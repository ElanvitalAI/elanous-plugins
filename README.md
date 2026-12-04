# Elanous plugins

The official, free Elanous plugin marketplace. Each plugin is a set of skills — and, for Elanous, graphs — signed and published with `elanous market publish`.

| Plugin | What it adds |
|---|---|
| `elanous-basics` | Web search and crawling (`omni-crawl`), link digests (`omni-digest`), project onboarding (`project-onboarding`), a grilling interviewer (`grill-me`), photo OCR intake (`photo-intake-ocr`). Asks for `XAI_API_KEY`, `UPSTAGE_API_KEY` and an optional `FIRECRAWL_API_KEY` as connection settings |
| `elanous-media` | Building videos (`video-builder`) and word-timed motion B-roll (`motion-broll`) |
| `video-broll` | Cut word-timed motion B-roll into a talking-head video — the first plugin with a graph (`graphs/broll-line.yaml`) |
| `job-coach` | Career coaching from an interview: job candidates matched to Korea's NCS competency units, researched courses and a report — personal mode and an enterprise HRD mode. Needs a public-data NCS service key (`NCS_SERVICE_KEY`) |
| `elanous-hwp` | Korean HWP/HWPX documents: read to Markdown (`hwp-read`), write from templates (`hwp-write`), fill existing forms (`hwp-fill`) — plus `to-md`/`from-md` step kinds for graphs. Needs `python3`; legacy `.hwp` reading uses the optional, user-installed `hwp5txt` |
| `hangul-docs` | Hangul Docs (HWP · HWPX): read `.hwp`/`.hwpx` to Markdown with every table as JSON and CSV, create `.hwpx` or `.hwp` from Markdown in Korean official layouts, fill existing forms keeping their formatting, and convert HWP ⇄ HWPX (`hangul-docs` skill, `read`/`create`/`fill`/`convert` step kinds). Needs `node` ≥ 20 and `npm`; on first use installs the open-source `kordoc` (MIT) and, for writing `.hwp`, `@rhwp/core` (MIT) at pinned versions |

## Install in Codex

```bash
codex plugin marketplace add ElanvitalAI/elanous-plugins
codex plugin add elanous-basics@elanous
```

## Verify

`marketplace.json` is signed as bytes by `index.sig` (Ed25519). The official public key is `keyId 4d809b69` — the same key Elanous trusts by default. Each package under `<plugin>/<version>/<sha256>.tgz` matches the `artifact.sha256` in the index.

- Signed index (static): https://elanvitalai.github.io/elanous-plugins/marketplace.json
- Build your own plugin: https://github.com/ElanvitalAI/elanous/blob/main/docs/build-a-plugin.md

## Licenses

Apache-2.0 (see `LICENSE`), except `skills/motion-broll/` inside `elanous-media` and `video-broll`, which is MIT from Barty-Bart/motion-graphics (its own `LICENSE` and `SOURCE.md` are included; the bundled Geist fonts are OFL). `image-first-shorts` is PolyForm Noncommercial 1.0.0 — adapted with permission from Gongnyang AI Lab (credit in its `SOURCE.md`); noncommercial use only, and its `LICENSE` notice and `SOURCE.md` must stay in every copy. `hangul-docs` bundles no third-party code; the MIT packages it installs at first use are listed with their license texts in its `THIRD_PARTY_NOTICES.md`.
