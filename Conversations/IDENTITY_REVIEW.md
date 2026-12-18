# Identity review and confirmed source mappings

Updated: 2026-12-17

## Confirmed identity decisions

- Emily is Instagram account @emilymr0se. The export display name is “Emily 🥑”; place that source under the person folder `Emily/` and preserve its account ID in the filename.
- Dart confirmed the following duplicate Instagram display-name accounts refer to the same person. Keep each account as a separate source file directly inside that person's folder:
  - Heather Olsen: `heatherolsen_1254615781666559` and `921603735907797`.
  - Matt Smith: `mattsmith_479457423452050` and `mattsmith_922790991625095`.
  - Trysta Lebow: `trystalebow_136228551710604` and `905766387491532`.
  - The two “FOLLOWERS & LIKES FOR FREE” display-name accounts were also confirmed as the same sender identity; retain separate source files and flag likely spam.
- Dart confirmed that duplicate SMS exports with the same base contact/group filename represent the same contact/group. Keep every original export as a separate source file. Repeated base names in the supplied SMS ZIP include Emily (2), My Romance Frenemy ❤️ and 2 others (4), Mom and 1 other (3), Lena and 1 other (2), My Romance Frenemy ❤️ and 1 other (3), Tyler (2), Grace and 1 other (2), Matt (2), +18339913448 (2), ʼUNKNOWN_SENDER!ʼ and 1 other (2), and Makayla (2). Distinct group participant lists remain distinct sources.
- Tiffany, Kaylee, Emily, Ella, and Sarah have newer user-provided message updates. Keep each update in the matching person's folder. When the originating platform/source is established, append the continuation to that person's existing transcript for that source, under a clearly marked supplemental-continuation heading, without altering historical messages. When platform provenance is not established (Emily), keep a neutral supplemental record in the same person folder until provenance can be confirmed. Never invent timestamps.

## Cross-source matches

- Tiffany update -> SMS Tiffany: high confidence based on the continued catch-up thread and matching context.
- Kaylee update -> SMS Kaylee: high confidence based on matching workplace, certifications, schedule, family, and school discussion.
- Emily update -> SMS Emily and person Emily / @emilymr0se: high confidence based on matching business, people, visits, and dated messages.
- Ella update -> Instagram account Ella Brown (`ellabrown_982698032464250`): high confidence based on matching Saratoga Springs, her brother, and Bear Lake discussion.
- Sarah update -> SMS Sarah: Dart explicitly confirmed this match. Keep the SMS export and newer update as separate files in `Sarah/`. The SMS conversation identifies Sarah as “Sarah from Instagram” on Feb 13, 2026. The exact Instagram account remains unresolved: candidate accounts include `sarah_1524184328983065` and `sarahgallup_1489478239120341`. Do not assign either account to this person without stronger corroboration.

## Instagram “Instagram User” accounts

The original Instagram export contains 65 conversations displayed as “Instagram User”. Keep every account ID as a separate file in an `Unidentified/` or dedicated comparison area until individually identified. Do not merge them into named people based on generic display names. The earlier repository notes said 28 had been transferred; that historical count has not been re-audited against the current archive path-by-path.

## Unresolved identity policy

- A matching display name alone is not sufficient evidence to merge two sources.
- Preserve source account IDs, phone numbers, and original SMS export filenames.
- Keep group conversations separate from individual conversations.
- Use message content and timestamps as corroboration, not as permission to guess.
- Leave ambiguous records in `Unidentified/` and collect the unresolved candidates for Dart to review in a batch.

## Required file layout

Each person's folder contains the platform/source files directly, with no nested platform or account folders:

```
Conversations/
  Person Name/
    Instagram_<account_id>.md
    SMS_<phone_or_source_identifier>.md
    UserProvided_Update_platform_unverified.md (only if source is unverified)
  Unidentified/
    Instagram_<account_id>.md
    SMS_<phone_or_source_identifier>.md
```

For SMS exports where no phone number is supplied, use a stable identifier based on the original export filename and preserve that original filename in the transcript header. Never infer a phone number.

## Follow-up source comparison (2026-12-17)

The original exports were re-opened and message content was checked against the manual-update context.

- **Ella Brown:** The Instagram export account `ellabrown_982698032464250` contains the Oct 28–30, 2025 exchange about Dart reaching out after remembering Bear Lake and Ella saying she and her brother bought a house in Saratoga. This is a strong direct match to the newer Ella message asking about Saratoga and recalling Bear Lake. Keep it under `Ella Brown/`.
- **Sarah:** The Instagram export account `sarah_1524184328983065` is displayed as Sarah and contains the earlier 2024 discussion of the soap shop. The SMS `Sarah.txt` explicitly begins “Sarah from Instagram” on Feb 13, 2026. These facts establish a cross-platform relationship, but the SMS export does not identify the exact Instagram account. The account match is plausible but not fully proven from the archive alone; keep the candidate noted, do not merge automatically.
- **Emily:** The Instagram export has an account displayed as “Emily 🥑” with source ID `emily_1023930949008408`. The supplied SMS `Emily.txt` explicitly identifies its sender as Sara's sister Emily and discusses photography. The newer manual Instagram update mentions Matt, Easter, and a soap-shop visit, but the exported Instagram account's available history does not yet independently establish that it is the same Emily. Do not assume the handle `@emilymr0se` from the manual note is the export's account ID. Keep the account candidate pending corroboration.
- **Tiffany and Kaylee:** The SMS exports `Tiffany.txt` and `Kaylee.txt` exist and should be preserved as independent SMS sources. Their newer user-provided messages appear to continue existing relationships, but no exact Instagram account identifier has been established from the supplied evidence. Do not create or assign guessed Instagram accounts.
- **Sarah, Tiffany, Kaylee, and Emily:** The manual updates should remain distinct supplemental sources from the original SMS exports. The raw SMS exports are not replacements for the newer message updates.

These comparisons are source-derived clues, not a complete identity reconciliation. The 246 Instagram conversations and 158 SMS exports still need per-source transcript import and validation.


## Repository correction applied (2026-12-17)

The five incorrectly named `Instagram_manual_updates.md` records were relocated using a single Git tree commit, preserving their exact blob contents and person-folder placement:

- `Tiffany/SMS_Tiffany_user_provided_continuation.md` — SMS provenance supported by the identity review.
- `Kaylee/SMS_Kaylee_user_provided_continuation.md` — SMS provenance supported by the identity review.
- `Sarah/SMS_Sarah_user_provided_continuation.md` — SMS provenance supported by the identity review.
- `Emily/UserProvided_Update_platform_unverified.md` — kept neutral because the update's originating platform is not established by the supplied update itself.
- `Ella Brown/Instagram_ellabrown_982698032464250_user_provided_continuation.md` — Instagram identity match is strongly supported by the account ID and matching Saratoga/Bear Lake history.

The user-provided continuation files now live directly inside matching person folders. The user's latest instruction supersedes the older separate-file-only rule: append each continuation to its matching source transcript once the original source is present and confirmed, preserving the original transcript verbatim and placing the continuation after it with a clear provenance marker and no invented timestamp. Emily remains platform-neutral until verified.

The repository tree currently still lacks the original `Tiffany.txt`, `Kaylee.txt`, `Sarah.txt`, and `Emily.txt` SMS export transcripts, despite those source exports being present in the supplied SMS ZIP. These must be imported under the respective person folders as `SMS_<original_export_filename>.md`. Do not confuse `Emily-1.txt` with `Emily.txt`; keep the former unidentified unless independent matching evidence is found.


## Active completion checklist (supersedes older transfer notes)

- [ ] Import the 88 missing Instagram source transcripts (246 archive sources minus 158 original Instagram transcripts currently present).
- [ ] Import the 110 missing SMS exports (158 archive sources minus 48 original SMS transcripts currently present).
- [ ] Place the original `Tiffany.txt`, `Kaylee.txt`, and `Sarah.txt` under their named folders as SMS transcripts; place `Emily.txt` under `Emily/` only after confirming the source identity; keep `Emily-1.txt` separate in `Unidentified/`.
- [ ] Append Tiffany, Kaylee, and Sarah continuations to their matching SMS transcripts after import; resolve Emily's platform before appending; Ella's continuation belongs with the verified Ella Brown Instagram source.
- [ ] Reconcile all 404 archive paths to repository paths by exact Instagram account ID or original SMS filename.
- [ ] Compare every repository transcript with its original ZIP entry; preserve raw lines, timestamp order, attachment references, and all non-text blocks.
- [ ] Audit every filename's platform prefix and every person's folder assignment; keep group chats and ambiguous identities separate.
- [ ] Produce a final unresolved-identity list for user review and update transfer counts only after verification.


## Latest source-folder reconciliation (2026-12-17)

Completed:
- Imported the full original SMS export `Tiffany.txt` as `Tiffany/SMS_Tiffany.txt.md`.
- Appended Tiffany's user-supplied updated exchange to that transcript as a dated-unknown continuation and removed the duplicate standalone update file.
- Moved five existing SMS transcripts from `Unidentified/` into named contact folders where the source labels provide the corresponding person name: Adam, Karissa, Paul Saunders, Quentin Lowe, and Stephanie Haacke.
- Kept the separate Stephanie Haacke group conversation under Unidentified because it includes another participant and should not be merged with the one-to-one transcript.

Still unresolved:
- `Emily.txt` versus `Emily-1.txt` and the Instagram Emily account: keep distinct until conversation-history evidence confirms a match. The newer Emily update remains platform-neutral.
- `Sara.txt` versus the phone-number SMS export whose first message identifies the sender as Sara: do not merge based on first name alone.
- Generic SMS labels such as Jessica, Joy, Sam, Matt, Kyle, Tyler, and Maty remain distinct until source-history matching establishes the actual person.
- Numeric-only senders, unknown senders, and multi-participant group chats remain separate.


## Current structure correction — 2026-12-18 (supersedes older layout notes)

The canonical layout is now one person folder with one Markdown file per distinct source directly inside it. There are no nested platform/account folders.

```text
Conversations/
  Person Name/
    +15551234567_SMS.md
    accountname_123456789_Instagram.md
    SMS_OriginalExportName.md
  Unidentified/
    +15551234567_SMS.md
    accountname_123456789_Instagram.md
```

- SMS phone sources use the phone number as the stable identifier, with _SMS.md to identify the source.
- Instagram sources preserve the username and numeric account ID, with _Instagram.md.
- SMS exports without a known phone number use the original export name as the identifier; do not invent a number.
- Multiple accounts or numbers belonging to the same person remain separate files in that person's folder.
- Group chats remain separate sources. Do not split a group conversation into individual conversations.
- Uncertain identities remain in Unidentified/ or in their existing explicitly unverified folder.

### Structural audit results

A recursive GitHub tree check after the correction found 281 total files under Conversations/, comprising:
- 279 conversation/source records.
- 160 Instagram-labelled files.
- 118 SMS-labelled files.
- 1 platform-neutral Emily user-provided update.
- 2 documentation files (IDENTITY_REVIEW.md and TRANSFER_STATUS.md).
- 162 person/source folders.
- 0 nested files below the person-folder level.
- 0 remaining legacy Instagram_... or SMS_... prefix filenames.
- 0 remaining .txt_SMS.md filename suffixes.
- 0 duplicate Instagram account IDs across person folders.

These are structural filename counts, not verified archive-coverage counts. The archive inventory remains 246 Instagram conversations (inbox plus message requests) and 158 SMS text exports. Some current source-labelled files are user-provided continuations rather than complete original exports; the full archive-to-repository reconciliation and transcript comparison remain incomplete.

### Duplicate account folders consolidated

The following same-account-ID duplicates were consolidated into one person folder, retaining differing prior transcript renderings inside the canonical account file for audit: Lena/LenaWinn; Riya Singh/Riya singh; Ana Wright/ana wright; Ashlyn Richardss/ashlyn._.richardss; Abby/a•bb•y display-name folders; Keshi Mateu/keshi mateu😍❤️; Sadie/sadie 🦢; Anika/✨𝒶𝓃𝒾𝓀𝒶✨; Samm/𝖘𝖆𝖒𝖒🦷; and Muhammad Yusufi/Unidentified.

No additional cross-person identity merges were made solely from similar names.

### Manual-update cleanup

- Tiffany's supplied continuation remains appended to the original Tiffany SMS transcript; the duplicate unknown-account Instagram-labelled copy was removed.
- Kaylee's supplied continuation remains in Kaylee/Kaylee_SMS.md; the duplicate unknown-account Instagram-labelled copy was removed. The original Kaylee.txt export is still not present in the canonical transcript.
- Sarah's supplied continuation remains in Sarah/Sarah_SMS.md; the candidate Instagram-account-labelled copy was removed because the exact Instagram account is not proven. The original Sarah.txt export is still not present in the canonical transcript.
- Emily's update remains in Emily/UserProvided_Update_platform_unverified.md; the duplicate unknown-account Instagram-labelled copy was removed.
- Ella's supplied update remains associated with the Ella Brown account ID, but the full original Instagram export still needs to be restored/compared. The current file should not be treated as a complete source transcript.

### Known remaining accuracy work

- Reconcile all 246 Instagram archive entries and 158 SMS export filenames against the current files by exact source ID/path.
- Import missing originals, including the known missing Kaylee and Sarah SMS exports and the original Ella Brown Instagram export.
- Compare each transcript against its exact ZIP entry, including timestamps, original order, message blocks, attachment placeholders, and media references.
- Review source files currently in named folders where the original account/number-to-person link is not yet supported.
- Do not mark the project complete based on file counts alone.


## Group conversation placement correction — 2026-12-18

A follow-up review identified group chats stored under participant-list or group-title folders. These are not individual people, so they were moved into the shared `Conversations/Group Conversations/` folder. This includes five Instagram group threads and eight SMS group threads. Their original account/source identifiers and transcript contents were preserved. Individual contact folders remain separate; no group thread was split into individual conversations.

The latest recursive tree audit now reports 281 total files under Conversations/: 279 source/update records plus the two documentation files. The 279 records include 160 Instagram-labelled files, 118 SMS-labelled files, and one platform-neutral Emily update. There are 157 non-group folders (including Unidentified) and 13 files in Group Conversations/. There are still no nested folders below person/group folders, no legacy platform prefixes, no malformed .txt_SMS.md names, and no duplicate Instagram account IDs across the current source files. These remain structural counts, not proof that every original archive entry is present or verified.
