## Get property value by name
```c#
var value = (string)GetType().GetProperty("SomeProperty").GetValue(this, null);
```
- http://stackoverflow.com/questions/1196991/get-property-value-from-string-using-reflection-in-c-sharp

## Get environment variable
```c#
var value = System.Environment.GetEnvironmentVariable("key");
```

## Get value from *.config file
```c#
var value = System.Configuration.ConfigurationManager.AppSettings[key];
```