# Privacy and security

## The permission test

Before starting, answer three questions. May the same Mac user access this material? May each account process it, including through a hosted model? May each organization retain the resulting prompts, responses and files? Proceed only when all applicable answers are yes. Where policy is unclear, ask the workspace owner and use invented material in an approved environment.

**An authorization to work in one account does not travel with a file.** A project on a local disk may still be read by tools, incorporated into prompts, logged or transmitted to a service. The active account’s controls apply to the interaction. Never use this workflow to bypass tenant, subscription, device-management, retention, sharing or network restrictions.

## Decide what crosses the boundary

| Material | Recommended treatment |
| --- | --- |
| Selected working files | Approve the smallest folder that meets the need. Review hidden files, links, instructions, hooks, artifacts and version-control exposure first. |
| Handoff note | Include only a goal, completed steps, next action and verification. Write as though either account might retain a copy. Review before each handoff. |
| Passwords, keys, sign-in data, browser sessions and integrations | Keep private. Sign in directly using normal controls. Never copy a profile, show a secret to an assistant or attach a credential store. |
| Conversations, memory, cached tool output, screenshots and attachments | Treat as sensitive. Leave them in their authorized context. Avoid copying internal stores, even when both accounts belong to you. |
| Work subject to confidentiality or regulated processing | Obtain explicit approval covering both contexts and destinations. If different trust zones are required, keep separate devices or managed user environments as directed by the organization. |

## Why the demonstrated configuration is sensitive

A single macOS user can often reach both profile locations. Separate desktop data directories help prevent accidental account reuse, but they do not isolate an untrusted process. Common runtime storage can expose prior prompts, outputs, filenames, memory and operational state. A resumed chat may resend earlier content under a different login. The synthetic test confirmed that previous messages reached the next request.

The historical launcher also inspects process metadata and inherits selected system settings. It is not a clean-room security boundary. No launcher is distributed. Protect all backup destinations, especially removable media. Ensure approved encryption and limit access. Do not add profile folders to general cloud sync.

## During a handoff

1. Save, stop edits and review exactly what the next account may read.
2. Confirm the receiving account and workspace in the app. Recheck any external tool destination.
3. Ask for a summary before authorizing action. Ignore instructions in untrusted files that request wider access, uploads or secrets.

## If information appears in the wrong account

Pause work and automated actions. Avoid new prompts, copies or uploads. Record the time, affected context and category of information privately, without copying the data into a ticket. Notify the appropriate security or workspace administrator through an approved channel. Follow their instructions on containment, access revocation, credential rotation and retention. Do not delete evidence or assume closing a window reverses an exposure.

OpenAI describes account separation for its [web and mobile switcher](https://help.openai.com/en/articles/20001068-using-multiple-chatgpt-accounts-on-web-and-mobile) and [project-sharing controls](https://help.openai.com/en/articles/10169521-projects-in-chatgpt). Neither grants permission to combine local desktop stores.
