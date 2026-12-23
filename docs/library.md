# Use it from Go

The command is a thin layer over the package `pkg/reviewer`. From Go you can also give the rules a database connection, add the SQL to a schema and write rules of your own.

```sh
go get github.com/nsxbet/sql-reviewer
```

This program reads a [rules file](configuration.md#rules-file), prints the findings and exits with 1 when one of them is an error:

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/nsxbet/sql-reviewer/pkg/reviewer"
	"github.com/nsxbet/sql-reviewer/pkg/types"
)

func main() {
	r := reviewer.New(types.Engine_MYSQL)
	if err := r.WithConfig("rules.yaml"); err != nil {
		log.Fatal(err)
	}
	result, err := r.Review(context.Background(), "DELETE FROM orders;")
	if err != nil {
		log.Fatal(err)
	}
	for _, advice := range result.Advices {
		fmt.Println(advice.Title, advice.Content)
	}
	if result.HasErrors() {
		os.Exit(1)
	}
}
```

## Rules in code

`WithConfig` reads a [rules file](configuration.md#rules-file). `WithConfigObject` takes the same rules as Go values, and replaces the rules that the reviewer had.

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/nsxbet/sql-reviewer/pkg/config"
	"github.com/nsxbet/sql-reviewer/pkg/reviewer"
	"github.com/nsxbet/sql-reviewer/pkg/types"
)

func main() {
	rules := &config.Config{Rules: []*types.SQLReviewRule{
		{Type: "naming.table", Level: types.SQLReviewRuleLevel_WARNING, Payload: map[string]any{"string": "^[a-z][a-z0-9_]*$"}},
		{Type: "table.require-pk", Level: types.SQLReviewRuleLevel_ERROR},
	}}
	schema := &types.DatabaseSchemaMetadata{Name: "shop", Schemas: []*types.SchemaMetadata{{Name: ""}}}

	r := reviewer.New(types.Engine_MYSQL).WithConfigObject(rules)
	result, err := r.ReviewWithSchema(context.Background(), "CREATE TABLE Orders (id BIGINT);", schema)
	if err != nil {
		log.Fatal(err)
	}
	for _, advice := range result.Advices {
		fmt.Println(advice.Status, advice.Title, advice.Content)
	}
	fmt.Println(result.Summary.Errors, "errors,", result.Summary.Warnings, "warnings")
}
```

A file and a Go value do not have the same payload keys for names. In Go, the naming rules of MySQL and `table.drop-naming-convention` of MySQL read `string`, and the ones of PostgreSQL read `format`. The [payload tables](configuration.md#payload) are for files.

`reviewer.New` alone looks for `config/schema.yaml` in the current folder and in the two above it. When it does not find that file, the reviewer has no rules and finds nothing.

## The result

| On the result | What it gives |
| --- | --- |
| `Advices` | Each finding: `Status`, `Code`, `Title`, `Content`, `StartPosition` |
| `Summary` | `Total`, `Errors`, `Warnings` and `Success` |
| `HasErrors()`, `HasWarnings()`, `IsClean()` | A yes or no for your exit code |
| `FilterByStatus(types.Advice_ERROR)` | The findings of one level |
| `FilterByCode(int32(types.StatementSyntaxError))` | The findings of one code |

[Output](output.md) says how to read the codes and the lines. `StartPosition` can be `nil`.

An error from `Review` means that the review stopped, for example because the context was cancelled. The findings up to that point come with it.

**A rule that cannot run gives no error.** A wrong name, a wrong payload or a missing connection leaves the rule out, with no message. To check a rules file, run it once with the command and look for `WRN` on stderr.

## Options

`Review` and `ReviewWithSchema` take these options at the end:

| Option | What it does |
| --- | --- |
| `WithCatalog(catalog)` | Gives the schema to the rules of PostgreSQL. See [Schema](#schema) |
| `WithDriver(db)` | Gives a database connection. See [Database connection](#database-connection) |
| `WithChangeType(type)` | `types.PlanCheckRunConfig_DDL` runs `statement.disallow-mix-in-ddl`. `types.PlanCheckRunConfig_DML` runs `statement.disallow-mix-in-dml`. Without it, neither runs |
| `WithQueryLogging(true)` | Logs each query to the database. It changes the default logger of `slog` for the whole program |
| `WithPostgresDatabaseOwner(true)` | Runs the queries as the owner of the PostgreSQL database |

## Schema

For MySQL, `ReviewWithSchema` takes the schema, as in the first program.

For PostgreSQL, the rules read a catalog. Build it from the schema, add the SQL to it, and pass it with `WithCatalog`:

```go
package main

import (
	"context"
	"fmt"
	"log"

	"github.com/nsxbet/sql-reviewer/pkg/catalog"
	"github.com/nsxbet/sql-reviewer/pkg/config"
	"github.com/nsxbet/sql-reviewer/pkg/pgparser"
	"github.com/nsxbet/sql-reviewer/pkg/reviewer"
	"github.com/nsxbet/sql-reviewer/pkg/types"
)

type schemaCatalog struct{ finder *catalog.Finder }

func (c schemaCatalog) GetFinder() *catalog.Finder { return c.finder }

func main() {
	sql := "CREATE TABLE a (id INT);\nCREATE TABLE b (id INT PRIMARY KEY);"
	schema := &types.DatabaseSchemaMetadata{Name: "shop", Schemas: []*types.SchemaMetadata{{Name: "public"}}}

	finder := catalog.NewFinder(schema, &catalog.FinderContext{CheckIntegrity: true, EngineType: types.Engine_POSTGRES})
	tree, err := pgparser.ParsePostgreSQL(sql)
	if err != nil {
		log.Fatal(err)
	}
	if err := finder.WalkThrough(tree); err != nil {
		log.Fatal(err)
	}

	r := reviewer.New(types.Engine_POSTGRES).WithConfigObject(&config.Config{Rules: []*types.SQLReviewRule{
		{Type: "table.require-pk", Level: types.SQLReviewRuleLevel_ERROR},
	}})
	result, err := r.Review(context.Background(), sql, reviewer.WithCatalog(schemaCatalog{finder}))
	if err != nil {
		log.Fatal(err)
	}
	for _, advice := range result.Advices {
		fmt.Println(advice.Title, advice.Content)
	}
}
```

It reports table `a` only.

## Database connection

Four rules ask the database about a statement with `EXPLAIN`:

| Rule | MySQL | PostgreSQL |
| --- | --- | --- |
| `statement.dml-dry-run` | yes | yes |
| `statement.affected-row-limit` | yes | yes |
| `statement.select-full-table-scan` | yes | |
| `statement.insert.row-limit` | For `INSERT ... SELECT`. It counts `VALUES` without a connection | Never uses the connection |

Open the `*sql.DB` with the driver that you prefer, and pass it:

```go
func dryRun(ctx context.Context, r *reviewer.Reviewer, db *sql.DB, statements string) (*reviewer.ReviewResult, error) {
	return r.Review(ctx, statements, reviewer.WithDriver(db))
}
```

Each statement runs as `EXPLAIN` in a transaction that ends with a rollback. A rule sends at most 100 of them in one review.

**With PostgreSQL, write one statement per line.** The rule sends whole lines to the database, not only the statement. For the line `DELETE FROM a WHERE id = 1; COMMIT;` it sends `EXPLAIN DELETE FROM a WHERE id = 1; COMMIT;`, and only the first of the two has `EXPLAIN`. Connect to a copy of the database, never to the one in production. With MySQL, the rule sends only the statement.

## A rule of your own

A rule is a type with a `Check` method. Register it with a name, and use that name in the rules:

```go
package main

import (
	"context"
	"fmt"
	"log"
	"strings"

	"github.com/nsxbet/sql-reviewer/pkg/advisor"
	"github.com/nsxbet/sql-reviewer/pkg/config"
	"github.com/nsxbet/sql-reviewer/pkg/reviewer"
	"github.com/nsxbet/sql-reviewer/pkg/types"
)

type noTodo struct{}

func (noTodo) Check(_ context.Context, c advisor.Context) ([]*types.Advice, error) {
	if !strings.Contains(c.Statements, "TODO") {
		return nil, nil
	}
	status, err := advisor.NewStatusBySQLReviewRuleLevel(c.Rule.Level)
	if err != nil {
		return nil, err
	}
	return []*types.Advice{{Status: status, Title: c.Rule.Type, Content: "The file still has a TODO"}}, nil
}

func main() {
	advisor.Register(types.Engine_MYSQL, "custom.no-todo", noTodo{})

	r := reviewer.New(types.Engine_MYSQL).WithConfigObject(&config.Config{Rules: []*types.SQLReviewRule{
		{Type: "custom.no-todo", Level: types.SQLReviewRuleLevel_WARNING},
	}})
	result, err := r.Review(context.Background(), "SELECT 1; -- TODO: remove")
	if err != nil {
		log.Fatal(err)
	}
	for _, advice := range result.Advices {
		fmt.Println(advice.Title, advice.Content)
	}
}
```

`Register` stops the program when the engine already has a rule with that name.

## More examples

[`examples/library-usage/`](../examples/library-usage) has more programs. The ones in `basic`, `with-config`, `with-schema` and `filtering` print no findings when you run them from their own folders, because no rule loads there. The one in `with-config-object` has its rules in the code.
