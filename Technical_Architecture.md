# Technical architecture

## Finding

One macOS application bundle served two launch profiles under one Mac user. A custom launcher routed each instance to a distinct Codex home and desktop user-data directory. Both homes selected the same local runtime state area and resolved session and writer-lock paths to common targets. Project roots pointed to existing working folders. A separate, one-time reconciliation aligned local catalogs and copied selected library files.

These are three mechanisms with different guarantees. Edits reach a shared file through the filesystem. Saved thread history reaches another backend through common runtime storage. Separately cached navigation and duplicated assets can drift.

## The reproducible baseline

~~~text
       Approved login A                  Approved login B
       private app state                 private app state
       private history                   private history
                |                                 |
          local project A                   local project B
                |                                 |
                +--------------+------------------+
                               |
                    One approved folder
                    work files + reviewed note
~~~

A local project is a registration of a folder. It can have different internal IDs in each context. Verify the directory on the actual volume and perform a two-way content test. A new chat can read a reviewed note when asked. Separate registrations were sufficient in the isolated control. The [setup prompt](Universal_Codex_Setup_Prompt.md) implements this design only.

## The custom installation examined

~~~text
                  One signed application bundle
                               |
                   Custom role-aware launcher
                   /                       \
         Instance A                       Instance B
    independent home A               independent home B
    desktop user data A              desktop user data B
    local indexes A                  local indexes B
             |                               |
             +---------------+---------------+
                             |
          +------------------+--------------------+
          |                  |                    |
     Local state        Session files        Writer locks
     and history        and archives         per thread
          |
     Project registry ---------> Existing working folders
                                 on mounted volumes

   One-time work included merging missing history, aligning
   profile catalogs and copying selected assets.
~~~

Diagram labels describe roles. Paths are intentionally generic. Both processes run with the same operating-system identity. A second profile is not a security boundary.

## Evidence and implementation details

Evidence identifiers refer to [Validation](Validation_Report.md). This section describes observations. Do not use it as installation instructions.

| Layer | Observed mechanism | Consequence |
| --- | --- | --- |
| Bundle | One signed executable and a bundled app-server component. Two pairs of desktop shortcuts target a custom launcher. | Both roles use the installed build. No separate binary patch was necessary. E1 |
| Startup | The launcher matches a role, serializes launches per role, focuses an existing instance or starts one from a neutral working directory. It constructs a restricted environment. | Two launches can coexist. The launch lock only protects startup. It does not serialize editing. E1 |
| Profile | Per-role CODEX_HOME and CODEX_ELECTRON_USER_DATA_PATH plus an aligned user-data-dir argument. The launcher sets CODEX_APP_SERVER_USE_LOCAL_DAEMON to zero. | Different homes, desktop caches and settings. These desktop controls are implementation details. Their necessity in other versions is untested. E1–E2 |
| Local state | Separate config.toml files have equal sqlite_home settings. The common area includes state, thread history, turns, memory, goals, queue and logs databases. | More than conversation text can be exposed. The current scope of every table is unknown. E2 |
| Transcripts | The two sessions paths converge locally. Older branches and archived_sessions resolve to external storage. | Losing a disk can remove access to only part of a thread’s material. E2 |
| Writers | Both thread-writer-locks paths resolve to one directory. A second resume was refused while a writer held the thread. | Finish and release the first backend before a handoff. Never remove a lock to force access. T6–T8 |
| UI | Each home has its own global settings store, desktop catalog and session title index. A shared project registry exists as well. | Matching roots can coexist with different sorting, cached locations or missing sidebar entries. E3–E4 |
| Library | Selected images, attachments, visualizations, custom skills and loose working documents were reconciled once. Some shortcuts point to live folders. | A link follows its target. Copies can diverge. No general library replication service was established. E3 |
| Cloud | No cloud invitations, account merges or remote project moves were part of this design. | Local state cannot establish access to the other workspace’s cloud projects. E1 through E4 |

### Sequence of custom changes

1. The operator created separate profile locations, launcher shortcuts and a neutral startup directory. A preliminary migration separated the secondary data and repaired references to compressed session files.
2. A one-time local migration imported missing records into the common store, reconciled session paths and connected both session trees and locks. The original report records an active primary process during parts of this work. It was **not** a proven atomic migration across all stores. Do not repeat it on live data.
3. New session storage was moved back onto the internal disk after a removable-volume failure. Historic paths still depend on mounted storage. Both profiles explicitly disabled installation of updates while idle. That setting is incidental to sharing.
4. A later maintenance pass reconciled profile settings, project-to-chat assignments, indexes and library copies, produced snapshots and corrected two folder references. It did not install continuous replication. No direct recurring job was found in the inspected startup locations. Indirect or remote triggers remain possible.

## Twelve practical questions

| Question | Answer and evidence |
| --- | --- |
| 1. Same physical project files? | Yes for the accessible common roots checked. Two backends wrote and read identical bytes. Some stored roots were unavailable. E4, T1 |
| 2. How is history shared? | Common SQLite-backed state plus session files and coordinated writers in the custom setup. A one-time import reconciled prior histories. The portable setup keeps histories separate. E2–E3, T3–T7 |
| 3. Can the other instance continue a conversation? | The fixture resumed the same thread in both directions after release. Older local verification corroborates handoff. Current signed-in desktop continuation is unverified. T7–T9 |
| 4. Are changes immediate? | Saved bytes and updated thread metadata were readable on demand. A three-second listener received no update. No guaranteed push, streaming or sidebar refresh. T1, T5 |
| 5. After app restart? | Both test servers exited and reopened successfully. A restarted Personal view matched the earlier catalog. A fresh two-GUI restart was not performed. E4, T8 |
| 6. After a reboot? | Paths and launcher files are persistent. Automatic relaunch, mount order and two-account continuity after a reboot remain unverified. T11 |
| 7. Simultaneous use? | Two backend processes worked on different threads. One active writer blocked another for the same thread. Two authenticated windows were observed previously. No protection against concurrent edits to one file. E3, T6 |
| 8. Separate identities? | Different profile homes and desktop data locations, file-based credential-store preference and separate normal sign-ins. Prior verification reports distinct identities. Current credentials were deliberately not inspected. E1–E3, T10 |
| 9. Exclusive information? | Separate configuration, local view preferences and plugin directories remain profile-specific. Service entitlements, cloud membership and billing follow the signed-in service. Local history, associated artifacts and possibly runtime memory are exposed by the custom design. E2, T10 |
| 10. What about updates? | One bundle serves both roles. Prior updates closed instances and reopened one role. A release may change paths, storage schemas, locks or flags. No new update was initiated. E3, T12 |
| 11. What can go wrong? | Stale catalogs, conflicting edits, incomplete copies, lock conflicts, missing disks, unexpected data processing and incompatible migrations. See [privacy](Privacy_and_Security.md) and [recovery](Backup_and_Rollback.md). |
| 12. What is essential? | The portable workflow needs authorized folder access, the exact same folder and independent sign-ins. A note carries selected context. The lab tested a combined history configuration, not the necessity of each internal flag. Two app copies, an external disk, scheduled copying and database surgery are unnecessary for the portable workflow. T1–T4 |

## Supported surface and references

The vendor documents [opening a folder](https://developers.openai.com/codex/app/), the [Codex home](https://developers.openai.com/codex/config-advanced/), [runtime state settings](https://developers.openai.com/codex/config-reference/) and the [app-server interface](https://developers.openai.com/codex/app-server/). These individual capabilities do not establish a supported multi-account history store. Treat the observed combination as unsupported for deployment. No private launcher, profile, executable or migration script is bundled.
