<center>

![image](https://inrae.github.io/pgd-mmdt/images/logo.png)

## Welcome to the wiki pages of Maggot-SSO

**Daniel Jacob, INRAE, 2025**

<br>

Adding a Single Sign-On (SSO) layer on top of Maggot offers several advantages, including an improved user experience and enhanced security. With SSO, the user authenticates once to access multiple services, which simplifies credential management and reduces the risks associated with password proliferation. Authentication is handled centrally by the SSO layer (e.g., via OpenID Connect), while Maggot application remains responsible for managing authorizations—that is, determining what the user is allowed to do once logged in. This separation improves modularity, facilitates integration with other systems, and strengthens overall access control.

There are different ways to implement SSO authentication depending on the system’s needs and architecture. One option is to use an identity and access management solution like Keycloak, which can serve as the central authentication provider (see [Single-Sign-On](../Single-Sign-On)). Alternatively, the application can delegate authentication to an external identity portal — such as INRAE ​​authentication portal. This flexibility allows organizations to integrate seamlessly with existing identity infrastructures while maintaining control over user access and permissions within the application (see [SSO-and-INRAE-Portal](../SSO-and-INRAE-Portal)).
<br>
<br>

![image](https://github.com/user-attachments/assets/688b053a-7609-4d90-93cf-9d86e72b5199)

</center>