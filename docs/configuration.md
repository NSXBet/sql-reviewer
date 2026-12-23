# Configuration

The rules file, the payload of each rule, the schema file and the settings of the command. [Review rules](review-rules.md) says what each rule reports.

## Rules file

A YAML or JSON file with one list, `rules`:

```yaml
rules:
  - type: statement.where.require.update-delete
    level: ERROR
    engine: POSTGRES
  - type: statement.maximum-limit-value
    level: WARNING
    payload:
      number: 500
```

| Key | Value |
| --- | --- |
| `type` | The name of the rule |
| `level` | `ERROR`, `WARNING` or `DISABLED`, in capitals |
| `engine` | `MYSQL` or `POSTGRES`, in capitals. Without it, the rule runs for both |
| `payload` | The options of the rule. See [Payload](#payload) |
| `comment` | Free text for the people who read the file |

Pass the file with `--rules` (`-r`). An `id` beside `rules` is accepted.

These mistakes do not stop the command. It goes on without the rule, and the exit code can be 0:

| Mistake | What you see on stderr |
| --- | --- |
| A rule name that does not exist | `WRN Rule not implemented` |
| A missing or wrong payload | `WRN Rule check failed` |
| No `level`, or a level in lowercase | `WRN` with `unexpected rule level type: 0` |
| `ruleList:` in place of `rules:` | Nothing. No rule runs |
| An engine in lowercase, such as `mysql` | Nothing. The rule runs for both engines |

So run a new rules file once and look for `WRN`. The script in [Exit codes](../README.md#exit-codes) fails the pipeline when it finds one.

## Without a rules file

Without `--rules`, the command looks for `config/schema.yaml` and then `schema.yaml` in the current folder. That file is in this repository, and it is **not inside the binary**. In any other folder the command prints `WRN schema.yaml not found` on stderr, runs no rule, prints `No issues found.` and exits with 0.

Inside a clone of this repository, the default set is almost every rule of the engine, all at `ERROR`. Some of its entries do not run:

| Engine | Entries that do not run | Reason |
| --- | --- | --- |
| MySQL | `naming.table`, `naming.index.uk`, `naming.index.idx`, `naming.index.fk`, `naming.column.auto-increment` | The payload does not load |
| PostgreSQL | `table.drop-naming-convention` | The payload does not load |
| PostgreSQL | `table.disallow-trigger`, `statement.disallow-limit`, `statement.disallow-order-by`, `system.view.disallow-create` | The rule does not exist for this engine |

`column.require-charset` is there twice for MySQL, so it reports twice.

## A file to start with

For MySQL:

```yaml
rules:
  - { type: naming.table, level: WARNING, engine: MYSQL, payload: { string: "^[a-z][a-z0-9_]*$" } }
  - { type: naming.column, level: WARNING, engine: MYSQL, payload: { format: "^[a-z]+(_[a-z]+)*$" } }
  - { type: statement.where.require.update-delete, level: ERROR, engine: MYSQL }
  - { type: statement.where.no-leading-wildcard-like, level: WARNING, engine: MYSQL }
  - { type: statement.select.no-select-all, level: WARNING, engine: MYSQL }
  - { type: statement.insert.must-specify-column, level: ERROR, engine: MYSQL }
  - { type: statement.merge-alter-table, level: WARNING, engine: MYSQL }
  - { type: schema.backward-compatibility, level: WARNING, engine: MYSQL }
  - { type: column.no-null, level: WARNING, engine: MYSQL }
  - { type: column.disallow-changing-order, level: WARNING, engine: MYSQL }
  - { type: index.no-duplicate-column, level: ERROR, engine: MYSQL }
  - { type: engine.mysql.use-innodb, level: ERROR, engine: MYSQL }
```

For PostgreSQL:

```yaml
rules:
  - { type: naming.table, level: WARNING, engine: POSTGRES, payload: { format: "^[a-z][a-z0-9_]*$", maxLength: 63 } }
  - { type: naming.column, level: WARNING, engine: POSTGRES, payload: { format: "^[a-z][a-z0-9_]*$", maxLength: 63 } }
  - { type: naming.index.idx, level: WARNING, engine: POSTGRES, payload: { templateList: ["^idx_{{table}}_{{column_list}}$"], maxLength: 63 } }
  - { type: statement.where.require.update-delete, level: ERROR, engine: POSTGRES }
  - { type: statement.where.no-leading-wildcard-like, level: WARNING, engine: POSTGRES }
  - { type: statement.select.no-select-all, level: WARNING, engine: POSTGRES }
  - { type: statement.insert.must-specify-column, level: ERROR, engine: POSTGRES }
  - { type: statement.disallow-add-not-null, level: ERROR, engine: POSTGRES }
  - { type: statement.add-check-not-valid, level: ERROR, engine: POSTGRES }
  - { type: statement.add-foreign-key-not-valid, level: ERROR, engine: POSTGRES }
  - { type: index.create-concurrently, level: ERROR, engine: POSTGRES }
  - { type: schema.backward-compatibility, level: WARNING, engine: POSTGRES }
```

There are more in [`examples/`](../examples). Some rules of these files do not run: the three `naming.index` rules in `postgres-production.yaml` and `postgres-all-rules.yaml`, `table.drop-naming-convention` in the second one, and `naming.table` and `statement.query.minimum-plan-level` in `prod.yaml`.

## Payload

A rule that is not here takes no payload.

### A number

`payload: { number: 500 }`

| Rule | Engine | Default set |
| --- | --- | --- |
| `column.auto-increment-initial-value` | MySQL | 1 |
| `column.maximum-character-length` | both | 20 |
| `column.maximum-varchar-length` | MySQL | 2560 |
| `index.key-number-limit` | PostgreSQL | 5 |
| `index.total-number-limit` | both | 5 |
| `statement.affected-row-limit` | both | 1000 |
| `statement.insert.row-limit` | both | 1000 |
| `statement.maximum-join-table-count` | MySQL | 2 |
| `statement.maximum-limit-value` | both | 1000 |
| `statement.maximum-statements-in-transaction` | MySQL | 10 |
| `statement.where.maximum-logical-operator-count` | MySQL | 10 |
| `system.comment.length` | PostgreSQL | 64 |
| `table.limit-size` | MySQL | 10000000 |
| `table.text-fields-total-length` | MySQL | 1000 |

"Default set" is the value in `config/schema.yaml`. The rule has no value of its own: give one.

### A list

`payload: { list: ["JSON", "BLOB"] }`

| Rule | Engine | The list has |
| --- | --- | --- |
| `column.required` | PostgreSQL | The columns that each table needs |
| `column.type-disallow-list` | both | Forbidden types |
| `index.primary-key-type-allowlist` | both | Allowed types |
| `index.type-allow-list` | MySQL | Allowed index types |
| `system.charset.allowlist` | both | Allowed character sets |
| `system.collation.allowlist` | both | Allowed collations |
| `system.function.disallowed-list` | MySQL | Forbidden functions |
| `table.disallow-ddl` | MySQL | Tables that nobody may change |
| `table.disallow-dml` | MySQL | Tables whose data nobody may change |

An empty list of allowed values rejects everything. An empty list of forbidden values rejects nothing.

### A name

The key depends on the rule and on the engine:

| Rule | MySQL | PostgreSQL |
| --- | --- | --- |
| `naming.table` | `string` | `format`, `maxLength` |
| `naming.column` | `format`, but the value is ignored | `format`, `maxLength` |
| `naming.column.auto-increment` | `format` | |
| `naming.index.pk` | | `format`, `maxLength` |
| `naming.index.uk`, `naming.index.idx`, `naming.index.fk` | `format` | `templateList`, `maxLength` |
| `table.drop-naming-convention` | `format` | Does not load from a file. It works [from Go](library.md#rules-in-code) |

`format` and `string` are a regular expression. In an index rule the pattern can have names in double braces:

| Rule | Names | Example |
| --- | --- | --- |
| `naming.index.idx`, `.uk`, `.pk` | `{{table}}`, `{{column_list}}` | `^idx_{{table}}_{{column_list}}$` |
| `naming.index.fk` | `{{referencing_table}}`, `{{referencing_column}}`, `{{referenced_table}}`, `{{referenced_column}}` | `^fk_{{referencing_table}}_{{referencing_column}}_{{referenced_table}}_{{referenced_column}}$` |

`templateList` takes one or more patterns, and a name is right when it matches one of them.

### A comment

`table.comment` and `column.comment` in PostgreSQL take `required` and `maxLength`:

```yaml
rules:
  - { type: table.comment, level: WARNING, engine: POSTGRES, payload: { required: true, maxLength: 200 } }
```

### A plan level

`statement.query.minimum-plan-level` in MySQL takes `payload: { level: INDEX }`. The level only goes into the message: the rule does not read a plan.

### Rules with fixed values in MySQL

These rules accept a payload and do not use it:

| Rule | Value |
| --- | --- |
| `naming.column` | `^[a-z]+(_[a-z]+)*$`, up to 64 characters |
| `column.required` | `id`, `created_ts`, `updated_ts`, `creator_id`, `updater_id` |
| `column.comment`, `table.comment` | Required, up to 10 characters |
| `index.key-number-limit` | 5 |

The maximum length of every name in MySQL is also fixed, at 64.

## Schema file

Some rules compare the SQL with the tables that already exist. `--schema` gives them a JSON file that describes the database. The command does not create this file.

For MySQL, the schema has an empty name and the primary key is an index named `PRIMARY`:

```json
{
  "name": "shop",
  "schemas": [{
    "name": "",
    "tables": [{
      "name": "users",
      "rowCount": 1200,
      "columns": [
        { "name": "id", "type": "bigint", "nullable": false },
        { "name": "email", "type": "varchar(255)", "nullable": false }
      ],
      "indexes": [
        { "name": "PRIMARY", "expressions": ["id"], "type": "BTREE", "unique": true, "primary": true }
      ]
    }]
  }]
}
```

For PostgreSQL, use `"name": "public"` in the schema.

| Rule | Without the file |
| --- | --- |
| `table.require-pk`, `index.total-number-limit` | Reports nothing, in both engines |
| `table.limit-size`, `column.disallow-change-type` in MySQL | Reports nothing |
| `database.drop-empty-database` in MySQL | Reports every `DROP DATABASE` |
| `column.disallow-drop-in-index`, `index.pk-type-limit`, `index.primary-key-type-allowlist`, `index.type-no-blob` in MySQL | Sees only the tables in the SQL file |
| `column.no-null`, `naming.fully-qualified`, `naming.index.idx`, `naming.index.pk`, `naming.index.uk` in PostgreSQL | Sees only the tables in the SQL file |

Two things to know:

- In MySQL, `index.total-number-limit` needs each table that the SQL names. When one is missing, stderr has `WRN catalog walkthrough failed` and the rule reports nothing.
- In PostgreSQL, the command does not add the SQL to the schema first. So `table.require-pk` reports each new table, even one with a primary key, and `index.total-number-limit` counts only the indexes in the file. From Go you can [add the SQL to the schema](library.md#schema).

## Options of the command

`sql-reviewer check [flags] <file>` takes one SQL file.

| Flag | Meaning | Default |
| --- | --- | --- |
| `-e`, `--engine` | `mysql`, `postgres` or `postgresql` | `mysql` |
| `-r`, `--rules` | The rules file | See [Without a rules file](#without-a-rules-file) |
| `--schema` | The schema file, in JSON | |
| `-o`, `--output` | `text`, `json` or `yaml`. See [Output](output.md) | `text` |
| `--fail-on-error` | Exit with 1 when there is an error | off |
| `--fail-on-warning` | Exit with 1 when there is a warning. An error does not count | off |
| `--config` | The settings file | See below |
| `--debug` | More log on stderr | off |

There is also `--verbose`, which changes nothing that you can see. `sql-reviewer version` prints the version, and `sql-reviewer completion` writes the completion script of a shell.

## Settings file and environment

The options can be in `.sql-reviewer.yaml`, in the current folder or in your home folder:

```yaml
engine: postgres
rules: rules.yaml
fail-on-error: true
fail-on-warning: true
```

`--config` names another file. When that file does not exist, the command goes on without it and says nothing.

The command also reads the environment variables `ENGINE`, `RULES`, `SCHEMA`, `OUTPUT`, `DEBUG` and `VERBOSE`. These names have no prefix, so a variable that your pipeline sets for something else can change the result. A flag wins over both.
