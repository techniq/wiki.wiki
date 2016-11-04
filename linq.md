## Reference
- https://msdn.microsoft.com/en-us/library/bb310804.aspx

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