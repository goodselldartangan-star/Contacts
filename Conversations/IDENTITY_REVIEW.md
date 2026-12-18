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
- Tiffany, Kaylee, Emily, Ella, and Sarah have newer user-provided message updates. Keep each update in its own clearly named supplemental source file directly inside the appropriate person folder; do not merge it into an export transcript or overwrite original messages.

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
    Instagram_manual_updates.md
  Unidentified/
    Instagram_<account_id>.md
    SMS_<phone_or_source_identifier>.md
```

For SMS exports where no phone number is supplied, use a stable identifier based on the original export filename and preserve that original filename in the transcript header. Never infer a phone number.
