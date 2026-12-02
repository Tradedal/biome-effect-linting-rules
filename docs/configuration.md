# Configure lintEffect

## Check generated code separately

Keep built-in lint settings in a shared `biome.base.jsonc` without lintEffect in its `extends`. Use the main configuration for handwritten files. For example, if your generator writes to `src/generated/`:

```jsonc
{
  "extends": ["./biome.base.jsonc", "linteffect"],
  "files": { "includes": ["src/**", "!src/generated/**"] }
}
```

Add `biome.generated.jsonc` alongside it:

```jsonc
{
  "extends": ["./biome.base.jsonc"],
  "files": { "includes": ["src/generated/**"] }
}
```

Run both commands from the project root. Run the second command in the generator before it publishes its output.

```sh
yarn biome lint src
yarn biome lint --config-path=biome.generated.jsonc src/generated
```

Biome applies the [file selection](https://biomejs.dev/configuration/configure-biome/#control-files-via-configuration) in each configuration. Both runs use your built-in rules; only the first loads the Effect preset.

## Enable the Effect Language Service checks

Enable these Effect Language Service diagnostics at error severity to replace the removed Biome rules:

| Removed Biome rule | Effect Language Service diagnostic |
| --- | --- |
| `no-effect-do` | `effectDoNotation` |
| `no-effect-sync-console` | `globalConsoleInEffect` |
| `no-pipe-ladder` | `unnecessaryPipeChain` |

TypeScript also rejects the removed `Effect.async` API, so the presets no longer include `no-effect-async`.

Install the language service and TypeScript in your project:

```sh
yarn add -D @effect/language-service@0.87.5 typescript@~6.0.3
```

Merge `compilerOptions.plugins` from the [configuration example](../examples/tsconfig.effect.jsonc) into your `tsconfig.json`. Keep your existing compiler settings and other plugins.

Run the compiler patch as part of your typecheck so it reapplies after dependency updates. For example, add this script to `package.json`:

```json
{
  "scripts": {
    "typecheck": "effect-language-service patch && tsc --noEmit"
  }
}
```

For an existing typecheck script, put the patch before its compiler command and preserve its flags. Run `yarn typecheck` after dependency installation in CI.

Configure your editor to use the project's TypeScript installation. In VS Code, run `TypeScript: Select TypeScript Version`, choose `Use Workspace Version`, then run `TypeScript: Restart TS Server`.

Run the patched typecheck alongside Biome to enforce these three replacements.

## Related tools

This project has been adapted for other linters through community forks:

- [OXC Effect](https://github.com/shekohex/oxc-effect-linting-rules) by shekohex adapts the rules for Oxlint and ESLint. It targets Effect v4.

Effect also provides tools to check Effect code:

- [Effect Language Service](https://github.com/Effect-TS/language-service) adds Effect diagnostics, quick fixes, and refactors to your editor. It checks for problems such as unresolved service requirements and Effects that never execute.
- [Effect tsgo](https://github.com/Effect-TS/tsgo) brings those tools to the native TypeScript compiler for TypeScript 7 and newer. It also supports type-aware Effect rules in Oxlint, with an [Oxlint setup guide](https://github.com/Effect-TS/tsgo/blob/main/docs/README.md).
