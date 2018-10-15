## Application Insights
- [Introducing Application Insights Analytics
](https://blogs.msdn.microsoft.com/bharry/2016/03/28/introducing-application-analytics/)
- [Get started with queries in Log Analytics](https://docs.microsoft.com/en-us/azure/log-analytics/query-language/get-started-queries?toc=/azure/azure-monitor/toc.json)

### Reference
- https://docs.microsoft.com/en-us/azure/kusto/query/
- [SQL to Log Analytics query language cheat sheet](https://docs.microsoft.com/en-us/azure/log-analytics/query-language/sql-cheatsheet?toc=/azure/azure-monitor/toc.json)
- [Useful operators in Log Analytics queries](https://docs.microsoft.com/en-us/azure/log-analytics/query-language/useful-operators?toc=/azure/azure-monitor/toc.json)

### Videos
- [Kusto Query Language (KQL) from Scratch](https://www.pluralsight.com/courses/kusto-query-language-kql-from-scratch)

### Demos
- [Application Insights Analytics](https://analytics.applicationinsights.io/demo#/discover/home)
- [Azure Data Explorer Samples](https://kusto.azure.com/clusters/help/databases/Samples)

## Examples
### Summarize by part of timestamp
```jsx
// By hour
requests 
 | summarize count() by bin(timestamp, 1h) 

// By day
requests 
 | summarize count() by bin(timestamp, 1d) 

// By week
requests 
 | summarize count() by bin(startofweek(timestamp), 1) 

// By month
requests 
  | summarize count()  by bin(datepart("Month", timestamp), 1) 

// By year
requests 
  | summarize count()  by bin(datepart("Year", timestamp), 1) 
```

See also: `startofday(timestamp)`, `startofweek`, `startofmonth` and `startofyear`

- https://stackoverflow.com/questions/44391378/azure-application-insights-summarize-by-part-of-timestamp

### More
- https://4pp1n51ght5.com/
- https://github.com/toddkitta/azure-content/blob/master/articles/application-insights/app-analytics-samples.md
