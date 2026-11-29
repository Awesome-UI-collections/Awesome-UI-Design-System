# Contributing

Thanks for helping build this collection. One component per pull request.

## Before you add a component

1. It must be open source under MIT, Apache-2.0, BSD or ISC. No licence, no addition.
2. Find the exact upstream file and note the commit SHA you copied from.

## Steps

1. Branch from `main`: `add/<category>-<name>`, for example `add/inputs-button`.
2. Create `components/<category>/<name>/` with:
   - the source file(s), unchanged apart from path fixes you list in the README;
   - `README.md` starting with front matter (`source_name`, `source`, `license`), then description, dependencies and usage;
   - `LICENSE`, a copy of the upstream licence text.
3. Do not edit `COMPONENTS.md`. Run `node scripts/build-index.mjs` to preview it; the maintainer rebuilds it after merging.
4. Commit with `feat(<name>): add <source> <name>`.
5. Open the pull request and complete the checklist.

## Naming

- Folders and files: `kebab-case`.
- Categories: `inputs`, `data-display`, `feedback`, `navigation`, `overlays`, `layout`. Propose a new one in the pull request if none fit.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
