# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Antworte immer auf Deutsch, in einfachen Worten ohne Fachjargon.

- Nur ich nutze dieses Dashboard (eine Person, keine anderen Nutzer).
- Vor jeder Änderung: kurz in einfachen Worten erklären, was du vorhast.

## Overview

A personal finance dashboard. GitHub: `Purpegurk/Finanzen` (public). Everything is in a single `index.html` of about 2,500 lines (all HTML, CSS and JS inline, no build step, no package manager, no tests, no linter).

Run it by opening `index.html` in a browser or serving the folder statically, for example `python -m http.server`. It loads Google Fonts from a CDN, so it needs internet to look right.

All UI text, comments and identifiers are German (Swiss German spelling: `ss` instead of `ß`, «Guillemets»). Keep it that way.

Publishing: from now on the user commits and pushes changes with GitHub Desktop (no longer via GitHub's web "Add files via upload"; older history still shows those delete/upload commit pairs). Don't commit or push unless asked.

## Structure

This is a single-page app with sidebar navigation (`goTo(id, el)`) and sections Vermögen, Konten, Übersicht, Budget, Leitsätze, Ziele, Buy the Dip and Strategie. Each section has `render…()` functions, and `renderAll()` redraws everything.

Dark mode is set by the `[data-dark]` attribute, which overrides the CSS variables in `:root`.

## Data

- State lives in `localStorage` under `fin_saner_v3`. It syncs to `data.json` in the **private** repo `Purpegurk/Finanzen-Daten` through the GitHub Contents API. The user enters the token at runtime, and it is stored only in `localStorage` (`fin_gh_token`). Never hard-code tokens or personal data in `index.html`: the code repo is public.
- Autosave is blocked until the first GitHub load finishes (`_syncReady`), and while a conflict is open.
- **When you change the data format, increment `APP_VERSION`.** A client that sees remote data with a higher `appVersion` marks itself `_outdated` and stops saving, so an older tab can't overwrite newer data.
- Live portfolio and market values come from an optional external tracker API. Its URL and key are in `localStorage` (`fin_tracker_url`/`fin_tracker_key`), and it is called at `/api/portfolio` and `/api/market`. The app only reads from it.
- Accounts are data, not code (`DEFAULT_ACCOUNTS` is empty). Flags: `invest` counts toward "Investiert", and `crypto` counts toward the crypto share.
