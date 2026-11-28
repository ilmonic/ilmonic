# FINISH — resume, set up the final layout and fonts, regenerate, deploy. No new scope.

You are resuming interrupted work in the project at `C:\ilmon\Masūdāt\quran_querer`. Goal: the folder
`C:\ilmon\Masūdāt\Qur’ān` (apostrophe is U+2019) must hold 6,350 notes (114 surah + 6,236 ayah) built ONLY from the
Quran.com data already cached in `data/`, in the final layout below, with the three fonts visible in Obsidian, and with
NOTHING inserted, generated or altered in the Qur'anic text.

## Hard rules
1. Content comes only from the cache in `data/` (fetched from Quran.com). Nothing Qur'anic is typed, recalled, generated,
   corrected or completed by you, in code, tests, docs or notes. If the cache lacks something, report it; never fill it.
2. The ONLY allowed changes to displayed text: Arabic `.trim()`; translation: trimEnd, first letter capitalized (one
   character, only its uppercase), `<sup foot_note=ID>n</sup>` → `[^n]`, whitespace differences (e.g. non-breaking space →
   space); footnote HTML → text with lists/paragraphs kept (continuation lines indented 4 spaces, blank line before a list
   and before the next `[^n]:`); footnote verse-reference links (text unchanged, never on Bible citations); the fixed
   label `Footnote unavailable (HTTP 404 for ID <id>).` for the two footnotes the API can't return (18:66, 21:30).
3. Other text in notes: property names, tags, the fixed alias labels, callout labels, class names. Nothing else.
4. Presentation codes (U+FDFD and the surah-name private-use codes) live only in `snippets/quran.css`, never in notes.
5. Writes: the project folder and `os.tmpdir()` (never a literal `/tmp`). Exceptions only in step 7.
6. NO new scope: no mutation tests, ledgers, manifests, extra reports, live fetches (never re-run the 30-minute fetch).
   Keep tool output short (counts, heads/tails; never print whole files).
7. Quota safety: after every step update `status/PROGRESS.md` (done / next exact command). If you suspect your quota is
   almost used, write PROGRESS.md first. A later agent must be able to resume from it.
8. Retry limit: 3 attempts per failing check, then stop and tell me exactly what fails.

## Decisions (closed — don't ask)
- Surah note body: `<span class="quran-surah-name surah-<n>">` with the API Arabic name, then the About callout. No Bismillah
  in surah notes, including surah 9.
- Ayah note title: the Bismillah (Arabic of verse 1:1 from data, trimmed) as a link to THAT ayah on quran.com, class
  `quran-bismillah`, for ALL 6,236 ayat including surah 9 (one constant `BISMILLAH_ON_SURAH_9_AYAT = true`).
- Classes: `quran-arabic` (Hafs font), `quran-bismillah` (bismillah.ttf), `quran-surah-name` (surah_names.ttf) + per-surah
  `surah-<n>`; one snippet `quran.css`. The rename from `bismillah-title` is approved.
- Capitalization ON. Translation 131 stays from the cache (not obtainable live); no more attempts.
- Bismillah look: thin glyph, normal weight, about 25.6px, synthetic bold off (already implemented).
- The real vault folder currently has about 8 notes; they are disposable and will be replaced.

## Layout (placeholders only; `TEMPLATES.md` is generated from the real code and must match)
```
AYAH NOTE
---
aliases:
  - "<s>:<v>"
  - "Surah <name>, verse <v>"
  - "Qur'an <s>:<v>"
  - <translation segments from the existing alias logic>
tags:
  - "noteType/reference"
  - "subjectType/ayah"
surahName: "[[<nameArabic> · <name>|<name>]]"
surahArabicName: "[<nameArabic>](https://quran.com/<s>)"
surahNumber: <s>
ayahNumber: <v>
arabicContent: "<ARABIC FROM DATA>"
---
> [!quote] <span class="quran-bismillah">[<BISMILLAH FROM DATA 1:1>](https://quran.com/<s>/<v>)</span>
> <span class="quran-arabic"><ARABIC FROM DATA></span>
>
> <TRANSLATION FROM DATA, with [^n] markers>

[^n]: <footnote text>

SURAH NOTE
---
aliases:
  - "Surah <name>"
  - "Chapter <s>"
tags:
  - "noteType/reference"
  - "subjectType/surah"
surahNumber: <s>
surahArabicName: "[<nameArabic>](https://quran.com/<s>)"
verses: <n>
revelationPlace: "<place>"
revelationOrder: <n>
---
<span class="quran-surah-name surah-<s>"><nameArabic FROM DATA></span>

> [!info]+ About Surah <name>
> <shortExcerpt FROM DATA>
```
Quote callouts have no `+`. YAML starts at byte 0; strings JSON-quoted; numbers bare; one trailing newline.

## Steps

**Step 0 — resume.** `git status`, `git log --oneline -8`, current branch (expected `wip-task7`, last known commit `0a4062f`).
Read `CONSTITUTION.md`, the Task 8 interim report, `TEMPLATES.md`, and `status/PROGRESS.md` if it exists. Commit any
uncommitted work as "wip". Run `npm test` (expect about 58 passing, offline). Create or update `status/PROGRESS.md`.

**Step 1 — templates and snippet final.** Make the generator match the layout and decisions above (including the surah-9
ayah title constant). Regenerate `TEMPLATES.md` and `snippets/quran.css` (`scripts/buildSnippet.js`). Confirm that the set
of classes used in generated notes equals the set defined in `quran.css`. `npm test` green. Commit.

**Step 2 — link sanity (no report file).** Confirm: no link is preceded by a Bible book name (whole-word match); compared with
the Task 4 audit, the removed links are exactly the 24 Bible citations. Print the links that exist now but not in
Task 4 (expected about 4, e.g. 2:219) one per line with ±40 characters of context; any that is not a real Qur'an
reference, fix. Commit.

**Step 3 — stage the full tree.** `node index.js --out <os.tmpdir()>\quran-final-staging` (cache only, no network). Print the path.

**Step 4 — content-equality check.** Write `scripts/checkNotes.js --dir <tree>`: independent of `utils/` (reuse the
comparison code from `scripts/statusRun.js`), offline, exit non-zero on any failure, writes `CHECK_PASS.json`
`{ treeHash, fileCount, time }` ONLY on a full pass. It checks:
- 114 folders and 6,350 `.md`, no other files; names `<nameArabic> · <name>` (surah) and `… · <n>` (ayat).
- Frontmatter at byte 0, parses, key order as in the layout, one trailing newline.
- Ayah: the callout span and `arabicContent` equal the data's Arabic `.trim()` exactly; the translation equals the data
  (markers → `[^n]`) after collapsing whitespace on both sides, except at most the first letter, uppercase only; footnote
  definitions equal the cached footnote text after your own minimal HTML→text conversion (strip tags, decode only
  entities that occur, remove backslash escapes, list/paragraph layout) with link wrappers unwrapped; list items in the
  notes == `<li>` in the cached HTML (all footnotes); placeholders only for the footnote IDs recorded as failures;
  title Bismillah text == data 1:1 trimmed, linked to that ayah; class names as decided.
- Surah: span text == `name_arabic`; class `surah-<id>`; excerpt == `shortExcerpt`; `verses`, `revelationPlace`,
  `revelationOrder` from data; no Bismillah callout.
- No U+FDFD or private-use character in any note; every link wrapper's target exists, its label equals the matched text.
Print one line per check with counts (Arabic trimmed, capitalized, link wrappers, placeholders). Run it on the staging tree.
Fix the CAUSE of any failure (never edit a note by hand), restage, rerun. Commit.

**Step 5 — compare with the approved tree.** Diff every ayah note against the approved preview backup
(`os.tmpdir()\quran-preview-approved-*`). Allowed difference kinds only: the Bismillah class rename line; footnote link
lines; the title of surah-9 ayat. Print counts per kind. Any other difference: STOP and show me 3 examples.

**Step 6 — preview vault, then STOP for me.** Build `os.tmpdir()\quran-preview-vault` from the exact tree that passed
Step 4 (never from another): the notes, plus `quran.css` in its `.obsidian\snippets\` enabled in ITS appearance.json only.
Print its path and tree hash, open it with `explorer`. Then ask me through the question tool (OK / problem I'll describe):
(1) surah 1: the surah-name glyph shows (no box) and the About callout; (2) surah 2, 9, 114: the glyph shows;
(3) ayah 1:7: Bismillah title thin and clickable, Arabic in the Hafs font; (4) ayah 73:20: footnote links open the right
ayat; (5) ayat 4:11 and 5:33: the lists sit inside their footnotes. If anything is wrong: fix the cause, restage,
recheck (Steps 3–5), rebuild the preview, ask again.

**Step 7 — deploy (only after I answer OK).**
a. Tell me to close the real vault in Obsidian, and wait for my confirmation.
b. Make `scripts/deploy.js` require `CHECK_PASS.json` whose tree hash equals the staging tree AND the notes of the preview
   vault I approved (replace any old PROVENANCE_PASS requirement; leave `test/provenanceGuard.test.mjs` passing).
   Keep its other safety checks (target basename exactly `Qur’ān`, only directories and `.md` files). List the target's
   current contents; if anything is not a generated note, STOP and tell me.
c. `npm run deploy -- --from <staging>` (dry run, summary only), then `--apply` (approved; don't ask again). Verify SHA-256 of
   every deployed file against staging: 0 mismatches.
d. Pre-approved by me: copy `snippets/quran.css` to `C:\ilmon\.obsidian\snippets\quran.css` (if a different file exists,
   back it up to `os.tmpdir()` first). Then, with Obsidian closed, back up `appearance.json` to `os.tmpdir()`, add `"quran"`
   to `enabledCssSnippets` (create the key if missing), keep the JSON valid and change nothing else. Touch nothing else in `.obsidian`.
e. Run `scripts/checkNotes.js --dir "C:\ilmon\Masūdāt\Qur’ān"`; it must pass. Report: 114 folders, 6,350 `.md`, 0 other files, and
   the count of `.md` files outside `Qur’ān` before and after (must be equal).
f. Tell me to reopen Obsidian, wait for indexing, and look at surah 1 and ayah 1:7.

**Step 8 — finish.** Add a short README section "Regenerate" (the 4 commands: stage, check, preview, deploy) and a
LIMITATIONS note (3 lines: translation 131 is the cache fetched 2026-11-13, give its full SHA-256; fonts work on this PC
only; presentation codes live in CSS only). Fast-forward merge `wip-task7` into `master` and tag `release-1`. Keep all
backups and branches. Delete nothing else.

## Reply format
One line per step: DONE / FAILED / NOT RUN + the key number. Then the final tree hash and the commit list. No long report.