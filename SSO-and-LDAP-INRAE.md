## Purpose

* Implement [Single Sign-On](https://en.wikipedia.org/wiki/Single_sign-on) (SSO) authentication by integrating an external LDAP-based identity provider. Example with INRAE ​​pre-production.

<br>

**Note** : We assume you have an internet domain name that can be found with a DNS lookup. Likewise, we assume that you have up-to-date SSL certificates corresponding to your internet domain name.

<br>

## Implementation

* Regarding the choice of software (Nginx and Keycloak) as well as a large part of their configuration, we will rely almost entirely on the elements described in the previous wiki page. In the remainder of this document, only additions or modifications to the configuration will be discussed.

*There are two ways to implement authentication based on an external identity provider: either we use a local identity provider to which we connect another external identity provider, or we use only the external identity provider.

<br>

### LDAP INRAE ​​(pre-production) connected as an external identity provider

* Use Keycloak as a multiple Identity Providers in one realm

<br><br>

### LDAP INRAE (preproduction) as a unique Identity provider

* based on [LemonLDAP](https://lemonldap-ng.org/documentation/latest/)



