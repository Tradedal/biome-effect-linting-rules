# lintEffect

lintEffect adds [Biome](https://biomejs.dev/) rules for TypeScript projects that use [Effect](https://effect.website/). The rules report Effect composition anti-patterns that obscure execution order or dependencies between steps, such as nested `Effect.gen` blocks.

## Install

```sh
npm install -D @biomejs/biome@2.6.9 linteffect
```

With Yarn 4, use `yarn add -D @biomejs/biome@2.6.9 linteffect` and set `nodeLinker: node-modules`. For previews, install `linteffect@dev`.

## Configure

Add the core preset to the `extends` array in `biome.json` or `biome.jsonc`:

```jsonc
{
  "extends": ["linteffect/core"]
}
```

Run `npx biome lint src` from the project root.

## Presets

| Package path | Rules included |
| --- | --- |
| `linteffect` | The full preset, also available as `linteffect/recommended` |
| `linteffect/core` | Effect composition, control flow, and execution order |
| `linteffect/web` | React hooks, atom access, state updates, and Vanilla Extract styles |
| `linteffect/ts-type` | Type assertions, data guards, optional values, and string statuses |

## Who uses it

- [Nomoss](https://github.com/Tradedal/nomoss) uses to develop Effect pure infrastructure automation.
- [Tradedal](https://tradedal.com/) uses the rules to develop app for options premium selling.

linteffect been also ported to other linters, for example Oxlint.

## Documentation

- [Understand and fix lint diagnostics](docs/linting.md)
- [Check generated code separately](docs/configuration.md#check-generated-code-separately)
- [Set up the Effect Language Service](docs/configuration.md#enable-the-effect-language-service-checks)
- [Develop and contribute](docs/development.md)
- [Roadmap](https://github.com/Tradedal/biome-effect-linting-rules/blob/dev/ROADMAP.md)

## License

[MIT](LICENSE)

## Migration

If you used `@tradedal/linteffect` or `@catenarycloud/linteffect`, replace the dependency and update its name in your Biome configuration. For Effect v3, use `@catenarycloud/linteffect@0.0.9`.
