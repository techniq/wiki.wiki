## Reference
- [Loading Related Entities](https://msdn.microsoft.com/en-us/data/jj574232.aspx?f=255&MSPPError=-2147217396)
- [Entity Framework: Storing complex properties as JSON text in database](https://www.codeproject.com/Articles/1166099/Entity-Framework-Storing-complex-properties-as-JSO)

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

## Code-Based Configuration (EF6 onwards)
- https://msdn.microsoft.com/en-us/data/jj680699

## Migrations
- [Code First Migrations](https://msdn.microsoft.com/en-us/data/jj591621.aspx)
- [Code First Migrations in Team Environments](https://msdn.microsoft.com/en-us/data/dn481501)
- [Customizing the Migrations History Table](https://msdn.microsoft.com/en-us/data/dn456841.aspx)
- [Entity Framework migrate.exe](https://msdn.microsoft.com/en-sg/data/jj618307.aspx)

### Commands
#### Create a new migration from code changes
`Add-Migration {MigrationName}`

#### Update to latest
`Update-Database`

#### Rollback to empty database
`Update-Database –TargetMigration: $InitialDatabase`

#### Generate SQL script (instead of applying)
`Update-Database -Script –SourceMigration: $InitialDatabase`

### Debug migration / seed
Add where you would like to force the debugger to attach
```csharp
if (System.Diagnostics.Debugger.IsAttached == false)
{
    System.Diagnostics.Debugger.Launch();
}
```
- http://stackoverflow.com/questions/17169020/debug-code-first-entity-framework-migration-codes

## Errors
- `The model backing the <Database> context has changed since the database was created.`
  - http://stackoverflow.com/questions/3600175/the-model-backing-the-database-context-has-changed-since-the-database-was-crea
 - http://stackoverflow.com/questions/21852121/the-model-backing-the-context-context-has-changed-since-the-database-was-cre

## Batch insert / update
- https://github.com/MikaelEliasson/EntityFramework.Utilities

## Best Practices
- http://stackoverflow.com/questions/19311491/how-entity-framework-works-for-large-number-of-records
- http://stackoverflow.com/questions/5940225/fastest-way-of-inserting-in-entity-framework

## Autofac
- [Autofac ASP.NET Web API 2.2 Integration](http://www.nuget.org/packages/Autofac.WebApi2/)
- [Generic Repository, Entity Framework, Unit Testing, Autofac and ASP.NET MVC](https://code.msdn.microsoft.com/Generic-Repository-Entity-b6b980f0/sourcecode?fileId=124052&pathId=528816812)
- [Dependency Injection for EF with Autofac on Web API](http://stackoverflow.com/questions/25018977/dependency-injection-for-ef-with-autofac-on-web-api)
- [Generic Repository and Unit of Work Pattern, Entity Framework, Unit Testing, Autofac IoC Container and ASP.NET MVC [Part 1]](http://techbrij.com/generic-repository-unit-of-work-entity-framework-unit-testing-asp-net-mvc)
- [N-Layered App with Entity Framework, Autofac, ASP.NET MVC and Unit Testing](http://techbrij.com/service-layer-entity-framework-asp-net-mvc-unit-testing)

## ASP.NET Core
- [Using EF6 with ASP.NET MVC Core 1.0 (aka MVC 6)](https://blog.tonysneed.com/2016/01/22/ef6-asp-net-core-mvc6/)
- [Using Entity Framework 6 with ASP.NET Core 2.0](https://github.com/tonysneed/Demo.AspNetCore2.EF6)
- [Getting started with ASP.NET Core and Entity Framework 6](https://docs.microsoft.com/en-us/aspnet/core/data/entity-framework-6)
  - [Getting Started with ASP.NET Core and Entity Framework 6](http://jakeydocs.readthedocs.io/en/latest/data/entity-framework-6.html) - older docs?

## Research items
- http://www.adaptivelinq.com/
- [Unique Constraint (i.e. Candidate Key) Support](https://data.uservoice.com/forums/72025-entity-framework-feature-suggestions/suggestions/1050579-unique-constraint-i-e-candidate-key-support)
- [Digging in to Multi-Tenant Migrations with EF6 Alpha](http://thedatafarm.com/data-access/digging-in-to-multi-tenant-migrations-with-ef6-alpha/)

## StackOverflow questions
- [What is the equivalent of “CASE WHEN THEN” (T-SQL) with Entity Framework?](http://stackoverflow.com/questions/20496919/what-is-the-equivalent-of-case-when-then-t-sql-with-entity-framework)
- [Using editable pivot with Entity Framework](http://stackoverflow.com/questions/28541084/using-editable-pivot-with-entity-framework)

## Reference
- http://www.entityframeworktutorial.net/

## See also
- [[Entity Framework Core]]