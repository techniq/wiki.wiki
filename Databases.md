## Table of Contents
- [Quick command reference](#quick-command-reference)
- [Helpful links](#helpful-links)
- [Permissions](#permissions)
- [Create view](#create-view)
- Columns
  - [Add column](#add-column)
  - [Renaming a column](#renaming-a-column-changing-its-data-type-and-optionally-changing-the-column-order)
  - [Change data type](#changing-a-columns-data-type-and-optionally-changing-the-column-order)
  - [Adding/removing defaults](#addingremoving-defaults-on-a-column)
  - [Change to not allow null](#change-a-column-to-not-allow-null)
- Indexes
  - [Create](#create-an-index)
  - [Show](#show-indexes)
  - [Remove](#remove-index)
  - [Full-text search index](#full-text-search-index)
    - [MySQL](#mysql)
    - [Postgres](#postgres)
    - [SQL Server](#sql-server)
    - [sqlite](#sqlite)
- Constraints
  - [Add foreign key constraint](#add-foreign-key-constraint)
  - [Drop foreign key constraint](#drop-foreign-key-constraint)
  - [Add unique constraint](#add-unique-constraint)
- [Postgres](#postgres-1)
  - [Timezone](#timezone)
  - [Dates](#dates)
  - [UUID](#uuid)
  - [Limit execution time of statements](#limit-execution-time-of-statements)
  - [Database size](#database-size)
  - [Reference](#reference)
- [MySQL](#mysql-1)
  - [Create user](#create-user)
  - [Drop all data](#drop-all-data)
  - [Export database](#export-database)
  - [Export all databases](#export-all-databases)
  - [Import database](#import-database)
  - [Import one database from all export](#import-one-database-from-all-export)
  - [Timezone](#timezone-1)
  - [Processes](#processes)
  - [Show "create table" for existing table](#show-create-table-for-existing-table)
  - [Reference](#reference-1)
- [SQL Server](#sql-server-1)
- [Oracle](#oracle)

## Quick command reference

|                     | Postgres         | MySQL
| ------------------- | ---------------- | -----------------
| CLI                 | `psql -U <username> -p <password> -d <dbname>` | `mysql -u <username> -p <password> <dbname>`
| CLI backup          | `pg_dump`        | `mysqldump`
| List databases      | `\l`             | `show databases;`
| Connect to database | `\c DBNAME`      | `use DBNAME`
| List tables         | `\dt`            | `show tables;`
| List views          | `\dv`            | `show tables;`
| Describe table      | `\d table_name`  | `describe table_name`
| List users          | `\du`            | `select user from mysql.user`;
| Display vertical    | `\x auto` [[1](http://stackoverflow.com/questions/9604723/alternate-output-format-for-psql)]| `select * from table_name\G`

See also: https://github.com/knq/usql

## Helpful links
- [A Visual Explanation of SQL Joins](http://blog.codinghorror.com/a-visual-explanation-of-sql-joins/)
- http://sqlfiddle.com/
- [Database comparison spreadsheet](https://docs.google.com/spreadsheets/d/1ydzdzD_RrJmEfr1FOIX5Vt7-JV6VqOmvEiZI0cpxfZE/edit#gid=0)

## Insert rows
```sql
INSERT INTO <TABLE_NAME> ( column1, column2, ...) VALUES (value1, value2, ...)
```

## Copy / Backup table
```sql
SELECT * INTO newTable FROM origTable;
```

## Update rows
```sql
UPDATE <TABLE_NAME> SET column1=value, column2=value WHERE id = 1234
```
### With joined table
- http://stackoverflow.com/questions/1293330/how-can-i-do-an-update-statement-with-join-in-sql

### Permissions

#### Create user
MySQL
```sql
CREATE USER 'user_name' IDENTIFIED BY 'password123';
```
Postgres
```sql
CREATE USER 'user_name' WITH PASSWORD 'password123';
```

#### List all users
MySQL
```sql
SELECT user,host FROM mysql.user;
```
Postgres
```sql
SELECT usename FROM pg_user;
```
or use `\du` within `psql`

#### Grant permissions to a user
MySQL
```sql
GRANT permission ON database.table TO 'user'@'localhost';
```
*permission*: `all`, `create`, `insert`, `select`, `update`, `delete`, `drop`, `execute`, `grant option`, `show databases`

http://www.liquidweb.com/kb/grant-permissions-to-a-mysql-user-on-linux-via-command-line/

#### Revoke permissions from a user
```sql
REVOKE permission ON database.table FROM user_name;
```

#### List all grants for a user
Postgres
```sql
select * from pg_roles;
```
or use `\du` within `psql`
```sql
select usename, nspname || '.' || relname as relation,
       case relkind when 'r' then 'TABLE' when 'v' then 'VIEW' end as relation_type,
       priv
from pg_class join pg_namespace on pg_namespace.oid = pg_class.relnamespace,
     pg_user,
     (values('SELECT', 1),('INSERT', 2),('UPDATE', 3),('DELETE', 4)) privs(priv, privorder)
where relkind in ('r', 'v')
      and has_table_privilege(pg_user.usesysid, pg_class.oid, priv)
      and not (nspname ~ '^pg_' or nspname = 'information_schema')
order by 2, 1, 3, privorder;
```
- http://www.postgresql.org/docs/8.1/static/user-manag.html
- https://www.digitalocean.com/community/tutorials/how-to-use-roles-and-manage-grant-permissions-in-postgresql-on-a-vps--2

Oracle
- http://stackoverflow.com/questions/1298473/how-can-i-list-all-grants-a-user-received

#### Check privilege for a user
Postgres
```sql
SELECT has_table_privilege('table_name', 'select'); /* current user */
SELECT has_table_privilege('user_name', 'table_name', 'select');
```
- http://www.postgresql.org/docs/current/static/functions-info.html#FUNCTIONS-INFO-ACCESS-TABLE

### Create table
```sql
CREATE TABLE table_name
(
  column_name1 data_type(size),
  column_name2 data_type(size),
  column_name3 data_type(size),
  ...
);
```

### Create view
MySQL, Postgres, Oracle
```sql
CREATE OR REPLACE VIEW "view_name" AS <select_statement>
```
Sql Server
```sql
IF OBJECT_ID('dbo.view_name', 'V') IS NOT NULL
    DROP VIEW dbo.view_name
GO

CREATE VIEW dbo.view_name AS <select_statement>
```

- http://dev.mysql.com/doc/refman/5.7/en/create-view.html
- https://msdn.microsoft.com/en-us/library/ms187956.aspx
- http://stackoverflow.com/questions/18534919/how-to-make-create-or-replace-view-work-in-sql-server

### Add column
```sql
ALTER TABLE "table_name" ADD [COLUMN] "column_name" column_definition NULL
```

### Adding/removing defaults on a column
```sql
ALTER TABLE "table_name" ALTER COLUMN "column_name" {SET DEFAULT literal | DROP DEFAULT}
```

### Renaming a column, changing it's data type and optionally changing the column order:
```sql
ALTER TABLE "table_name" CHANGE [COLUMN] "column_name" "new_column_name" column_definition
[FIRST|AFTER column_name]
```
SQL Server
```sql
EXEC sp_RENAME 'table_name.old_name', 'new_name', 'COLUMN'
```
- http://stackoverflow.com/questions/16296622/rename-column-sql-server-2008

### Changing a column's data type and optionally changing the column order:
```sql
ALTER TABLE "table_name" MODIFY [COLUMN] "column_name" column_definition [FIRST | AFTER column_name]
```
SQL Server
```sql
ALTER TABLE "table_name" ALTER COLUMN "column_name" column_definition [FIRST | AFTER column_name]
```

### Change a column to not allow null
```sql
ALTER TABLE "table_name" MODIFY [COLUMN] "column_name" column_definition NOT NULL;
```
SQL Server
```sql
ALTER TABLE "table_name" ALTER COLUMN "column_name" column_definition NOT NULL;
```

### Create an index
```sql
CREATE INDEX "index_name" ON "my_table" ("column_name"); # Requires an index name
-- or
ALTER TABLE "my_table" ADD INDEX ("column_name");        # Index name optional, placed before ("my_column")
```
- http://www.postgresql.org/docs/current/interactive/sql-createindex.html
- http://dev.mysql.com/doc/refman/5.5/en/create-index.html
- http://dev.mysql.com/doc/refman/5.5/en/alter-table.html
- https://dev.mysql.com/doc/innodb/1.1/en/innodb-create-index-examples.html

### Show indexes
```sql
SHOW INDEX FROM "table_name";
```
- https://dev.mysql.com/doc/refman/5.7/en/show-index.html

### Remove index
```sql
DROP INDEX "index_name" ON "table_name"
-- or
ALTER TABLE "table_name" DROP INDEX "index_name"
```
- https://dev.mysql.com/doc/refman/5.7/en/drop-index.html

### Full-text search index

#### MySQL
Add fulltext index
```sql
ALTER TABLE "table_name" ADD FULLTEXT("column_name");
-- or
CREATE FULLTEXT INDEX "index_name" ON "table_name";
-- or
ALTER TABLE "table_name" ADD FULLTEXT("column_name1", "column_name2");
```

Drop fulltext index
```sql
DROP INDEX "index_name" ON "table_name"
-- or
ALTER TABLE "table_name" DROP INDEX "index_name";
```

Search
```sql
... WHERE MATCH("column_name") AGAINST ('some words');
-- or
... WHERE MATCH("column_name1", "column_name2") AGAINST ('some words');
```
- https://blog.marceloaltmann.com/en-using-the-mysql-fulltext-index-search-pt-utilizando-mysql-fulltext/
- http://dev.mysql.com/doc/refman/5.6/en/fulltext-search.html

Tuning
- http://dev.mysql.com/doc/refman/5.7/en/fulltext-fine-tuning.html

#### Postgres
```sql
CREATE INDEX <INDEX NAME> ON <TABLE NAME> USING gin(to_tsvector(<COLUMN NAME>));

... WHERE <COLUMN NAME> @@ to_tsquery(<INPUT>);
```

- http://rachbelaid.com/postgres-full-text-search-is-good-enough/
- https://blog.lateral.io/2015/05/full-text-search-in-milliseconds-with-postgresql/
- http://shisaa.jp/postset/postgresql-full-text-search-part-1.html

#### SQL Server

```sql
... WHERE CONTAINS (Product.ProductName, '4S OR Iphone')
... WHERE CONTAINS (Product.ProductName, '"4S" NEAR "Iphone"')
... WHERE CONTAINS (Product.ProductName, '"4S" ~ "Iphone"')
```

- https://msdn.microsoft.com/en-us/library/ms187317.aspx?f=255&MSPPError=-2147217396
- http://blog.sqlauthority.com/2008/09/05/sql-server-creating-full-text-catalog-and-index/
- http://www.developer.com/db/article.php/3446891
- https://technet.microsoft.com/en-us/library/cc280900.aspx?f=255&MSPPError=-2147217396
- http://stackoverflow.com/questions/2739391/get-word-frequencies-from-sql-server-full-text-search

##### Identify costly queries
```sql
SELECT TOP 20
    qs.sql_handle,
    qs.execution_count,
    qs.total_worker_time AS Total_CPU,
    total_CPU_inSeconds = --Converted from microseconds
    qs.total_worker_time/1000000,
    average_CPU_inSeconds = --Converted from microseconds
    (qs.total_worker_time/1000000) / qs.execution_count,
    qs.total_elapsed_time,
    total_elapsed_time_inSeconds = --Converted from microseconds
    qs.total_elapsed_time/1000000,
    st.text,
    qp.query_plan
FROM
    sys.dm_exec_query_stats AS qs
        CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st
        CROSS apply sys.dm_exec_query_plan (qs.plan_handle) AS qp
ORDER BY qs.total_worker_time DESC
```
- [How to identify the most costly SQL Server queries using DMV’s](https://www.johnsansom.com/how-to-identify-the-most-costly-sql-server-queries-using-dmvs/)
- [SQL High CPU troubleshooting checklist](https://blogs.msdn.microsoft.com/docast/2017/07/30/sql-high-cpu-troubleshooting-checklist/)

##### View locks
```sql
EXECUTE dbo.sp_lock;
```

#### sqlite
```sql
CREATE VIRTUAL TABLE <TABLE> USING fts3(<COLUMN NAME> TEXT);

... WHERE <COLUMN NAME> MATCH <INPUT>;
```

### Add foreign key constraint
```sql
ALTER TABLE "table_name" ADD FOREIGN KEY ("column_name") REFERENCES other)table("column_name")
```
- https://dev.mysql.com/doc/refman/5.6/en/create-table-foreign-keys.html

### Drop foreign key constraint
```sql
ALTER TABLE "table_name" DROP FOREIGN KEY "constraint_name"
```

### Add unique constraint
```sql
ALTER TABLE "table_name" ADD UNIQUE ("column_name")
-- or
ALTER TABLE "table_name" ADD CONSTRAINT "constraint_name" UNIQUE ("column_name")
```

### Fast nearest-location finder
```sql
SELECT z.zip,
        z.primary_city,
        z.latitude, z.longitude,
        p.distance_unit
                 * DEGREES(ACOS(COS(RADIANS(p.latpoint))
                 * COS(RADIANS(z.latitude))
                 * COS(RADIANS(p.longpoint) - RADIANS(z.longitude))
                 + SIN(RADIANS(p.latpoint))
                 * SIN(RADIANS(z.latitude)))) AS distance_in_km
  FROM zip AS z
  JOIN (   /* these are the query parameters */
        SELECT  42.81  AS latpoint,  -70.81 AS longpoint,
                50.0 AS radius,      111.045 AS distance_unit
    ) AS p ON 1=1
  WHERE z.latitude
     BETWEEN p.latpoint  - (p.radius / p.distance_unit)
         AND p.latpoint  + (p.radius / p.distance_unit)
    AND z.longitude
     BETWEEN p.longpoint - (p.radius / (p.distance_unit * COS(RADIANS(p.latpoint))))
         AND p.longpoint + (p.radius / (p.distance_unit * COS(RADIANS(p.latpoint))))
  ORDER BY distance_in_km
  LIMIT 15
```
- http://www.plumislandmedia.net/mysql/haversine-mysql-nearest-loc/

## Postgres
### GUIs
- Mac
  - http://www.psequel.com/

### Timezone
Show timezone for connection
```sql
show timezone;
```

Change timezone for connection
```sql
set timezone='America/New_York';
```
Now, if you run a command such as `select now();`, the time will be in Eastern time.
- https://github.com/jbranchaud/til/blob/master/postgres/configure-the-timezone.md

### Dates
String as date
```sql
select '2015-03-30'::date
```

Day of week as name (ex. Sunday)
```sql
select to_char(now(), 'Day');
```
also 'Month'

As number (ex. 0-6, Sun-Sat)
```sql
select date_part('dow', now());
```
- https://github.com/jbranchaud/til/blob/master/postgres/day-of-week-by-name-for-a-date.md
- https://github.com/jbranchaud/til/blob/master/postgres/day-of-week-for-a-date.md
- http://www.postgresql.org/docs/current/static/functions-datetime.html
- http://www.postgresql.org/docs/current/static/functions-formatting.html

Intervals of time by week (ex. 14 days)
```sql
select '2 weeks'::interval;
```
ex. 49 days
```sql
select make_interval(0,0,7,0,0,0,0);
```
- https://github.com/jbranchaud/til/blob/master/postgres/intervals-of-time-by-week.md

### UUID
Generate UUID
```sql
create extension "uuid-ossp";
select uuid_generate_v4();
```
- http://www.postgresql.org/docs/9.4/static/uuid-ossp.html
- https://github.com/jbranchaud/til/blob/master/postgres/generate-a-uuid.md

### JSON
- [Reference](http://www.postgresql.org/docs/9.5/static/datatype-json.html)
- [Unleash the Power of Storing JSON in Postgres](http://blog.codeship.com/unleash-the-power-of-storing-json-in-postgres/)
- [What can you do with PostgreSQL and JSON](http://clarkdave.net/2013/06/what-can-you-do-with-postgresql-and-json/)
- [Is PostgreSQL Your Next JSON Database?](https://www.compose.io/articles/is-postgresql-your-next-json-database/)

### Limit execution time of statements
```sql
set statement_timeout = '1s';
```
Default time is 0 (see `show statement_timeout;`) which is no limit
- https://github.com/jbranchaud/til/blob/master/postgres/limit-execution-time-of-statements.md

### Database size
Size of database
```sql
select pg_database_size('db_name'); 
```
Size of table
```sql
select pg_relation_size('table_name');
```

Wrap either with `pg_size_pretty(...)` to pretty print the sizes (kB, MB, GB, etc)
- http://www.postgresql.org/docs/current/static/functions-admin.html
- https://github.com/jbranchaud/til/blob/master/postgres/pretty-print-data-sizes.md

Size for each database
```sql
SELECT
    pg_database.datname,
    pg_size_pretty(pg_database_size(pg_database.datname)) AS size
    FROM pg_database;
```

Size for each table
```sql
SELECT
   relname as "Table",
   pg_size_pretty(pg_total_relation_size(relid)) As "Size",
   pg_size_pretty(pg_total_relation_size(relid) - pg_relation_size(relid)) as "External Size"
   FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC;
```
- https://wiki-bsse.ethz.ch/display/ITDOC/Check+size+of+tables+and+objects+in+PostgreSQL+database

### Reference
- http://blog.jasonmeridth.com/posts/postgresql-command-line-cheat-sheet/
- https://gist.github.com/Kartones/dd3ff5ec5ea238d4c546
- http://www.petefreitag.com/cheatsheets/postgresql/
- http://qosys.info/662/postgresql-cheat-sheet
- [Postgres SQL Injection Cheat Sheet](http://pentestmonkey.net/cheat-sheet/sql-injection/postgres-sql-injection-cheat-sheet)
- https://github.com/jbranchaud/til#postgresql

## MySQL
### GUI
- http://sequelpro.com/

### Drop all data
```sql
DELETE FROM mytest.instance;
ALTER TABLE mytest.instance AUTO_INCREMENT = 1;
```
- http://stackoverflow.com/questions/5452760/truncate-foreign-key-constrained-table

### Export database
```
mysqldump database_name > database_exportname.sql
```

### Export all databases
```
mysqldump --all-databases > all_databases_export.sql
```

### Import database
```
mysql database_name < database_exportname.sql
```

### Import one database from all export
```
mysql --one-database database_name < all_databases_export.sql
```

### Timezone
Get global and connection time_zone
```sql
SELECT @@global.time_zone, @@session.time_zone;
```

Set per-connection time zone (ex. UTC)
```sql
SET time_zone = '+00:00';
```

Set global time zone (requires SUPER privilege)
```sql
SET GLOBAL time_zone = '+00:00';
```
- https://dev.mysql.com/doc/refman/5.6/en/time-zone-support.html
- https://dev.mysql.com/doc/refman/5.6/en/server-options.html#option_mysqld_default-time-zone
- http://stackoverflow.com/questions/930900/how-to-set-time-zone-of-mysql

### Processes
```sql
show processlist;
kill <process_id>
```
timeouts - http://dba.stackexchange.com/questions/1558/how-long-is-too-long-for-mysql-connections-to-sleep

### Show "create table" for existing table
```sql
SHOW CREATE TABLE "table_name"
```

### Pivot table
- [Pivot Tables in MySQL](http://codingsight.com/pivot-tables-in-mysql/)
- [how to rotate rows into columns in MySQL](http://onlybluefeet.com/2015/01/18/how-to-rotate-rows-into-columns-in-mysql/)

### Reference
- https://en.wikibooks.org/wiki/MySQL/CheatSheet
- http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html

## SQL Server
- http://www.c-sharpcorner.com/article/50-important-queries-in-sql-server/
### Delete duplicates
```sql
DELETE from someTable
where id in (
  select id from (
    select
      id,
      RANK() over (partition by column1, column2, ... order by column3 desc) score
    from someTable
  ) a where score > 1
)
```
- Set `column1`, `column2` to the columns you want to group by for uniqueness.
- Set `column2` to the column you want to determine the rank/score by (typically a date column)

### Pivot table
- https://www.youtube.com/watch?v=h3BtudZehuo

### Tree / recursive queries
```sql
WITH tree (empid, name, level) AS  (
  SELECT empid, name, 1 as level
  FROM emp
  WHERE name = 'Joan'

  UNION ALL

  SELECT child.empid, child.name, parent.level + 1
  FROM emp as child
  JOIN tree parent on parent.empid = child.mgrid
)

SELECT name FROM tree;
```
See:
- [SQL Server Equivalent of Oracle 'CONNECT BY PRIOR', and 'ORDER SIBLINGS BY'](https://stackoverflow.com/questions/31827817/sql-server-equivalent-of-oracle-connect-by-prior-and-order-siblings-by)
- [Simulation of CONNECT BY PRIOR of ORACLE in SQL SERVER](https://stackoverflow.com/questions/959804/simulation-of-connect-by-prior-of-oracle-in-sql-server)

### List columns 
```sql
select column_name from information_schema.columns
where table_name = 'some_table'
order by column_name asc
```

### JSON
- [JSON Support in SQL Server 2016](https://blogs.msdn.microsoft.com/jocapc/2015/05/16/json-support-in-sql-server-2016/)

### Geometry / Spatial
- [SQL Server Spatial Querying](https://gis.stackexchange.com/questions/158331/sql-server-spatial-querying?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
- [SQL Server 2008 Spatial: find a point in polygon](https://stackoverflow.com/questions/11054149/sql-server-2008-spatial-find-a-point-in-polygon?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
- https://docs.microsoft.com/en-us/sql/t-sql/spatial-geometry/filter-geometry-data-type

## Oracle

### Install [Oracle Instant Client](http://www.oracle.com/technetwork/database/features/instant-client/index-100365.html) (32-bit needed for PL/SQL Developer)
- Set the following [environment variables](http://tatshuya.blogspot.com/2010/05/using-plsql-developer-with-oracle.html):
  - `ORACLE_HOME`=`c:\instantclient_12_1`
  - `TNS_ADMIN`=`c:\instantclient_12_1`
  - `NLS_LANG`=`AMERICAN_AMERICA.TH8TISASCII`
  - `PATH` = `;c:\instantclient_12_1` (append)

### Extract month/day/year from date
```sql
select extract(year from some_column) from some_table
```

## Examples
### Histograms
- [How to build a histogram in T-SQL](https://sqlsunday.com/2014/09/14/histogram-in-t-sql/)
- [High-Performance Statistical Queries in SQL: Part 1 – Calculating Frequencies and Histograms](https://academy.vertabelo.com/blog/high-performance-statistical-queries-sql-part-1-calculating-frequencies-histograms/)
- [Generating a histogram from column values in a database](https://stackoverflow.com/questions/485409/generating-a-histogram-from-column-values-in-a-database)
- [Creating a Histogram in SQL](http://www.wagonhq.com/sql-tutorial/creating-a-histogram-sql)
- [Binning SQL Server Data to Reduce Column Cardinality](https://www.mssqltips.com/sqlservertip/4161/binning-sql-server-data-to-reduce-column-cardinality/)
- [Getting data for histogram plot](https://stackoverflow.com/questions/1764881/getting-data-for-histogram-plot)