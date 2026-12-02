# Roadmap

## Completed matcher batch

All three changes were published in `@tradedal/linteffect@0.1.1-dev.3` under npm's `dev` tag. [Release](https://github.com/Tradedal/biome-effect-linting-rules/releases/tag/v0.1.1-dev.3)

- [x] **React APIs in shared controls.** Allow direct reads of supported React Aria control contexts. Report other context and ref uses individually so a control can suppress its own use while application state from the same import still receives diagnostics. [Consumer guide](docs/linting.md#react-state-and-synchronization)
- [x] **Evaluated Effect values and complete Layers.** Allow evaluated `Effect.runSync` values and completed Layer pipelines that end in `Layer.unwrap` or `Layer.provideMerge`. Keep diagnostics for intermediate Effect declarations. [Staging rule](rules/no-effect-step-const-staging.grit)
- [x] **Work inside Match branches.** Allow a single lookup with a property projection and account for deferred CLI handlers. Keep diagnostics for dependent Effect work that the branch itself sequences. [Match rule](rules/no-match-effect-branch.grit)

The consumer rerun verified the React, Effect staging, and short lookup cases. A generic fixture covers deferred CLI handlers. The full suite passed all 159 tests with the checkout rules enabled, and both typechecks passed.

## Channel annotations

- [x] [no-manual-effect-channels](rules/no-manual-effect-channels.grit) reports generic inputs that a wrapper passes directly to `Effect.retry`, `Effect.exit`, `Layer.fresh`, or `Layer.orDie`. The fixtures cover arrows, named functions, object methods, callbacks, and direct module-level aliases. Each redundant annotation receives one error. Typed retry predicates can use the failure channel. The valid cases retain constrained failures, required services, parameter defaults, and a scoped opener whose Effect and Stream have separate failure channels.

## Rule policy decisions

- **Dynamic imports in CLI entry points.** Keep [`prevent-dynamic-imports`](rules/prevent-dynamic-imports.grit) unchanged. Generated command loaders need a narrow exception at the entry point; the matcher cannot establish from an import expression whether a module is generated.

- **Layer provision per invocation.** Keep [`no-inline-runtime-provide`](rules/no-inline-runtime-provide.grit) for reusable services. Review fresh Layer graphs at tool and test entry points against their resource lifetime before adding a matcher exception.

- **Assertions on trusted recordings.** Use the model decoder for imported recordings. An import establishes where the JSON came from; it cannot establish that each value meets the model contract.

- **Logging-only `Effect.tap`.** Keep this as a review convention. A syntax matcher cannot tell whether a named callback logs or changes application state. Consider a rule only for operations whose behavior the matcher can identify from their bindings. [Effect composition guide](docs/linting.md)

- **Compound collection predicates.** Leave collection predicate composition to review. A future rule needs evidence that any suggested rewrite preserves equality and short-circuit behavior.

## Performance on generated source

Measure the current full preset and individual rules on real large generated TypeScript modules. Use the baseline to identify expensive matchers before changing them. Keep the timing inputs and results outside tracked files when they contain nonpublic data. [Rule development guide](docs/rules-development.md#verify-preset-and-package-use)

The object-branch matcher now shares one decision check across property values and scans each immediate-call argument once. Recheck other candidates against generated modules before changing their matchers.

The [generated-code setup](docs/configuration.md#check-generated-code-separately) shows how to run built-in checks on generator output and apply Effect rules to handwritten files.

- [ ] Benchmark generated modules with many nodes that fall outside a rule's intended scope. Check that matchers test the local syntax before searching surrounding declarations. Measure across file sizes to detect repeated scans and verify that the same rules still report their existing diagnostics.
- [x] Document how consumers can keep Biome's built-in checks in a code generation pipeline and run Effect style rules on handwritten code. The distinction matters when a generated module must pass validation before the generator can publish it.

## Package and CLI proposals

- Consider `core` as the default preset for CLI trials. The current default is `full`.
- Consider a `/full` package export alongside the root and `/recommended` exports.
- Explore a `rewrite` command for deterministic fixes that preserve behavior. Use fixtures to establish where each rewrite applies and verify equivalent results, failure behavior, and side-effect order.

Keep the demo CLI in the checkout. Consider a separate npm package if consumers need to run it outside the repository.
