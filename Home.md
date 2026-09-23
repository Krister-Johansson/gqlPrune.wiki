# gqlPrune

gqlPrune is a schema-free command-line tool that finds unused GraphQL operations, unused fragments and orphaned `.gql` files in a project. It reads your `.gql` and `.graphql` files, then searches your TypeScript and JavaScript source for the names those definitions would be used under. You do not need a running server, a schema file or an introspection step.

Everything it reports is a candidate for you to review, not proof. A string search cannot see a name assembled at runtime, code that lives in another repository, or a reference in a file type the scan does not read. Check each finding before you delete it.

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
| Unused operations | on | Queries, mutations and subscriptions whose usage strings appear nowhere in the source tree |
| Unused fragments | on | Fragments that no operation spreads and no source file references |
| Orphaned files | on | `.gql` files where every definition is unused |
| Inline documents | `--inline` | Also scans `gql` tagged templates and `graphql()` calls inside source files |
| Field candidates | `--fields` | Selected fields whose name appears nowhere in the source; advisory only |
| Deprecated selections | `--schema <file>` | Selections of deprecated fields or enum values, validated against a local SDL file; advisory only |

## How usage is detected

An operation counts as used when any of the strings derived from its name appears in the source tree. The defaults match what GraphQL Code Generator emits for React Apollo. For `query GetUser` those strings are `useGetUserQuery`, `useGetUserLazyQuery`, `useGetUserSuspenseQuery` and `GetUserDocument`.

Projects on urql, react-query, graphql-request, Vue or raw documents need their own conventions. Set `usagePatterns` in the config, with `{name}`, `{Name}`, `{type}` and `{Type}` placeholders. Without an override, operations in those projects will be reported as unused. The README section [How it detects usage](https://github.com/Krister-Johansson/gqlPrune#how-it-detects-usage) has the full pattern reference.

## Confidence grades

Every candidate carries a grade based on a second search for the bare definition name as a whole word.

- high: the name appears nowhere in the scanned source.
- medium: the name appears only in files that look generated.
- low: the name appears in ordinary source, but never in a form a usage pattern recognizes.

Field candidates never rise above medium. Deprecated selections carry no grade because they are validated against a real schema.

`--min-confidence high` reports only the strongest findings, which also makes it the CI gate, since the exit code follows what is reported.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | The scan completed and nothing unused was found |
| 1 | The scan completed and unused operations or fragments were found |
| 2 | The run itself failed: unknown flag, missing config, unreadable config, a directory that does not exist, or a pattern that matches nothing |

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

**A live operation is reported as unused.** Either the usage pattern does not match your client library, or the code that uses it is outside `srcDir`. Run with `--verbose` to see the exact strings that were searched for each operation.

**Can it find unused fields inside a used operation?** Only as a heuristic. `--fields` lists fields whose name appears nowhere in the source, capped at medium confidence. Precise field analysis needs a schema and data-flow analysis, which sits outside the schema-free design. Deeper analysis is tracked in [issue #145](https://github.com/Krister-Johansson/gqlPrune/issues/145).

**How is the project moving forward?** The string-search engine is planned to be replaced by TypeScript AST-based usage detection, decided in the project's first architecture decision record and tracked in [issue #142](https://github.com/Krister-Johansson/gqlPrune/issues/142).

## Contributing

The project uses Conventional Commits and release-please. Branch off `main`, write the failing test first, and open a pull request that links its issue. See [CONTRIBUTING.md](https://github.com/Krister-Johansson/gqlPrune/blob/main/CONTRIBUTING.md) for the local checks CI runs.
