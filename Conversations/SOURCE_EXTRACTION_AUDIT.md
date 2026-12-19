# Original-export extraction audit

Audit date: 2026-12-18

This report records a fresh structural extraction/validation of the two supplied original archives. It is **not** a certification that the existing person-named conversation files have all been replaced or verified.

## Archive fingerprints

| Archive | SHA-256 |
|---|---|
| `instagram-moohot1-2026-12-16-rvVcL7im.zip` | `7c9703498180ce40d76c607158b4c09d37f6b5a6e891051b8ec81a79911ab349` |
| `message.zip` | `ab60361c70b7554e12766a6cf639acc62162bde170aab8e2993667fb27eec556` |

## Instagram extraction validation

- 246 distinct chat folders found under the export's `messages/inbox` and `messages/message_requests` directories.
- 247 HTML message files found across those folders.
- 62,208 message container blocks (`div._a6-g`) found.
- Sender headings were present in all 62,208 blocks.
- 77 blocks had no `div._a6-p` text body. These may represent attachment/event-only messages; they must not be silently discarded and need separate media/event inspection.
- One conversation spans multiple HTML files; source files must be combined in their original sequence.

The correct HTML structure uses `h2._a6-h` for the sender, `div._a6-p` for message body, and `div._a6-o` for displayed date. An earlier extraction attempt used incorrect selectors. Any previous package built with those selectors must be considered superseded.

## SMS extraction validation

- 158 TXT source entries were found in `message.zip`.
- Each TXT file was copied verbatim into its staged Markdown file inside a fenced `text` block.
- A byte/text content check against each original ZIP entry passed for all 158 staged transcripts (after normalizing the UTF-8 BOM and final newline only).

## Repository snapshot

The GitHub `Conversations/` tree contained 264 files at the time of this audit, including documentation. Presence of a file does not prove it contains the full original transcript. Existing files still require source-by-source comparison, especially the previously identified Emily, Kaylee, and Sarah SMS files.

## Remaining work

1. Compare every one of the 246 Instagram chat folders and 158 SMS entries with the existing person/source files.
2. Restore missing/truncated transcript bodies, retaining the exact source entry path and account/number.
3. Inspect the 77 Instagram blocks without text bodies for media/event references and preserve available metadata.
4. Keep multiple source accounts and SMS transcripts separate until identity is supported by evidence.
5. Mark a source verified only after content, sender, ordering, timestamps, and available attachment/event references have been compared.
6. Publish a review list for uncertain person matches rather than merging them.

## Staging artifact

The corrected extraction package is named `Conversations_Source_Reconciliation_corrected.zip` in the ChatGPT conversation attachment. It contains source-extracted Markdown files and a CSV manifest. It is an extraction baseline, not yet a fully reconciled final repository tree.
