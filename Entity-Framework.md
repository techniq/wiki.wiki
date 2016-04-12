
## Specify schema for table
```cs
[Table("TableName", Schema = "MySchema")]
public class Entity
{
}
```
or
```cs
public class MyContext : DbContext
{
    public DbSet<Entity> Entities { get; set; }

    protected override void OnModelCreating(DbModelBuilder modelBuilder)
    {
        modelBuilder.HasDefaultSchema("MySchema");
    }
}
```
- http://stackoverflow.com/questions/29129476/entity-framework-6-code-first-table-schema-from-classes-namespace
- http://stackoverflow.com/questions/9562883/can-i-change-the-default-schema-name-in-entity-framework-4-3-code-first
- http://www.entityframeworktutorial.net/code-first/configure-entity-mappings-using-fluent-api.aspx
- https://msdn.microsoft.com/en-us/data/jj819164.aspx?f=255&MSPPError=-2147217396

## Log generated SQL
```cs
public MyContext()
{
  Database.Log = s => Debug.WriteLine(s);
}
```
or
```cs
IQueryable query = from x in appEntities
             where x.id = 32
             select x;

var sql = ((System.Data.Objects.ObjectQuery)query).ToTraceString();
```
or in EF6
```cs
var sql = ((System.Data.Entity.Core.Objects.ObjectQuery)query)
            .ToTraceString();
```
- http://stackoverflow.com/questions/1412863/how-do-i-view-the-sql-generated-by-the-entity-framework
- http://stackoverflow.com/questions/16880687/how-can-i-log-the-generated-sql-from-dbcontext-savechanges-in-my-program

## Customizing the Migrations History Table (EF6 onwards)
- https://msdn.microsoft.com/en-us/data/dn456841.aspx

## Code-Based Configuration (EF6 onwards)
- https://msdn.microsoft.com/en-us/data/jj680699

## Migrations
- [Code First Migrations](https://msdn.microsoft.com/en-us/data/jj591621.aspx)
- [Code First Migrations in Team Environments](https://msdn.microsoft.com/en-us/data/dn481501)

## Errors
- `The model backing the <Database> context has changed since the database was created.`
  - http://stackoverflow.com/questions/3600175/the-model-backing-the-database-context-has-changed-since-the-database-was-crea
 - http://stackoverflow.com/questions/21852121/the-model-backing-the-context-context-has-changed-since-the-database-was-cre

## Research items
- http://www.adaptivelinq.com/
- [Unique Constraint (i.e. Candidate Key) Support](https://data.uservoice.com/forums/72025-entity-framework-feature-suggestions/suggestions/1050579-unique-constraint-i-e-candidate-key-support)
- [Digging in to Multi-Tenant Migrations with EF6 Alpha](http://thedatafarm.com/data-access/digging-in-to-multi-tenant-migrations-with-ef6-alpha/)

## Reference
- http://www.entityframeworktutorial.net/