# Conversations archive

## Directory and filename convention

Each first-level directory represents one person or one explicitly unresolved/group identity. Conversation files live directly inside that person's directory; there are no per-platform subdirectories.

- Instagram: `Instagram_<account_name>_<account_id>.md`
- SMS/MMS when the source phone number is known: `<phone_number>.md`
- SMS/MMS when the export provides only a contact/display label: `<contact_label>_SMS.md`
- Unconfirmed identities remain in a clearly labeled folder or retain an `unconfirmed` label. Do not merge them based only on a similar display name.
- Group threads remain under `Group Conversations` unless participants and identity can be confidently resolved.

## Formatting and preservation

Transcripts should preserve source wording, timestamps, chronological order, attachment references, and source identifiers. Do not silently deduplicate separate exports: compare their contents and source metadata first.

## Structural cleanup

The Instagram files were renamed to use the `Instagram_` prefix. Numeric SMS filenames were changed to the phone number without an `_SMS` suffix. Transcript contents were not rewritten during these filename-only changes.
