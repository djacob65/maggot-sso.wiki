## Purpose

* Implement [Single Sign-On](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) authentication by integrating an external LDAP-based identity provider. Example with INRAE ​​pre-production.

<br>

**Note** : We assume you have an internet domain name that can be found with a DNS lookup. Likewise, we assume that you have up-to-date SSL certificates corresponding to your internet domain name.

<br>

## Implementation

* Regarding the choice of software (Nginx and Keycloak) as well as a large part of their configuration, we will rely almost entirely on the elements described in the previous wiki page. In the remainder of this document, only additions or modifications to the configuration will be discussed.

* There are two ways to implement authentication based on an external identity provider: either we use a local identity provider to which we connect another external identity provider, or we use only the external identity provider.
<br>

<hr>

### LDAP INRAE ​​(pre-production) connected as an external identity provider

In this approach:

* The external Identity Provider manages the authentication attributes (i.e. associated with OIDC scopes)
* The local Identity Provider (Keycloak) manages access and therefore must set the authorization attributes specific to each user (groups, roles and other entities). Keycloak acts as multiple identity providers in a single domain.

![image](https://github.com/user-attachments/assets/7fa6b4e0-ccdb-4fa1-b2f2-14df9ee0c40e)

<br>

* **keycloak** : First step, we add an Identity Provider of type "OpenID Connect v1.0" and we give it a name, here "INRAE Preprod".

![image](https://github.com/user-attachments/assets/4cef3e0d-3744-4fd2-9a3e-c2291da33e69)

<br>

* **keycloak** : Then we parametrize as follow :

![image](https://github.com/user-attachments/assets/5dc68463-233a-44f3-a1c9-47e6719d9c00)

![image](https://github.com/user-attachments/assets/d86e5df7-9932-44ee-8787-6692b1501658)

![image](https://github.com/user-attachments/assets/693bfa76-d0a2-41a8-8f38-cf9bb87a2cb0)

<br>

* **keycloak** : If not done we add a valid redirect URL to the 'maggot' client 

![image](https://github.com/user-attachments/assets/9c017c5e-b862-40c8-ad26-083909a19f62)

<br>

* **nginx** : In the configuration file **_nginx_ssl.conf_** must correspond to the information to be put in the HTTP header. In particular the Identifier Provider Name as **_KEYCLOAK_** and also the access token.

![image](https://github.com/user-attachments/assets/5c582dd7-c37c-4adb-84a7-e7493aa80a4f)

<br>

* **Maggot** : In the configuration file **_web/inc/config/config.inc_** must match the name of the admin group in the **_ADMINGROUP_** variable. This is to determine which keycloak role gives access in administrator mode.

![image](https://github.com/user-attachments/assets/ea55d051-ec35-4a75-baff-1a7018008033)

<br>

* Fig1

![image](https://github.com/user-attachments/assets/11b9a366-466b-4f0f-9200-58a2b1b5a79e)

<br>

* Fig3

![image](https://github.com/user-attachments/assets/cd830c78-c79b-4334-af68-f3f4d03273e5)

<br>

* Fig6

![image](https://github.com/user-attachments/assets/fe984054-43ba-4192-90f4-640fee0c2cc5)

<br>

* Fig7

![image](https://github.com/user-attachments/assets/268761ac-4b99-48e5-8d63-aa4bbdcf4639)

<br><br>

<hr>

### LDAP INRAE (preproduction) as a unique Identity provider

* based on [LemonLDAP](https://lemonldap-ng.org/documentation/latest/)

In this approach, the external Identity Provider 

* manages access and therefore must set the authorization attributes specific to each user (i.e. groups, roles and other entities; e.g. supannEntiteAffectation scope)

* manages the authentication attributes (i.e. associated with OIDC scopes) 

<br><br>

## Documentation

* [How to Connect to an External Identity Provider Using OIDC](https://documentation.cloud-iam.com/resources/keycloak-authentications/identity-provider-oidc.html) - [Ref Doc](https://wjw465150.gitbooks.io/keycloak-documentation/content/server_admin/topics/identity-broker/oidc.html)
* [How to Connect to an External Identity Provider Using SAML](https://www.ibm.com/docs/en/manta-data-lineage?topic=management-how-connect-external-identity-provider-using-saml) - [Ref Doc](https://wjw465150.gitbooks.io/keycloak-documentation/content/server_admin/topics/identity-broker/saml.html)

#### INRAE

* Ariane Service: [Single and secure authentication for web applications](https://ariane.inrae.fr/block?id=ariane_sc_cat_item&sys_id=5c4c1b7a37d002006da398a543990ed2)



