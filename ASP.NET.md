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

### Identity Server
- http://identityserver.io/
- http://identityserver4.readthedocs.io/
- [Getting Started with IdentityServer 4](https://www.scottbrady91.com/Identity-Server/Getting-Started-with-IdentityServer-4)
- [Extending IdentityServer4 with WS-Federation Support](https://leastprivilege.com/2017/03/03/extending-identityserver4-with-ws-federation-support/)
- [Why does my Authorize Attribute not work?](https://leastprivilege.com/2016/08/21/why-does-my-authorize-attribute-not-work/)
- [2.0 breaking changes list](https://github.com/IdentityServer/IdentityServer4/issues/1057)
- https://github.com/openid/AppAuth-JS
- [OWIN Middleware to validate access tokens from IdentityServer3 (and 4)](https://github.com/IdentityServer/IdentityServer3.AccessTokenValidation)
- Endpoint - `/.well-known/openid-configuration`
- [Debugging JWT validation problems between an OWIN app and IdentityServer4](https://andrewlock.net/debugging-jwt-validation-problems-between-an-owin-app-and-identityserver4-2/)

### Javascript
- [Quickstarts > Adding a JavaScript client](http://docs.identityserver.io/en/release/quickstarts/7_javascript_client.html)
- [OpenID Connect (OIDC) and OAuth2 protocol support for browser-based JavaScript applications](https://github.com/IdentityModel/oidc-client-js)
- [OpenID Connect and JS applications with `oidc-client-js`](https://mderriey.com/2016/08/21/openid-connect-and-js-applications-with-oidc-client-js/)
- [IdentityServer4.Samples](https://github.com/IdentityServer/IdentityServer4.Samples/blob/release/Clients/src/JsOidc/wwwroot/app.js)

#### Videos
- [Identity Server 4 Tutorial - How to Setup Identity Server](https://www.youtube.com/watch?v=wQaOWc_bwpM)
- [How to secure an API site using Identity Server 4](https://www.youtube.com/watch?v=LKLbBQjpUTk)

### OpenIddict
- https://github.com/openiddict/openiddict-core

### Tools
- [OpenID Connect Playground](https://openidconnect.net/)

## Authorization
### General
- [Docs](https://docs.microsoft.com/en-us/aspnet/core/security/authorization/)
- [ASP.NET Core Authorization Lab](https://github.com/blowdart/AspNetAuthorizationWorkshop) - A workshop for moving through the various new pieces in ASP.NET Core Authorization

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