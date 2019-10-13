## Reference
- https://msdn.microsoft.com/en-us/library/bb310804.aspx
- [When to use C# LINQ with Query Syntax over Method Syntax](https://michaelscodingspot.com/when-to-use-c-linq-with-query-syntax-over-method-syntax/)

## Examples
### `IN` query
```c#
var q = from t1 in table1
        let t2s = from t2 in table2
                  where <Conditions for table2>
                  select t2.KeyField
        where t2s.Contains(t1.KeyField)
        select t1;
```

### `EXISTS` query
```c#
var q = from t1 in table1
        let t2s = from t2 in table2
                  where <Conditions for table2>
                  select t2.KeyField
        where t2s.Any(t1.KeyField)
        select t1;
```

### `LEFT OUTER JOIN`
```c#
var query = from person in people
            join pet in pets on person equals pet.Owner into gj
            from subpet in gj.DefaultIfEmpty()
            select new { person.FirstName, PetName = subpet?.Name ?? String.Empty };
```
- https://docs.microsoft.com/en-us/dotnet/csharp/linq/perform-left-outer-joins
- https://stackoverflow.com/questions/19293844/linq-join-iquery-how-to-use-defaultifempty
- Join vs GroupJoin - https://stackoverflow.com/questions/15595289/linq-to-entities-join-vs-groupjoin/15599143#15599143

### `LIKE`
```c#
var query = from person in people
            where person.LastName.StartsWith("Lynch")
            select person
```
- https://stackoverflow.com/questions/835790/how-to-do-sql-like-in-linq

### `DISTINCT`
```c#
var query = from p in people
            group p by new { p.Name } into g
            select g.FirstOrDefault();
```
or 
```c#
var query = (from p in people
            select p.Name).Distinct()
```
- https://stackoverflow.com/questions/489258/linqs-distinct-on-a-particular-property

### Pivot
- [aspnet/EntityFrameworkCore - issue #1196 - Add Pivot LINQ extension](https://github.com/aspnet/EntityFrameworkCore/issues/11963)
- [Querying Entity Model. Part 11 – Pivot](http://andreyzavadskiy.com/2016/04/29/querying-entity-model-part-11-pivot/)
