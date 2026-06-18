# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Blitz Word Challenge** is a single-file, offline, mobile-first party game (игра в объяснялки). A host draws a Russian word and must explain it using only words that start with one chosen letter (П / С / В); the rest of the table guesses. The entire app — UI, logic, data, and the React runtime — lives in one file: `index.html`.

The UI language and all content are **Russian**, stored as `\u`-escaped Cyrillic in the source.

## No build system

There is no `package.json`, no bundler, no test runner, no linter, and no dependencies to install. This is intentional: the app must run offline by opening a static file.

- **Run / test changes:** open `index.html` directly in a browser (`file://`), or serve it (`python3 -m http.server`). There is nothing to compile.
- React 17 and ReactDOM are **vendored inline as minified production builds** (the first two `<script>` blocks). Do not edit, reformat, or "upgrade" these — treat them as opaque binary blobs.

## Where the app code lives

Everything authored by hand is the **third `<script>` block** (`index.html:315`–`index.html:617`), an IIFE. Within it:

- `DATA` (`index.html:318`) — a ~540-entry array, all on one minified line, of word cards: `{ w: word, d: definition, lvl: difficulty 1–5 }`. This is the game's word deck.
- `shuffle()` — Fisher–Yates; produces the play order (`deck`).
- `App()` — the sole React component. State: `letter` (active explanation letter), `deck` (shuffled cards), `pos` (current index), `reveal` (whether the hint/definition is shown), `flip` (a counter used as a React `key` to retrigger the card-entry animation).
- `CSS` (`index.html:362`) — a template string of keyframes/global rules, injected via a `<style>` element inside the render tree.
- `S` (`index.html:385`) — a dictionary of inline-style objects; this is how all components are styled. `ACCENT`/`ACCENT2`/`TEXT`/`MUTE` are the color constants feeding it.
- Mounted at the bottom via `ReactDOM.createRoot(...).render(React.createElement(App))`.

## Conventions to follow

- **No JSX.** There is no Babel/transform step, so all UI is written with `React.createElement(...)` (note the `/* @__PURE__ */` markers). Keep using `React.createElement` — introducing JSX would break the app since nothing compiles it.
- **Styling is inline-object based.** Add or edit entries in the `S` object and reference them as `style: S.foo` (merge with spread for conditional states, e.g. `{ ...S.btn, ...active ? S.btnActive : {} }`). Reserve the `CSS` string for things inline styles can't do (keyframes, pseudo-selectors like `:active`/`:disabled`).
- **Adding words:** append objects to `DATA` in the `{ w, d, lvl }` shape. Russian text is written as `\uXXXX` escapes to keep the file ASCII-clean.
- **Keep it single-file and offline.** Do not add external CDN links, fonts, or network calls — the game is meant to work with no connection.
- **Animation retrigger pattern:** bumping `flip` (used as the card's `key`) forces React to remount the card so the `flipIn` animation replays. Preserve this when changing card transitions.

## Git workflow

Active development branch: `claude/claude-md-docs-khzum9`. Push with `git push -u origin claude/claude-md-docs-khzum9`. Do not open a pull request unless explicitly asked.
