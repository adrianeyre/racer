# Racer Game

[![CI](https://github.com/adrianeyre/racer/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/racer/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/racer/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/racer)
[![Release](https://github.com/adrianeyre/racer/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/racer/actions/workflows/release.yml)
[![Pages](https://github.com/adrianeyre/racer/actions/workflows/pages.yml/badge.svg?branch=master)](https://github.com/adrianeyre/racer/actions/workflows/pages.yml)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/racer?sort=semver)](https://github.com/adrianeyre/racer/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, React, SCSS, Vite

Requires **Node 26** or later (see `.nvmrc`) and **pnpm 12** or later.

The aim of the game is to navigate your car around the track avoiding the grass and other cars. Beware of the oil spills that will cause you to slip!

## Index

- [Installation and Run](#Install)
- [Scripts](#Scripts)
- [Continuous integration](#CI)
- [Releases](#Release)
- [Screen Shots](#Shots)
- [Play Racer](#Play)

## <a name="Install">Installation and Run</a>

- To clone the repo and run the game

```shell
$ git clone https://github.com/adrianeyre/racer
$ cd racer
$ nvm use
$ pnpm install
$ pnpm start
```

The dev server runs on <http://localhost:5173>.

## <a name="Scripts">Scripts</a>

| Script                    | What it does                                   |
| ------------------------- | ---------------------------------------------- |
| `pnpm start` / `pnpm dev` | Vite dev server with hot reload                |
| `pnpm build`              | Typecheck, then build the site into `dist-web` |
| `pnpm build:site`         | Build the site only, without the typecheck     |
| `pnpm preview`            | Serve the built site locally                   |
| `pnpm typecheck`          | `tsc --noEmit`                                 |
| `pnpm lint`               | ESLint                                         |
| `pnpm format`             | Prettier, writing changes                      |
| `pnpm format:check`       | Prettier, checking only — this is what CI runs |
| `pnpm test`               | Vitest, once                                   |
| `pnpm test:watch`         | Vitest, watching                               |
| `pnpm test:coverage`      | Vitest, once, with coverage into `coverage/`   |

## <a name="CI">Continuous integration</a>

The CI workflow runs on every pull request and every push to `master`. Formatting,
lint, typecheck, the tests (with coverage, sent to Codecov) and the build are each
a job of their own and run side by side, so a run takes about as long as the
slowest of them. `CI passed` needs them all, so it is the one check to require.

## <a name="Release">Releases</a>

Commits follow [Conventional Commits](https://www.conventionalcommits.org). When CI
passes on `master`, two workflows start from it side by side: **Release**, where
semantic-release works out the next version from the commit messages, tags it,
writes `CHANGELOG.md` and publishes the GitHub release, and **Pages**, which builds
the site and deploys it to GitHub Pages.

## <a name="Shots">Screen Shots</a>

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/racer/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/racer/master/src/images/screenshot1.png 'Game View')

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/racer/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/racer/master/src/images/screenshot2.png 'Game View')

## <a name="Play">Racer</a>

- [Racer](https://adrianeyre.github.io/racer/)
