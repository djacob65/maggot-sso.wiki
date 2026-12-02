## Purpose

* Implement a [Single Sign-On](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) solution for authentication via an external authentication portal.
Example with the INRAE ​​authentication portal in pre-production (INRAE ​​Portal for short)

<br>

**Note** : We assume we have an internet domain name that can be found with a DNS lookup. Likewise, we assume that we have up-to-date SSL certificates corresponding to our internet domain name (see [getssl](https://github.com/djacob65/maggot-sso/tree/main/getssl)).

<br>

## Implementation

* Regarding the choice of software (Nginx and Keycloak) as well as a large part of their configuration, we will rely almost entirely on the elements described in the [previous section](https://github.com/djacob65/maggot-sso/wiki/Single-Sign-On). In the remainder of this document, only additions or modifications to the configuration will be discussed.

* In this document, "_external_" means that the identity provider is not managed by us but by an external instance; unlike the so-called "_local_" identity provider that we have installed (most often on the same nginx server) and with which we have administrator access.

* We need to edit the [run](https://github.com/djacob65/maggot-sso/blob/main/run), then adapt parameters, especially check that there are the right ports i.e **_443_** for **_Nginx_** and **_8443_** for **_Keycloak_**.

* There are two ways to implement authentication based on an external Identity Provider (IdP): we use **_1_**) either a local IdP acting as an _Identity Broker_ to which we connect another external IdP, or **_2_**) only the external IdP, as shown below :

<img width="863" height="536" alt="image" src="https://github.com/user-attachments/assets/d64ac958-bf46-402a-a052-f96db271a3c6" />

* To distinguish the two flows, a label of the origin of the flow (**_IP_NAME_**) is added to the HTTP header when transmitting access information to the application (_4, blue_ and _8, brown_).
* In both cases, Identity Providers manage _authentications_ i.e checking of the user identity, and the application (here _Maggot_) must manage _authorisations_ (who has access to what).
* In the case of _Maggot_, a dedicated script for checking the authorisations has been added (see [web/inc/functions/auth.inc](https://github.com/inrae/pgd-mmdt/blob/main/web/inc/functions/auth.inc)).


<br>

<hr>

### 1 - INRAE Portal ​​(pre-production) via an Identity Broker

In this approach:

* Keycloak acts as an Identity Broker i.e. it acts as an intermediary between the user and the Identity Provider. This allows Keycloak to integrate federated authentication.
* The external Identity Provider manages the authentication attributes (i.e. associated with OIDC scopes)
* The local Identity Broker (Keycloak) allows us to set the authorization attributes specific to each user (groups, roles and other entities).

<br>

We need to edit the [run](https://github.com/djacob65/maggot-sso/blob/main/run) file, then choose the right nginx configuration file, i.e [nginx_ssl.conf](https://github.com/djacob65/maggot-sso/blob/main/nginx/nginx_ssl.conf)

   ```bash
   # NGINX configuration file
   NGINX_CONF=nginx_ssl.conf 
   ```

<br>

* **keycloak** : First step, we add an Identity Provider of type "**_OpenID Connect v1.0_**" and we give it a name, here "**_INRAE Preprod_**".

![image](https://github.com/user-attachments/assets/4c73c336-2496-4fb8-a7a7-ff338597d5a2)

<br>

* **keycloak** : Then we parametrize as follow :

![image](https://github.com/user-attachments/assets/bd1c5e46-13d9-4a6a-93c2-c1ab9ec5972e)

<br>

* **keycloak** : If not done we add a valid redirect URL to the '**_maggot_**' client 

![image](https://github.com/user-attachments/assets/3141a578-0d6a-4f33-a444-0d7135a02bfc)

<br>

* **nginx** : In the configuration file **nginx/lua/maggot.lua**, IP Name must be defined as **KEYCLOAK**.

    <img width="942" height="343" alt="image" src="https://github.com/user-attachments/assets/d8e8985e-f670-49fe-8144-4db6faa96d67" />

<br>

* **Maggot** : In the configuration file **_web/inc/config/config.inc_** the admin group must be defined in the **_ADMINGROUP_** variable. This is to determine which keycloak role gives access in administrator mode.

    <img width="544" height="158" alt="image" src="https://github.com/user-attachments/assets/bda88a25-0d64-4f7c-9cd8-7e4064fd7308" />

<br>

* **User's web browser** : Once the configuration is complete, we must restart all dockers. An overview of the authentication/authorization process is given below:

![image](https://github.com/user-attachments/assets/0a9fb0d8-5441-436a-80cf-a6e7542adf17)

<br>

* **User's web browser** : Header information (defined in the nginx configuration file) is provided to Maggot to determine access rights, primarily based on the role set in the keycloak configuration.

![image](https://github.com/user-attachments/assets/12bfa133-08f7-4b70-b0d8-c0e188fb4033)

<br>

* **User's web browser** : Flowchart showing the sequences for determining access rights in Maggot. Correspondingly, the information is provided in the browser console when the **_DEV_** option has been set to 1 in the Maggot configuration file (**_web/inc/config/config.inc_**).

![image](https://github.com/user-attachments/assets/07d547fe-8e3a-40c2-a600-ddc924c10291)

<br>

* When connecting via the external identity provider, the user was created in the Keycloak database if it didn't already exist. However, at this point, no role was assigned to it. This is why the information in parentheses remained empty. If, for example, we assign the 'admin' role to this newly created user, then we can retrieve this information from the token, which will be used by Maggot to set access rights.

![image](https://github.com/user-attachments/assets/bab0dca6-9129-4f58-98e7-b59cf33afa6d)

<br>

* **keycloak** : We can optionally set a default role to assign to each new user in Keycloak by setting default roles for a client in a realm. The figure below shows how to proceed :

![image](https://github.com/user-attachments/assets/ff46db91-c5d0-43a2-a664-df18945f9dfd)

<br><br>

<hr>

### 2 - INRAE Portal (preproduction) as a unique Identity provider

* based on [LemonLDAP](https://lemonldap-ng.org/documentation/latest/)

In this approach, we do not need keycloak. Indeed the external Identity Provider (IdP) :

* manages access and therefore must set the authorization attributes specific to each user (i.e. groups, roles and other entities; e.g. supannEntiteAffectation scope)

* manages the authentication attributes (i.e. associated with OIDC scopes) 

**Note**: 

* Instead of the `run` script, we should use the `run2` script, which launches only the proxy server (i.e., the Nginx Docker container).
* When requesting the creation of access to the SSO layer from the authentication portal administrators, you must specify the addition of the `preferred_username` and `supannEntiteAffectation` attributes.

<br>

We need to edit the [run2](https://github.com/djacob65/maggot-sso/blob/main/run2) file, then choose the right nginx configuration file, i.e [nginx_ssl_inrae.conf](https://github.com/djacob65/maggot-sso/blob/main/nginx/nginx_ssl_inrae.conf)

   ```bash
    # NGINX configuration file
    NGINX_CONF=nginx_ssl_inrae.conf 
   ```

<br>

* **_nginx_** : In the configuration file **nginx/lua/maggot_inrae.lua** 
    * **discovery**, **_client_id_** and **_client_secret_** must have been provided by the administrator of the external IdP
    * The **_scope_** field, besides standard scopes like '_openid_', '_profile_' and '_email_' can contain other specific scopes, e.g '_supannEntiteAffectattion_' that allows us to retrieve administrative affectation information.
    * **_IP Name_** must be defined as **_INRAE_PREPROD_**. <br><br>

    <img width="952" height="212" alt="image" src="https://github.com/user-attachments/assets/ef148698-e846-4532-b24b-da1c31790ff0" />

* **_Maggot_** : In the configuration file **_web/inc/config/config.inc_** 
    * the admin group must be defined in the **_ADMINGROUP_** variable. 
    * the **_ADMINUSERS_** array defines the list of users having the admin rights. Indeed, unlike the previous scenario where Keycloak allows us to define a specific role corresponding to that of administrator, this possibility is not offered with an external IdP. Only information concerning the location and administrative assignment of users is returned to us.
    * the **_AUTH_IP_** array must have an entry for each IdP name, e.g "INRAE_PREPROD". This is because the access token returned by LemonLDAP only contains the standard OIDC attributes. Therefore, a specific query is required to retrieve other attributes. For each IdP name, we need to define
        1. the oauth2-compliant 'userinfo' URL,
        2. the scope allowing us to retrieve certain information on which we will define access permissions,
        3. and possibly an array of items restricting access, e.g the INRAE unit number.<br><br>

        <img width="1012" height="213" alt="image" src="https://github.com/user-attachments/assets/6f3840c1-f94b-4c23-9bf1-b3b5af41c80b" />

* **User's web browser** : Once the configuration is complete, we must restart all dockers. An overview of the authentication process is given below:

![image](https://github.com/user-attachments/assets/674a6ec0-8538-48e5-8c57-571262b1fcbf)

<br>

* **User's web browser** : Header information (defined in the nginx configuration file) is provided to Maggot to determine authentication rights, primarily based on some attributes provided by the external IdP.

![image](https://github.com/user-attachments/assets/2e37d349-6161-41e5-963f-0b4b77e07051)

<br>

* **User's web browser** : Flowchart showing the sequences for determining access rights in Maggot. Correspondingly, the information is provided in the browser console when the **_DEV_** option has been set to 1 in the Maggot configuration file (**_web/inc/config/config.inc_**).

![image](https://github.com/user-attachments/assets/67f8866b-3d9e-4d2d-9337-6e1167386f59)

<br><br>

## Documentation

* [How to Connect to an External Identity Provider Using OIDC](https://documentation.cloud-iam.com/resources/keycloak-authentications/identity-provider-oidc.html) - [Ref Doc](https://wjw465150.gitbooks.io/keycloak-documentation/content/server_admin/topics/identity-broker/oidc.html)
* [How to Connect to an External Identity Provider Using SAML](https://www.ibm.com/docs/en/manta-data-lineage?topic=management-how-connect-external-identity-provider-using-saml) - [Ref Doc](https://wjw465150.gitbooks.io/keycloak-documentation/content/server_admin/topics/identity-broker/saml.html)

#### INRAE (Intranet)

* Ariane Service: [Single and secure authentication for web applications](https://ariane.inrae.fr/block?id=ariane_sc_cat_item&sys_id=5c4c1b7a37d002006da398a543990ed2)

* Technical documentation : https://am.wiki.inrae.fr/doku.php?id=public:corpus:protocole:oidc:informationtechnique:start

* List of attributes : https://test-saml.recette.inrae.fr/prod/

#### LemonLDAP

* https://lemonldap-ng.org/documentation/latest/presentation.html
* https://blog.raspot.in/fr/blog/installation-et-configuration-de-base-de-la-solution-sso-lemonldap-ng

#### Nginx / lua

* https://github.com/openresty/lua-nginx-module
* https://github.com/zmartzone/lua-resty-openidc





