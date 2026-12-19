# Codex on Mac — Multiple Accounts, One Workspace

**Use multiple OpenAI Codex accounts on one Mac to work on the same local project files.**

This macOS guide shows how to open one approved folder with your personal and work accounts, verify edits in both directions, and pass along the next step with a short note. The setup keeps sign-ins and chat histories separate.

## Choose the right level of continuity

| What you want | What this package provides |
| --- | --- |
| One working copy of selected files | A guided setup using ordinary local projects. Both contexts must be allowed to use those files. |
| A clear next step | An optional handoff note that you control. The next chat must explicitly read it. |
| The same saved conversation in two clients | A documented custom experiment. Two isolated backends resumed one synthetic conversation. The public setup does not join account histories. |
| Matching cloud projects, memories or subscriptions | Outside this setup. These remain subject to the active account and workspace. |

Begin with the [quick start](Quick_Start_Guide.md). For guided setup, copy the complete [Codex prompt](Universal_Codex_Setup_Prompt.md). The prompt inspects first and waits for approval.

You need two authorized sign-in contexts, access to the same local folder, permission to use its contents under both accounts, and a verified backup before changing existing work. One context at a time is enough. No second application installation or external drive is required. If you lack permission or the app cannot open a local folder in both contexts, stop at the assessment.

## Inside the package

- [Architecture](Technical_Architecture.md) explains the custom Mac, including the distinction between a project catalog and a working directory.
- [Validation](Validation_Report.md) records what passed, what failed and what remains unknown.
- [Privacy](Privacy_and_Security.md), [backup and rollback](Backup_and_Rollback.md) and [troubleshooting](Troubleshooting.md) cover safe operation.
- [Illustrated guide](Shareable_Guide.pdf) is the public reading copy. [Announcement](Social_Media_Announcement.md) is an optional draft.

Independent technical field report, December 2026. No vendor affiliation or guarantee. This package contains documentation only. It installs no services and sends no invitations.
