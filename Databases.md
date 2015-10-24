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

### Create user
```sql
CREATE USER 'testuser'@'localhost' IDENTIFIED BY 'test123test!';
```

List all users
```sql
SELECT User,Host FROM mysql.user;
```

Grant permissions to users
```sql
GRANT permission ON database.table TO 'user'@'localhost';
```
Permissions: `CREATE`, `DELETE`, `DROP`, `EXECUTE`, `GRANT OPTION`, `INSERT`, `SELECT`, `SHOW DATABASES`, `UPDATE`

http://www.liquidweb.com/kb/grant-permissions-to-a-mysql-user-on-linux-via-command-line/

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

### Processes
```sql
show processlist;
kill <process_id>
```
timeouts - http://dba.stackexchange.com/questions/1558/how-long-is-too-long-for-mysql-connections-to-sleep

- https://dev.mysql.com/doc/refman/5.6/en/time-zone-support.html
- https://dev.mysql.com/doc/refman/5.6/en/server-options.html#option_mysqld_default-time-zone
- http://stackoverflow.com/questions/930900/how-to-set-time-zone-of-mysql


- https://en.wikibooks.org/wiki/MySQL/CheatSheet
- http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html