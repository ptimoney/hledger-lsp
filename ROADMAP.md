# Roadmap

## Next

- **Merge Dependabot #33** (`vscode-languageserver` 11.0.0 → 11.0.2, patch
  releases of the LSP packages). Runtime bumps are left for manual merge. Tests
  and lint pass on it merged onto current `main`.
- **assertions-18.j**, the last corpus false positive. It's blocked on the
  one-`Amount`-per-posting model: hledger infers two amounts for one amount-less
  posting. Needs a data-model change.
- **Missed errors (~20 in the corpus report).** Add error *detection* to the
  parser: it records problems for the validator, and never fails.
- **Extend the fuzz grammar.** Each new construct is a new class under test; a
  clean run on the current grammar finds nothing new.

## Notes / TODO

- Clients without dynamic `didChangeWatchedFiles` registration still go stale on
  external edits to unopened included files. A fallback could re-check mtimes of
  cached files when validating. VS Code supports registration; Neovim does on
  macOS and Windows, but on Linux/BSD only with `inotifywait` (hledger-nvim then
  turns it on). So the gap is plain Neovim setups on Linux without inotify-tools.
- Config-file reload (`.hledger-lsp.json`) only runs when the client sent
  workspace folders. A lazily initialized workspace (first opened document) never
  reloads its config.
- Deferred dependency majors: TypeScript 7 (typescript-eslint peers <6.1).
- Exact-decimal (BigInt) parsing for commodities with more than 10 decimal places.
- `hledgerPath` setting (`src/server/settings.ts`, README) is documented but
  never read: the server never runs hledger. Remove it or give it a use.
- CI: macOS runners sometimes never start; GitHub cancels the queued job after
  ~15 minutes and the run fails with no steps run. Re-run with
  `gh run rerun <id> --failed`. Publishing needs the whole matrix, so a release
  tag can fail the same way.
