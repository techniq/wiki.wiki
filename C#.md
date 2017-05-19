## Get property value by name
```c#
var value = (string)GetType().GetProperty("SomeProperty").GetValue(this, null);
```
- http://stackoverflow.com/questions/1196991/get-property-value-from-string-using-reflection-in-c-sharp