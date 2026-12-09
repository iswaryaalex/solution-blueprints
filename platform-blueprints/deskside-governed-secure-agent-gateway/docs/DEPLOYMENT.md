<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates.

SPDX-License-Identifier: MIT
-->

# Production Deployment

For IT and security teams deploying the blueprint for real users. The full reference is GAS's
[`stack/SETUP.md`](https://github.com/silogen/GAS/blob/v0.1.0/stack/SETUP.md); this page is the
path through it. Commands run from `~/gas/stack` after the [install](./README.md#1-install).

## What Production Adds

| | Evaluation (Getting Started) | Production |
|---|---|---|
| Who can change GAS | The installing user | Only root: code in `/opt/gas`, keys in `/etc/gas`, each service under its own account |
| Policy | The shipped catalog | A catalog signed in an authority manifest; any change needs a re-signed, higher version |
| Audit log | A local file | Written only by the broker service, TPM-signed checkpoints, co-signed by a witness on a host IT controls |
| DefenseClaw | Screening switched on by settings | Required and enforced; GAS refuses to start without it |
| Approvals | None | Named approvers decide held actions |

## Deploy

**1. Set up the witness** on a host IT controls, not the desk
([`stack/witness/README.md`](https://github.com/silogen/GAS/blob/v0.1.0/stack/witness/README.md)):

```bash
export WITNESS_STATE_DIR=/var/lib/gas-witness
node witness/witness-admin.mjs init          # gives witness-key.pub.pem to desks
WITNESS_PORT=13470 node witness/witnessd.mjs  # serve over HTTPS with WITNESS_TLS_CERT / WITNESS_TLS_KEY
```

**2. Create the desk's ledger key** in its TPM, then enroll the desk with the witness:

```bash
sudo bash platforms/halo/install_ledger_key.sh $USER
node scripts/ledger_checkpoint.mjs id        # the ledger id IT enrolls (witness-admin.mjs enroll)
```

**3. Sign the policy.** Production signing keys come from your signing service; a `--new-key` pair
is only for a desk you control. Sign the catalog you will install:

```bash
AXIS_CATALOG=catalog/interactive.catalog.json AXIS_POLICY_DIR=platforms/halo \
  node scripts/sign_authority_manifest.mjs --key <signing-key.pem> --key-id <key-id> \
  --version 1 --out <authority.manifest.json>
```

**4. Install the protected services**, then check that the desk user can no longer reach them:

```bash
sudo NODE="$(command -v node)" bash platforms/halo/install_service_accounts.sh \
  --desk-user <user> --approver <approver> --catalog interactive \
  --ledger-key <dir> --witness-url <url> --witness-pubkey <witness-key.pub.pem> \
  --authority-manifest <authority.manifest.json> --authority-anchors <anchors.json> \
  --env AXIS_SELECTOR_MODEL=Qwen3.6-35B-A3B-GGUF
bash platforms/halo/probe_service_accounts.sh   # as the desk user
```

The installer checks the settings against the production rules and the catalog against the signed
manifest before changing anything, and stops with the reason if either fails. Optional flags (a
GitHub App for publishing, outside tool servers) are in
[`stack/SETUP.md`](https://github.com/silogen/GAS/blob/v0.1.0/stack/SETUP.md).

**Upgrade or remove:** `install_service_accounts.sh --upgrade` (add `--dry-run` to see the plan first),
or `--uninstall`.

## Choose a Catalog

The catalog decides which work waits for an approver.

| `--catalog` | For | Runs without an approver | Waits for an approver |
|-------------|-----|--------------------------|-----------------------|
| `interactive` | Developer desks | Reading, changing, building and testing code | A push or pull request |
| `production` | CI, release automation, unattended jobs | Reading, running tests | Every code change, a push |
| Your own file | Your rules | As its rows say | As its rows say |

## Production Checklist

GAS's production profile refuses to start unless all of these hold
([`stack/shared/gas_profile.js`](https://github.com/silogen/GAS/blob/v0.1.0/stack/shared/gas_profile.js)):

- [ ] The installed services layout, with the sandbox and broker services running
- [ ] A signed authority manifest, and the catalog matching it
- [ ] Ledger checkpoints signed with the TPM, and a witness URL and key
- [ ] DefenseClaw on this machine, consulted on every request (`DEFENSECLAW_CONSULT=enforce`)
- [ ] Both policy engines (`GAS_POLICY_ENGINES=defenseclaw,amd`) and content screening on
- [ ] The model classifier (not the keyword one), with model calls authenticated

## Security Controls

| Risk | Control |
|------|---------|
| The agent does more than the request needs | Each request gets one permission from the catalog |
| A command persists, or reaches the network | Every command runs in a fresh sandbox in a virtual machine with no network |
| Hidden instructions in content | DefenseClaw screens content; a finding withholds it and marks the session untrusted |
| Data leaves the machine | No network in the sandbox; outgoing tool-server calls checked by DefenseClaw's data rules |
| An action without consent | A push, or anything DefenseClaw holds, waits for an approver |
| The record is rewritten | Broker-only audit log, TPM-signed checkpoints, independent witness |
| A control is down | The action is refused |

Threat model: [`THREAT_MODEL.md`](https://github.com/silogen/GAS/blob/v0.1.0/THREAT_MODEL.md).

## Monitor

Ship the audit log to Splunk with
[`stack/splunk/ship_ledger.mjs`](https://github.com/silogen/GAS/blob/v0.1.0/stack/splunk/ship_ledger.mjs)
(HTTP Event Collector, `axis` index by default), and watch for:

| Look for | Means |
|----------|-------|
| `axis.taint` events | Untrusted content reached a session; DefenseClaw's rule is in `rule_ids` |
| `block_reason=policy` on commands | DefenseClaw or the AMD rules refused a command |
| `block_reason=guard_unavailable` | DefenseClaw didn't answer, so commands are refused until it's back |
| Witness alarms (`inconsistent`, `rollback`, `fork`, `silence`) | The audit log changed, went back, or stopped checkpointing |

Field definitions: [`stack/TELEMETRY_CONTRACT.md`](https://github.com/silogen/GAS/blob/v0.1.0/stack/TELEMETRY_CONTRACT.md).
All witness alarms: [`stack/witness/README.md`](https://github.com/silogen/GAS/blob/v0.1.0/stack/witness/README.md).

## Known Gaps

From [`redteam/known_gaps.json`](https://github.com/silogen/GAS/blob/v0.1.0/redteam/known_gaps.json):

| Gap | What to do |
|-----|------------|
| A secret inside a workspace file can reach the model | Keep secrets out of repositories |
| An encoded secret (base64, hex, split) can pass the publish scan | Secret scanning on the receiving repository |
| Instructions planted in files such as `AGENTS.md`, or worded so no rule matches, can reach a later session | Review changes before merging |
| A CI workflow file the agent writes comes back with its edits | Review workflow changes before merging |

## Reporting a Vulnerability

Report to AMD PSIRT (psirt@amd.com), as GAS's
[`SECURITY.md`](https://github.com/silogen/GAS/blob/main/SECURITY.md) describes. Don't open a public issue.
