# Review Rules

SQL Reviewer provides customizable SQL lint rules to check common issues in database change and query process.

## Every rule by engine

MySQL has 89 rules and PostgreSQL has 57. This list has each rule that the code registers. A rule that links to a section has more detail below. The [configuration](configuration.md#payload) has the payload of each rule.

| Mark | Meaning |
| --- | --- |
| yes | Reads the SQL text only |
| manual | Does not check anything: it reports each case and asks you to run `EXPLAIN` or compare the types |
| schema | Reports nothing without a [schema file](configuration.md#schema-file) |
| connection | Runs only [from Go, with a database connection](library.md#database-connection) |
| Go only | Runs only [from Go, with a change type](library.md#options) |
| no check | You can configure it, and it never reports anything. The code has no check yet |

| Rule | MySQL | PostgreSQL | What it reports |
| --- | --- | --- | --- |
| [`column.auto-increment-initial-value`](#column.auto-increment-initial-value) | yes |  | An `AUTO_INCREMENT` start value other than the configured one |
| [`column.auto-increment-must-integer`](#column.auto-increment-must-integer) | yes | no check | An `AUTO_INCREMENT` column that is not an integer |
| [`column.auto-increment-must-unsigned`](#column.auto-increment-must-unsigned) | yes | no check | An `AUTO_INCREMENT` column without `UNSIGNED` |
| [`column.comment`](#column.comment) | yes | yes | A column without a comment, or with a long one |
| [`column.current-time-count-limit`](#column.current-time-count-limit) | yes |  | More than two columns with the current time as default, or more than one with `ON UPDATE` |
| [`column.default-disallow-volatile`](#column.default-disallow-volatile) |  | yes | `ADD COLUMN` with a volatile default, such as `clock_timestamp()` |
| [`column.disallow-change`](#column.disallow-change) | yes |  | `ALTER TABLE ... CHANGE COLUMN` |
| [`column.disallow-change-type`](#column.disallow-change-type) | schema | yes | A change of the type of a column |
| [`column.disallow-changing-order`](#column.disallow-changing-order) | yes |  | `FIRST` or `AFTER` in a change of a column |
| `column.disallow-drop` | yes |  | `DROP COLUMN` |
| [`column.disallow-drop-in-index`](#column.disallow-drop-in-index) | yes |  | `DROP COLUMN` of a column that is in an index |
| [`column.disallow-set-charset`](#column.disallow-set-charset) | yes |  | A character set on a column |
| [`column.maximum-character-length`](#column.maximum-character-length) | yes | yes | A `CHAR` longer than the limit |
| [`column.maximum-varchar-length`](#column.maximum-varchar-length) | yes |  | A `VARCHAR` longer than the limit |
| [`column.no-null`](#column.no-null) | yes | yes | A column that accepts `NULL` |
| `column.require-charset` | yes |  | A text column without a character set |
| `column.require-collation` | yes |  | A text column without a collation |
| [`column.require-default`](#column.require-default) | yes | yes | A column without `DEFAULT` |
| [`column.required`](#column.required) | yes | yes | A table without the required columns |
| [`column.set-default-for-not-null`](#column.set-default-for-not-null) | yes | no check | A `NOT NULL` column without `DEFAULT` |
| [`column.type-disallow-list`](#column.type-disallow-list) | yes | yes | A column of a type in the list |
| [`database.drop-empty-database`](#database.drop-empty-database) | yes |  | `DROP DATABASE` of a database with tables. Without a schema file, every `DROP DATABASE` |
| [`engine.mysql.use-innodb`](#engine.mysql.use-innodb) | yes |  | A storage engine other than InnoDB |
| [`index.create-concurrently`](#index.create-concurrently) |  | yes | `CREATE INDEX` or `DROP INDEX` without `CONCURRENTLY` |
| [`index.key-number-limit`](#index.key-number-limit) | yes | yes | An index with more columns than the limit |
| [`index.no-duplicate-column`](#index.no-duplicate-column) | yes | yes | The same column twice in an index |
| [`index.pk-type-limit`](#index.pk-type-limit) | yes |  | A primary key that is not `INT` or `BIGINT` |
| [`index.primary-key-type-allowlist`](#index.primary-key-type-allowlist) | yes | yes | A primary key of a type outside the list |
| [`index.total-number-limit`](#index.total-number-limit) | schema | schema | A table with more indexes than the limit |
| `index.type-allow-list` | yes |  | An index of a type outside the list |
| [`index.type-no-blob`](#index.type-no-blob) | yes |  | A `BLOB` or `TEXT` column in an index |
| [`naming.column`](#naming.column) | yes | yes | A column name that does not match the pattern |
| [`naming.column.auto-increment`](#naming.column.auto-increment) | yes |  | The name of an `AUTO_INCREMENT` column that does not match the pattern |
| [`naming.fully-qualified`](#naming.fully-qualified) |  | yes | An object name without its schema. In a `SELECT`, only tables that are in the schema file |
| [`naming.identifier.no-keyword`](#naming.identifier.no-keyword) | yes |  | A name that is a keyword |
| [`naming.index.fk`](#naming.index.fk) | yes | yes | A foreign key name that does not match the template |
| [`naming.index.idx`](#naming.index.idx) | yes | yes | An index name that does not match the template |
| [`naming.index.pk`](#naming.index.pk) |  | yes | A primary key name that does not match the template |
| [`naming.index.uk`](#naming.index.uk) | yes | yes | A unique key name that does not match the template |
| [`naming.table`](#naming.table) | yes | yes | A table name that does not match the pattern |
| [`schema.backward-compatibility`](#schema.backward-compatibility) | yes | yes | A change that can break code that uses the old schema, such as a drop or a rename |
| [`statement.add-check-not-valid`](#statement.add-check-not-valid) |  | yes | A `CHECK` constraint added without `NOT VALID` |
| `statement.add-column-without-position` | yes |  | `ADD COLUMN` with `FIRST` or `AFTER` |
| `statement.add-foreign-key-not-valid` |  | yes | A foreign key added without `NOT VALID` |
| [`statement.affected-row-limit`](#statement.affected-row-limit) | connection | connection | `UPDATE` or `DELETE` that `EXPLAIN` estimates above the limit |
| `statement.check-set-role-variable` |  | yes | SQL that does not start with `SET ROLE` |
| [`statement.create-specify-schema`](#statement.create-specify-schema) |  | yes | `CREATE TABLE` without a schema in the name |
| [`statement.disallow-add-column-with-default`](#statement.disallow-add-column-with-default) |  | yes | `ADD COLUMN` with a `DEFAULT` |
| [`statement.disallow-add-not-null`](#statement.disallow-add-not-null) |  | yes | `SET NOT NULL` on an existing column |
| [`statement.disallow-commit`](#statement.disallow-commit) | yes | yes | `COMMIT` |
| [`statement.disallow-limit`](#statement.disallow-limit) | yes |  | `LIMIT` in `INSERT`, `UPDATE` or `DELETE` |
| `statement.disallow-mix-in-ddl` | yes | yes | Data statements beside schema statements |
| `statement.disallow-mix-in-dml` | Go only | Go only | Schema statements beside data statements. Runs with `WithChangeType(types.PlanCheckRunConfig_DML)` |
| [`statement.disallow-on-del-cascade`](#statement.disallow-on-del-cascade) |  | yes | `ON DELETE CASCADE` |
| [`statement.disallow-order-by`](#statement.disallow-order-by) | yes |  | `ORDER BY` in `UPDATE` or `DELETE` |
| [`statement.disallow-rm-tbl-cascade`](#statement.disallow-rm-tbl-cascade) |  | yes | `CASCADE` in `DROP TABLE` or `TRUNCATE` |
| `statement.disallow-using-filesort` | manual |  | Every `SELECT`, with a message to look for filesort in `EXPLAIN` |
| `statement.disallow-using-temporary` | manual |  | Every `SELECT`, with a message to look for temporary tables in `EXPLAIN` |
| [`statement.dml-dry-run`](#statement.dml-dry-run) | connection | connection | `INSERT`, `UPDATE` or `DELETE` that `EXPLAIN` rejects |
| [`statement.insert.disallow-order-by-rand`](#statement.insert.disallow-order-by-rand) | yes | yes | `INSERT ... SELECT` with a random order |
| [`statement.insert.must-specify-column`](#statement.insert.must-specify-column) | yes | yes | `INSERT` without the list of columns |
| [`statement.insert.row-limit`](#statement.insert.row-limit) | yes | yes | `INSERT` with more rows than the limit. In MySQL with a connection, `INSERT ... SELECT` too |
| `statement.join-strict-column-attrs` | manual |  | Every join on two columns, with a message to compare their types |
| `statement.max-execution-time` | yes |  | SQL that does not set `max_execution_time` |
| `statement.maximum-join-table-count` | yes |  | More joins than the limit |
| `statement.maximum-limit-value` | yes | yes | `LIMIT` above the maximum |
| `statement.maximum-statements-in-transaction` | yes |  | More statements in a transaction than the limit |
| [`statement.merge-alter-table`](#statement.merge-alter-table) | yes | yes | Several `ALTER TABLE` on one table. In PostgreSQL, only on a table created in the same file |
| `statement.mysql.disallow-implicit-commit-ddl-mix` | yes |  | A statement that commits implicitly, in a file with other statements |
| `statement.non-transactional` |  | yes | A statement that cannot run in a transaction, such as `CREATE INDEX CONCURRENTLY` |
| `statement.object-owner-check` |  | no check | Nothing yet |
| `statement.prior-backup-check` |  | no check | Nothing yet |
| `statement.query.minimum-plan-level` | manual |  | Every `SELECT`, with a message to check the plan level in `EXPLAIN` |
| `statement.require-algorithm-option` | yes |  | `ALTER TABLE` without `ALGORITHM` |
| `statement.require-lock-option` | yes |  | `ALTER TABLE` without `LOCK` |
| `statement.select-full-table-scan` | connection |  | `SELECT` that `EXPLAIN` shows as a full table scan |
| [`statement.select.no-select-all`](#statement.select.no-select-all) | yes | yes | `SELECT *` |
| `statement.where.disallow-functions-and-calculations` | yes |  | `SELECT` with a function such as `RAND()` in `WHERE`. It does not see calculations, or functions that are keywords, such as `YEAR()` |
| `statement.where.maximum-logical-operator-count` | yes |  | More values in `IN`, or more `OR` conditions, than the limit |
| `statement.where.no-equal-null` | yes |  | `= NULL` in `WHERE` |
| [`statement.where.no-leading-wildcard-like`](#statement.where.no-leading-wildcard-like) | yes | yes | `LIKE '%...'` |
| [`statement.where.require.select`](#statement.where.require) | yes | yes | `SELECT` without `WHERE` |
| [`statement.where.require.update-delete`](#statement.where.require) | yes | yes | `UPDATE` or `DELETE` without `WHERE` |
| [`system.charset.allowlist`](#system.charset.allowlist) | yes | yes | A character set outside the list |
| [`system.collation.allowlist`](#system.collation.allowlist) | yes | yes | A collation outside the list |
| [`system.comment.length`](#system.comment.length) |  | yes | A comment longer than the limit |
| `system.event.disallow-create` | yes |  | `CREATE EVENT` |
| `system.function.disallow-create` | yes |  | `CREATE FUNCTION` |
| `system.function.disallowed-list` | yes |  | A call to a function in the list |
| `system.procedure.disallow-create` | yes |  | `CREATE PROCEDURE` |
| `system.view.disallow-create` | yes |  | `CREATE VIEW` |
| [`table.comment`](#table.comment) | yes | yes | A table without a comment, or with a long one |
| `table.disallow-ddl` | yes |  | A schema change on a table in the list |
| `table.disallow-dml` | yes |  | A data change on a table in the list |
| [`table.disallow-partition`](#table.disallow-partition) | yes | yes | A partitioned table |
| `table.disallow-set-charset` | yes |  | A character set on a table |
| `table.disallow-trigger` | yes |  | `CREATE TRIGGER` |
| [`table.drop-naming-convention`](#table.drop-naming-convention) | yes | yes | `DROP TABLE` of a table whose name does not match the pattern |
| [`table.limit-size`](#table.limit-size) | schema |  | `ALTER`, `DROP` or `TRUNCATE` of a table with more rows than the limit |
| `table.no-duplicate-index` | yes |  | Two indexes with the same columns |
| [`table.no-foreign-key`](#table.no-foreign-key) | yes | yes | A foreign key |
| `table.require-charset` | yes |  | A table without a character set |
| `table.require-collation` | yes |  | A table without a collation |
| [`table.require-pk`](#table.require-pk) | schema | schema | A table without a primary key |
| `table.text-fields-total-length` | yes |  | Text columns that together are longer than the limit |

To count them again, from the root of the repository:

```sh
grep -cE '^[[:space:]]registerMySQLRule' pkg/rules/mysql/init.go
grep -rh --include='*.go' 'advisor.Register(' pkg/rules/postgres | wc -l
```

## Supported rules

* Engine
  * [Require InnoDB](./review-rules.md#engine.mysql.use-innodb)
* Naming
  * [Fully qualified object name](./review-rules.md#naming.fully-qualified)
  * [Table naming convention](./review-rules.md#naming.table)
  * [Column naming convention](./review-rules.md#naming.column)
  * [Auto-increment column naming convention](./review-rules.md#naming.column.auto-increment)
  * [Index naming convention](./review-rules.md#naming.index.idx)
  * [Primary key naming convention](./review-rules.md#naming.index.pk)
  * [Unique key naming convention](./review-rules.md#naming.index.uk)
  * [Foreign key naming convention](./review-rules.md#naming.index.fk)
* Statement
  * [Disallow SELECT \*](./review-rules.md#statement.select.no-select-all)
  * [Require WHERE](./review-rules.md#statement.where.require)
  * [Disallow leading % in LIKE](./review-rules.md#statement.where.no-leading-wildcard-like)
  * [Disallow COMMIT](./review-rules.md#statement.disallow-commit)
  * [Disallow LIMIT](./review-rules.md#statement.disallow-limit)
  * [Disallow ORDER BY](./review-rules.md#statement.disallow-order-by)
  * [Merge ALTER TABLE](./review-rules.md#statement.merge-alter-table)
  * [INSERT statements must specify columns](./review-rules.md#statement.insert.must-specify-column)
  * [Disallow ORDER BY RAND in INSERT statements](./review-rules.md#statement.insert.disallow-order-by-rand)
  * [Limit the inserted rows](./review-rules.md#statement.insert.row-limit)
  * [Limit affected rows](./review-rules.md#statement.affected-row-limit)
  * [Dry run DML statements](./review-rules.md#statement.dml-dry-run)
  * [Disallow add column with default](./review-rules.md#statement.disallow-add-column-with-default)
  * [Add CHECK constraints with NOT VALID option](./review-rules.md#statement.add-check-not-valid)
  * [Disallow add NOT NULL constraints to an existing column](./review-rules.md#statement.disallow-add-not-null)
  * [Disallow ON DELETE CASCADE](./review-rules.md#statement.disallow-on-del-cascade)
  * [Disallow CASCADE when removing tables](./review-rules.md#statement.disallow-rm-tbl-cascade)
  * [Require explicit schema specification](./review-rules.md#statement.create-specify-schema)
* Table
  * [Limit DDL operations on tables with large data volumes](./review-rules.md#table.limit-size)
  * [Require primary key](./review-rules.md#table.require-pk)
  * [Disallow foreign key](./review-rules.md#table.no-foreign-key)
  * [Drop naming convention](./review-rules.md#table.drop-naming-convention)
  * [Disallow partition table](./review-rules.md#table.disallow-partition)
  * [Table comment convention](./review-rules.md#table.comment)
* Schema
  * [Backward incompatible schema change](./review-rules.md#schema.backward-compatibility)
* Column
  * [Enforce the required columns in each table](./review-rules.md#column.required)
  * [Column type disallow list](./review-rules.md#column.type-disallow-list)
  * [Columns no NULL value](./review-rules.md#column.no-null)
  * [Disallow changing column type](./review-rules.md#column.disallow-change-type)
  * [Set DEFAULT value for NOT NULL columns](./review-rules.md#column.set-default-for-not-null)
  * [Disallow ALTER TABLE CHANGE COLUMN statements](./review-rules.md#column.disallow-change)
  * [Disallow changing column order](./review-rules.md#column.disallow-changing-order)
  * [Use integer for auto-increment columns](./review-rules.md#column.auto-increment-must-integer)
  * [Disallow set charset for columns](./review-rules.md#column.disallow-set-charset)
  * [Set unsigned attribute on auto-increment columns](./review-rules.md#column.auto-increment-must-unsigned)
  * [Column comment convention](./review-rules.md#column.comment)
  * [Maximum CHAR length](./review-rules.md#column.maximum-character-length)
  * [Auto-increment initial value](./review-rules.md#column.auto-increment-initial-value)
  * [Limit the count of current time columns](./review-rules.md#column.current-time-count-limit)
  * [Require column default value](./review-rules.md#column.require-default)
  * [Prohibit dropping columns in indexes](./review-rules.md#column.disallow-drop-in-index)
* Index
  * [Disallow duplicate column in index keys](./review-rules.md#index.no-duplicate-column)
  * [Limit the count of index keys](./review-rules.md#index.key-number-limit)
  * [Limit key type for primary keys](./review-rules.md#index.pk-type-limit)
  * [Disallow BLOB and TEXT for index keys](./review-rules.md#index.type-no-blob)
  * [Index count limit](./review-rules.md#index.total-number-limit)
  * [Primary key type allowlist](./review-rules.md#index.primary-key-type-allowlist)
  * [Create index concurrently](./review-rules.md#index.create-concurrently)
* Database
  * [Drop database restriction](./review-rules.md#database.drop-empty-database)
* System
  * [Charset allow list](./review-rules.md#system.charset.allowlist)
  * [Collation allow list](./review-rules.md#system.collation.allowlist)
  * [Comment length limit](./review-rules.md#system.comment.length)

## Engine

<div id="engine.mysql.use-innodb" />

### Require InnoDB

InnoDB is the default storage engine of MySQL 5.5+. It provides powerful transaction features. Normally, using InnoDB as the storage engine is the only option. SQL Reviewer provides this rule to catch all scenarios where other engines are attempted.

#### How the rule works

SQL Reviewer defaults MySQL to use InnoDB storage engine.

So if the following situation occurs, SQL Reviewer considers this rule to be violated:

* Explicitly specify other storage engines when creating tables. e.g. `CREATE TABLE t(id int) ENGINE = CSV`
* Explicitly specify other storage engines when `ALTER TABLE`. e.g. `ALTER TABLE t ENGINE = CSV`
* Try to set `default_storage_engine` other than InnoDB. e.g. `SET default_storage_engine = CSV`

#### Support database engine

* MySQL

## Naming

<div id="naming.fully-qualified" />

### Fully qualified object name

Using fully qualified object names in SQL ensures clarity and precision. It helps the database system to quickly locate and distinguish between objects, even if they have the same name but exist in different schemas or databases. This practice can improve performance by reducing ambiguity and aiding in the efficient execution of queries.

#### How the rule works

SQL Reviewer checks whether the object name appearing in the SQL statement is fully qualified. The exception is that bytebase does not check pseudo table names in common table expressions (CTE), such as `foo` in `WITH foo AS (SELECT * FROM public.pokes) SELECT * FROM foo`.

##### Some typical format

| Object Name                             | Fully qualified |
| --------------------------------------- | --------------- |
| table\_name                             | no              |
| schema\_name.table\_name                | yes             |
| database\_name.schema\_name.table\_name | yes             |

#### Support database engine

* PostgreSQL

<div id="naming.table" />

### Table naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the table naming convention.

#### About convention format

`Table Naming Convention` uses [regular expression](https://en.wikipedia.org/wiki/Regular_expression) as the format for naming pattern, and also limits the naming max length. In MySQL the maximum length is always 64 characters. In PostgreSQL it is the `maxLength` of the payload.

##### Some typical format

| Name               | Regular Expression       |
| ------------------ | ------------------------ |
| snake\_lower\_case | `^[a-z]+(_[a-z]+)*$`     |
| CamelCase          | `^([A-Z][a-z]*)+$`       |
| lowerCamelCase     | `^[a-z]+([A-Z][a-z]*)*$` |
| kebab-case         | `^[a-z]+(-[a-z]+)*$`     |

#### How the rule works

SQL Reviewer checks that all table names in DDL conform to the naming conventions.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE RENAME TO` statements
* `RENAME TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="naming.column" />

### Column naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the column naming convention.

#### About convention format

`Column Naming Convention` uses [regular expression](https://en.wikipedia.org/wiki/Regular_expression) format for naming pattern, and also limits the naming max length. In MySQL the maximum length is always 64 characters. In PostgreSQL it is the `maxLength` of the payload.

##### Some typical format

| Name               | Regular Expression       |
| ------------------ | ------------------------ |
| snake\_lower\_case | `^[a-z]+(_[a-z]+)*$`     |
| CamelCase          | `^([A-Z][a-z]*)+$`       |
| lowerCamelCase     | `^[a-z]+([A-Z][a-z]*)*$` |
| kebab-case         | `^[a-z]+(-[a-z]+)*$`     |

#### How the rule works

SQL Reviewer checks that all column names in DDL conform to the naming conventions.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE RENAME COLUMN` statements
* `ALTER TABLE ADD COLUMNS` statements
* `ALTER TABLE CHANGE COLUMN` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="naming.column.auto-increment" />

### Auto-increment column naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the auto-increment column naming convention.

#### About convention format

`Auto-increment Column Naming Convention` uses [regular expression](https://en.wikipedia.org/wiki/Regular_expression) format for naming pattern, and also limits the naming maximum length, which is always 64 characters.

##### Some typical format

| Name | Regular Expression |
| ---- | ------------------ |
| id   | `^id$`             |

#### How the rule works

SQL Reviewer checks all auto-increment column names in DDL conforming to the naming conventions.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL

<div id="naming.index.idx" />

### Index naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the index naming convention.

#### About convention format

`Index Naming Convention` uses `template` format. Specifically, the `template` is an extended [regular expression](https://en.wikipedia.org/wiki/Regular_expression). The rest follows the regular expression rules except the part with curly braces.

For example, `^idx_{{table}}_{{column_list}}$` is a `template` where `{{table}}` is the table name and `{{column_list}}` is the list of the column name. So for index on `user(id, name)`, the legal name is `idx_user_id_name`.

It also limits the naming max length. In MySQL the maximum length is always 64 characters. In PostgreSQL it is the `maxLength` of the payload.

#### How the rule works

SQL Reviewer checks that all index names in DDL conform to the naming conventions.

<Note>
  `Index Naming Convention` rule is only valid for index, which means it does **NOT** work for unique key, foreign key and primary key.
  Also see primary key naming, unique key naming convention and foreign key naming convention.
</Note>

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE RENAME INDEX` statements
* `ALTER TABLE ADD CONSTRAINT` statements
* `CREATE INDEX` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="naming.index.pk" />

### Primary key naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the primary key naming convention.
This rule does **NOT** support MySQL and TiDB. Because the name of a PRIMARY KEY is always PRIMARY in MySQL and TiDB.

#### About convention format

`Primary Key Naming Convention` uses `template` format. Specifically, the `template` is an extended [regular expression](https://en.wikipedia.org/wiki/Regular_expression). The rest follows the regular expression rules except the part with curly braces.

For example, `^pk_{{table}}_{{column_list}}$` is a `template` where `{{table}}` is the table name and `{{column_list}}` is the list of the column name. So for primary key on `user(id, name)`, the legal name is `pk_user_id_name`.

#### How the rule works

SQL Reviewer checks that all index names in DDL conform to the naming conventions.

<Note>
  `Primary Key Naming Convention` rule is only valid for primary key, which means it does **NOT** work for unique key, foreign key and normal index.
  Also see index naming convention, unique key naming convention and foreign key naming convention.
</Note>

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER INDEX RENAME TO` statements
* `ALTER TABLE ADD CONSTRAINT` statements

#### Support database engine

* PostgreSQL

<div id="naming.index.uk" />

### Unique key naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the unique key naming convention.

#### About convention format

`Unique Key Naming Convention` uses `template` format. Specifically, the `template` is an extended [regular expression](https://en.wikipedia.org/wiki/Regular_expression). The rest follows the regular expression rules except the part with curly braces.

For example, `^uk_{{table}}_{{column_list}}$` is a `template` where `{{table}}` is the table name and `{{column_list}}` is the list of the column name. So for unique key on `user(id, name)`, the legal name is `uk_user_id_name`.

It also limits the naming max length. In MySQL the maximum length is always 64 characters. In PostgreSQL it is the `maxLength` of the payload.

#### How the rule works

SQL Reviewer checks that all unique key names in DDL conform to the naming conventions.

<Note>
  `Unique Key Naming Convention` rule is only valid for unique key, which means it does **NOT** work for index, foreign key and primary key.
  Also see index naming convention, primary key naming convention and foreign key naming convention.
</Note>

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE RENAME INDEX` statements
* `ALTER TABLE ADD CONSTRAINT` statements
* `CREATE INDEX` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="naming.index.fk" />

### Foreign key naming convention

The unified naming convention is desired by developers. And the same applies to the database space. SQL Reviewer provides this rule to unify the foreign key naming convention.

#### About convention format

`Foreign Key Naming Convention` uses `template` format. Specifically, the `template` is an extended [regular expression](https://en.wikipedia.org/wiki/Regular_expression). The rest follows the regular expression rules except the part with curly braces.

For example, `^fk_{{referencing_table}}_{{referencing_column}}_{{referenced_table}}_{{referenced_column}}$` is a `template` where `{{referencing_table}}` is the name of the referencing table, `{{referencing_column}}` is the list of the referencing column name, `{{referenced_table}}` is the name of the referenced table and `{{referenced_column}}` is the list of the referenced column name. So for a foreign key from `orders(user_id)` to `users(id)`, the legal name is `fk_orders_user_id_users_id`.

It also limits the naming max length. In MySQL the maximum length is always 64 characters. In PostgreSQL it is the `maxLength` of the payload.

#### How the rule works

SQL Reviewer checks that all foreign key names in DDL conform to the naming conventions.

<Note>
  `Foreign Key Naming Convention` rule is only valid for foreign key, which means it does **NOT** work for index, unique key and primary key.
  Also see index naming convention, primary key naming convention and unique key naming convention.
</Note>

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE ADD CONSTRAINT` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="naming.table.no-keyword" />

### Disallow keywords as table names

Using keywords as table names in Oracle, or any other database management system, is generally not recommended for several reasons:

1. Reserved Keywords: Database systems have a set of reserved keywords that are used for defining the structure and operations of the database. These keywords have specific meanings and functionalities within the system. If you use a reserved keyword as a table name, it can lead to conflicts and ambiguity when executing queries or performing operations on the table.

2. Query Conflicts: When you use a reserved keyword as a table name, it can cause conflicts and confusion when constructing SQL queries. The database may interpret the keyword as a command or function instead of a table name, resulting in unexpected behavior or errors. It becomes necessary to use special techniques or syntax to differentiate the table name from the keyword, which can make the queries more complex and error-prone.

3. Code Readability: Using keywords as table names can make the code less readable and maintainable. Table names are meant to represent the entities or concepts they represent in the system. Choosing descriptive and meaningful names for tables improves code clarity and understanding. When keywords are used, it can be challenging for developers, administrators, or future maintainers to grasp the purpose and usage of the tables quickly.

4. Portability: If you decide to migrate your database from one DBMS to another in the future, using keywords as table names can cause compatibility issues. Different database systems have different sets of reserved keywords, and these keywords may vary in meaning and functionality. Migrating a database containing table names that are keywords in the target DBMS may require modifying the table names or using workarounds, which can be time-consuming and error-prone.

#### Support database engine

None. There is no `naming.table.no-keyword` rule in the code: use `naming.identifier.no-keyword`.

<div id="naming.identifier.no-keyword" />

### Disallow keywords as identifiers

The same reason as `Disallow keywords as table names` above.

#### Support database engine

* MySQL

## Statement

<div id="statement.select.no-select-all" />

### Disallow SELECT \*

`SELECT *` introduces additional performance cost or ambiguous semantics.

For scenarios where all columns are not required, you should SELECT the columns you need to avoid getting unneeded data.

For scenarios where all columns are required, you should list all column names to avoid semantic ambiguity. Otherwise, the data consumer cannot know the column information. And `SELECT *` may bring additional modifications and errors when modifying the table schema.

#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL has `SELECT *`.

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.where.require" />

### Require WHERE

There are countless stories about people forgetting the WHERE clause in an UPDATE or DELETE and losing data. In queries, not using WHERE can also cause performance issues.

If you are sure you need to act on all data, use `WHERE 1=1` to remind yourself of the consequences of that action.

#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL has no WHERE clause.

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.where.no-leading-wildcard-like" />

### Disallow leading % in LIKE

Database cannot use an index to match entries when there is a leading wildcard. It can cause serious performance problems because it may scan the entire table.

#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL has leading wildcard LIKE.

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.disallow-commit" />

### Disallow COMMIT

Disallow using COMMIT statement.

#### How the rule works

SQL Reviewer alerts users if there exists COMMIT statement.

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.disallow-limit" />

### Disallow LIMIT

Disallow LIMIT clause for INSERT, UPDATE and DELETE statements.

#### How the rule works

Specifically, SQL Reviewer checks:

* `INSERT` statements
* `UPDATE` statements
* `DELETE` statements

#### Support database engine

* MySQL

<div id="statement.disallow-order-by" />

### Disallow ORDER BY

Disallow ORDER BY clause for UPDATE and DELETE statements.

#### How the rule works

Specifically, SQL Reviewer checks:

* `UPDATE` statements
* `DELETE` statements

#### Support database engine

* MySQL

<div id="statement.merge-alter-table" />

### Merge ALTER TABLE

For readability, it's better not to use multiple `ALTER TABLE` statements for the same table.

#### How the rule works

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.insert.must-specify-column" />

### INSERT statements must specify columns

For readability, it's better to explicitly specify columns for INSERT statements, such as `INSERT INTO table_t(id, name) VALUES(...)`.

#### How the rule works

Specifically, SQL Reviewer checks:

* `INSERT` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.insert.disallow-order-by-rand" />

### Disallow ORDER BY RAND in INSERT statements

The `ORDER BY RAND()` clause is not necessary for INSERT statements.

#### How the rule works

Specifically, SQL Reviewer checks:

* `INSERT` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.insert.row-limit" />

### Limit the inserted rows

Alert users if the inserted rows exceed the limit.


#### How the rule works

* For `INSERT INTO ... VALUES(...)` statements, SQL Reviewer checks the count of value list.
* For `INSERT INTO ... SELECT ...` statements in MySQL, SQL Reviewer runs `EXPLAIN` statements for them and check the rows in `EXPLAIN` statement results. This needs a [database connection](library.md#database-connection).

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.affected-row-limit" />

### Limit affected row limit

Alert users if the affected rows in `UPDATE` or `DELETE` exceed the limit.


#### How the rule works

For `UPDATE` and `DELETE` statements, SQL Reviewer runs `EXPLAIN` statements for them and check the rows in `EXPLAIN` statement results. This needs a [database connection](library.md#database-connection): the command does not run this rule.

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.dml-dry-run" />

### Dry run DML statements

Dry run DML statements for validation.


#### How the rule works

Dry run DML statements by `EXPLAIN` statements. This needs a [database connection](library.md#database-connection): the command does not run this rule. Specifically, SQL Reviewer checks:

* `INSERT` statements
* `UPDATE` statements
* `DELETE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="statement.disallow-add-column-with-default" />

### Disallow add column with default

The PostgreSQL will lock the table and rewrite the whole table when you adding column with default value. You can separate the adding column, setting default value and backfilling all existing rows.

#### How the rule works

SQL Reviewer checks all `ALTER TABLE ADD COLUMN` statements.

#### Support database engine

* PostgreSQL

<div id="statement.add-check-not-valid" />

### Add CHECK constraints with NOT VALID option

Adding CHECK constraints without NOT VALID can cause downtime because it blocks reads and writes. You can manually verify all rows and validate the constraint after creating.


#### How the rule works

SQL Reviewer checks all `ALTER TABLE ADD CONSTRAINT` statements.

#### Support database engine

* PostgreSQL

<div id="statement.disallow-add-not-null" />

### Disallow add NOT NULL constraints to an existing column

It can cause downtime because it blocks reads and writes. You can add CHECK(column IS NOT NULL) constraints with NOT VALID option to avoid this.


#### How the rule works

SQL Reviewer checks all `ALTER TABLE ... ALTER COLUMN ... SET NOT NULL` statements.

#### Support database engine

* PostgreSQL

<div id="statement.disallow-on-del-cascade" />

### Disallow ON DELETE CASCADE

Disallow using the CASCADE option in ON DELETE clauses of foreign key constraints. CASCADE can lead to unintended data deletion when a referenced row is removed, potentially causing data loss if not carefully managed.

#### How the rule works

SQL Reviewer checks for ON DELETE CASCADE in foreign key definitions.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements with foreign key constraints
* `ALTER TABLE ADD CONSTRAINT` statements with foreign keys

#### Support database engine

* PostgreSQL

<div id="statement.disallow-rm-tbl-cascade" />

### Disallow CASCADE when removing tables

Disallow using the CASCADE option when dropping or truncating tables. CASCADE automatically drops dependent objects (views, foreign keys, etc.), which can lead to unintended consequences if not carefully reviewed.

#### How the rule works

SQL Reviewer checks for CASCADE option in table removal statements.

Specifically, SQL Reviewer checks:

* `DROP TABLE` statements
* `TRUNCATE TABLE` statements

#### Support database engine

* PostgreSQL

<div id="statement.create-specify-schema" />

### Require explicit schema specification

Require explicit schema specification when creating tables. This ensures clarity about which schema objects are being created in and prevents accidental creation in the default (public) schema.

#### How the rule works

SQL Reviewer checks if table names include an explicit schema specification (e.g., `schema_name.table_name`).

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements

#### Support database engine

* PostgreSQL

## Table

<div id="table.limit-size" />

### Limit DDL operations on tables with large data volumes

DDL operations on large tables can cause long locks because they need exclusive access to update the table’s structure and metadata, which takes more time for bigger tables.

#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL tries to apply DDL operations on a table with sizes exceeding the set value.

#### Support database engine

* MySQL

<div id="table.require-pk" />

### Require primary key

In almost all cases, each table needs a primary key.

e.g. in MySQL, [the InnoDB storage engine always creates a primary key](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html) if you didn't specify it explicitly or didn't create a unique key, thus making an extra column you don't have access to.


#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL tries to create a no primary key table or drop the primary key. If the SQL drops all columns in the primary key, SQL Reviewer also considers that this SQL drops the primary key.

#### Support database engine

* MySQL
* PostgreSQL

<div id="table.no-foreign-key" />

### Disallow foreign key

This rule disallows users to create foreign key in the table.

A foreign key is a logical association of rows between two tables, in a parent-child relationship. A row in a "parent" table may be referenced by one or more rows in a "child" table.

`FOREIGN KEY` constraints are impossible to maintain once your data grows and is split over multiple database servers. This typically happens when you introduce functional partitioning/sharding and/or horizontal sharding.


#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL tries to:

* `CREATE TABLE` statement with foreign key
* `ALTER TABLE ADD CONSTRAINT FOREIGN KEY` statement

#### Support database engine

* MySQL
* PostgreSQL

<div id="table.drop-naming-convention" />

### Drop naming convention

Only tables named with specific naming patterns can be deleted. This requires users to do a rename and then drop the table.

The naming convention uses [regular expression](https://en.wikipedia.org/wiki/Regular_expression) format. By default the table name must have `_del` suffix.


#### How the rule works

SQL Reviewer checks that the table names in DDL conform to the naming conventions.

Specifically, SQL Reviewer checks:

* `DROP TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="table.disallow-partition" />

### Disallow partition table


#### How the rule works

SQL Reviewer checks if the SQL statement will create the partition table.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="table.comment" />

### Table comment convention

Configure whether the table requires comments and the maximum comment length. In MySQL both are fixed: the comment is required, with up to 10 characters.


#### How the rule works

SQL Reviewer checks the table comment convention.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

## Schema

<div id="schema.backward-compatibility" />

### Backward incompatible schema change

Introducing backward incompatible schema changes is one of the most common mistakes made by developers. And enforcing backward compatible schema change is the standard practice adopted by many engineering organizations. SQL Reviewer provides the built-in backward compatible check to catch all common incompatible schema change [scenarios](https://www.bytebase.com/docs/reference/error-code/advisor/#compatibility).

#### How the rule works

If the following situation occurs, SQL Reviewer considers this rule to be violated:

* Drop database
* Rename table/view
* Drop table/view
* Rename column
* Drop column
* Add primary key
* Add Unique key
* Add Foreign key
* Add check enforced
* Alter check enforced
* Modify column
* Change column

#### Support database engine

* MySQL
* PostgreSQL

## Column

<div id="column.required" />

### Enforce the required columns in each table

For most projects, you may want to enforce some columns for every table. For example, need `id` as identification and the primary key for each table or need `created_ts` and `updated_ts` to record creation and modification times.

In PostgreSQL you can customize which columns are required. In MySQL the list is fixed: `id`, `created_ts`, `updated_ts`, `creator_id` and `updater_id`.


#### How the rule works

SQL Reviewer defaults all tables to meet the requirements. If the SQL tries to define a table not having all the required columns or attempts to drop the required column, SQL Reviewer considers this rule to be violated.

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.type-disallow-list" />

### Column type disallow list

Set column type disallow list to ban column types.


#### How the rule works

SQL Reviewer checks if the SQL statement creates the column type in the disallow list.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.no-null" />

### Columns no NULL value

NULL is a special value. It can cause confusion or performance issues. SQL Reviewer provides this rule to enforce that all columns cannot have NULL value.


#### How the rule works

SQL Reviewer considers this rule to be violated if the SQL defines a column allowing NULL value.

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.disallow-change-type" />

### Disallow changing column type

Changing column type may fail because the data cannot be converted. SQL Reviewer provides this rule to alert you that the SQL statement would change the column type.


#### How the rule works

SQL Reviewer checks if the SQL statement will change the column type.

Specifically, SQL Reviewer checks:

* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.set-default-for-not-null" />

### Set DEFAULT value for NOT NULL columns

NOT NULL columns have no default value. It requires users to manually set default values for NOT NULL columns.


#### How the rule works

SQL Reviewer checks if setting default values for NOT NULL columns.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL: accepted, but the code has no check yet

<div id="column.disallow-change" />

### Disallow ALTER TABLE CHANGE COLUMN statements

CHANGE COLUMN is a MySQL extension to standard SQL. CHANGE COLUMN can change column definition and names, or both.
Most of the time, you just want to change one of two. So you need to use RENAME COLUMN and MODIFY COLUMN instead of CHANGE COLUMN to avoid unexpected modifications.


#### How the rule works

SQL Reviewer checks if using `ALTER TABLE CHANGE COLUMN` statements.

#### Support database engine

* MySQL

<div id="column.disallow-changing-order" />

### Disallow changing column order

Changing column order may cause performance issues. Users should be cautious about this.


#### How the rule works

SQL Reviewer checks if changing column order.

Specifically, SQL Reviewer checks:

* `ALTER TABLE` statements

#### Support database engine

* MySQL

<div id="column.auto-increment-must-integer" />

### Use integer for auto-increment columns

The auto-increment column must be integer.

#### How the rule works

SQL Reviewer checks the auto-increment column type.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL: accepted, but the code has no check yet

<div id="column.disallow-set-charset" />

### Disallow set charset for columns

It's better to set the charset in the table or database.


#### How the rule works

SQL Reviewer checks if setting charset for columns.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL

<div id="column.auto-increment-must-unsigned" />

### Set unsigned attribute on auto-increment columns

Setting unsigned attribute on auto-increment columns to avoid negative numbers.

#### How the rule works

SQL Reviewer checks the unsigned attribute for auto-increment columns.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL: accepted, but the code has no check yet

<div id="column.comment" />

### Column comment convention

Configure whether the column requires comments and the maximum comment length. In MySQL both are fixed: the comment is required, with up to 10 characters.


#### How the rule works

SQL Reviewer checks the column comment.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.maximum-character-length" />

### Maximum CHAR length

The CHAR type is the fixed-length type. A longer CHAR will require more storage space.


#### How the rule works

SQL Reviewer checks the length for the CHAR type.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.maximum-varchar-length" />

### Maximum VARCHAR length


#### How the rule works

SQL Reviewer checks the length for the VARCHAR type.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL

<div id="column.auto-increment-initial-value" />

### Auto-increment initial value

Set initial value for auto-increment columns.

#### How the rule works

SQL Reviewer checks the initial value for auto-increment columns.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements

#### Support database engine

* MySQL

<div id="column.current-time-count-limit" />

### Limit the count of current time columns

Limit the count of `NOW()`, `CURRENT_TIME()` and `CURRENT_TIMESTAMP()` columns.


#### How the rule works

This rule will count the two types of the columns:

1. the column with default current time , such as `DEFAULT NOW()`
2. the column with ON UPDATE current time, such as `ON UPDATE NOW()`

If the count of type one columns is more than two or the count of type two columns is more than one, this rule will alert users.

The meaning of the number is:

1. A table usually has `created_ts` and `updated_ts` column with `DEFAULT NOW()`.
2. A table usually has `updated_ts` column with `ON UPDATE NOW()`

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL

<div id="column.require-default" />

### Require column default value

Require default value for all columns, except PRIMARY KEY, JSON, BLOB, TEXT, GEOMETRY, AUTO\_INCREMENT, GENERATED columns.


#### How the rule works

SQL Reviewer checks the column default value.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="column.disallow-drop-in-index" />

### Prohibit dropping columns in indexes

Dropping columns in indexes may cause performance issues. Users should be cautious about this.


#### How the rule works

SQL Reviewer checks if dropping columns in indexes.

Specifically, SQL Reviewer checks:

* `ALTER TABLE DROP COLUMN` statements

#### Support database engine

* MySQL

<div id="column.default-disallow-volatile" />

### Disallow setting volatile default value on columns

Volatile functions, such as `clock_timestamp()`, update each row with the value at the time of `ALTER TABLE ADD COLUMN` execution. This can lead to lengthy updates and potential performance issues.

#### How the rule works

SQL Reviewer checks if the default value of columns is volatile in `ALTER TABLE ADD COLUMN` statements.

#### Support database engine

* PostgreSQL

## Index

<div id="index.no-duplicate-column" />

### Disallow duplicate column in index keys


#### How the rule works

SQL Reviewer checks if there exists duplicate column in index keys.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements
* `CREATE INDEX` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="index.key-number-limit" />

### Limit the count of index keys

Limit the count of index keys in one index. In MySQL the limit is always 5.


#### How the rule works

SQL Reviewer checks the count of index keys in each index.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements
* `CREATE INDEX` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="index.pk-type-limit" />

### Limit key type for primary keys

Alert users if key type is not INT or BIGINT in primary keys.


#### How the rule works

SQL Reviewer checks the key type for primary keys.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL

<div id="index.type-no-blob" />

### Disallow BLOB and TEXT for index keys

Disallow using BLOB and TEXT type as index keys.


#### How the rule works

SQL Reviewer checks the key type for index keys.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements
* `CREATE INDEX` statements

#### Support database engine

* MySQL

<div id="index.total-number-limit" />

### Index count limit

Limit the index count in one table.


#### How the rule works

SQL Reviewer checks the index count for each table.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements
* `CREATE INDEX` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="index.primary-key-type-allowlist" />

### Primary key type allowlist

Limit the data type for primary key.

#### How the rule works

SQL Reviewer checks the data type for each primary key.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE ADD CONSTRAINT` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="index.create-concurrently" />

### Create index concurrently

Creating indexes blocks writes (but not reads) on the table until it's done. Use CONCURRENTLY when creates indexes can allow writes to continue.


#### How the rule works

Specifically, SQL Reviewer checks:

* `CREATE INDEX` statements

#### Support database engine

* PostgreSQL

## Database

<div id="database.drop-empty-database" />

### Drop database restriction

Can only drop the database if there's no table in it. Without a [schema file](configuration.md#schema-file), the rule reports every `DROP DATABASE`.
It requires users to drop all containing tables first before dropping the database.


#### How the rule works

SQL Reviewer checks if there exists any table in the specific database.

Specifically, SQL Reviewer checks:

* `DROP DATABASE` statements

#### Support database engine

* MySQL

## System

<div id="system.charset.allowlist" />

### Charset allow list


#### How the rule works

SQL Reviewer checks if the SQL statement uses the charset outside of the allow list.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="system.collation.allowlist" />

### Collation allow list


#### How the rule works

SQL Reviewer checks if the SQL statement uses the collation outside of the allow list.

Specifically, SQL Reviewer checks:

* `CREATE TABLE` statements
* `ALTER TABLE` statements

#### Support database engine

* MySQL
* PostgreSQL

<div id="system.comment.length" />

### Comment length limit


#### How the rule works

SQL Reviewer checks all `COMMENT ON` statements.

#### Support database engine

* PostgreSQL
