<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates.

SPDX-License-Identifier: MIT
-->

# Deployment and Security

For IT and security teams rolling Chief of Staff out to employees' PCs. The app's own documentation
is the reference: [install](https://github.com/amd/chief-of-staff/blob/main/docs/install.md) and
[architecture](https://github.com/amd/chief-of-staff/blob/main/docs/developer/architecture.md).

## What Gets Installed

| | |
|---|---|
| Installer | A per-user MSI; no admin rights needed |
| Application | `%LOCALAPPDATA%\Chief of Staff`: the desktop app, its private runtime and the local model server |
| Data | `%LOCALAPPDATA%\ChiefOfStaff`: the database, logs and backups |
| Background service | A task at Windows logon (`cosw.exe`) that runs syncs and the morning briefing |
| Local backend | Listens on this PC only (`127.0.0.1:8765`) and requires a token |

If endpoint security blocks `cosw.exe`, the app still works while it's open, but the unattended
morning briefing doesn't run. Allow it to keep the briefing.

## What Stays on the PC, and What Leaves

| Stays on the PC | Leaves the PC |
|-----------------|---------------|
| Fetched mail, messages, notes, tickets, tasks and chats, in one local database | The content each cloud job needs: task context, relevant item text, pull-request diffs |
| Finding tasks, search, speech to text | Web search queries, to the cloud model |
| Sign-ins and keys, in Windows Credential Manager or a file encrypted to the Windows account | Approved calendar changes, to Outlook |

To keep every job off the public cloud, use the **Private** profile. Cloud token use is counted in
the app, but no spending cap is enforced.

## Controls

| Risk | Control |
|------|---------|
| The assistant changes something without the user | Chat can only propose calendar changes. Each approval covers one exact change; unapplied proposals expire after 24 hours; only meetings the user organizes can be changed. The app writes to no other service |
| Hidden instructions in an email or message | Source content is passed to the model as data. The only action the assistant can take is a calendar proposal, which needs the user's approval. Injected text can still mislead a summary or ranking |
| Credentials exposed | Kept in Windows Credential Manager or encrypted to the Windows account; never in the database, a config file or a log |
| Another program or web page drives the app | The backend listens on this PC only, and checks a token, the host and the request origin |

## Updates

The app checks its releases at startup and every six hours, and verifies a signed update manifest.
It installs an update only when the user chooses **Install and restart**, and backs up the database
first.

## Removing Everything

Uninstalling from Windows **Settings → Apps** keeps data and sign-ins. To remove both, run the MSI,
choose **Remove**, and tick **Clear existing app data and settings**. Cleared data goes to the Recycle
Bin; sign-ins are deleted.

## Known Gaps

| Gap | What to do |
|-----|------------|
| The local database is protected only by the Windows account | Use full-disk encryption |
| Cloud jobs send work content to the model provider | Choose a provider your data policy allows, or use the Private profile |
| A crafted email could mislead a summary or ranking | Calendar changes still need the user's approval |
| No central management or audit export | Pilot with a small group; agree settings up front |
| The installer isn't code-signed yet | Distribute the MSI from the project's Releases page only |

## Reporting a Vulnerability

Report to AMD PSIRT (psirt@amd.com). Don't open a public issue.
