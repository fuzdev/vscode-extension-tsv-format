# fuzdev.tsv-format

> VSCode extension: format-on-save for TypeScript/JS, Svelte, and CSS,
> backed by tsv (`@fuzdev/tsv-format-wasm`). Scoped deliberately to **just
> formatting** — one canonical, non-configurable style.

**Status**: published to the VSCode Marketplace and Open VSX. Marketplace id is
`fuzdev.tsv-format` (the manifest `name` must be hyphenated — VSCode forbids `_` in
extension names; the `displayName` is free text).

Registers a single synchronous `DocumentFormattingEditProvider` and relies on VSCode's
built-in `editor.formatOnSave`; the extension never listens for save events itself. tsv
is non-configurable, so the extension exposes no settings. Targets both the Node host
(desktop / VSCode Server / remote) and the web host (vscode.dev / github.dev).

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
- **A document that fails to format is left untouched**: no edits, and a report to the
  status item and the Output channel. An unchanged result also returns no edits, so a
  clean file is never marked dirty.
- **Never register or dispatch a language tsv can't format**: json/jsonc, html, jsx/tsx
  (`javascriptreact`/`typescriptreact`), scss/less/postcss.
- **The parse goal follows the path, not the languageId.** `.mjs` and `.mts` parse as
  modules with no script retry. Only `format_typescript` takes the goal: the other two
  formatters throw on a set `sourceType`.
- **A rejected document is a returned result, not a throw**: `{ok: false, error}`, whose
  `kind` is `parse`, `too_deep` (past tsv's depth limits, reported as a parse error) or
  `refused`. Only what no result can report throws: the engine failing, or a source over
  the 4 GiB cap or holding a lone surrogate. The last two leave the instance whole, so
  they are reported without a recovery.
- **A trap does not outlive the document that caused it.** V8's `RangeError` strands the
  shadow stack pointer, and a WASM trap (`WebAssembly.RuntimeError`) from a stack
  overflow poisons the whole instance, so on either class, a panic's trap included, the
  extension calls the package's `reinstantiate()` before the next save, exactly as
  `tsv format` does between files. Unlike `cli.js` the *attempt* is never latched: a run
  ends, an editor session outlives whatever made one fail.
- The **skip check** is graded by where it threw instead of by the error's class: the
  matcher is handed cached text and a relative path, so it has no document to reject and
  any throw out of it is the engine's.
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

It honors the same ignore files the CLI does, via the `IgnoreStack` export from
`@fuzdev/tsv-format-wasm` — the same matcher, in the CLI's two regimes keyed on `.git`.
**Inside a repo** (a `<folder>/.git` exists): `.gitignore` **hierarchically** (one per
directory, git-faithful) + `.formatignore` **hierarchically** + `.prettierignore`
**hierarchically**, each shadowed by a *sibling* `.formatignore` in the same directory;
override layers apply after `.gitignore`, so a `!` re-includes. **Outside a repo**: only
`.formatignore` (hierarchically); `.gitignore` / `.prettierignore` are not read —
exactly as the CLI does. It skips ignored files on save **and** on explicit "Format
Document": the provider can't tell the two apart, and a save-hook would break the sync
design, so both skip — matching prettier-vscode. The ignore files are the one config
input; they govern *which* files format, never *how*.

- To match "skip exactly what `tsv format` skips," the extension defers the **whole**
  directory-prune decision — both the per-file ancestor *walk* and the prune *verdict* —
  to the shared `IgnoreStack.is_path_pruned(rel)` (the tsv workspace's `tsv_discover`
  crate). Never rebuild any of it in TypeScript. It applies the safety nets
  (`.git`/`node_modules`/`.sl`/`.hg`/`.svn`/`.jj`), the build-output heuristic
  (`dist`/`build`/`target` + hidden dirs with its `!`-re-include override), and the
  matcher. A `.gitignore` above a directory turns the heuristic off for it.
- **A warning about an ignore file's rules is the CLI's own line**, phrased by the
  shared matcher, never templated here. The one exception is `unreadable_warning`,
  restated by hand since the two `tsv` bins template it themselves.
- They go to the **Output channel**, which is not revealed for them (a hint is
  information, not a failure, and must not steal focus from the parse-error indicator).
  The hint set is computed on a folder reload, never on the save path, covers only the
  directories `tsv format <folder>` descends into (an unreadable or symlinked file, or a
  shadow, in a pruned one is not logged), and is logged only when it changes. A shadow
  warning (an override-layer `!` re-include under a pruned directory, which does nothing)
  is logged once until the ignore files change; a safety-net prune stays quiet, as it
  does on a walk.
- Precedence is by **presence**, not readability: an unreadable `.formatignore` still
  shadows its sibling `.prettierignore`, an unreadable `.gitignore` still leaves the
  build-output heuristic on for its subtree (no anchor is pushed), and a shadowed
  `.prettierignore` is never read at all, so its only line is
  `prettierignore_shadowed_warning`, from `ignore_hints`. A present ignore file is a
  regular file, reached through a link when the name is one, so a **directory** of that
  name is absent. Unreadable is a read error, or invalid UTF-8 (reading is strict UTF-8,
  as on both CLIs, never a lenient decode into patterns nobody wrote): the file's rules
  are dropped, with a warning.
- A symlinked `.gitignore` is not applied, as in git: it is dropped like an unreadable one
  (no anchor, so the build-output heuristic stays on for its subtree) and warned about.
  The other two are read through links.

The VS Code API behaviors the loading code is built around:

- **`findFiles` takes `null` as its exclude on purpose**: it applies the user's
  `files.exclude` on top of any exclude glob and disregards it only for `null`, and a
  `**/dist` there would hide an ignore file the CLI reads.
- **A `findFiles` rejection** (likeliest on the web host's virtual FS) is caught and
  logged, degrading to the folder-root ignore files plus the always-on
  safety-net/heuristic pruning — never aborting activation or formatting everything. The
  folder-root files are read directly so that they survive it.
- **A virtual-FS provider may report a missing file with a bare error**, so whether a
  folder-root file exists is asked with `stat`, where any failure is absence.
- **`getWorkspaceFolder` answers the innermost folder**, and the eval root is the
  outermost: go through `root_folder_for`.
- **Watchers fire during a load and in bursts.** They are installed before the initial
  load so nothing written during it is missed, the latest-*started* reload wins, and
  activation awaits the folder's *latest* reload before it registers the provider. The
  `.git` watcher is per folder and non-recursive, never `**/.git`.

### Limits

Each is known and left as it is.

- **Ignore files above the opened folder are not read.** The **workspace folder is
  treated as the eval root** (the common case where it is the repo root). The CLI walks
  up to the `.git` repo root; the extension does not — ignore files in ancestors *above*
  an opened subdirectory are out of scope (and unwatchable from within the folder). A
  subdir-opened repo therefore falls back to the loose regime (`.formatignore` +
  heuristic, no `.gitignore`): `dist`, `build`, `target` and hidden directories stay
  skipped even where that `.gitignore` turns the CLI's heuristic off, and a file that
  only the repo's `.gitignore`, a `.prettierignore`, or a `.formatignore` above the folder
  covers is formatted.
- **A folder opened beside its ancestor has no state of its own.** In a multi-root
  workspace the eval root is the **outermost** open folder containing the document: a
  package folder opened beside its repo root is covered by the root, whose ignore files
  reach it hierarchically as they do for the CLI run from there.
- **An open document is not a named path.** The CLI bounds a path an argument *names* by
  the ignore files alone — the safety nets and the build-output heuristic prune only
  what a walk discovers, so `tsv format node_modules/pkg/a.ts` formats — while the
  extension keeps the walk model: a save grades a document by the prunes a
  `tsv format <folder>` walk applies on the way down to it (by path, so a document under
  a symlinked directory, which that walk does not follow, still formats). Opening a file
  is not a statement of intent to format it (go-to-definition lands in `node_modules`, a
  stack trace in `dist`), and a save that rewrote a vendored or generated file wholesale
  would be a surprise; prettier-vscode skips `node_modules` for the same reason. The
  skip stays silent, as it is for an ignore-file match, so the CLI's excluded-argument
  warning has no counterpart here.
- **With the user's `search.followSymlinks` off, nested symlinked ignore files are
  missed**: `findFiles` takes no per-call link option at the `engines.vscode` floor
  (`scan_ignore_files` says what each file loses). With the setting on (the default), the
  listing also descends symlinked directories, which the CLI's walk does not follow.
- **A folder added later is loaded without awaiting** (the event handler can't hold VS
  Code), so a save in it before that load finishes skips the ignore check, and an ignored
  file may be formatted that one time — left open deliberately, since a silently skipped
  format would be the worse outcome.

## Manifest shape

Beyond `main`/`browser`/`activationEvents`, the manifest carries:

- `contributes.languages` — declares the `.svelte` → `svelte` association, so a
  `.svelte` file gets the `svelte` languageId (and fires `onLanguage:svelte`)
  **without** the Svelte extension. VSCode core ships no `.svelte` association — only
  the Svelte extension does — so without this, `onLanguage:svelte` would never fire for
  a lone `.svelte` file and the provider would never activate. Language contributions
  merge by id, so this coexists with the Svelte extension (adds nothing when it's
  present).
- `capabilities.untrustedWorkspaces.supported: true` — format-on-save must keep working
  in a Restricted-Mode (untrusted) workspace, the default for a freshly opened/cloned
  folder. Safe to declare: tsv is non-configurable, runs no project-supplied code, and
  reads ignore files as data only.
- `capabilities.virtualWorkspaces: true` — explicit support for the web host's virtual
  workspaces (vscode.dev / github.dev), matching the `browser` entry.

## Build & publish

- Both bundles are **CommonJS**, and must stay so: the web Worker extension host still
  can't load ESM. So `import.meta.url` is dead in both: the web entry reads the `.wasm`
  itself, and the Node build shims the value (`esbuild.js`).
- `@fuzdev/tsv-format-wasm` is the single runtime dependency. Its `engines.node`
  (`>=22`) applies to a `npm install` here, not to the extension host: the package is
  bundled, and its glue uses nothing past the Node 20 the `engines.vscode` floor ships.
- The `engines.vscode` floor (`^1.90.0`) and `@types/vscode` track the **minimum**
  supported host, not latest; raise both together only when a newer host API is actually
  needed.

### Publishing & updating

The runtime dependency is **vendored into the bundle**: esbuild inlines
`@fuzdev/tsv-format-wasm` and copies its `.wasm` into `dist/{node,web}/`, and
`.vscodeignore` excludes `node_modules/**`. So the `.vsix` ships whatever WASM is in
`node_modules` *at build time* — the published extension does not resolve the dependency
at install time. Two consequences:

- **The bundled WASM must have published provenance.** A tree with a locally-built WASM
  linked into `node_modules` builds fine but can carry exports the reported version
  never published — a `.vsix` built from it ships an unpublished WASM. **Before a
  marketplace publish:** run a clean `npm install` so `package-lock.json` resolves the
  range from the registry. The go/no-go check is "`npm ci` succeeds against the
  registry."
- **Updating the formatter = rebuild, not a user dependency bump.** To pick up a new tsv
  release, bump the `@fuzdev/tsv-format-wasm` range, `npm install`, `npm run check`,
  then re-`package`/publish. There is no runtime auto-update of the formatter — its
  version is frozen into each `.vsix`. A minor needs the range bump to resolve at all (a
  0.x caret won't cross it); a patch resolves under the existing caret, but bump the
  floor anyway (`^0.4.0` → `^0.4.1`) so a later resolve can't land back on the pre-fix
  WASM.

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
carries, beside its bundle, the `.wasm` and the package's own `NOTICE` (`esbuild.js`
copies both): the WASM compiles in the WHATWG named character references, BSD-3-Clause,
so the notice must travel with every copy of the binary — hence the manifest license
`0BSD AND BSD-3-Clause`, copied rather than committed so it always matches the tsv
version the `.vsix` freezes in. `.vscodeignore` is a denylist — a new top-level file
ships unless it's listed there, so check `vsce package`'s printed file tree after adding
one. It keeps out `AGENTS.md` (a symlink to this file, so excluding `CLAUDE.md` alone
doesn't cover it), `.claude/**` and `*.local*`.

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
