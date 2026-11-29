# Awesome UI Design System

A growing collection of open-source UI components, design tokens and design-system resources, gathered in one place with a consistent folder layout. Every component keeps its original licence and a link back to where it came from.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## What this repo is

Good UI components are spread across many libraries, each with its own layout and docs. This repo collects them so you can browse, compare and copy what you need.

- **One component per folder**, with the source file, a short README and the upstream licence.
- **One component per pull request**, so history stays reviewable and credit is clear.
- **Attribution first.** Nothing is added without its source URL, pinned commit and licence.

See [`COMPONENTS.md`](COMPONENTS.md) for the full index.

## Layout

```
components/
  <category>/
    <component-name>/
      <component-name>.tsx     # source as published upstream
      README.md                # what it is, dependencies, usage, source link
      LICENSE                  # the upstream licence text, unchanged
COMPONENTS.md                  # index of every component (generated)
scripts/build-index.mjs        # rebuilds COMPONENTS.md
CONTRIBUTING.md                # how to add a component
```

Categories: `inputs`, `data-display`, `feedback`, `navigation`, `overlays`, `layout`.

## Licensing

The repo's own files are MIT (see [`LICENSE`](LICENSE)). Each component stays under the licence of its original authors, which is included in its folder. Only permissive licences (MIT, Apache-2.0, BSD, ISC) are accepted. Check a component's folder before reusing it.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md). In short: one component per pull request, use the folder layout above, include the upstream licence, and fill in the README front matter. The maintainer rebuilds the index after merge.

## Sources so far

| Source | Licence | Link |
| --- | --- | --- |
| shadcn/ui | MIT | https://github.com/shadcn-ui/ui |

## Security and conduct

- Report vulnerabilities privately: see [SECURITY.md](SECURITY.md).
- Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
