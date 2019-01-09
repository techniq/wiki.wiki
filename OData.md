- [Data Points - A New Option for Creating OData: Web API](https://msdn.microsoft.com/en-us/magazine/dn201742.aspx)
- [Breeze and OData case sensitive](https://ict.ken.be/breeze-and-odata-case-sensitive)
- https://blogs.msdn.microsoft.com/odatateam/2015/01/11/how-to-consume-sql-spatial-data-with-web-api-v2-2-for-odata-v4/
- [Calling an OData Service From a .NET Client](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/odata-v3/calling-an-odata-service-from-a-net-client)
- [Web API OData V4 Lessons Learned](https://blogs.msdn.microsoft.com/davidhardin/2014/12/17/web-api-odata-v4-lessons-learned/)

## Querying
Options
- `$select`
- `$filter`
- `$orderBy`
- `$expand`
- `$top`
- `$skip`
- `$count`
- `$apply=groupby((StatusId),aggregate(Id with countdistinct as Total))`

### Reference
- [OData system query options using the OData endpoint](https://msdn.microsoft.com/en-us/library/gg309461(v=crm.7).aspx)
- [Using Filter Expressions in OData URIs](https://msdn.microsoft.com/en-us/library/hh169248%28v=nav.90%29.aspx?f=255&MSPPError=-2147217396)
- [Basic Tutorial](http://www.odata.org/getting-started/basic-tutorial/)
- [OData Version 4.0: URL Conventions - System Query Options](http://docs.oasis-open.org/odata/odata/v4.0/errata03/os/complete/part2-url-conventions/odata-v4.0-errata03-os-part2-url-conventions-complete.html#_Toc453752357)
- [Examples](https://github.com/ODataOrg/tutorials/tree/master/src)
- [OData query cheat sheet](https://help.nintex.com/en-us/insight/OData/HE_CON_ODATAQueryCheatSheet.htm)
- [Microsoft Graph - Use query parameters to customize responses](https://developer.microsoft.com/en-us/graph/docs/concepts/query_parameters)

### Aggregation
- [OData Extension for Data Aggregation Version 4.0](http://scn.sap.com/people/ralf.handl/blog/2013/08/28/odata-extension-for-data-aggregation-version-40)

### ASP.NET
- [Supporting OData Query Options in ASP.NET Web API 2](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options)
- [Using $select, $expand, and $value in ASP.NET Web API 2 OData](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/using-select-expand-and-value)
- [Routing Conventions in ASP.NET Web API 2 Odata](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/odata-routing-conventions)
- http://www.odata.org/documentation/odata-version-2-0/uri-conventions/#FilterSystemQueryOption
- http://wiki.sensenet.com/OData_REST_API

#### Convert OData query string to .NET expression tree
- [How to convert an OData query string to .NET expression tree](https://stackoverflow.com/questions/40089918/how-to-convert-an-odata-query-string-to-net-expression-tree)
- [Parsing OData queries for decoupled data entities in ASP.NET WebApi](http://www.ben-morris.com/parsing-odata-queries-decoupled-data-entities-webapi/)
- [Parsing $filter and $orderby using the ODataUriParser](https://blogs.msdn.microsoft.com/alexj/2012/12/06/parsing-filter-and-orderby-using-the-odatauriparser/)
- https://github.com/IharYakimush/comminity-data-odata-linq
- https://github.com/voronov-maxim/OdataToEntity

### Using Excel
- http://www.odata.org/blog/microsoft-power-query-for-excel-releases-support-for-odata-v4/
- [Microsoft Power Query for Excel](https://www.microsoft.com/en-us/download/details.aspx?id=39379)
- http://www.odata.org/blog/microsoft-power-query-for-excel-releases-support-for-odata-v4/
- [Use an OData Feed to Pull Data into Excel using Power Query and Power Pivot](https://www.youtube.com/watch?v=SAuUUSTrvZg)

## WebAPI
- [OData in Web API](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api)
  - [Create an OData v4 Endpoint Using ASP.NET Web API 2.2](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/odata-v4/create-an-odata-v4-endpoint)
- [Building OData Service using ASP.Net Web API Tutorial – Part 1](http://bitoftech.net/2014/04/14/building-odata-service-using-asp-net-web-api-tutorial)
  - https://github.com/tjoudeh/eLearning.WebAPI
- [Getting started with Web API and OData v4](https://damienbod.com/2014/06/10/getting-started-with-web-api-and-odata-v4/)
- [How to Use Web API OData to Build an OData V4 Service without Entity Framework](http://www.odata.org/blog/how-to-use-web-api-odata-to-build-an-odata-v4-service-without-entity-framework/)
- [Web Api Samples](https://github.com/xuzhg/WebApiSample)
- https://github.com/gordon-matt/Extenso/blob/master/Extenso.AspNetCore.OData/GenericODataController.cs

```c#
using System.Web.OData;
using System.Web.OData.Query;

        //...
        [HttpGet]
        public IQueryable<ItemSummary> GetSummary(ODataQueryOptions<Item> queryOptions)
        {
            var query = queryOptions.ApplyTo(from i in db.Set<Item>() select i) as IQueryable<Item>;
            return from i in query
                   group s by new {
                       s.CreatedAt.Year,
                       s.CreatedAt.Month
                   } into g
                   select new ItemSummary{
                       Year = g.Key.Year,   
                       Month = g.Key.Month,
                       Count = g.Count()
                   };
        }
    }
}
```
- http://stackoverflow.com/questions/15154469/is-there-a-odata-query-to-linq-where-expression-odata-to-linq

### Actions and Functions
- [Actions and Functions in OData v4 Using ASP.NET Web API 2.2](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/odata-v4/odata-actions-and-functions)
- http://stackoverflow.com/questions/34455425/odata-filter-on-array-element/34599317#34599317

### Security
- [Protect your Queryable API with the validation feature in ASP.NET Web API OData](https://blogs.msdn.microsoft.com/webdev/2013/02/06/protect-your-queryable-api-with-the-validation-feature-in-asp-net-web-api-odata/)
- [Security Guidance for ASP.NET Web API 2 OData](https://docs.microsoft.com/en-us/aspnet/web-api/overview/odata-support-in-aspnet-web-api/odata-security-guidance)
- [Supporting OData Query Options in ASP.NET Web API 2](https://docs.microsoft.com/en-us/aspnet/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options)
- [Exclude property from WebApi OData (EF) response in c#](https://stackoverflow.com/questions/27781607/exclude-property-from-webapi-odata-ef-response-in-c-sharp/27783177#27783177)
- https://stackoverflow.com/questions/31928063/webapi-odata-restrict-few-columns-based-on-user-role
- [Modifying ODataQueryOptions on the fly](https://d-fens.ch/2017/02/26/modifying-odataqueryoptions-on-the-fly/)
- [Part 14 – OData v4 in ASP.NET WebApi – Query Options – SELECT](https://denhamcoder.net/2018/02/28/part-14-odata-v4-in-asp-net-webapi-query-options-select/)

### Batching
- https://damienbod.com/2014/08/14/web-api-odata-v4-batching-part-10/
- http://stackoverflow.com/questions/23486789/post-ienumerable-1000s-of-records

## Libraries
C#
- `Microsoft.AspNet.Odata`
- https://github.com/object/Simple.OData.Client
- [OData v4 Web API](http://odata.github.io/WebApi/)
- [ODataLib](http://odata.github.io/odata.net/)
- [Microsoft.AspNetCore.OData](http://www.nuget.org/packages/Microsoft.AspNetCore.OData/) - Unofficial with support for ASP.NET Core

Javascript
- https://github.com/techniq/odata-query
- https://github.com/techniq/react-odata
- https://github.com/janhommes/o.js
- https://github.com/devnixs/ODataAngularResources
- http://olingo.apache.org/doc/javascript/
- https://github.com/TossShinHwa/node-odata
- https://github.com/Azure/azure-odata-sql-js
- https://github.com/auth0/node-odata-parser
- https://github.com/jaystack/odata-v4-parser
- https://github.com/jaystack/odata-v4-metadata
- https://github.com/bodia-uz/odata-filter-builder
- https://github.com/gallayl/angular2-odata

More
- http://www.odata.org/libraries/

## Tools
- http://linqtoquerystring.azurewebsites.net/
- https://pragmatiqa.com/xodata/

## Examples
- https://github.com/OData/ODataSamples/tree/master/WebApi/v4/DynamicEdmModelCreation

## StackOverflow questions
- [How to pass Array to OData function in ASP.NET Web API implementation?](http://stackoverflow.com/questions/26634730/how-to-pass-array-to-odata-function-in-asp-net-web-api-implementation)

## Reference
- Official docs
  - [2.0](http://www.odata.org/documentation/odata-version-2-0/)
  - [3.0](http://www.odata.org/documentation/odata-version-3-0/)
  - [4.0](http://www.odata.org/documentation/odata-version-4-0/)
- [OData Extension for Data Aggregation Version 4.0](http://docs.oasis-open.org/odata/odata-data-aggregation-ext/v4.0/csprd02/odata-data-aggregation-ext-v4.0-csprd02.html)
- [Why not OData](https://github.com/ServiceStack/ServiceStack/wiki/Why-not-OData)
- [Example Datasets](https://www.odata.org/odata-services/)
  - http://services.odata.org/V4/Northwind/
  - http://services.odata.org/V4/TripPinService/