# fuzdev.tsv-format

Each release freezes one [tsv](https://github.com/fuzdev/tsv) version into its
`.vsix` — the formatter is bundled, not resolved at install time, so new tsv
fixes arrive only in a new extension release. Every entry names the tsv version
it ships.

## Unreleased

- chore: bundle tsv 0.13.0 (through 0.12.0): formatting and parsing fixes. Output
  matches Prettier in more layouts, and Svelte text after inline elements formats
  stably in one pass. Some input that formatted under 0.11.0 is now a parse error,
  as in tsc or Svelte: a parenthesized pattern in a destructuring assignment, a
  keyword spelled with an escape, and in Svelte `<div/ >` and an invalid
  component name. Ignore-file handling is unchanged

## 0.1.6

- chore: bundle tsv 0.11.0 — formatting and parsing fixes and performance
  improvements. Some input that formatted under 0.10.0 is now a parse error: a
  `//` comment in CSS, a stray token in a CSS rule block, and a few TypeScript
  forms tsc rejects. Ignore-file handling is unchanged

## 0.1.5

- chore: bundle tsv 0.10.0 — formatting and parsing fixes; output follows
  Prettier 3.10 and prettier-plugin-svelte 4.2. Ignore-file handling is
  unchanged
- fix: an engine trap inside the ignore matcher is reported as a trap again;
  freeing the matcher after the trap threw its own error, which replaced the
  trap and kept the recovery from reinstantiating the engine

## 0.1.4

- chore: bundle tsv 0.8.1 — formatting and parsing fixes (more meaning-carrying
  parens and comment placements kept, `prettier-ignore`d type members kept
  verbatim) and CSS support for Tailwind v4's `*` wildcard in custom property
  names. No extension changes; ignore-file handling is unchanged

## 0.1.3

- chore: bundle tsv 0.8.0 — formatting and parsing fixes and performance
  improvements; deeply nested input is refused as a parse error instead of
  overflowing the engine's stack. Ignore-file handling is unchanged
- feat: a Svelte source the formatter refuses to print (a lone CR inside an
  in-tag `//` comment) is reported as `refused` rather than as a parse error
- chore: ship tsv's `NOTICE` beside the bundled WASM and declare the license
  `0BSD AND BSD-3-Clause` — the WASM compiles in the WHATWG named character
  references, under BSD-3-Clause

## 0.1.2

- chore: bundle tsv 0.5.0 — formatting and parsing fixes and performance
  improvements. No extension changes; ignore-file handling is unchanged

## 0.1.1

- chore: bundle tsv 0.4.1 — formatting and parsing fixes, tracking
  Svelte 5.57.0. No extension changes; ignore-file handling is unchanged

## 0.1.0

- feat: initial release, bundling tsv 0.4.0 — format-on-save for TypeScript/JS,
  Svelte and CSS in both the desktop and web (`vscode.dev` / `github.dev`)
  extension hosts, via a single non-configurable `DocumentFormattingEditProvider`
- feat: honor the same ignore files the tsv CLI does — `.gitignore`,
  `.formatignore` and `.prettierignore` hierarchically inside a repo,
  `.formatignore` alone outside one — plus tsv's directory pruning, so a save
  touches exactly the files `tsv format` would
- feat: report parse failures and engine traps on a `⚠ tsv` status item and a
  `tsv` Output channel, recovering the WASM engine so one bad document can't
  break format-on-save for the rest of the session
