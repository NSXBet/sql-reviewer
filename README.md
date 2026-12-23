<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-hero-dark.svg">
  <img src=".github/assets/banner-hero-light.svg" alt="sql-reviewer: check SQL migrations against your rules, before they run. Missing WHERE, locks, keys, types and names, for MySQL and PostgreSQL. A command line and a Go library, with output in text, JSON and YAML." width="100%">
</picture>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a>&nbsp;·&nbsp;
  <a href="#the-rules"><b>The rules</b></a>&nbsp;·&nbsp;
  <a href="#exit-codes"><b>Exit codes</b></a>&nbsp;·&nbsp;
  <a href="#use-it-from-go">Use it from Go</a>&nbsp;·&nbsp;
  <a href="#limits">Limits</a>&nbsp;·&nbsp;
  <a href="#development">Development</a>&nbsp;·&nbsp;
  <a href="#license">License</a>
</p>

# sql-reviewer

A command and a Go library that read SQL for MySQL or PostgreSQL and report what breaks your rules. It is for teams that review migrations before they run, by hand or in a pipeline.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-quick-start-dark.svg">
  <img src=".github/assets/section-quick-start-light.svg" alt="Quick start: sql-reviewer / install and check one file" width="100%">
</picture>

## Quick start

Install it with Go 1.24.5 or newer:

```sh
go install github.com/nsxbet/sql-reviewer@latest
```

Without Go, the [releases](https://github.com/NSXBet/sql-reviewer/releases) have archives for macOS, Linux (x86_64) and Windows (x86_64). The newest one is v0.4.3, and `go install` gives v0.4.4.

Choose the rules in a file, `rules.yaml`:

```yaml
rules:
  - { type: index.create-concurrently, level: ERROR }
  - { type: statement.where.require.update-delete, level: ERROR }
  - { type: statement.select.no-select-all, level: WARNING }
```

And check a migration, `migration.sql`:

```sql
CREATE INDEX idx_orders_status ON orders (status);
DELETE FROM sessions;
SELECT * FROM users WHERE id = 1;
```

```sh
sql-reviewer check -e postgres -r rules.yaml migration.sql
```

```text
[ERROR] index.create-concurrently at line 1, column 0
  Creating indexes will block writes on the table, unless use CONCURRENTLY

[ERROR] statement.where.require.update-delete at line 2, column 0
  "DELETE FROM sessions;" requires WHERE clause

[WARNING] statement.select.no-select-all at line 3, column 0
  "SELECT * FROM users WHERE id = 1;" uses SELECT all

Summary: 2 error(s), 1 warning(s)
```

> [!IMPORTANT]
> Always pass a rules file. Without one, the installed command has no rules: it prints `No issues found.` for any SQL and exits with 0.

`-o json` and `-o yaml` print the same findings for another program. See [Output](docs/output.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-the-rules-dark.svg">
  <img src=".github/assets/section-the-rules-light.svg" alt="The rules: sql-reviewer / what it can catch, and how to choose" width="100%">
</picture>

## The rules

| Group | MySQL | PostgreSQL | Examples of what it reports |
| --- | --- | --- | --- |
| `statement` | 31 | 25 | `UPDATE` without `WHERE`, `SELECT *`, a constraint without `NOT VALID` |
| `column` | 20 | 11 | A column that accepts `NULL`, a forbidden type |
| `table` | 14 | 5 | No primary key, a foreign key |
| `index` | 7 | 5 | The same column twice, `CREATE INDEX` without `CONCURRENTLY` |
| `naming` | 7 | 7 | A name that does not match your pattern |
| `system` | 7 | 3 | A character set outside your list |
| `schema`, `database`, `engine` | 3 | 1 | A change that breaks the old code, a table that is not InnoDB |
| **Total** | **89** | **57** | |

These are the rules that the code registers. [Review rules](docs/review-rules.md) has the complete list, and the commands that count them.

Most rules read only the SQL text. The others need more, and **report nothing when they do not have it**:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/diagram-inputs-dark.svg">
  <img src=".github/assets/diagram-inputs-light.svg" alt="What you give it decides what it can check. With the SQL file alone, 81 rules for MySQL and 47 for PostgreSQL work, in the command and in Go. A schema file, with --schema or from Go, adds 4 rules for MySQL and 2 for PostgreSQL, such as table.require-pk. A database connection, from Go only, adds 3 and 2, which ask the database with EXPLAIN. The type of change, from Go only, adds 1 and 1, statement.disallow-mix-in-dml. A rule without its input reports nothing. Five more PostgreSQL rules exist by name and check nothing yet." width="100%">
</picture>

Each rule in the file has a `level`: `ERROR`, `WARNING` or `DISABLED`. Some have a `payload`, such as a limit or a pattern for names. [Configuration](docs/configuration.md) has a file to start with for each database, every payload, and the format of the schema file.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-exit-codes-dark.svg">
  <img src=".github/assets/section-exit-codes-light.svg" alt="Exit codes: sql-reviewer / stop a pipeline" width="100%">
</picture>

## Exit codes

A finding does not fail the command until you ask for it:

| What happened | No flag | `--fail-on-error` | `--fail-on-warning` |
| --- | --- | --- | --- |
| No findings | 0 | 0 | 0 |
| Only warnings | 0 | 0 | 1 |
| Only errors | 0 | 1 | **0** |
| The SQL does not parse | 0 | 1 | 0 |
| A rule could not run: wrong name, level or payload | 0 | 0 | 0 |
| No rules, with any SQL | 0 | 0 | 0 |
| A file is missing, or an option is wrong | 1 | 1 | 1 |

`--fail-on-warning` alone lets errors pass, so use both flags to stop on everything. A rule that could not run only leaves `WRN` on stderr. This script works in any pipeline with a shell. It checks each file, and also fails when a rule was left out:

```sh
failed=0
for file in migrations/*.sql; do
  sql-reviewer check -e postgres -r rules.yaml --fail-on-error --fail-on-warning "$file" 2> stderr.txt || failed=1
  cat stderr.txt
  if grep -q WRN stderr.txt; then failed=1; fi
done
exit $failed
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-use-it-from-go-dark.svg">
  <img src=".github/assets/section-use-it-from-go-light.svg" alt="Use it from Go: sql-reviewer / the same rules as a library" width="100%">
</picture>

## Use it from Go

Add the module with `go get github.com/nsxbet/sql-reviewer`, and import `pkg/reviewer` and `pkg/types`:

```go
r := reviewer.New(types.Engine_MYSQL)
if err := r.WithConfig("rules.yaml"); err != nil {
	return err
}
result, err := r.Review(ctx, "DELETE FROM orders;")
if err != nil {
	return err
}
for _, advice := range result.Advices {
	fmt.Println(advice.Title, advice.Content)
}
```

In Go, a rule that could not run leaves no message at all. [Use it from Go](docs/library.md) has a complete program, rules in code, the schema, a database connection and rules of your own.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-limits-dark.svg">
  <img src=".github/assets/section-limits-light.svg" alt="Limits: sql-reviewer / know these before you trust it" width="100%">
</picture>

## Limits

- It reads MySQL and PostgreSQL only. The text of `--help` names other databases, and the command refuses them.
- One run reads one file. The findings of a file do not know about the files before it.
- MySQL counts lines from 0 and PostgreSQL counts from 1. Add 1 to a line of MySQL.
- When the SQL does not parse, no rule runs. The same syntax error appears once for each rule.
- Five MySQL rules have fixed values and ignore the ones in your file: `naming.column`, `column.required`, `column.comment`, `table.comment` and `index.key-number-limit`.
- Five PostgreSQL rules check nothing yet, and four MySQL rules only ask you to look at the plan or at the types. The [list](docs/review-rules.md#every-rule-by-engine) marks them.
- In PostgreSQL, `table.require-pk` with a schema file reports each new table, even one with a primary key. It works [from Go](docs/library.md#schema).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-development-dark.svg">
  <img src=".github/assets/section-development-light.svg" alt="Development: sql-reviewer / build, test, add a rule" width="100%">
</picture>

## Development

```sh
go build -o sql-reviewer .
go test ./...
```

| Path | What it has |
| --- | --- |
| `cmd/` | The command and its options |
| `pkg/reviewer/` | The library |
| `pkg/advisor/` | The rule names, and the registry |
| `pkg/rules/mysql/`, `pkg/rules/postgres/` | One file for each rule, with test cases in `testdata/` |

A new MySQL rule goes in the list of `pkg/rules/mysql/init.go`. A PostgreSQL rule registers itself in its own file. Both need a name in `pkg/advisor/advisor.go`, test cases, and an entry in `config/schema.yaml`, the default set of this repository.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/section-license-dark.svg">
  <img src=".github/assets/section-license-light.svg" alt="License: sql-reviewer / no license file" width="100%">
</picture>

## License

This repository has no license file. [`pkg/pgparser`](pkg/pgparser/pgparser.go) wraps the PostgreSQL parser of [Bytebase](https://github.com/bytebase/bytebase).
