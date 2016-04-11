## WebApi with OWIN on System.Web
First, .
- Create a new project
  - In Visual Studio 2012, use the `ASP.NET Empty Web Application` project type
  - In Visual Studio 2013: Create `Visual C#` > `Web` >  `ASP.NET Web Application` project, then select the `Empty` template.
- Add NuGet packages
  - `Microsoft.AspNet.WebApi.Owin`
  - `Microsoft.Owin.Host.SystemWeb`
  - `Microsoft.Owin.Diagnostics`
  - `Microsoft.Owin.FileSystems`
  - `Microsoft.Owin.StaticFiles`
  - `Microsoft.Owin.Cors`

- Create `Startup.cs` at the root of your project
```cs
using Microsoft.Owin;
using Microsoft.Owin.Cors;
using Microsoft.Owin.Extensions;
using Microsoft.Owin.FileSystems;
using Microsoft.Owin.StaticFiles;
using Newtonsoft.Json.Converters;
using Newtonsoft.Json.Serialization;
using Owin;
using System.Net.Http.Formatting;
using System.Net.Http.Headers;
using System.Web.Http;

[assembly: OwinStartup(typeof(Dashboard.Startup))]
namespace Dashboard
{
    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            var config = SetupWebApi();
            //var container = SetupAutofac();
            //config.DependencyResolver = new AutofacWebApiDependencyResolver(container);

            app.UseErrorPage();
            //app.UseAutofacMiddleware(container);
            //app.UseAutofacWebApi(config);
            app.UseCors(CorsOptions.AllowAll);
            //app.Use<NoCacheMiddleware>(new Regex("api/v1", RegexOptions.IgnoreCase));
            app.UseWebApi(config);
            
            app.UseFileServer(new FileServerOptions
            {
                RequestPath = PathString.Empty,
                FileSystem = new PhysicalFileSystem("dist")
            });
            app.UseFileServer(new FileServerOptions
            {
                RequestPath = new PathString("/public"),
                FileSystem = new PhysicalFileSystem("public")
            });

            // Ensure the above occur before map handler to prevent native static content handler
            app.UseStageMarker(PipelineStage.MapHandler);
        }

        private HttpConfiguration SetupWebApi()
        {
            var config = new HttpConfiguration();

            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );

            // TODO: convert to OWIN middleware
            //config.Filters.Add(new DefaultErrorExceptionFilterAttribute());

            // Set Json as default formatter
            var jsonFormatter = config.Formatters.JsonFormatter;
            jsonFormatter.SupportedMediaTypes.Add(new MediaTypeHeaderValue("text/html"));
            jsonFormatter.MediaTypeMappings.Add(new QueryStringMapping("json", "true", "application/json")); // /api/items?json=true
            jsonFormatter.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver();
            jsonFormatter.SerializerSettings.Converters.Add(new StringEnumConverter());
            jsonFormatter.SerializerSettings.Converters.Add(new IsoDateTimeConverter { DateTimeFormat = "yyyy'-'MM'-'dd'T'HH':'mm':'ss.fff'Z'" }); // Always output 3 millisecond precision
            jsonFormatter.Indent = true;

            return config;
        }

        /*
        private static IContainer SetupAutofac()
        {
            var builder = new ContainerBuilder();

            // Register the Web API controllers.
            builder.RegisterApiControllers(Assembly.GetExecutingAssembly())
                .PropertiesAutowired();

#if DEBUG
            //var connectionString = "FEEDBACK_DEV";
            var connectionString = "FEEDBACK_PROD";
#else
            var connectionString = "FEEDBACK_PROD";
#endif
            var dbFactory = CustomDatabaseFactory.Setup(connectionString);

            builder.RegisterType<HttpUserContext>()
                .As<IUserContext>()
                .InstancePerRequest();

            builder.Register(c => dbFactory.GetDatabase() as CustomDatabase)
                .As<IDatabase>()
                .AsSelf()
                .InstancePerRequest()
                .OnActivating(d => {
                    d.Instance.BeginTransaction();
                })
                .OnRelease(d => d.CompleteTransaction());

            builder.RegisterAssemblyTypes(typeof(CustomDatabase).Assembly)
                .Where(t => t.Name.EndsWith("Repository"))
                .PropertiesAutowired();

            builder.Register(x => new Notification())
                .PropertiesAutowired();

            var container = builder.Build();
            return container;
        }
        */
    }
}
```