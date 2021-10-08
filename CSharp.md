## Iterate properties of object
```c#
using System;
using System.Collections.Generic;
using System.Linq;

public class Program
{
  public static void Main()
  {
    var person = new Person { FirstName = "Sean", LastName = "Lynch", Age = 38 };

    foreach (var prop in person.GetType().GetProperties())
    {
      var type = Nullable.GetUnderlyingType(prop.PropertyType) ?? prop.PropertyType;
      var value = prop.GetValue(person, null);

      Console.WriteLine($"Name: {prop.Name}, Value: {value}, Type: {type}");
    }
  }
}

public class Person
{
  public string FirstName { get; set; }
  public string LastName { get; set; }
  public int? Age { get; set; }
}
```

## Get property value by name
```c#
var value = (string)GetType().GetProperty("SomeProperty").GetValue(this, null);
```
- http://stackoverflow.com/questions/1196991/get-property-value-from-string-using-reflection-in-c-sharp

## Get private property via reflection
```c#
var someValue = (SomeType)someObject
    .GetType()
    .GetProperty("SomeProperty", BindingFlags.Instance | BindingFlags.NonPublic)
    .GetValue(someObject);
```

## Get PropertyInfo
### via name
```c#
PropertyInfo result = typeof(MyObject).GetProperty(nameof(MyObject.MyProperty))
```

### via lambda
```c#
public static class PropertyHelper<T>
{
    public static PropertyInfo GetProperty<TValue>(
        Expression<Func<T, TValue>> selector)
    {
        Expression body = selector;
        if (body is LambdaExpression)
        {
            body = ((LambdaExpression)body).Body;
        }
        switch (body.NodeType)
        {
            case ExpressionType.MemberAccess:
                return (PropertyInfo)((MemberExpression)body).Member;
            default:
                throw new InvalidOperationException();
        }
    }
}

PropertyInfo prop = PropertyHelper<Foo>.GetProperty(x => x.Bar);
```
- https://stackoverflow.com/questions/491429/how-to-get-the-propertyinfo-of-a-specific-property

## via Visitor pattern
- https://github.com/OData/WebApi/blob/master/src/Microsoft.AspNet.OData.Shared/Builder/PropertySelectorVisitor.cs


## Get environment variable
```c#
var value = System.Environment.GetEnvironmentVariable("key");
```

## Get value from *.config file
```c#
var value = System.Configuration.ConfigurationManager.AppSettings[key];
```

## Group by property
- [What is the difference between LINQ ToDictionary and ToLookup](https://stackoverflow.com/questions/5659066/what-is-the-difference-between-linq-todictionary-and-tolookup)
  - Dictionary
    - 1:1 map (each key is mapped to a single value) and is mutable
  - Lookup
    - 1:many map (multi-map; each key is mapped to an `IEnumerable<>` of the values with that key) and is not mutable via the `ILookup<,>` interface.
    - An overly simplified way of looking at it is that a `Lookup<TKey,TValue>` is roughly comparable to a  `Dictionary<TKey,IEnumerable<TValue>>`

### Dictionary
```c#
var itemsByProperty = items.ToDictionary(i => i.SomeProperty);

foreach(KeyValuePair<int, dynamic> pair in itemsByProperty)
{
    int key = pair.Key;
    dynamic value = pair.Value;
}
```
- [What is the best way to iterate over a Dictionary in C#?](https://stackoverflow.com/questions/141088/what-is-the-best-way-to-iterate-over-a-dictionary-in-c)
- [Looping through dictionary object](https://stackoverflow.com/questions/14719955/looping-through-dictionary-object)

### Lookup
```c#
var itemsByProperty = items.ToLookup(i => i.SomeProperty);

foreach(IGrouping<string, List<CustomObject>> groupItem in itemsByProperty)
{
    groupItem.Key;
    // groupItem is <IEnumerable<List<CustomObject>>
    var customers = groupItem.SelectMany(item => item);
}
```

## Strip Html
```c#
string htmlContents = new System.IO.StreamReader(resultsStream,Encoding.UTF8,true).ReadToEnd();

var doc = new HtmlAgilityPack.HtmlDocument();
doc.LoadHtml(htmlContents);
if (doc == null) return null;

var output = "";
foreach (var node in doc.DocumentNode.ChildNodes)
{
  output += node.InnerText;
}
```
- https://stackoverflow.com/questions/785715/how-can-i-strip-html-tags-from-a-string-in-asp-net

## Print Dictionary / KeyValuePair
```c#
var message = string.join(Environment.NewLine, dictionary.Select(kvp => $"{kvp.Key}:{kvp.Value.ToString()}"))}
Console.WriteLine(message);
```
- https://stackoverflow.com/questions/28552603/c-sharp-print-dictionary

## async/await / Task
- [Docs - Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)
- [Task cancellation in C# and things you should know about it](https://binary-studio.com/2015/10/23/task-cancellation-in-c-and-things-you-should-know-about-it/)
- [Cancel asynchronous operations in C#](https://johnthiriet.com/cancel-asynchronous-operation-in-csharp/#)
- [Cancellation in Managed Threads](https://docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads)
- [Need to understand the usage of SemaphoreSlim](https://stackoverflow.com/questions/20056727/need-to-understand-the-usage-of-semaphoreslim)

### Libraries
- https://github.com/StephenCleary/AsyncEx

### Videos
- [Correcting Common Async/Await Mistakes in .NET - Brandon Minnick](https://www.youtube.com/watch?v=J0mcYVxJEl0)

## Timers
- [Docs - Timers](https://docs.microsoft.com/en-us/dotnet/standard/threading/timers)
- [System.Timers.Timer vs System.Threading.Timer](https://stackoverflow.com/questions/1416803/system-timers-timer-vs-system-threading-timer)

## Debounce / Throttle
- [C# event debounce](https://stackoverflow.com/a/29491927/191902)
- https://github.com/Husseinhj/RateLimiting.NET
- https://github.com/NovaShang/DotNetFuncTools
- [Approaches for throttling asynchronous methods in C#](https://blog.briandrupieski.com/throttling-asynchronous-methods-in-csharp)
- https://github.com/Dasync/AsyncEnumerable

## Convert `ImmutableId` to `objectGuid`

```c#
using System;
using System.Collections.Generic;
using System.Linq;

public class Program
{
  public static void Main()
  {
    var encodedObjectId = "...base64..."; // ends with "=="
    var encodeAsBytes = System.Convert.FromBase64String(encodedObjectId);
    var oidAsGuid = new Guid(encodeAsBytes).ToString();
    Console.WriteLine(oidAsGuid);
  }
}
```

### related
- https://www.easy365manager.com/how-to-convert-immutableid-to-objectguid-and-back/