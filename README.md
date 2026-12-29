# zabankhan-langs

Complete content for the newer languages of the Zabankhan app, served by GitHub
Pages. All data of one language lives in one repository: Italian (`it`) and
Russian (`ru`) are here; French, English, German and Spanish stay in
[zabankhan-learn](https://github.com/Ziaeemehr/zabankhan-learn) and
[zabankhan-dict](https://github.com/Ziaeemehr/zabankhan-dict). The one exception is
`dictation/`, which holds the dictation voices of all six languages.

| Path | Content |
|---|---|
| `<lang>/v2/` | Offline dictionary shards |
| `catalog.json`, `packs/<lang>/` | Lesson packs and starter dataset |
| `audio/<lang>/`, `images/<lang>/` | Lesson audio, covers and grammar posters |
| `video-pronunciation/<lang>/` | Caption index for real-speech clips |
| `dictation/<lang>-<sha256 start>.zip` | Dictation voices, one pack per language, made by `tools/video_dictation/voices.py` of the app; keep the old packs, published apps use them |
| `drafts/<lang>/`, `tools/` | Grammar sources and their merge scripts |

In the app, `LanguageSpec.contentRepo` names this repository. Paths match the two
older repositories, so their build tools (`build_packs.py`, `validate.py`, poster
renderer) work on this checkout too. Keep the published site under 1 GB.

## Licences and credits

The dictation voices are synthetic (Microsoft Edge voices).

The dictionaries are shared under CC BY-SA 4.0. They adapt English Wiktionary via
kaikki.org and use wordfreq. Persian meanings are AI generated. See the
[Italian](docs/italian-pack.md#credits) and [Russian](docs/russian-pack.md#credits)
credits. Both languages are experimental and have not been reviewed by a native speaker.
