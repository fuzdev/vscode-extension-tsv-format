# fuzdev.tsv-format

> VSCode extension: format-on-save for TypeScript/JS, Svelte, and CSS,
> backed by tsv (`@fuzdev/tsv-format-wasm`). Scoped deliberately to **just
> formatting** — one canonical, non-configurable style.

**Status**: published to the VSCode Marketplace and Open VSX as `fuzdev.tsv-format` (the
manifest `name` must be hyphenated: VSCode forbids `_` in extension names).

Registers a single synchronous `DocumentFormattingEditProvider` and relies on VSCode's
built-in `editor.formatOnSave`; the extension never listens for save events itself, and
exposes no settings. Targets both the Node host (desktop / VSCode Server / remote) and the
web host (vscode.dev / github.dev).

Conventions and standing rules: the
[fuz-stack skill](https://docs.fuz.dev/skills/fuz-stack).

```bash
npm run check  # typecheck, build both bundles, run the smoke test
```

The repo doesn't use Gro and has no CI, linter or format check. The smoke test drives
the real provider and matcher over a mock `vscode` (`test/mock_vscode.cjs`), so nothing
runs either bundle in a real host: that is the
[pre-publish checklist](#pre-publish-checklist). `tsc` reads only `src/`, so a type
error in `test/` fails nothing.

A change a user can notice, a tsv bump included, adds its entry to `CHANGELOG.md` under
`## Unreleased` in the same commit; create the section if it isn't there. There are no
changesets.

Where to look. The provider is all in `src/format_provider.ts`, which both hosts share,
and the comment on each symbol named here says how it works:

- **What a save does and reports**: `format_document`, then `report_format_failure` for
  the status item and the `tsv` Output channel.
- **Which formatter and parse goal a document gets**: `formatter_for_document`,
  `source_type_for_document`.
- **Engine failures**: `TsvEngine`, `is_engine_failure`, `recover_engine`.
- **Which files are skipped**: `is_document_ignored`, and `IgnoreStack` for the
  matcher's surface.
- **Reading and caching the ignore files**: `reload_ignore_folder`, then
  `scan_ignore_files` and `collect_ignore_files`. `activate_ignore` wires the watchers.
- **The ignore-file lines in the Output channel**: `ignore_hints`, and
  `report_shadow_hint` for the one raised on a save.
- **Workspace folders**: `root_folders`, `root_folder_for`, `sync_ignore_folders`.
- **How each host loads the WASM**: `src/extension.node.ts`, `src/extension.web.ts`, and
  `esbuild.js` for the bundles.
- **Expected behavior, case by case**: `run_dispatch_cases` and the numbered scenarios
  in `test/smoke.ts`.
- **What a user sees and sets up**: the README.
- **The CLI behavior mirrored here**: [tsv](https://github.com/fuzdev/tsv)'s
  `crates/tsv_discover` and `crates/tsv_wasm/npm/cli.js`.

## Formatting

- **The provider stays synchronous**: no disk read and no `await` between VSCode's
  request and the edits, so they apply to the document version they were computed from.
  What it needs is cached off the save path.
- **Never register or dispatch a language tsv can't format**: json/jsonc, html, jsx/tsx
  (`javascriptreact`/`typescriptreact`), scss/less/postcss.
- **The parse goal follows the path, not the languageId**, and only `format_typescript`
  takes one: the other two formatters throw on a set `sourceType`.
- **A rejected document is a returned result, not a throw.** What throws is the engine
  failing, a source over the 4 GiB cap, or one holding a lone surrogate. The last two
  leave the instance whole, so they are reported without a recovery. Any throw out of the
  skip check is the engine's, whatever its class.
- **After a trap or a `RangeError` the engine is recovered before the next save**
  (`reinstantiate()`), as `tsv format` does between files. Unlike `cli.js` the *attempt*
  is never latched: a run ends, an editor session outlives whatever made one fail.
- **Never keep an `IgnoreStack` across calls**: `reinstantiate()` invalidates every one
  the old instance backed. The provider builds and frees one per call, and the skip
  check has already freed its own before the formatter runs.

To add a language tsv has learned to format, change these together:
`formatter_keys_by_language` and the provider's `selector` in `src/format_provider.ts`,
`activationEvents`, `displayName` and `description` in `package.json`, the README's
opening, language lists and settings block, the list of unsupported languages above, and
the dispatch cases in `test/smoke.ts`. A new `format_*` export also goes in `TsvEngine`,
`FormatterKey`, `src/extension.node.ts`, `src/extension.web.ts` and the `engine` object in
`test/smoke.ts`, which `tsc` doesn't check.

## Ignore files

The extension skips what `tsv format <folder>` skips, but for the [limits](#limits),
through the CLI's own matcher (`IgnoreStack`), in the CLI's two regimes:

- **Inside a repo** (a `<folder>/.git` exists): `.gitignore`, `.formatignore` and
  `.prettierignore`, each hierarchical, with a `.prettierignore` shadowed by a
  `.formatignore` in the same directory. The last two are override layers, applied after
  `.gitignore`, so a `!` in one re-includes.
- **Outside a repo**, the loose regime: only `.formatignore`, hierarchical.

They are the one config input, and govern *which* files format, never *how*. The rules:

- **Never rebuild a skip decision in TypeScript.** The walk up a file's ancestors and the
  verdict on each are `IgnoreStack.is_path_pruned`'s (safety nets like `node_modules`; the
  build-output heuristic, which skips `dist`, `build`, `target` and hidden directories
  where no `.gitignore` is in scope, unless an override layer's `!` re-includes one; the
  matcher).
- **A save and an explicit "Format Document" both skip an ignored file**: the provider
  can't tell the two apart, and a save hook would break the sync design.
  prettier-vscode does the same.
- **A warning about an ignore file's rules is the CLI's own line**, phrased by the
  shared matcher, never templated here. The one exception is `unreadable_warning`,
  restated by hand since the two `tsv` bins template it themselves.
- **Those lines never reveal the Output channel**, so they don't steal focus from the
  parse-error indicator. A line about an ignore file in a directory the CLI's walk prunes
  isn't logged, and none is logged again while the ignore files and the regime stay the
  same.
- **Precedence is by presence, not readability**: an unreadable `.formatignore` still
  shadows its sibling `.prettierignore`. A file that can't be read or isn't valid UTF-8
  has its rules dropped with a warning, and so does a symlinked `.gitignore`, which git
  doesn't follow. A `.gitignore` dropped either way leaves the build-output heuristic on
  for its subtree.

The VS Code API behaviors the loading code is built around, each explained on the function
that meets it:

- **`findFiles` takes `null` as its exclude on purpose**, or the user's `files.exclude`
  would hide ignore files the CLI reads. When it rejects, loading falls back to the
  folder-root files and never aborts activation (`scan_ignore_files`).
- **A virtual-FS provider may report a missing file with a bare error**, so whether a
  folder-root file exists is asked with `stat`, where any failure is absence
  (`collect_ignore_files`).
- **`getWorkspaceFolder` answers the innermost folder**, and the eval root is the
  outermost: go through `root_folder_for`.
- **Watchers fire during a load and in bursts**: they are installed before the initial
  load, the latest-*started* reload wins, and activation awaits each folder's *latest*
  reload before it registers the provider (`activate_ignore`, `ignore_folder_settled`).
  The `.git` watcher is per folder and non-recursive, never `**/.git` (`watch_folder_git`).

### Limits

Each is known and left as it is.

- **Ignore files above the opened folder are not read.** The workspace folder is the eval
  root, while the CLI walks up to the repo's. Files above the folder are out of scope, and
  can't be watched from within it. A subdirectory of a repo opened on its own therefore
  falls back to the loose regime: `dist`, `build`, `target` and hidden directories stay
  skipped even where the repo's `.gitignore` turns the CLI's heuristic off, and a file
  that only the repo's `.gitignore`, a `.prettierignore`, or a `.formatignore` above the
  folder covers is formatted.
- **A folder opened beside its ancestor has no state of its own.** In a multi-root
  workspace the eval root is the **outermost** open folder containing the document, whose
  ignore files reach it hierarchically as they do for the CLI run from there.
- **An open document is not a named path.** `tsv format node_modules/pkg/a.ts` formats,
  since the CLI bounds a path an argument names by the ignore files alone. A save is
  graded as a walk from the folder reaches the document, by path, so one under a symlinked
  directory, which that walk doesn't follow, still formats. Opening a file isn't intent to
  format it (go-to-definition lands in `node_modules`, a stack trace in `dist`), and a
  save that rewrote a vendored or generated file wholesale would be a surprise;
  prettier-vscode skips `node_modules` for the same reason. The skip is silent, with no
  counterpart to the CLI's excluded-argument warning.
- **With the user's `search.followSymlinks` off, nested symlinked ignore files are
  missed**: `findFiles` takes no per-call link option at the `engines.vscode` floor
  (`scan_ignore_files` says what each file loses). With the setting on (the default), the
  listing also descends symlinked directories, which the CLI's walk does not follow.
- **A folder added later is loaded without awaiting** (the event handler can't hold VS
  Code), so an ignored file saved before that load finishes may be formatted that one
  time. A silently skipped format would be the worse outcome.

## Manifest shape

The entries in `package.json` whose reasons it can't carry:

- `contributes.languages` declares the `.svelte` → `svelte` association. VSCode core ships
  none, only the Svelte extension does, so without it `onLanguage:svelte` would never fire
  for a lone `.svelte` file and the provider would never activate. Language contributions
  merge by id, so it coexists with the Svelte extension.
- `capabilities.untrustedWorkspaces.supported: true`, because a freshly cloned folder
  opens in Restricted Mode by default and format-on-save must work there. Safe to declare:
  tsv is non-configurable, runs no project-supplied code, and reads ignore files as data
  only.
- `capabilities.virtualWorkspaces: true`, for the web host's virtual workspaces
  (vscode.dev / github.dev), matching the `browser` entry.

## Build & publish

- Both bundles are **CommonJS**, and must stay so: the web Worker extension host still
  can't load ESM. `esbuild.js` says how each finds its `.wasm` without `import.meta.url`.
- `@fuzdev/tsv-format-wasm` is the single runtime dependency. Its `engines.node`
  (`>=22`) applies to a `npm install` here, not to the extension host: the package is
  bundled, and its glue uses nothing past the Node 20 the `engines.vscode` floor ships.
- The `engines.vscode` floor and `@types/vscode` track the **minimum** supported host, not
  latest; raise both together only when a newer host API is actually needed.
- `"private": true` keeps the package off npm, where its unscoped name isn't ours. `vsce`
  doesn't read the field, so packaging and publishing the extension are unaffected.

### Publishing & updating

The runtime dependency is **vendored into the bundle**, so the `.vsix` ships whatever WASM
is in `node_modules` *at build time*, and nothing is resolved at install time. Two
consequences:

- **The bundled WASM must have published provenance.** A tree with a locally-built WASM
  linked into `node_modules` builds fine but can carry exports the reported version
  never published — a `.vsix` built from it ships an unpublished WASM. **Before a
  marketplace publish:** run a clean `npm install` so `package-lock.json` resolves the
  range from the registry. The go/no-go check is "`npm ci` succeeds against the
  registry."
- **Updating the formatter = rebuild, not a user dependency bump.** To pick up a new tsv
  release, bump the `@fuzdev/tsv-format-wasm` range, `npm install`, `npm run check`.
  Users get it with the next publish ([the flow](#publish-flow)). A minor needs the range
  bump to resolve at all (a 0.x caret won't cross it); a patch resolves under the existing
  caret, but bump the floor anyway (`^0.4.0` → `^0.4.1`) so a later resolve can't land
  back on the pre-fix WASM.

A tsv release can also move what this repo restates by hand, and no test compares the
two. Check these against tsv when bumping it, the first against
`crates/tsv_discover/src/policy.rs` and the rest against `crates/tsv_wasm/npm/cli.js`:

- `safety_net_dirs`: `SAFETY_NET_DIRS`
- `has_extension`, `source_type_for_document`: `has_extension_ignoring_case`,
  `source_type_from_extension`
- `override_layer_presence`, `gitignore_presence`: `is_ignore_file`,
  `gitignore_presence`
- `run_ignore_reload`, `with_ignore_stack` (which files each regime reads, the shadow, the
  layer order): `probe_ignore_presence`, `push_layers`, `override_layer_content`
- `unreadable_warning`: `read_ignore_file`
- `is_engine_failure`, `recover_engine`, `failure_text`: `is_engine_failure`,
  `recover_engine_suffix`, `failure_text`

**What ships** is only `package.json`, `icon.png`, `dist/{node,web}/`, and `readme.md`,
`changelog.md` and `LICENSE.txt`, as `vsce` renames those three. Each `dist/` target
carries, beside its bundle, the `.wasm` and the package's own `NOTICE`: the WASM compiles
in the WHATWG named character references, BSD-3-Clause, so the notice must travel with
every copy of the binary, and the manifest license is `0BSD AND BSD-3-Clause`.
`esbuild.js` copies the notice, and it isn't committed, so it always matches the bundled
tsv version. `.vscodeignore` is a denylist — a new top-level file ships unless it's listed
there, so check `vsce package`'s printed file tree after adding one. It keeps out
`AGENTS.md` (a symlink to this file, so excluding `CLAUDE.md` alone doesn't cover it),
`.claude/**` and `*.local*`.

### Publish flow

Maintainer-owned: the version bump and both uploads.

1. `npm run build`, then the **pre-publish checklist** (live confirmation, can't be
   driven headlessly), below — it exercises the built `dist/`.
2. Stamp the changelog's `## Unreleased` section with the new version, naming the tsv
   version this `.vsix` freezes in. Then bump `version` in `package.json` and
   `package-lock.json` and commit all three, so the `.vsix` builds from a committed
   tree.
3. `npm ci` (the provenance go/no-go above) → `npm run check` → `npm run package`, which
   writes `tsv-format-<version>.vsix` to the repo root. `*.vsix` is gitignored, so keep
   a copy outside the repo.
4. Upload **that `.vsix`** to the VSCode Marketplace (the publisher management page, or
   `npx @vscode/vsce publish --packagePath <file>`).
5. Publish **the same `.vsix`** to Open VSX: `npx ovsx publish <file> -p <token>`.
   Always pass the file — a bare `ovsx publish` repackages from the working tree, and
   the two registries could then ship different bytes.
6. Tag the release commit (`v<version>`).

Open VSX can lag the Marketplace (the registries are independent; nothing in the
extension or build references either) — publish the kept `.vsix` when ready, or rebuild
it from the tag with `npm ci`, which pins the same WASM.

**Open VSX one-time setup**: sign in to open-vsx.org with GitHub, link an Eclipse
Foundation account and sign the Publisher Agreement in the profile settings, create an
access token there, then `npx ovsx create-namespace fuzdev -p <token>`. Namespaces are
first-come; claim ownership (an issue on the open-vsx.org GitHub repo) to get the
verified mark.

### Pre-publish checklist

F5 via `.vscode/launch.json`:

- **Desktop multi-root** ("Run Extension (Desktop)") — a workspace of several repos:
  files format, ignored files are skipped.
- **Web host** ("Run Extension (Web)") — runs the `browser` bundle in a Web Worker, the
  path the desktop run never touches (the `.wasm` read through `workspace.fs` + async
  `init`). Confirm under **Developer: Show Running Extensions** that the extension sits
  in the **Web Worker** host. Check: ts / svelte / css / `.mjs` format, an ignored file
  is skipped, a syntax error shows the `⚠ tsv` status item and clears once fixed;
  optionally, input nested past tsv's depth limits
  (`node -e "console.log('x = ' + '['.repeat(200000) + ']'.repeat(200000))"`) reports a
  parse error and the next format still works.
- Launch notes: the `npm: watch` preLaunchTask never exits and has no problem matcher
  (no `tasks.json`) — if the launch waits on it, `npm run build` first and "Debug
  Anyway". Uninstall any `.vsix` copy of the extension (or add `--disable-extensions` to
  `args`) so it's unambiguous which copy runs, and so no other formatter (Prettier)
  claims the default.
- Optionally, a real browser over a virtual FS, closer to vscode.dev:
  `npx @vscode/test-web --browserType=none --extensionDevelopmentPath=. <folder>`, then
  open `http://localhost:3000`. If `findFiles` is unsupported there, the tsv Output
  channel logs it and formatting continues on the folder-root ignore files plus the
  always-on pruning.
