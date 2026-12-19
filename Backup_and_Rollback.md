# Backup and rollback

## Before opening an existing project

1. **Set a boundary.** Confirm that both contexts may access and process the folder, including hidden files. Identify the original by its full path and volume. If two copies exist, pause until their owner chooses one. Record the original project registrations in a private location. Do not put the record in the shared folder.
2. **Save and pause.** Finish active work. Close editors on the files being protected when safe. If other tools keep changing them, arrange a quiet window. Do not interrupt another person’s work.
3. **Protect a complete copy.** Use an approved encrypted backup destination outside the project and outside either account’s upload areas. Include hidden, ignored and untracked working files, assets and required metadata. Check linked targets, submodules and externally stored dependencies separately. A Git commit alone misses unsaved and untracked work. Follow organizational rules for credential-bearing content. Never make a second account a backup destination.
4. **Prove recovery.** Restore a harmless sample to a different empty folder. Open it and compare its contents or checksum with the original. Check that the backup inventory covers every required directory and external dependency. Record date, scope, exclusions, verification and a private restore location. If verification fails, do not continue.
5. **Plan a small change.** List only newly added registrations, trial files and the proposed note, including expected contents or fingerprints. An empty new trial needs a record that its path was previously absent. Keep a copy of any later changes worth retaining.

The public procedure does not change sign-ins, home paths, databases, launchers, system permissions or account settings. There is no reason to duplicate a profile for it.

## Undo the portable setup

1. Stop new edits. Save current work to an approved private location, including changes made since the backup. Compare the change record with the current folder. Preserve every unexpected or edited file.
2. In each context close only the views added during setup. If a menu clearly offers **Remove from recent** without deleting content, it can clear a shortcut. Leave ambiguous Delete or Remove controls alone. If the project was already present, leave it registered.
3. Move unchanged, newly created trial files to a private review folder. Archive an approved note only if its owner agrees. Leave pre-existing files alone. An empty trial folder may be kept or archived. Check version-control status so no handoff note is accidentally published.
4. If an original was damaged, restore the backup to a new folder, compare it with the latest work and reconcile differences with the owner. Replace anything only after explicit approval and a verified copy of the newer state. A normal rollback needs no bulk restore.
5. Reopen the original work in the intended context. Check its full location, a known file, pending edits, original registrations and account indicator. Record the result and any remaining access. Retain backups according to policy.

Closing a view does not revoke OS access, undo completed uploads, or erase service-side history. If sensitive material crossed a boundary, follow [incident guidance](Privacy_and_Security.md).

## If the Mac already has shared runtime storage

The portable steps cannot safely split an existing shared history. Both clients may have written unique information since the original configuration. Restoring an old profile over today’s store could lose both sets of changes.

- Stop automatic setup. Record link locations and destinations using metadata. Get approval from the data owner and an administrator or vendor support specialist.
- Schedule downtime. Finish work and obtain permission before closing every writer, including background clients. Do not attempt a file-by-file copy of a running SQLite store.
- Use an approved, access-controlled, consistent system backup that covers every relevant volume, external target, settings file and database sidecar as one recovery point. Keep access restricted to the original owner. Do not export authorization data or restore another person’s identity.
- Have the specialist verify a restore in an isolated environment. Retain the current shared state and pre-change recovery points. Use documented vendor migration or recovery facilities for separate clean profiles and normal sign-in. If no supported separation method exists, keep the recovery points intact and stop.
- Validate owned projects and authorized histories independently before retiring any legacy path. Never remove locks, rewrite records, or repoint a live profile to a stale snapshot. Any reversal of a custom launcher must follow its own recorded pre-change mapping.

This guide provides a complete rollback for the file-only setup. It makes no guarantee of lossless separation of a previously combined history.
