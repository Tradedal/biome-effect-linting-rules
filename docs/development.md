# Develop and contribute

Clone this repository and install dependencies with `yarn install --immutable`. Run `yarn test` to check the rules and `yarn build` to regenerate project files, run the tests, and create the npm archive.

`yarn lint:dev` checks implementation code against the installed stable release of `linteffect`. The `npm:latest` dependency resolves to the published package. Run `yarn up -R linteffect` to refresh its lockfile entry.

`yarn lint:local` checks the same files with this checkout's rules. Both configurations share formatting, import organization, recommended Biome rules, and Git ignore settings. Fixture source receives formatting checks only because it contains deliberate lint violations. Pass a path to focus either check:

```sh
yarn lint:dev src/cli.ts
yarn lint:local src/cli.ts
```

Tests and builds run `yarn lint`. Set `BIOME_CONFIG_PATH=biome.local.jsonc` to use the checkout's rules, for example `BIOME_CONFIG_PATH=biome.local.jsonc yarn test`. Compare published and local diagnostics before a rewrite.

`.projenrc.ts` generates both configurations and their shared `biome.base.jsonc`. It derives the local plugin list from `configs/full.jsonc`.

The Effect Language Service checks Effect usage and boolean conditions in editors and `yarn typecheck`. Compiler tasks apply its patch automatically. `yarn effect:diagnostics` reports its findings separately. Errors fail the typecheck; warnings and suggestions do not. Biome checks syntax and format.

`yarn typecheck` also compiles every rule fixture and composition example. Run `yarn typecheck:fixtures` to check those examples separately. Their compiler configuration omits the LSP plugin because the invalid fixtures deliberately trigger lint diagnostics.

Fixture tests also check each example against the full preset and shared built-in lint rules. They reject diagnostics beyond those from the selected rule, including warnings and informational findings. These checks run automatically in `yarn test`, without the fixture lint overrides.

Add rule test cases using the [fixture layout](rules-development.md#fixture-layout) and [test commands](rules-development.md#run-and-review-fixtures).

The rules are in `rules/*.grit`, and the files in `configs/` list the rules for each preset. The project uses Projen. Edit [`.projenrc.ts`](../.projenrc.ts) to change package metadata or build tasks.

The [guide for rule development](./rules-development.md) explains how to write and test a rule and add it to a preset. The [implementation documentation guide](./code-documentation.md) covers comments in the repository's own implementation. Fixture and composition comments follow the [example guide](./rules-development.md#write-fixtures-as-learning-examples). Follow [the prose guide](unslop.md) for other documentation and diagnostic messages.

## Demo CLI

The demo CLI runs from a checkout with Node.js 24 or newer. After you install dependencies and run `yarn compile`, run `node bin/linteffect.mjs check src --preset=core`.
