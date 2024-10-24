## Purpose

* Implement [Single Sign-On](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) authentication through a web application without modifying it.

## Method

* We use [OpenID Connect](https://openid.net/developers/how-connect-works/) (OIDC) authentication mechanism which is a thin layer that sits on top of [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth), with [Keycloak](https://www.keycloak.org/) as the *identity provider* ([IdP](https://en.wikipedia.org/wiki/Identity_provider)), and [OpenResty](https://openresty.org/en/) as the *relying party* ([RP](https://en.wikipedia.org/wiki/Relying_party))

* The [OpenID standard](https://en.wikipedia.org/wiki/OpenID) defines a situation whereby a cooperating site can act as an RP, allowing the user to log into multiple sites using one set of credentials. The user benefits from not having to share their login credentials with multiple sites, and the operators of the cooperating site avoid having to develop their own login mechanism.

* In an Nginx and Keycloak architecture:

    * [Keycloak](https://www.keycloak.org/) is the Authentication Provider (*Identity Provider*).
    * [Nginx](https://nginx.org/en/), with the right configuration, can act as an *OAuth2 Proxy* to interact with Keycloak, validate tokens, and enforce access control rules on backend APIs or applications.

## Implementation

* In keycloak we need to create a realm (here *myrealm*):

![realm](uploads/5d96105a7ff0ec8f6a2bd5912f4937b0/realm.png)

<br>

* to which we add roles (here *admin* and *users*) :

![realm-roles](uploads/2e2c445d62f0cc7f21417953667d1a2e/realm-roles.png)

<br>

* Then at least one user to whom we associate a role (here *users*):

![user](uploads/e05e194cf240f1a1b0352b9cb5dae04e/user.png)

<br>
<br>

>>>
 **Important** : We need two configurations i.e **two clients**(*), one <b>to authenticate users who want to access the web application</b>, involving a redirect to the *identity provider*, the other <b>to directly access the resources provided by the web API</b> using a [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) (JWT).

(*) *Clients are entities that can request Keycloak to authenticate a user. Most often, clients are applications and services that want to use Keycloak to secure themselves and provide a single sign-on solution. Clients can also be entities that just want to request identity information or an access token so that they can securely invoke other services on the network that are secured by Keycloak.*
>>>

<br>
<br>

### 1- Authenticate users who want to access the web application

* We have the following sequence diagram of the standard flow:

![flow1](uploads/4911c738cebe5c69974aac17ac969fd4/flow1.png)

<br>

* Creating and configuring a client in keycloak: only the standard flow needs to be specified to make redirections

![client_1](uploads/28659620291f13940b68b7ec150c4943/client_1.png)

<br>

* The corresponding configuration part in the [nginx.conf](https://forgemia.inra.fr/wapnmr/sso/-/blob/main/nginx/nginx.conf?ref_type=heads) file

```lua
local opts = {
     redirect_uri_path = "/redirect_uri",
     discovery = "http://10.0.0.106:8080/realms/myrealm/.well-known/openid-configuration",
     client_id = "nginx",
     client_secret = "GUWHrrBXnJp3dtT3Nl15oIqDgyxaGGx2",
     scope = "openid email",
     access_token_expires_leeway = 30,
     renew_access_token_on_expiry = true,
     redirect_uri_scheme = "http",
     logout_path = "/logout",
     revoke_tokens_on_logout = true,
     redirect_after_logout_uri = "http://10.0.0.106:8080/realms/myrealm/protocol/openid-connect/logout?client_id=nginx",
     redirect_after_logout_with_id_token_hint = false,
     session_contents = {id_token=true, access_token=true}
}
local res, err = require("resty.openidc").authenticate(opts)
if err then
   ngx.status = 403
   ngx.say(err)
   ngx.exit(ngx.HTTP_FORBIDDEN)
end
ngx.req.set_header("X-Token", res.access_token)
```

<br>

* When you want to access the application's web page (here http://10.0.0.106), you are redirected to the keycloak login page.

![login](uploads/834a1af0218b6ae7df37b49d5653f41a/login.png)

<br>

* To log out, simply call the url http://10.0.0.106/logout and you will get the keycloak logout page.

![logout](uploads/e4f32a9d2d300ea019d0393520bce58a/logout.png)

<br>
<br>

