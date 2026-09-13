# Server Update: Schema v28

Schema v28 preserves the optional workshop-record link on a Scratch Pad note.
Schema v27 adds opt-in note sharing: a note appears on another device only when
**Share with workspace** is enabled. Private notes remain backed up to their
source device.

## Safe update

Use the Supabase bundle attached to the **same Inventorinator release** as the
app. Replace the extracted server bundle as a complete unit. Keep its
`migrations/`, `install-or-update.sh`, and `apply-migrations.sh` together. Do
not copy individual SQL files or run SQL manually.

1. Back up the PostgreSQL database.
2. Replace the server's complete Inventorinator Supabase bundle with the new
   extracted bundle.
3. From that bundle, run:

```sh
./apply-migrations.sh
```

4. Confirm the updater ends with:

```text
Inventorinator schema v28 is ready.
```

If the updater reports that its v28 migration is missing, the server directory
contains a mixed bundle. Replace the complete bundle from the release and run
the same command again.

## Verify Scratch Pad

Open Scratch Pad on two paired devices. Create a note and turn on **Share with
workspace**. It should appear under **Shared with workspace** on the other
device. A note without that toggle remains private to its device while its
backup remains available for recovery and removed-device review.
