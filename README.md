# Kirby GitHub Actions

Reusable workflows and actions for the CI of Kirby's core, libraries and plugins (PHP 8.3+).

## Usage

The whole CI:

```yaml
jobs:
  php:
    uses: getkirby/actions/.github/workflows/php.yml@<sha> # <version>
    secrets: inherit

  node:
    uses: getkirby/actions/.github/workflows/node.yml@<sha> # <version>
    secrets: inherit
```

Or single actions as steps:

```yaml
jobs:
  analysis:
    runs-on: ubuntu-24.04

    steps:
      - name: Checkout
        uses: getkirby/actions/checkout@<sha> # <version>

      - name: Setup PHP
        uses: getkirby/actions/php@<sha> # <version>

      - name: Analyze PHP
        uses: getkirby/actions/psalm@<sha> # <version>
```

Pin each action to a commit with its version as comment.

## Workflows

### php.yml

Tests on every PHP version that `composer.json` allows, plus once with the latest dependencies if there is a `composer.lock`. Runs the composer, psalm and php-cs actions on the lowest PHP version. Steps without their composer script are skipped. A `CODECOV_TOKEN` secret uploads the coverage.

| Input                | Default | Purpose                                                                           |
| -------------------- | ------- | --------------------------------------------------------------------------------- |
| `apt`                |         | System packages, e.g. `imagemagick locales-all`                                   |
| `codecov-flags`      |         | Codecov flags, e.g. `backend`                                                     |
| `composer-normalize` | `false` | Check that `composer.json` is normalized                                          |
| `coverage-shards`    | `1`     | Split the coverage run into this many ParaTest shards                             |
| `env`                |         | Environment variables, as `KEY=value` lines                                       |
| `extensions`         |         | PHP extensions, e.g. `mbstring, gd`                                               |
| `ini`                |         | php.ini values, e.g. `apc.enable_cli=1`                                           |
| `phpunit-args`       |         | Arguments for the `test` script, e.g. `--display-skipped`                         |
| `sarif`              | `false` | Upload the Psalm results to code scanning (needs `security-events: write`)        |
| `services`           |         | `redis` and/or `memcached`                                                        |
| `suggestions`        | `false` | Post code style fixes as pull request suggestions (needs `pull-requests: write`)  |
| `upstream`           |         | Only run in this repository and in forks outside its owner, e.g. `getkirby/kirby` |

### node.yml

Runs the npm scripts `lint`, `format`, `types`, `test` (with the vitest action) and `build`. Missing scripts are skipped. A `CODECOV_TOKEN` secret uploads the coverage.

```json
"scripts": {
	"build": "kirbyup src/index.js",
	"format": "prettier --check .",
	"format:fix": "prettier --write .",
	"lint": "eslint . --max-warnings 0",
	"lint:fix": "eslint . --fix",
	"test": "vitest run",
	"types": "tsc --noEmit"
}
```

`lint`, `format` and `types` only check, their `:fix` variants write. `@vitest/coverage-v8` adds the coverage.

| Input               | Default | Purpose                                                                           |
| ------------------- | ------- | --------------------------------------------------------------------------------- |
| `codecov-flags`     |         | Codecov flags, e.g. `frontend`                                                    |
| `upstream`          |         | Only run in this repository and in forks outside its owner, e.g. `getkirby/kirby` |
| `working-directory` | `.`     | Directory of `package.json`                                                       |

### php-versions.yml

The php-versions action as a job, e.g. for a matrix:

```yaml
jobs:
  versions:
    uses: getkirby/actions/.github/workflows/php-versions.yml@<sha> # <version>

  tests:
    needs: versions
    strategy:
      matrix:
        php: ${{ fromJSON(needs.versions.outputs.versions) }}
```

## Actions

The PHP actions each run one composer script:

```json
"scripts": {
	"analyze:composer": [
		"composer validate --strict --no-check-version --no-check-all",
		"cpx icanhazstring/composer-unused:0.9.9 --no-progress"
	],
	"analyze:psalm": "cpx vimeo/psalm:7.38.0",
	"fix": "cpx getkirby/php-cs:0.4.0 fix",
	"test": "cpx phpunit/phpunit:12.5.48"
}
```

### apt

Installs system packages, cached by their resolved versions, as the runner's apt mirror is slow.

| Input      | Default | Purpose                                  |
| ---------- | ------- | ---------------------------------------- |
| `packages` |         | Packages, e.g. `imagemagick locales-all` |

### checkout

Checks out the last two commits, which Codecov needs for pull requests, without keeping the token in the git config.

| Input                 | Default | Purpose                                               |
| --------------------- | ------- | ----------------------------------------------------- |
| `ref`                 |         | Branch, tag or commit, defaults to the triggering one |
| `persist-credentials` | `false` | Keep the token, for jobs that push                    |

### composer

Runs `analyze:composer`. If the php action installed composer-normalize through `tools`, also checks that `composer.json` is normalized.

### node

Sets up Node and runs `npm ci`, unless `node_modules` is cached.

| Input               | Default | Purpose                                                         |
| ------------------- | ------- | --------------------------------------------------------------- |
| `version`           |         | Node version, defaults to the lowest that `package.json` allows |
| `working-directory` | `.`     | Directory of `package.json`                                     |

### node-versions

Finds the Node versions that `engines.node` allows. Runs on the runner's Node, so it can come before the node action.

| Input               | Default | Purpose                     |
| ------------------- | ------- | --------------------------- |
| `working-directory` | `.`     | Directory of `package.json` |

| Output     | Purpose                       |
| ---------- | ----------------------------- |
| `versions` | JSON list, e.g. `["22","24"]` |
| `lowest`   | The lowest of them            |

### php

Sets up PHP with cached extensions, [cpx](https://github.com/laravel/cpx) and the Composer dependencies.

| Input          | Default  | Purpose                                                                                        |
| -------------- | -------- | ---------------------------------------------------------------------------------------------- |
| `version`      |          | PHP version, defaults to the lowest that `composer.json` allows                                |
| `extensions`   |          | PHP extensions, e.g. `mbstring, gd`                                                            |
| `ini`          |          | php.ini values                                                                                 |
| `coverage`     | `none`   | `pcov` or `xdebug`                                                                             |
| `tools`        |          | [setup-php](https://github.com/shivammathur/setup-php) tools, e.g. `composer-normalize:2.59.0` |
| `dependencies` | `locked` | `locked`, `latest`, `lowest` or `none` (for a committed `vendor`)                              |

### php-cs

Runs `fix -- --diff --dry-run`.

| Input         | Default | Purpose                                                                                                 |
| ------------- | ------- | ------------------------------------------------------------------------------------------------------- |
| `suggestions` | `false` | Post the fixes as pull request suggestions (needs `pull-requests: write`, not for forks and Dependabot) |

### php-versions

Finds the PHP versions that `composer.json` allows. Runs on the runner's PHP, so it can come before the php action.

| Output     | Purpose                         |
| ---------- | ------------------------------- |
| `versions` | JSON list, e.g. `["8.3","8.4"]` |
| `lowest`   | The lowest of them              |

### phpunit

Checks the platform requirements and runs `test`, caching `.phpunit.cache`. With a coverage driver from the php action, it uploads a Clover report to Codecov if a token is given.

| Input           | Default | Purpose                                               |
| --------------- | ------- | ----------------------------------------------------- |
| `args`          |         | Arguments for the `test` script, e.g. `--processes 4` |
| `shard`         |         | Only run this ParaTest shard, e.g. `1/2`              |
| `codecov-token` |         | Codecov token, e.g. `${{ secrets.CODECOV_TOKEN }}`    |
| `codecov-flags` |         | Codecov flags, e.g. `backend`                         |

### psalm

Runs `analyze:psalm` with GitHub annotations. Psalm checks built-in functions against the PHP that runs it, so use the lowest version (the php action's default).

| Input   | Default | Purpose                                                              |
| ------- | ------- | -------------------------------------------------------------------- |
| `sarif` | `false` | Upload the results to code scanning (needs `security-events: write`) |

### vitest

Runs `test`. With `@vitest/coverage-v8` installed, it uploads a Clover report to Codecov if a token is given.

| Input               | Default | Purpose                                            |
| ------------------- | ------- | -------------------------------------------------- |
| `working-directory` | `.`     | Directory of `package.json`                        |
| `codecov-token`     |         | Codecov token, e.g. `${{ secrets.CODECOV_TOKEN }}` |
| `codecov-flags`     |         | Codecov flags, e.g. `frontend`                     |

## Conventions

Each workflow sets these itself:

```yaml
on:
  # long-lived branches only, so a pull request runs once
  # and restores the caches of its base branch
  push:
    branches: [main]
  pull_request:

# a new push cancels older runs; fixed prefix, as github.workflow
# is the caller's name in a called workflow
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

# a job that needs more asks for it
permissions:
  contents: read

jobs:
  tests:
    # pinned like any version; anchors for repeated values
    runs-on: &runner ubuntu-24.04
    # GitHub's default is six hours
    timeout-minutes: &timeout 10
    strategy:
      # one failing PHP version doesn't cancel the others
      fail-fast: false

    steps:
      # every action pinned to a commit, with its version as comment
      - uses: getkirby/actions/checkout@<sha> # <version>

  analysis:
    runs-on: *runner
    timeout-minutes: *timeout
```

And each repository:

- **Versions:** PHP and Node versions only in `require.php` and `engines.node`.
- **Dependencies:** caret ranges with the locked versions as lower bound, so a release stays installable when a dependency gets a security advisory. CI tests the locked and the latest versions.
- **Tools:** exact versions in the composer scripts, run through cpx, so every repository formats and analyzes alike. composer-normalize, which cpx can't run, is the exception. npm tools are pinned by `package-lock.json`.
- **getkirby/actions:** updated by Dependabot on each release, as its pins are already a week old. If development happens on another branch than the default, set it as `target-branch`:
  ```yaml
  version: 2

  updates:
    - package-ecosystem: github-actions
      directory: /
      schedule:
        interval: weekly
      allow:
        - dependency-name: getkirby/actions
      commit-message:
        prefix: chore
  ```
- **Updates:** everything else by hand, to versions at least a week old, security releases right away:
  ```sh
  # other GitHub Actions
  npx actions-up --min-age 7

  # npm
  npx npm-check-updates --interactive --cooldown 7

  # Composer
  composer outdated --direct --cooldown-period="7 days"
  composer update && composer bump

  # cpx tools, with --update to apply
  cpx getkirby/actions outdated --min-age 7
  ```

## Updates

Dependabot updates the pinned actions and the npm packages of `test-project` monthly. Before each release, update by hand: the cpx tools in both `composer.json` files (`php bin/kirby-actions outdated --min-age 7 --update`) and the versions in `run` commands and `tools` inputs (composer/semver, semver, cpx/cpx, composer-normalize).

## Tests

CI runs the actions and `kirby-actions outdated` on `test-project`, php.yml on this repository's PHP code, and checks that the archive GitHub downloads for the actions contains them.
