## Purpose

* Implement [Single Sign-On](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) authentication through a web application without modifying it.

## Method

* We use [OpenID Connect](https://openid.net/developers/how-connect-works/) (OIDC) authentication mechanism which is a thin layer that sits on top of [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth), with [Keycloak](https://www.keycloak.org/) as the *identity provider* ([IdP](https://en.wikipedia.org/wiki/Identity_provider)), and [OpenResty](https://openresty.org/en/) as the *relying party* ([RP](https://en.wikipedia.org/wiki/Relying_party))

* The [OpenID standard](https://en.wikipedia.org/wiki/OpenID) defines a situation whereby a cooperating site can act as an RP, allowing the user to log into multiple sites using one set of credentials. The user benefits from not having to share their login credentials with multiple sites, and the operators of the cooperating site avoid having to develop their own login mechanism.

* In an Nginx and Keycloak architecture:

    * [Keycloak](https://www.keycloak.org/) is the Authentication Provider (*Identity Provider*).
    * [Nginx](https://nginx.org/en/), with the right configuration, can act as an *OAuth2 Proxy* to interact with Keycloak, validate tokens, and enforce access control rules on backend APIs or applications.

## Implementation

* In keycloak we need to create a realm (here *Maggot*):

![realm](https://github.com/user-attachments/assets/0be9f5ff-161d-49fe-8010-256e2be799d8)

<br>

* to which we add roles (here *admin* and *users*) :

![realm-roles](https://github.com/user-attachments/assets/37f56d35-5a29-44af-b448-13b4da1f9ac9)

<br>

* Then at least one user to whom we associate a role (here *users*):

![user](https://github.com/user-attachments/assets/d2c15962-426d-42dc-8cc4-48e20c60a6bd)

<br>
<br>

### Authenticate users who want to access the web application

>>>
 **Important** : We need to create **one clients**(*), <b>to authenticate users who want to access the web application</b>, involving a redirect to the *identity provider*, 
the other <b>to directly access the resources provided by the web API</b> using a [JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token) (JWT).

(*) *Clients are entities that can request Keycloak to authenticate a user. Most often, clients are applications and services that want to use Keycloak to secure themselves and provide a single sign-on solution. Clients can also be entities that just want to request identity information or an access token so that they can securely invoke other services on the network that are secured by Keycloak.*
>>>

* We have the following sequence diagram of the standard flow:

![flow1](https://github.com/user-attachments/assets/d60d7c4b-50f9-4292-a49d-e6386c920f12)

<br>

* Creating and configuring a client in keycloak: only the standard flow needs to be specified to make redirections

![client](https://github.com/user-attachments/assets/b833c158-afef-4fd6-a357-655509c38eec)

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

