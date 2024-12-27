# OAuth 2.0
OAuth 2.0, which stands for "Open Authorization", is a standard designed to allow a website or application to access resources hosted by other web apps on behalf of a user.

## OAuth2.0 Roles
- Resource Owner: The user or system that owns the protected resources and can grant access to them.
- Client: The client is the system that requires access to the protected resources. To access resources, the Client must hold the appropriate Access Token.
- Authorization Server: This server receives requests from the Client for Access Tokens and issues them upon successful authentication and consent by the Resource Owner. The authorization server exposes two endpoints: the Authorization endpoint, which handles the interactive authentication and consent of the uesr, and the Token endpoint, which is involved in a machine to machine interaction.
- Resource Server: A server that protects the user's resources and receives access request from the Client. It accepts and validates an Access Token from the Client and returns the appropriate resources to it.

## Obtaining Authorization
OAuth defines four grant types: authorization code, implicit, resource owner password credentials, and client credentials.

- Authorization Code Grant

![image](https://github.com/user-attachments/assets/2822b4f0-6cd3-415d-a1f8-43e1756452ed)

- Implicit Grant

![image](https://github.com/user-attachments/assets/6f09e585-79d2-45af-aaa0-463abaa97b59)

- Resource Owner Password Credentials Grant

![image](https://github.com/user-attachments/assets/57d1cbfb-4a25-4b0d-b578-2005629ce63f)

- Client Credentials Grant

![image](https://github.com/user-attachments/assets/810e9bd3-e4e5-4588-8e37-cb93af5f24ba)

# OpenID Connect
OpenID Connect or OIDC is an identity protocol that utiizes the authroization and authentication mechanisms of OAuth 2.0. You can use OIDC to enable single sign-on (SSO) between your OAuth-enabled applications by using a security token called ID token.

## How Does OpenID Connect Fit with OAuth 2?
OIDC utilizes OAuth 2.0 as an underlying protocol. The principal extensions are a special scope value ("openid"), the use of an extra token (the ID Token, which encapsulates the identify claims in JSON format), and the emphasis on authentication rather than authorization. Also, in OIDC, the term "flow" is used in place of OAuth2 "grant".