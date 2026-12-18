# Identity review and confirmed source mappings

Updated: 2026-12-17

## Confirmed by Dart

- Duplicate Instagram display-name pairs refer to the same person. Keep each Instagram account as its own source folder under the shared person folder; do not combine account transcripts.
  - Heather Olsen: `heatherolsen_1254615781666559` and `921603735907797`.
  - Matt Smith: `mattsmith_479457423452050` and `mattsmith_922790991625095`.
  - Trysta Lebow: `trystalebow_136228551710604` and `905766387491532`.
  - The two “FOLLOWERS & LIKES FOR FREE” display-name accounts are also the same sender identity per user's blanket confirmation, but retain them as separate source records and flag as likely spam.
- All duplicate SMS exports with the same base contact/group filename are the same contact/group. Keep every original export as a separate source folder under that shared contact/group. Repeated base names in the supplied SMS ZIP: Emily (2 files); My Romance Frenemy ❤️ and 2 others (4); Mom and 1 other (3); Lena and 1 other (2); My Romance Frenemy ❤️ and 1 other (3); Tyler (2); Grace and 1 other (2); Matt (2); +18339913448 (2); ʼUNKNOWN_SENDER!ʼ and 1 other (2); Makayla (2). Group names with different participant counts (e.g. “and 1 other” vs “and 2 others”) remain distinct groups.
- Emily is Instagram account @emilymr0se. The export's visible display name is “Emily 🥑”; map that account to the person folder Emily. The archive path ID is `emily_1023930949008408`; preserve that export ID as source metadata.

## Message-context matches

- Tiffany manual update -> SMS contact Tiffany. The SMS export contains the earlier conversation and a Dec 13, 2026 catch-up invitation; the supplied update continues the same post-holiday catch-up thread. High confidence.
- Kaylee manual update -> SMS contact Kaylee. The SMS export mentions the same Thermo workplace, forklift/scissor-lift certifications, day shift, 10-hour shifts, weekends with family, and the pediatric-nursing/school discussion. High confidence.
- Emily manual update -> SMS contact Emily and person Emily / @emilymr0se. The SMS export contains the same e-commerce business, Matt, Easter visit, soap-shop outing, and Dec 14, 2026 messages. High confidence.
- Ella manual update -> Instagram account Ella Brown (`ellabrown_982698032464250`). The Instagram thread explicitly discusses Saratoga Springs, moving there with her brother, and Bear Lake nostalgia. High confidence.
- Sarah manual update -> SMS contact Sarah. Dart confirmed the new messages are newer messages missing from the SMS export and are the same person. Keep the original SMS export and the newer update as separate source files under `Conversations/Sarah/`. The SMS Sarah says she is “Sarah from Instagram” on Feb 13, 2026. The SMS conversation discusses therapy, relationships, hobbies, coloring, Legos, and a possible hike; the newer update continues the hug/hiking discussion. This establishes the update-to-SMS identity match. The exact Instagram account is not conclusively identified yet: the export has two Sarah accounts (`sarah_1524184328983065` and `sarahgallup_1489478239120341`), and the SMS conversation's Feb 2026 topics appear closer to Sarah Gallup, but do not merge the Instagram account until corroborated.

## Instagram User accounts

All accounts exported with the display name “Instagram User” are intentionally kept together in a separate comparison area, with each account ID retained as a distinct source. Do not merge them into named people until individually identified.

- Original export contains 65 such accounts.
- 28 had already been transferred to GitHub and were moved under `Conversations/Instagram User/For later comparison/`.
- The remaining 37 still need to be transferred from the original Instagram export.

## Important handling rules

- Same display name does not automatically mean same individual unless Dart confirmed that duplicate display-name group.
- Preserve each account ID / phone number / original export filename as a distinct source folder.
- Never merge transcripts across sources. A person folder may contain multiple platform/account folders.
- Use message content and timestamps as evidence, but leave ambiguous matches unresolved.
