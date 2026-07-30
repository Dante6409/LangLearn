# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

LangBench is a single-file, static language-learning web app (`index.html`). There is no build step, no package manager, and no dependencies — it's plain HTML/CSS/JS in one file, opened directly in a browser or served statically.

It has two independent features on one page:
1. **Translate & practice** — paste text, translate it via a free API, then hide either the original or the translation and try to reconstruct the hidden side. A word-level diff scores the attempt.
2. **Flashcards** — front/back flashcard playlists, organized per language pair, with a play mode, persisted to `localStorage`.

## Running it

There's no dev server config. To run and test changes in a real browser (needed because `fetch` calls to the translation API behave more reliably over HTTP than `file://`):

```bash
python3 -m http.server 8000 --directory .
# then open http://localhost:8000/index.html
```

There is no lint, build, or test tooling in this repo — verify changes by loading the page and exercising the feature manually (or driving it with a headless browser).

## Architecture

Everything lives in `index.html`: styles in one `<style>` block, markup in `<body>`, and logic in a single `<script>` block containing **two separate self-invoking IIFEs** that are intentionally decoupled:

- **IIFE 1 — Translate & practice.** Owns the `From`/`To` language `<select>`s at the top of the page, the Original/Translation/Attempt panels, Notes, and the Quick Translator widget. It exposes one thing globally for the other IIFE to reuse: `window.LL_langName(code)` (language code → display name).
- **IIFE 2 — Flashcards.** Reads the same `From`/`To` `<select>` elements (by ID) to know the active language pair, but otherwise owns its own state, rendering, and `localStorage` persistence. The two IIFEs do not call into each other beyond that one global function.

Both features key off the same "active language pair," but treat it differently:
- Translate & practice cares about **direction** (source vs. target matters — it's what gets sent to the translation API and what "hide the original" vs. "hide the translation" means).
- Flashcards treats the pair as **unordered** — playlists are filed under a `pairKey` built by *sorting* the two language codes and joining them (`currentPairKey()`), so swapping From/To resolves to the same playlist set instead of fragmenting it.

### Translation backend

All translation (main translate, the diff-practice flow, and the Quick Translator) goes through `translateChunk()`, which calls the free MyMemory API (`api.mymemory.translated.net`) directly from the browser — no backend, no API key. Because MyMemory has a practical per-request length limit, `translateFullText()` splits long input into ~450-character, sentence-boundary-aware chunks via `chunkText()` and stitches the results back together. Translation quality/output is whatever the free API returns (it can be inconsistent for short phrases) — this is a known limitation, not a bug to chase.

### Rendering approach

No framework — state is plain JS objects (`state` in IIFE 1; `cards`/`playlists` in IIFE 2) mutated directly, with explicit re-render functions called after every mutation (`renderPanels()`/`updatePracticeTarget()` in IIFE 1; `renderAll()` → `renderPlaylists()`/`renderList()`/`renderPlayCard()` in IIFE 2). DOM updates are done via `innerHTML` template strings (flashcards) or direct `createElement`/`textContent` (practice panels). There's no diffing/virtual DOM, so re-render functions rebuild the relevant DOM subtree wholesale each time.

The Original panel is a special case: it's an editable `<textarea>` that gets destroyed and recreated (`renderPanels()`) whenever it's hidden/shown, since "hidden" swaps it out for a placeholder `<div>`. When editing it, always read/write through `getOriginalText()` / `state.original` rather than assuming the `#originalInput` element is currently in the DOM.

### Flashcards persistence & migration

Cards and playlists persist to `localStorage` under `langbench_flashcards` and `langbench_playlists`. Every playlist has a `langPair` (a sorted pairKey) and every card belongs to a `playlistId`; a default "Quick reference" playlist is auto-created per language pair the first time it's needed (`ensureDefaultPlaylistForPair`). There's one-time migration logic at startup for a pre-pair-aware version of the app that had a single fixed-id `quick-reference` playlist — if that legacy ID is found, its cards and ID get rekeyed onto the current pair's default playlist. Don't remove this migration without confirming no users still have the legacy shape in `localStorage`.

Playlist rename is a deliberate slow-double-click on the selected playlist's name (400–1500ms between clicks — `RENAME_CLICK_MIN_MS`/`RENAME_CLICK_MAX_MS`), not a dedicated button, so it doesn't fire on a normal fast double-click or an unrelated single click.

### Diff scoring

Practice-attempt scoring uses a word-level LCS diff (`diffWords()`/`tokenize()`/`normalize()`) shared by the Check-attempt flow, comparing the user's attempt against whichever side (original/translation) is currently hidden. Words are normalized (lowercased, punctuation-stripped) for matching but rendered with their original casing/punctuation in the output.
