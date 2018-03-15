# Serving Portal Client with (M)EAN Stack

## Introduction
### A Tale of Two Technology Stacks
The realm of technology seems to be divided into multiple parallel universes.  There are .NET developers, Java developers, Objective-C developers, and so on.  Each of these types of develoeprs has it's preferred associated platform or standard stack of technologies upon which to build solutions.  In the Angular world, the preferred stack is referred to as MEAN.

| Code | Product | Web Site
| :---: | :--- | :---
| M | MongoDB | https://www.mongodb.com/
| E | Express | https://expressjs.com/
| A | Angular | https://angular.io/
| N | Node.js | https://nodejs.org/en/

The primary purpsoe of user story [S48696][1] is to showcase two (2) different technology stacks to serve up the LMS Portal client application.  It's a bakeoff between the .NET stack and the (M)EAN stack.  Or, more acutely, a bakeoff between ASP.NET Core MVC and Node.js.

[*NOTE: As MongoDB is absent from this solution, we drop the M and are left with the EAN stack.*]

### Problems to Solve
User story [S48696][1] seeks to demonstrate the use of back-end web server technology to serve a SPA client application (1) with the correct locale, given the user's preferences; (2) for the right tenent, given the user's context; (3) for only those user's who have been authenticated and authorized to access the SPA client application. In essense, the solution must address the following problems:

1. Localization (l10n)
2. Multitenancy
3. Authentication

Each technology stack approaches these problems in a slightly different manner.

## Localization (l10n) Support
### Problem
At build time, multiple versions of the static SPA distribution assets are created; one for each language/locale.  This repository `/dist` folder looks as follows.

```console
hugo@boss:~/dev/lms-www-portal/dist$ ls -ld
total 0
drwxr-xr-x   5 hugo  staff  160 Mar  2 18:00 .
drwxr-xr-x  25 hugo  staff  800 Mar 13 20:39 ..
drwxr-xr-x  18 hugo  staff  576 Mar  2 17:58 en-US
drwxr-xr-x  18 hugo  staff  576 Mar  2 18:00 es-ES
drwxr-xr-x  18 hugo  staff  576 Mar  2 17:59 fr-CA
```
Only one of these can be distributions can be sent to the client at one time.  And it is up to the web server to determine which distribution to serve.

### Solution
A series of custom middleware functions are weaved together in a manner that resolves this problem.

#### 1. Obtain User's Locale
Use the [**express-request-language**][2] middleware to obtain the user's locale.  This middleware allows the set of all supported languages to be configured. It then chooses the most appropriate language based on what the user prefers and what the application supports. It figures out which language the user prefers by parsing the Accept-Language header or the value of a language cookie.

```javascript
app.use(requestLanguage({
  languages: ['en-US', 'es-ES', 'fr-CA']
}));
```

The application currently supports American english, Spain spanish, and Canadian french.

### 2. Wire Up Localized Static Resources
Configured middleware such that the server serves static resources from a particular base folder, given that the resource path begins with a particular locale.

```javascript
app.use(enUs, isAuthenticated, express.static(path.join(__dirname, distro, enUs)));
app.use(esEs, isAuthenticated, express.static(path.join(__dirname, distro, esEs)));
app.use(frCa, isAuthenticated, express.static(path.join(__dirname, distro, frCa)));
```

If the base folder for our distributions is `/root/dist`, then requesting the following resource

```curl
GET http://localhost/es-ES/bootstrap.js
```

would result in the following file being served

```javascript
/root/dist/es-ES/bootstrap.js
```

The only problem is that the request for static resources don't include the locale in the URL.  They look like this.

```curl
GET http://localhost/bootstrap.js
```

So we need middleware to localize the request.

```javascript
function localizeRequest(req, res, next) {
  req.url = path.join(req.language, req.path);
  next();
}
```

The `localizeRequest()` method prepends the path portion of the request with the standardized locale string based on the user's disired language as determined by the `express-request-language` middleware.

### 3. Serve Localized Client
Identify all paths that should result in the client application getting served.

```javascript
app.get('[/](index(.htm[l]?)?)?([^.]+)?', isAuthenticated, getClientCtrl);
```

Serve the index.html file from the appropriate, localized distribution.

```javascript
function getClientCtrl(req, res, next) {
  let localizedUri = path.join(__dirname, `dist/${req.language}/index.html`);
  let data = { customerId: customerId };
  res.render(localizedUri, data);
}
```

If the base folder for our application is `/root/` and the configured locale is `es-ES` then the client application will be served as

```javascript
/root/dist/es-ES/index.html
```

## Multitenant Support
### Problem
The LMS Portal is a multitenant application.  Due to legacy constraints, however, user credentials are only guaranteed to be unique within the scope of a given customer.  Therefore we need to (1) know who the customer is in advance of the user making a resource request and (2) we must propagate the customer context on all downstream requests.

### Solution

In order to gain a priori knowledge of the customer identity, a customer identifier will be placed in the resource URL.

```
http://<baseUrl>/<customerId>/<resource>
```

#### 1. Obtain Customer Identifier
The current implementation hard codes the `customerId`.  Future implementations will parse the customerId from the URL.

#### 2. Serve Customer-Agnostic Resources
Though the user must place the customer identifier in the URL when requesting resources, the resources themselves are customer agnostic.  Therefore the customer identifier must be stripped from the resource URI prior to routing.

```javascript
app.use(stripCustomerTag);

function stripCustomerTag(req, res, next) {
  var sentinel = `/${customerId}`;
  var path = req.path.toString();
  if (path.includes(sentinel)) {
    req.url = path.replace(sentinel, '');
  };
  next();
}
```

#### 3. Add Customer Identifier to Client Rendering
[EJS][3] is Effective or Embedded JavaScript templating. It can be used an an Express view engine that parses and pre-renders javascript before serving the resource.

```javascript
app.engine('html', require('ejs').renderFile);
```

EJS is configured as the view engine for files with a .html extension.

```html
<title>Learning Portal</title>
<base href="/<%= customerId %>">
<link rel="icon" type="image/x-icon" href="favicon.ico">
```

In the HTML snippet, above, the base URL for the SPA will be set to the value of `customerId`.

```javascript
function getClientCtrl(req, res, next) {
  let localizedUri = path.join(__dirname, `dist/${req.language}/index.html`);
  let data = { customerId: customerId };
  res.render(localizedUri, data);
}
```

In the code, above, the `res.render()` function takes two (2) parameters.  The first parameter is the resource URI for the client SPA.  The second parameter is an object containing the customerId.  When `render()` is called, the EJS view engine runs the javascript replaces the tempate code with the value of `customerId`.  If the `data` object, above,  was `{ customerId: 'peoplefluent' }`, then the output would be

```html
<title>Learning Portal</title>
<base href="/peoplefluent">
<link rel="icon" type="image/x-icon" href="favicon.ico">
```

## Authentication (SSO)
### Problem
A user should not be able to get access to the SPA unless the user has been authenticated and has a current session.  Additionally, a logged in user should be able to log out and end the current session.

### Solution
The LMS Portal authentication needs will be serviced by an LMS IdP built upon the IdentityServer v4 technology.  This product supports, both, OAuth2 and OIDC protocols.  As such, this application uses the [node-openid-client][4] to facilitate interactions with the client.

A very common middleware, [Passport][5], is used to facilitate authentication in node / express applications.  Passport has the notion of an authentication **strategy** and `node-openid-client` exposes a passport authentication strategy.

The server configures a strategy, wires up the strategy as middleware, then wires up gaurd middleware to protect routes that require authentication.

#### 1. Protecting the SPA
The middleware function, below, acts a guard and can be used to protect routes that are only accessible to authenticated users.

```javascript
function isAuthenticated(req, res, next) {
  if (!req.isAuthenticated()) {
    return res.redirect('login');
  }
  next();
}
```

Below, is an example of how this guard is used to pretect the SPA.

```javascript
app.get('[/](index(.htm[l]?)?)?([^.]+)?', isAuthenticated, getClientCtrl);
```

#### 2. Configure the Authentication Strategy

```javascript
    return Issuer.discover(idp.endpoint) // => Promise
    .then((lmsIssuer) => {
        console.log('Discovered issuer %s', lmsIssuer);
        var client = createClient(lmsIssuer);
        return client;
    })
```

Autodiscovery is used to find the OAuth2 / OpendID endpoints necessary for authentication and then create a client proxy.  This eliminates the need to hardcode such values.

```javascript
      .then((client) => {
        let nonceLength = 32;
        let nonce = crypto.randomBytes(Math.ceil(256))
          .toString('base64')
          .slice(0, nonceLength);
        let redirectUri = `${server.baseUrl}:${server.port}${idp.callbackUriPath}`;
        let postLogoutRedirectUri = `${server.baseUrl}:${server.port}${idp.logoutUriPath}`;
  
        var params = {
          redirect_uri: redirectUri,
          scope: 'openid profile',
          response_mode: 'form_post',
          response_type: 'code id_token',
          nonce: nonce,
          post_logout_redirect_uri: postLogoutRedirectUri
        };

        let passRequestToCallback = true;

        var options = {
          client,
          params,
          passRequestToCallback
        };

        var strategy = new OpenIdStrategy(options, (tokenset, userinfo, done) => {
```

Above, all of the pieces necessary to create a `node-openid-client` strategy are aseembled.  This includes a cryptographically secure pseudorandom string-based nonce.

The strategy aceepts a callback method that is executed upon authentcation.  This is where the tokens are parsed and the user object is crafted and forwarded to the passport middleware for attachment to the request context.

```javascript
        var strategy = new OpenIdStrategy(options, (tokenset, userinfo, done) => {

          var user = {
            username: userinfo.sub,
            name: {
              last: userinfo.family_name,
              first: userinfo.given_name,
              full: `${userinfo.given_name} ${userinfo.family_name}`
            },
            idToken: tokenset.id_token,
            claims: tokenset.claims
          };

          return done(null, user);
        });
        return strategy;
      })
```

#### 3. Login
When an authenticated user attempts to request a protected resource, the `isAuthenticated()` guard redirects them to the `/login` route.

```javascript
app.get('/login', passport.authenticate('oidc', identityServerOptions));
```

This invokes the passport authentication function using the named, `oidc`, strategy and begins the interaction with the LMS IdP.

Initially, there are no cookies associated with the web application [http://localhost:5002].

![Starting Point](images/lms.s48696.node-cookies-start.png)

##### Initiating Login
![Before Logging In](images/lms.s48696.node-cookies-pre-login.png)

But once Passport initiates the protocol with the LMS IdP and determines that there is (a) no local session for the user and (b) no IdP session for the user, then the user is presented with the LMS IdP login page.  Notice that there are now two (2) cookies associated with the web application.

| # | Name | Description
| :---: | :--- | :---
| 1 | .AspNetCore.Antiforgery.Rq92-0ktxXo | LMS IdP anti-forgery cookie
| 2 | connect.sid | Express session cookie


##### Login Complete
Upon successful login, the user is redirected back to the web application's authentication callback method.

```javascript
// IdentityServer4 callback handler
app.post('/signin-oidc',
  passport.authenticate('oidc', {failureRedirect: '/404'}),
  postLoginCallbackCtrl
);
```

The callback method associated with the Passport named, `'oidc'`, strategy is then called to handle the returned tokens.  Finally the `postLoginCallbackCtrl()` function is called.

```javascript
function postLoginCallbackCtrl(req, res, next) {
  if (!req.user) {
    throw new Error('user null');
  }

  var redirectUrl = '/';
  res.redirect(redirectUrl);
}
```

This method ensures that there is a user object associated wtih the request context prior to redirecting the user to the route that servces the SPA.  In a future implementation, we'd handle deep-linking, here.

![After Logging In](images/lms.s48696.node-cookies-post-login.png)

The SPA home page is currently a login page.  This will be addressed moving forward as it makes no sense to be presented with a login page after the user has just logged in.  Notice that there are addtional cookies.

| # | Name | Description
| :---: | :--- | :---
| 1 | .AspNetCore.Antiforgery.Rq92-0ktxXo | LMS IdP anti-forgery cookie
| 2 | connect.sid | Express session cookie
| 3 | __cfduid | [Cloudflare cookie][6]
| 4 | idsrv | IdentityServer authentication cookie
| 5 | idsrv.session | IdentityServer session cookie

#### 4. Logout (SLO)
A user must be authenticated in order to logout.  The `/logout` route is protected by the `isAuthenticated()` guard middleware.

```javascript
app.get('/logout', isAuthenticated, getLogoutCtrl);
```

If the user is authenticated, the `getLogoutCtrl()` controller function is called.  This function auto-discovers the IdP's end-session-endpoint and uses it to initiate SLO (single logout).

```javascript
function getLogoutCtrl(req, res, next) {
  let Issuer = require('openid-client').Issuer;
  Issuer.discover(idpConfiguration.endpoint)
    .then((lmsIssuer) => {
      const { URL, URLSearchParams } = require('url');
      let redirectUrl = new URL(lmsIssuer.end_session_endpoint);
      let postLogoutRedirectUri = `${serverConfiguration.baseUrl}:${serverConfiguration.port}${idpConfiguration.logoutUriPath}`;
      redirectUrl.searchParams.append('post_logout_redirect_uri', postLogoutRedirectUri);
      redirectUrl.searchParams.append('id_token_hint', req.user.idToken);
      res.redirect(redirectUrl);
    })
    .catch((error) => next(error))
}
```

After the IdP performs it's session ending duties, it redirects to the `post_logout_redirect_uri`.

```javascript
app.get('/signout-oidc', getLogoutCallbackCtrl);
```

Calls to this route execute the `getLogoutCallbackCtrl()` controller function.

```javascript
function getLogoutCallbackCtrl(req, res, next) {
  req.logout();
  req.session.destroy((error) => {
    if (error) {
      console.log(error);
      next(error);
    }
    res.clearCookie('connect.sid', {
      path: '/',
      httpOnly: true
    }).redirect('/loggedOut');
  });
}
```

This function removes the `req.user` property, destroys the in-memory Express session, and deletes the session cookie.

![After Logging Out](images/lms.s48696.node-cookies-logout.png)

Upon successful logout, all cookies are removed except the anti-forgery cookie.

## Perceived Advantages
TBD

## Appendix
### Resources
| Title | Description
| :--- | :---
| [IdentityServer4][7] | Technology used to implement the LMS Portal IdP
| [Node.js][9] | Lightweight JavaScript runtime
| [Express][8] | Web framework for Node.js
| [Passport][5] | Authentication middleware for node/express applications.
| [node-openid-client][10] | OpenID / OAuth2 proxy 
| [OAuth2 Specification][11] | RFC 6749 and other specifications realted to OAuth2
| [OIDC Specifications][12] | Specifications realated to OpenID Connect.

[1]: https://rally1.rallydev.com/#/196260866788/detail/userstory/197880349980?fdp=true
[2]: https://github.com/tinganho/express-request-language
[3]: http://ejs.co/
[4]: https://github.com/panva/node-openid-client
[5]: http://www.passportjs.org/
[6]: https://support.cloudflare.com/hc/en-us/articles/200170156-What-does-the-Cloudflare-cfduid-cookie-do-
[7]: http://docs.identityserver.io/en/release/
[8]: https://expressjs.com/
[9]: https://nodejs.org/en/
[10]: https://github.com/panva/node-openid-client
[11]: https://oauth.net/2/
[12]: http://openid.net/developers/specs/