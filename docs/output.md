# Output

The findings go to stdout. The log (`WRN`, `ERR`) and the usage text go to stderr, with colour codes even when stderr is a file. [Exit codes](../README.md#exit-codes) says when the command fails.

The examples on this page come from this file and these rules:

```sql
CREATE INDEX idx_orders_status ON orders (status);
DELETE FROM sessions;
SELECT * FROM users WHERE id = 1;
```

```yaml
rules:
  - { type: index.create-concurrently, level: ERROR }
  - { type: statement.where.require.update-delete, level: ERROR }
  - { type: statement.select.no-select-all, level: WARNING }
```

## Text

The default. The [README](../README.md#quick-start) shows it in full. The findings are in the order of the rules in the file, not in the order of the lines. With no finding, it prints `No issues found.`

## JSON

`sql-reviewer check -e postgres -r rules.yaml -o json migration.sql` prints one object. This is its first finding:

```json
{
  "advices": [
    {
      "status": 3,
      "code": 814,
      "title": "index.create-concurrently",
      "content": "Creating indexes will block writes on the table, unless use CONCURRENTLY",
      "startPosition": {
        "line": 1,
        "column": 0
      }
    }
  ]
}
```

| Key | Value |
| --- | --- |
| `status` | A number: `2` is a warning and `3` is an error |
| `code` | The kind of problem, as a number. See [Codes](#codes) |
| `title` | The name of the rule, or `Syntax error` |
| `content` | The message |
| `startPosition` | The place. See [Lines](#lines) |

With no finding, `advices` is `null` and not an empty list. This command prints only the errors, and works in both cases:

```sh
sql-reviewer check -e postgres -r rules.yaml -o json migration.sql | jq '.advices[]? | select(.status == 3)'
```

## YAML

`-o yaml` prints the same data. The place has the key `startposition`, all in lowercase, and with no finding `advices` is an empty list:

```yaml
advices:
    - status: 3
      code: 814
      title: index.create-concurrently
      content: Creating indexes will block writes on the table, unless use CONCURRENTLY
      startposition:
        line: 1
        column: 0
```

## Lines

| Finding | The first line is |
| --- | --- |
| A rule of MySQL | 0, so add 1 |
| A rule of PostgreSQL | 1 |
| A syntax error, in both engines | 1 |
| `statement.dml-dry-run` of PostgreSQL | 0, so add 1 |

`statement.disallow-on-del-cascade` of PostgreSQL can point one line too early. The column is 0 in every finding of a rule. Only a syntax error has a real column.

## Syntax errors

When the SQL does not parse, no rule runs on that file. The command reports the same syntax error **once for each rule** in the rules file, always as an error, even when every rule is a warning:

```text
[ERROR] Syntax error at line 2, column 0
  mismatched input 'SELEC' expecting <EOF>
```

## Codes

| Codes | Subject |
| --- | --- |
| 101 to 112 | A change that can break code that uses the old schema |
| 201 | A syntax error |
| 202 and up | Statements |
| 301 and up | Names |
| 401 and up | Columns |
| 501 | Storage engine |
| 601 and up | Tables |
| 701 and up | Databases |
| 801 and up | Indexes |
| 1001 and up | Character sets, collations, inserts, comments, and objects such as views and events |

A few rules use a number outside these groups. The rules take their codes from the constants in [`pkg/types/store.go`](../pkg/types/store.go). Use `title` to know which rule reported something: more than one rule can have the same code.
