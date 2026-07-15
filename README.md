# @lchemy/orm
TODO

[![NPM Version](https://img.shields.io/npm/v/@lchemy/orm.svg)](https://www.npmjs.com/package/@lchemy/orm)
[![Build Status](https://img.shields.io/travis/lchemy/orm/master.svg)](https://travis-ci.org/lchemy/orm)
[![Coverage Status](https://img.shields.io/coveralls/lchemy/orm/master.svg)](https://coveralls.io/r/lchemy/orm?branch=master)
[![GitHub Issues](https://img.shields.io/github/issues/lchemy/orm.svg)](https://github.com/lchemy/orm)

## Wat?
- Wat?

## Usage
TODO

## Publishing
The package is published from the built output in `dist/`, never from the repo root. The root `package.json` is marked `private` and carries a `prepublishOnly` guard that fails on purpose; `gulp build:package` strips both, drops `devDependencies`, and sets `main` on the way into `dist/`.

```bash
npm run build
cd dist && npm publish
```

Use the Node version in `.nvmrc`. Preview the tarball first with `npm publish --dry-run` from `dist/`.

### Gotchas
- **`npm ci` fails on `sqlite3`.** There is no prebuilt binary for current Node on arm64, so it builds from source, which shells out to `python` — a binary modern macOS doesn't ship. Install with scripts skipped instead:
  ```bash
  npm ci --ignore-scripts
  ```
  That is enough to build and publish. `sqlite3` is a devDependency needed only by the tests; to run those, rebuild it against `python3` first:
  ```bash
  npm_config_python="$(command -v python3)" npm rebuild sqlite3 --build-from-source
  npm test
  ```
- **Publishing needs a 2FA one-time password.** Pass it inline with `--otp=<code>`. Codes rotate every ~30 seconds, so use a fresh one.
- **CI does not verify releases.** `.travis.yml` pins Node 10 and travis-ci.org has been shut down, so nothing checks a release but you. Run `npm test` locally before publishing.
