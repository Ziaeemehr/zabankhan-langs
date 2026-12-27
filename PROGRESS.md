# Progress of the lessons up to B1

Plan: `docs/LESSONS-B1-PLAN.md` in the app repository. No native speaker has read or listened to the content.
Units 1 to 3 had their second review from Luna, except es unit 2; that one and units 4 to 10 had it from Claude Haiku, with its edits checked by Claude Opus.

| Language | Level | Text | Review 1 | Review 2 | Audio | Pictures | Published |
|---|---|---|---|---|---|---|---|
| it | A1 | 10 units | done | done | 240 clips | 58 of 60 | v2, 2026-12-27 |
| ru | A1 | 10 units | done | done | 240 clips | 54 of 60 | v2, 2026-12-27 |

A2 and B1 have a curriculum only (`drafts/<language>/curriculum.json`).

## Pictures still to make

- [ ] `it.a1.vaporetto`
- [ ] `ru.a1.tram`, `ru.a1.card`, `ru.a1.station`

They wait for the Codex quota. `tools/lesson_pictures.py LANG A1` makes only the missing ones. The level is already published (`tools/publish_level.py LANG A1 --pictures-later`); commit the new pictures under the same names, no new pack version is needed.

Pictures with a small fault, good enough to keep: `ru.a1.snow` 2 (Dasha has no skates on).

## Audio to listen to

Whisper heard something else; several are only spelling: `it.a1.cognome` t3 and t5, `it.a1.pane` t6, `it.a1.dentista` t7, `it.a1.vaporetto` t7, `ru.a1.directions` t8, `ru.a1.board` t4, `ru.a1.coat` t3 and t7.
