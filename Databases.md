## Helpful links
- [A Visual Explanation of SQL Joins](http://blog.codinghorror.com/a-visual-explanation-of-sql-joins/)

## Quick command reference
                    | Postgres    | MySQL
------------------- | ----------- | -----------------
List databases      | `\l`        | `show databases;`
Connect to database | `\c DBNAME` | `use DBNAME`
List tables         | `\dt`       | `show tables;`
Select vertical     |             | `select * from tablename\G`

## Postgres
- http://blog.jasonmeridth.com/posts/postgresql-command-line-cheat-sheet/
- https://gist.github.com/Kartones/dd3ff5ec5ea238d4c546
- http://www.petefreitag.com/cheatsheets/postgresql/
- http://qosys.info/662/postgresql-cheat-sheet
- [Postgres SQL Injection Cheat Sheet](http://pentestmonkey.net/cheat-sheet/sql-injection/postgres-sql-injection-cheat-sheet)

## MySQL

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

- https://en.wikibooks.org/wiki/MySQL/CheatSheet
- http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html