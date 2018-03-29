## ASP.NET
- https://github.com/aspnet/home

## ASP.NET Core
- https://docs.microsoft.com/en-us/aspnet/core/
- https://docs.microsoft.com/en-us/aspnet/core/getting-started
- https://github.com/dotnet/core/blob/master/release-notes/download-archives/2.0.0-download.md
- https://github.com/tintoy/msbuild-project-tools-vscode
- [How to create your own templates for dotnet new](https://blogs.msdn.microsoft.com/dotnet/2017/04/02/how-to-create-your-own-templates-for-dotnet-new/)

## Authentication
### General
- [Docs](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/)
- [Which OpenID Connect/OAuth 2.0 Flow is the right One?](https://leastprivilege.com/2016/01/17/which-openid-connectoauth-2-o-flow-is-the-right-one/)
- [Identity vs Permissions](https://leastprivilege.com/2016/12/16/identity-vs-permissions/)
- [ASP.NET Core 2.0 Authentication and Authorization System Demystified](https://digitalmccullough.com/posts/aspnetcore-auth-system-demystified.html)

### Azure Active Directory
- [Azure Active Directory v2.0 and the OpenID Connect protocol](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-protocols-oidc)

### Third party
- [[IdentityServer]]
- [OpenIddict](https://github.com/openiddict/openiddict-core)

### Tools
- [OpenID Connect Playground](https://openidconnect.net/)

## Authorization
### General
- [Docs](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/)
- [ASP.NET Core Authorization Lab](https://github.com/blowdart/AspNetAuthorizationWorkshop) - A workshop for moving through the various new pieces in ASP.NET Core Authorization
- [Policy-based authorization in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/policies)
  -[How do you create a custom AuthorizeAttribute in ASP.NET Core?
](https://stackoverflow.com/questions/31464359/how-do-you-create-a-custom-authorizeattribute-in-asp-net-core)
  - [Cutting Edge - Policy-Based Authorization in ASP.NET Core](https://msdn.microsoft.com/en-us/magazine/mt826337.aspx?f=255&MSPPError=-2147217396)

### Videos
- [implementing authorization in web applications and APIs - Dominick Baier & Brock Allen](https://www.youtube.com/watch?v=EJeZ3YNnqz8&t=2325s)

## Configuration
- [Configuration in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration?tabs=basicconfiguration)
- [Safe storage of app secrets during development in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?tabs=visual-studio)
- [Keeping Secrets in ASP.NET Core](http://www.blinkingcaret.com/2017/06/21/keeping-secrets-in-asp-net-core/)

## Deprecated
### dnvm
.NET Version Manager

- Previously kvm
- DNVM can be used to download versions of the .NET Execution Environment and manage which version you are using
- `dnvm list`
- `dnvm install ...`
- `dnvm uninstall ...`
- `dnvm upgrade`
- `dnvm use ...`
- `dnvm run ...`
- `dnvm exec ...`

### dnx 
.NET Execution environment 

- https://docs.asp.net/en/latest/dnx/overview.html
- Previously kre
- `dnx web`
- `dnx ef`
  - See `commands` under `project.json`

### dnu
.NET Development Utility
- Previously kpm
- `dnu build`
- `dnu install <name>`
- `dnu list`
- `dnu restore`

Reference
- http://weblogs.asp.net/scottgu/introducing-asp-net-5
- https://msdn.microsoft.com/en-us/magazine/dn879354.aspx
- http://www.talkingdotnet.com/summary-what-changed-in-aspnet5/
- https://github.com/aspnet/Announcements/issues/4