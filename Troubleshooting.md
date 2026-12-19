# Troubleshooting

Start with the active account, workspace and exact folder in Finder. Use only an approved test file. Save pending work before switching contexts.

| Symptom | What to check | Safe response |
| --- | --- | --- |
| A project is missing | Is this a cloud project, a local folder, or a remote coding environment? Is the section collapsed or sorted differently? | In the local coding view, open the existing authorized folder. Preserve cloud project membership. If the local picker is unavailable, stop and check the version and policy. |
| Same name, different files | Compare Get Info locations, mounted disks, links, Git worktrees, branches and pending edits. | Freeze edits and retain both versions. Let the owner select the original. Never sync by newest timestamp alone. |
| One account sees yesterday’s file | Save the first editor. Reopen the file from its full location. Test both directions with fresh text. | If only the sidebar is stale, refresh the view or switch away and back when safe. If bytes differ, check for offline copies and unsaved changes. |
| A chat or memory is missing | Check whether the setup shares only files. | Start a new authorized chat, ask it to read the reviewed note, and confirm the next step. A file-only setup does not transfer an old chat. |
| The note is ignored | Verify the exact folder, note filename, text and current sign-in. | Ask explicitly for the next action from that file. If it cannot be read, check access without broadening permissions. |
| A disk is missing | Check Finder for the original volume and exact mount point. A path might resolve through several links. | Reconnect only the intended disk. Do not create a blank replacement under the same name. Stop if the target cannot be verified. |
| The app reports an active writer | An older custom history arrangement may still hold the thread. | Finish the first task. With permission, quit the owning instance normally after saving, then retry. Never delete locks or force a second writer. |
| One window disappears after an update | Check the installed version, account indicator and available official sign-in controls. | Reopen only an approved context. Verify the folder with a disposable read. Do not reinstall old launcher flags or downgrade the database. |
| Same account opens twice | Check whether both windows belong to the same sign-in or switching is restricted. | Use the supported sign-in flow. If isolation cannot be confirmed, stop. Do not copy login data. |
| Unexpected content from another account | Determine whether a shared folder, cloud share or pre-existing history arrangement could explain it. | Stop processing immediately and follow [privacy guidance](Privacy_and_Security.md). |
| The app reports a damaged store | Note the exact error category and time without capturing private content. | Stop writes, preserve recovery points and contact support. Do not repair, merge or replace live databases. |

For a support request, share the app version, operating system version, whether the folder is local or removable, and the outcome of each synthetic test. Remove account names, project names, paths, private messages, device names and identifiers. See [backup and rollback](Backup_and_Rollback.md).
