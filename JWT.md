## Quick decode payload of token
```js
var token = 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL3NhbXBsZXMuYXV0aDAuY29tLyIsInN1YiI6ImZhY2Vib29rfDEwMTU0Mjg3MDI3NTEwMzAyIiwiYXVkIjoiQlVJSlNXOXg2MHNJSEJ3OEtkOUVtQ2JqOGVESUZ4REMiLCJleHAiOjE0MTIyMzQ3MzAsImlhdCI6MTQxMjE5ODczMH0.7M5sAV50fF1-_h9qVbdSgqAnXVF7mz3I6RjS6JiH0H8';
var payload = JSON.parse(atob(token.split('.')[1]))
```
-  [Base64 polyfill](https://github.com/davidchambers/Base64.js) (IE<10) for `window.atob` and `window.btoa`
- For a better implementation, use [auth0/jwt-decode](https://github.com/auth0/jwt-decode)

## Token expiry
```js
new Date(JSON.parse(atob(localStorage.access_token.split('.')[1])).exp * 1000)
```

## Curl examples
Simple login (probably returns JSON with "token" property)
```sh
curl -i -X POST -d username=test -d password=test "http://localhost:8080/auth/login"
```

Send token in request
```sh
curl -i -X POST -H "Authorization: bearer JWT_TOKEN" "http://localhost:8080/api/v1/restricted"
```

## Helpful site
http://jwt.io/

## Libraries
- [auth0/jwt-decode](https://github.com/auth0/jwt-decode)
- [pose/webcrypto-jwt](https://github.com/pose/webcrypto-jwt)
  - Decodes, verifies, and signs using W3C Web Cryptography (`window.crypto.subtle`)
  - http://caniuse.com/#feat=cryptography
  - `window.crypto` polyfill - [Netflix/NfWebCrypto](https://github.com/Netflix/NfWebCrypto)
- [koajs/jwt](https://github.com/koajs/jwt)
- [jwt-dotnet/jwt](https://github.com/jwt-dotnet/jwt)
- [michaelnoonan/Auth0-Owin-JwtBearerAuthentication](https://github.com/michaelnoonan/Auth0-Owin-JwtBearerAuthentication)
- [auth0/angular-jwt](https://github.com/auth0/angular-jwt)

## Reference
- [Understanding JWT](https://developer.atlassian.com/static/connect/docs/latest/concepts/understanding-jwt.html)
- [Where to Store Your JWTs - Cookies vs HTML5 Web Storage](https://stormpath.com/blog/where-to-store-your-jwts-cookies-vs-html5-web-storage/)
- [JSON Web Tokens vs. Session Cookies: In Practice](https://ponyfoo.com/articles/json-web-tokens-vs-session-cookies)
- [10 Things You Should Know about Tokens](https://auth0.com/blog/ten-things-you-should-know-about-tokens-and-cookies/)
- [What the heck is JWT anyway?](https://dev.to/siwalik/what-the-heck-is-jwt-anyway--47hg)
- [Creating And Validating JWT Tokens In ASP.NET Core](https://dotnetcoretutorials.com/2020/01/15/creating-and-validating-jwt-tokens-in-asp-net-core/)
- [Implementing JWT Authentication in ASP.NET Core 5](https://www.codemag.com/Article/2105051/Implementing-JWT-Authentication-in-ASP.NET-Core-5)
- [Make secure .NET Microservices and Web Applications](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/secure-net-microservices-web-applications/)

## PKCE
- https://github.com/auth0/spa-pkce
- https://github.com/aaronpk/pkce-vanilla-js
- https://github.com/auth0/auth0-spa-js
- https://github.com/BitySA/oauth2-auth-code-pkce
- https://github.com/scottbrady91/AspNetCore.Pkce
- https://github.com/openid/AppAuth-JS