# Validation report

**Scope** — December 19, 2026. One Mac, one installed desktop build, historical local records and independently created test homes. PASS means the stated observation met its criterion. FAIL means that specific expectation was not met. UNVERIFIED means the evidence cannot answer the question.

## Evidence register

- **E1 · Installation.** Bundle metadata, strict code-signature verification, role shortcuts and launcher source. The same executable path serves both profiles. Only the secondary desktop process was running during this audit. No startup action was taken.
- **E2 · Storage.** Allowlisted storage preferences, filesystem identity checks and open-file metadata. Both session roots, archives and locks resolved to the same respective objects. Each profile’s local catalog, configuration and title index were distinct. The running backend held the shared state and history files open.
- **E3 · Historical evidence.** The original migration report, handoff test source, prior verification, update review and later sync report describe a one-time merge, simultaneous use, saved-history handoff, idle-update interruptions and a later catalog alignment. These records are corroboration, not new tests of signed-in accounts.
- **E4 · Current view.** A read-only project listing in the active profile matched the previously reconciled project IDs, names, order and roots. Some configured directories were absent. No live conversation contents, authentication stores or live database queries were needed.

## Controls and method

The test used the signed installation’s bundled backend, separate temporary homes, synthetic workspaces and newly generated protocol definitions. The children had a minimal environment, denied access to the real user home and known production stores, and writes limited to the test area. The first probes denied network access. The completed-turn test allowed the backend to reach only a local responder on a dedicated loopback port. The responder generated fixed-format replies and compared random marker presence. No hosted inference, customer data, real credentials or production database edits were used.

**Control group.** Two fresh server processes used separate default storage and the same trial folder. Each registered that folder independently. File tests exchanged random bytes and a plain-text handoff. Both processes were stopped and recreated.

**Experimental group.** Two other test homes shared a disposable runtime state area and common session, archive and writer-lock locations. A created a project and a named thread. B queried them, opened another thread, tried to resume A’s thread and queried again after a rename. The first process exited before B resumed. A second run used complete synthetic turns and a local responder to measure context sent on the next request.

## Results

| Test | Status | Evidence and boundary |
| --- | --- | --- |
| T1 · Shared file writes A to B and B to A | PASS | Each backend wrote fresh bytes. The other backend’s read matched both the source bytes and the disk. Passed with separate and shared runtime state. |
| T2 · Independent projects and handoff note | PASS | The same folder had different project IDs. Each backend saw only its own registration. B read A’s random note and replaced it with a reply. Both read the reply after restarting. |
| T3 · Automatic conversation crossover with separate storage | FAIL | B could not load A’s newly named thread by ID. This expected negative control shows the limits of common files. |
| T4 · Shared project and thread discovery | PASS | B listed A’s project, checked its ID and roots, read the thread’s name and confirmed its project membership. |
| T5a · Read after rename | PASS | B retrieved the revised name on a new read while A was still running. |
| T5b · Automatic rename event | FAIL | No event arrived at B during a three-second observation without a dedicated subscription. This does not rule out other notification mechanisms. |
| T6 · Concurrent activity and exclusion | PASS | B created and named a different thread while A retained its own. B’s attempt to resume A’s thread returned an active-writer error. |
| T7 · Sequential handoff | PASS | B resumed A’s ID after A exited, renamed it and released it. A resumed the same ID and saw the new name. |
| T8 · Persistence across backend restarts | PASS | After both children exited, recreated servers discovered the same project and could resume the original thread. |
| T9a · Raw injected markers as visible chat items | FAIL | Raw markers reached the synthetic session file but produced no displayed turns or paged items. File presence alone failed this test. |
| T9b · Completed-turn context across A to B to A | PASS | On two independent runs B read the first user and assistant markers. Its request contained both plus the next user marker. Relaunched A read all four stored markers and sent all four with a fifth. This tests context transport, not model understanding. |
| T10a · Profile storage separation | PASS | Independent homes and UI data targets were confirmed. The control catalogs remained separate. This is not a security isolation test. |
| T10b · Current signed-in identity independence | UNVERIFIED | Prior reports describe distinct accounts. No credentials were inspected, no account was switched and no second live login was started. |
| T11 · Both GUI restarts, reboot and dual-window behavior today | UNVERIFIED | Only one desktop role was active. No live app or Mac restart was authorized or performed. Historical evidence is described in E3. |
| T12 · Future updates and managed-workspace compatibility | UNVERIFIED | No upgrade, cross-organization transfer or workspace policy change was attempted. |
| T13 · Complete availability of all configured project roots | FAIL | Some roots were missing even though the active catalog matched the saved inventory. No substitute folders were created. |
| T14 · Limited file rollback | PASS | After the trial, the new note was moved aside. The original file was the only item left and matched a separately saved copy byte for byte. |
| T15 · Full profile restoration and model recall | UNVERIFIED | No profile was restored and no live model evaluated the synthetic exchange. |

## Interpretation

The control supports a simple, reversible file-sharing workflow. The experiment shows how a particular build carried saved context across processes. The copy-and-paste prompt was reviewed against these steps. Its end-to-end execution on a second Mac remains UNVERIFIED. It gives no assurance about access control, complete UI parity, deterministic model responses, safe multi-writer history or future migrations. The public prompt deliberately stops at the file boundary.
