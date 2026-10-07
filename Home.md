# gqlPrune

gqlPrune is a schema-free command-line tool that finds unused GraphQL operations, unused fragments and orphaned `.gql` files in a project. It reads your `.gql` and `.graphql` files, then parses your TypeScript and JavaScript source with the TypeScript compiler and follows imports, re-exports and barrel files to check whether each definition is referenced. You do not need a running server, a schema file or an introspection step.

Everything it reports is a candidate for you to review, not proof. A static read of the source cannot see a name assembled at runtime, code that lives in another repository, or a reference in a file type the scan does not parse. Check each finding before you delete it.

Upgrading from 3.x? Version 4.0 replaced the whole-word text search with the parser. The README section [Migrating from 3.x to 4.0](https://github.com/Krister-Johansson/gqlPrune#migrating-from-3x-to-40) lists what changes for an existing project.

Links: [npm package](https://www.npmjs.com/package/gqlprune), [README](https://github.com/Krister-Johansson/gqlPrune#readme), [changelog](https://github.com/Krister-Johansson/gqlPrune/blob/main/CHANGELOG.md), [issues](https://github.com/Krister-Johansson/gqlPrune/issues).

## Quick start

gqlPrune needs Node.js 20 or newer.

```bash
npm install --save-dev gqlprune
npx gqlprune init
npx gqlprune
```

`init` writes a `gqlPrune.config.yaml` at the project root. It detects your GraphQL and source directories, reads a GraphQL Code Generator config when one exists, and pre-fills any generated file that would otherwise mask every result. When the file is written it prints a preview of what a real run would find.

You can also skip the config file and pass everything as flags:

```bash
npx gqlprune --graphql ./graphql --src ./src --exclude __generated__
```

## What it detects

| Check | Default | What it reports |
| --- | --- | --- |
| Unused operations | on | Queries, mutations and subscriptions that no reference in the source resolves to |
| Unused fragments | on | Fragments that no operation spreads and no source file references |
| Orphaned files | on | `.gql` files where every definition is unused |
| Inline documents | `--inline` | Also scans `gql` tagged templates and `graphql()` calls inside source files |
| Field candidates | `--fields` | Selected fields whose name appears nowhere in the source; advisory only |
| Deprecated selections | `--schema <file>` | Selections of deprecated fields or enum values, validated against a local SDL file; advisory only |

## How usage is detected

An operation counts as used when something in the source references an identifier that resolves to one of the names derived from the operation. gqlPrune parses every `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `.mts` and `.cts` file (a parse only: nothing runs and no type checker is involved) and follows imports, `export ... from`, `export *`, barrel files, renamed and default imports back to the exported name. A call, an argument, a property access, a type annotation and a JSX tag are references. An unread import, a declaration, an object key, a comment and a string are not.

The default names match what GraphQL Code Generator emits for React Apollo. For `query GetUser` they are `useGetUserQuery`, `useGetUserLazyQuery`, `useGetUserSuspenseQuery` and `GetUserDocument`.

Projects on urql, react-query, graphql-request, Vue or raw documents need their own conventions. Set `usagePatterns` in the config, with `{name}`, `{Name}`, `{type}` and `{Type}` placeholders. Each pattern must expand to an identifier. Without an override, operations in those projects will be reported as unused.

Vue, Svelte and Astro files are not parsed as modules. When `sourceExtensions` names them, they are scanned by their tokens, without import resolution. The README section [How it detects usage](https://github.com/Krister-Johansson/gqlPrune#how-it-detects-usage) has the full pattern reference.

## Confidence grades

Every candidate carries a grade and a reason. The grade comes from the same parse: it looks for the bare definition name (`GetUser`) as an identifier and inside string literals, which the usage check never counts.

- high (`name-absent`): the name appears nowhere in the scanned source.
- medium (`generated-only`): the name appears only in files that look generated.
- low (`name-referenced`): an identifier with exactly that name is read in ordinary source, but nothing resolves to a usage pattern.
- low (`string-mention`): the name appears inside a string in ordinary source, which may build a reference at runtime.

Field candidates never rise above medium. Deprecated selections carry no grade because they are validated against a real schema.

`--min-confidence high` reports only the strongest findings, which also makes it the CI gate, since the exit code follows what is reported.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | The scan completed and nothing unused was found |
| 1 | The scan completed and unused operations or fragments were found |
| 2 | The run itself failed: unknown flag, missing config, unreadable config, a directory that does not exist, a directory pattern that matches nothing, or a usage pattern that does not expand to an identifier |

Advisory checks (field candidates, deprecated selections, orphaned files on their own) never change the exit code.

## Running in GitHub Actions

Under GitHub Actions, gqlPrune emits `::warning` annotations that point at each unused operation, fragment and orphaned file, so findings show up on the pull request's Files changed tab. This turns on by itself when `GITHUB_ACTIONS` is set.

```yaml
name: gqlprune
on: [pull_request]
jobs:
  gqlprune:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx gqlprune --min-confidence high
```

Drop `--min-confidence high` to fail the job on every finding, or add `--json` to produce a machine-readable report on stdout. Annotations go to stderr, so the two combine.

## JSON output

`--json` prints a single JSON document on stdout and nothing else there. Diagnostics go to stderr. The report carries the findings with their `confidence` and `reason`, a `summary` block with counts, and a `warnings` array for advisory notices such as a generated file that masks results. The key set is pinned by the project's end-to-end tests, and a change to it is treated as a breaking change.

## Common questions

**Everything shows as used, even operations I know are dead.** A generated file inside the source directory references every operation. gqlPrune prints a warning when it spots one. Add the file to `exclude` or run `init`, which detects it and pre-fills the exclusion.

**A live operation is reported as unused.** Either the usage pattern does not match your client library, or the code that uses it is outside `srcDir`. Run with `--verbose`: for each used operation it shows the reference that decided it (file, line and column) and the import chain behind it, and for each unused one the identifiers it looked for.

**Can it find unused fields inside a used operation?** Only as a heuristic. `--fields` lists fields whose name appears nowhere in the source, capped at medium confidence. Deeper field analysis on top of the parser is tracked in [issue #145](https://github.com/Krister-Johansson/gqlPrune/issues/145).

**Does gqlPrune go online?** No. It makes no network requests; version 4.0 removed the old npm update check.

**How is the project moving forward?** Version 4.0 shipped the TypeScript parser engine decided in the project's first architecture decision record ([issue #142](https://github.com/Krister-Johansson/gqlPrune/issues/142)). Next on the list are field analysis ([issue #145](https://github.com/Krister-Johansson/gqlPrune/issues/145)) and parsing the `<script>` blocks of single-file components.

## Contributing

The project uses Conventional Commits and release-please. Branch off `main`, write the failing test first, and open a pull request that links its issue. See [CONTRIBUTING.md](https://github.com/Krister-Johansson/gqlPrune/blob/main/CONTRIBUTING.md) for the local checks CI runs.
