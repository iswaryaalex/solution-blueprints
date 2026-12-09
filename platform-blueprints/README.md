<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates.

SPDX-License-Identifier: MIT
-->

This directory contains non-k8s based blueprints: applications that run on a single AMD machine.

| Blueprint | Status | Description |
|-----------|--------|-------------|
| [AMD GAS + Cisco DefenseClaw: Deskside Governed Secure Agent Gateway](deskside-governed-secure-agent-gateway/README.md) | Experimental | A governed local agentic stack on AMD Ryzen AI Max: run AI agents on real work with every action permitted, contained and audited. Built on GAS v0.1.0 and Cisco DefenseClaw. |
| [Deskside Secure Agent Gateway](deskside-secure-agent-gateway/README.md) | Experimental | Earlier engineering snapshot of the gateway |

**Experimental:** an early release for evaluation and pilots; it may change between versions.
**Preview:** an installable preview release, ahead of general availability.

## Adding a Platform Blueprint

A blueprint is a high-level guide and use case; the software's own docs are the reference.

| File | What it's for |
|------|---------------|
| `docs/README.md` | Overview, how it works, the use case, getting started, a runnable walkthrough, limits |
| `docs/DEPLOYMENT.md` | Production deployment, security controls, monitoring and known gaps |
| `blueprint.yaml`, `licenses.yaml` | Metadata, the version it describes, third-party licenses |

Keep it simple and true:

- Plain words, short sentences, tables over paragraphs.
- Every fact comes from the software it describes; link to its docs rather than restating them.
- Only claim what's tested; write "pending" for anything not measured.
- No internal names, hosts or keys; example addresses use `example.com`.
- Say what it can't do.
