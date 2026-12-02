# Fix lint diagnostics

## Plan the rewrite

Read the operation and its contract before editing. Preserve its result, execution order, failures, recovery, and cleanup. If one method mixes several domain tasks, give each task a named operation. Fix the structure that triggered the diagnostic before running lint again.

If a diagnostic conflicts with the operation's contract or a supported library API, check the API against the installed version. Preserve valid behavior and report a suspected matcher bug with a minimal, anonymized example. Keep the report separate from source changes that fix confirmed violations.

## Composition and state

Keep each operation in one generator or pipeline. Sequence dependent effects with `Effect.gen`, `Effect.flatMap`, or `Effect.andThen`. Use `Effect.all` to collect results, including per-item successes and failures with `mode: "result"`. If you use `concurrency: 1` only to order actions, express that sequence directly. This package reserves `Effect.tap` for logging that retains the preceding result.

Name public service methods for what callers can accomplish. Return complete operations from the service and let TypeScript infer their result, error, and dependency types. Keep parsing, normalization, and intermediate Effect steps inside the operation that uses them. Expose a decoder or transform when callers need it as a domain operation. See the [service operation examples](service-effect-operations.md).

Use `Match.value`, `Option.match`, or `Result.match` instead of ternaries. Compute selected values before you construct an object from them. Keep callback blocks when local bindings or multiple steps improve readability.

### Conditional Effect work

A callback can contain a pipeline that computes a different value from the enclosing pipeline. Keep that computation local. Combine pipelines when one pipeline's result feeds directly into another.

Use `Effect.when` to run an Effect only if an Effect-valued condition succeeds with `true`. It returns `Some` with the result when the operation runs or `None` when it skips. A failure in the condition propagates. Use `Effect.asVoid` only if callers do not need to distinguish those outcomes:

```ts
import { Effect } from "effect";

interface Writer {
  readonly write: Effect.Effect<void, Error>;
}

/** writeWhen runs the supplied write only when enabled is true. */
export const writeWhen = Effect.fn("writeWhen")(
  (enabled: boolean, writer: Writer) =>
    // It correctly applies the condition to the write Effect.
    writer.write.pipe(Effect.when(Effect.succeed(enabled)), Effect.asVoid),
);
```

### Dependency assembly

Yield dependencies inside reusable operations and compose their layers at application or test entry points. Provide one stateful layer around the complete sequence when calls must share state. Use `Effect.provideService` for contextual values that vary at runtime.

For a static service layer, use an explicit class name, such as `Layer.effect(Counter, Counter.make)`. If the layer uses an external constructor, keep that constructor. This is a package convention.

Keep resources acquired with `Effect.acquireRelease` in scope through their last use. Use `Effect.acquireUseRelease` when one operation owns acquisition, use, and cleanup. Preserve the resource lifetime and finalizers during rewrites.

### Data and state

Use `Schema.decodeUnknownEffect` for unknown input and `Schema.decodeEffect` for inputs already typed as the schema's encoded type. Keep input validation and defaults in the schema, and keep decisions that depend on service state in the operation.

Use `Option` for absence, typed errors for failures, and tagged unions for domain outcomes. Keep display text and other string data as strings.

Use `Record` operations inside `Struct.evolve` to update fields, and reconstruct models with their schema constructors. For JSON, pass the schema to `Schema.fromJsonString`, then decode or encode with the corresponding Schema API.

### React state and synchronization

Use atoms for values and projections, and Effect services for domain transitions and cleanup. Components read prepared values and invoke commands through `@effect/atom-react`. Keep side effects out of render.

Shared controls can read `OverlayTriggerStateContext` and `SelectStateContext` directly from React Aria Components with `use` or `useContext`. The rule reports other context and ref APIs at their use sites because syntax alone cannot tell what their values represent. For presentation context, a DOM ref, or transient gesture data, place `// biome-ignore lint/plugin/no-react-state: <reason>` immediately above the use and explain how the control uses the value. Keep the suppression on that line so application uses of the same import still receive diagnostics.

An atom command that reads state, copies it with object spread, and writes it back spreads a domain transition across separate calls. Give that transition a service operation with an explicit result.

The `Atom` operations `get`, `set`, `update`, `modify`, and `refresh` return Effects. Yield them or compose them directly. Registry instance methods, such as `registry.get` and `registry.set`, execute synchronously. Keep `Effect.sync` around those methods when an Effect must defer their execution.

If the UI shows stale state after a command, trace the write and the read to the service instance each uses. Check that both use the same state and runtime before changing the component. Test the transition by invoking the command and observing the resulting value through the reader. Seeding the final value directly won't expose a split between the writer and reader.

## Related fields

When fields are valid only in particular combinations, describe each allowed combination as a complete schema member. Derive that schema from the authoritative facts and use its decoder wherever a caller needs to validate a candidate.

For example, suppose a document supports PDF and an image supports PNG:

```ts
import { Schema } from "effect";

const SupportedFile = Schema.Union([
  Schema.Struct({
    kind: Schema.Literal("document"),
    format: Schema.Literal("pdf"),
  }),
  Schema.Struct({
    kind: Schema.Literal("image"),
    format: Schema.Literal("png"),
  }),
]);

export const decodeSupportedFile =
  // It correctly derives the decoder from complete allowed field combinations.
  Schema.decodeUnknownEffect(SupportedFile);
```

This schema accepts the two recorded combinations. Separate unions for `kind` and `format` would also admit an image with PDF or a document with PNG. The relation between the fields is part of the contract.

If the allowed combinations come from a larger set of facts, generate the schema members from those facts. Reuse the same decoder wherever callers need to validate a candidate. Keep any separate classification of the decoded value in a domain operation.

## Collection keys

Use `HashMap` or `HashSet` for lookups that must find a stored entry through a newly constructed, equal key. Native `Map` and `Set` compare objects by reference and suit deliberate instance identity or scalar keys.

Effect compares ordinary objects and arrays structurally. To opt an object out of structural equality, create an identity with `Equal.byReference` and reuse that returned object when you store or look up the key. Each call creates a new proxy.

## Vanilla Extract

For an empty style declaration, add the required styles or remove the declaration and its `className` use. Export each generated class under one name and update consumers to use it. Compose private base classes through `style`, `styleVariants`, or recipes.

## Verify changes

### Enable the replacement Effect checks

Run the patched project typecheck alongside Biome. The [Effect Language Service setup](configuration.md#enable-the-effect-language-service-checks) lists the diagnostics that replace earlier Biome rules.

### Check the assigned files

Choose the lint scope from the task. For a file fix or feature change, check the edited files with the repository's Biome configuration:

```bash
npx --no-install biome lint <file>
```

Use the repository's lint task when it provides the same scope. In a monorepo, check which configuration applies to each workspace and run the command where it loads that configuration and its plugins.

For a directory cleanup or an assigned directory status check, run a summary for that directory:

```bash
npx --no-install biome lint <directory> --reporter=summary
```

Resolve the assigned files' diagnostics before another summary pass. Record unrelated diagnostics separately and keep the checks focused on the assigned files. Follow the repository's source-edit procedure for the formatter and import checks.

For Markdown-only changes, review the document and its links. Skip Biome when it excludes those files.

### Check types and behavior

Run the repository's project typecheck after the rewrite. Use the project's compiler configuration so it checks the workspace's tests, dependencies, and declaration output. A compiler command with individual source-file arguments can bypass that configuration and report errors unrelated to the workspace's checks.

Use the repository's test policy to choose the relevant behavior checks. Finish when the edited files satisfy lint and project typechecks and the relevant tests confirm the operation's behavior. Report unrelated project failures separately, with enough detail to distinguish them from the edited files.

### Resolve exported declaration errors

If declaration emit cannot name an exported type, inspect the declaration it reports. For `TS4023`, check the exported variable and the type from the other module. For `TS4020`, check the exported class's base type. Keep assembly details private and give the exported API a type consumers can name. Rerun the project check that emits declarations.

## Inspect Effect types and services

Use the editor language service or the repository's type inspection tool when you need the exact result, error, or dependency types of an Effect or Layer. For a large file, inspect its services, exported values, and local helpers before the rewrite. A source outline can show that structure; the TypeScript language service supplies the inferred types.

If the project has `@effect/language-service` installed, its CLI can report Effect diagnostics for a selected file:

```bash
npx --no-install effect-language-service diagnostics --file <absolute-file-path> --format text --severity error,warning
```

Run these commands from the workspace with that dependency. Use `overview` to inspect the file's exported services, errors, and layers:

```bash
npx --no-install effect-language-service overview --file <absolute-file-path> --max-symbol-depth 1
```

Use `layerinfo` to inspect what an exported layer provides and requires:

```bash
npx --no-install effect-language-service layerinfo --file <absolute-file-path> --name <exported-layer-name>
```
