See also: [[Databases]]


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

## Permissions

### Create user
```sql
CREATE USER 'user_name' WITH PASSWORD 'password123';
```

### List all users
```sql
SELECT usename FROM pg_user;
```
or use `\du` within `psql`


### List all grants for a user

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

### Check privilege for a user

```sql
SELECT has_table_privilege('table_name', 'select'); /* current user */
SELECT has_table_privilege('user_name', 'table_name', 'select');
```

## JSON

### Expand elements within nested collection
```sql
SELECT
  l ->> 'id' AS item_id,
  count(*)
FROM
  events e,
  jsonb_array_elements(e.data #> '{nested,someList}') AS l
GROUP BY l ->> 'id'
```

### Aggregate elements within nested collection
```sql
SELECT
  org,
  SUM(item_count) FILTER (WHERE item_id = 'catA') AS catA,
  SUM(item_count) FILTER (WHERE item_id = 'catB') AS catB
FROM (
  SELECT
    group,
    t ->> 'id' AS item_id,
    COUNT(*) AS item_count
  FROM
    events AS e,
    jsonb_array_elements(e.data #> '{nested,someList}') AS l
  GROUP BY
    group,
    l ->> 'id'
) _
GROUP BY org
```