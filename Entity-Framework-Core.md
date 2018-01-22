## Articles
- [Missing Features in Entity Framework Core](https://weblogs.asp.net/ricardoperes/missing-features-in-entity-framework-core)
- [Tutorial: Using Entity Framework Core as an In-Memory Database for ASP.NET Core](https://stormpath.com/blog/tutorial-entity-framework-core-in-memory-database-asp-net-core)

## Testing
- [Using an In Memory Database as a Test Double with Entity Framework](https://www.stevefenton.co.uk/2015/11/using-an-in-memory-database-as-a-test-double-with-entity-framework/)
- [Entity Framework Core In Memory Testing](https://www.scottbrady91.com/Entity-Framework/Entity-Framework-Core-In-Memory-Testing)

## Migrations
- [Migrations - EF Core with ASP.NET Core MVC tutorial (4 of 10)](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/migrations)

## Configuration
### Disable client evaluation
```cs
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder
        .UseSqlServer(@"...")
        .ConfigureWarnings(warnings => warnings.Throw(RelationalEventId.QueryClientEvaluationWarning));
}
```
- https://docs.microsoft.com/en-us/ef/core/querying/client-eval

## See also
- [[Entity Framework]]