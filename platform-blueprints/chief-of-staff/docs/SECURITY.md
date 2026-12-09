<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates.

SPDX-License-Identifier: MIT
-->

# Security and Data Handling

## What Stays on the PC, and What Leaves

| Stays on the PC | Leaves the PC |
|-----------------|---------------|
| Your mail, messages, tickets, tasks and chats (one local database) | Task context, to the cloud model, for ranking, chat and summaries |
| Finding tasks, search and speech to text | Web search questions, to the cloud model |
| Sign-ins and keys (Windows Credential Manager) | Calendar changes, to Outlook, after you approve each one |

## Controls

- **Approval:** the assistant can only suggest calendar changes. Each approval covers one exact
  change and expires after 24 hours. It writes to nothing else.
- **Hidden instructions:** content from your sources is treated as data, so an email can't make
  the assistant act.
- **The app itself:** its local service answers only this PC, and only with its own token.

## Removing Everything

Nothing is deleted automatically. To remove it all, sign out (`cos auth signout --all`), then delete
the `%LOCALAPPDATA%\ChiefOfStaff` folder. Uninstalling keeps your data unless you tick the option to
clear it.

## Known Gaps

| Gap | What to do |
|-----|------------|
| The local database is protected only by your Windows account | Use full-disk encryption |
| Task context, which may quote your mail, goes to the cloud model | Choose a provider your data policy allows |
| A crafted email could still mislead a summary or a ranking | Changes always need your approval |
| No central logging or management | Pilot with a small group first |

## Reporting a Vulnerability

Report to AMD PSIRT (psirt@amd.com). Don't open a public issue.
