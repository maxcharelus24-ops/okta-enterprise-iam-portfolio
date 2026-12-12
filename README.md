# Enterprise Identity & Access Management – Okta

## Project Overview

A hands-on enterprise Identity and Access Management (IAM) lab designed to simulate a fictional organization, BlueCore Security.

This project demonstrates the integration of Microsoft Entra ID and Okta, centralized authentication policies, automated identity provisioning, application federation, and identity lifecycle management.

## Technologies Used

- Okta Identity Platform
- Microsoft Entra ID
- Microsoft Graph PowerShell
- Okta REST API
- SAML 2.0
- OpenID Connect (OIDC)
- OAuth 2.0 Authorization Code Flow with PKCE
- SCIM 2.0
- Python and Flask
- Cloudflare Tunnel
- Windows 11 and VirtualBox

## Implemented Capabilities

| Capability | Implementation |
|---|---|
| Identity integration | Microsoft Entra ID and Okta |
| Identity automation | PowerShell and REST API provisioning |
| Access management | Departmental security groups |
| Authentication | Centralized MFA policies |
| Executive security | Phishing-resistant MFA policy |
| Application federation | SAML 2.0 SSO |
| Modern authentication | OIDC with PKCE and ID token validation |
| Access enforcement | Unauthorized application access denial |
| Automated provisioning | SCIM 2.0 |
| Identity lifecycle | Joiner, Mover, Leaver workflows |

## Enterprise Identity Architecture

Microsoft Entra ID serves as the source directory for scripted user and group provisioning into Okta.

Okta provides centralized authentication, group-based application assignments, MFA enforcement, and automated downstream application provisioning.

Custom Python applications demonstrate SAML, OIDC, and SCIM integrations.

## Project Modules

### 01 – Identity Integration and Automation

- Microsoft Graph PowerShell integration
- Okta REST API authentication
- Automated user and group creation
- Departmental group membership management

### 02 – Authentication and Access Security

- Employee MFA enrollment
- Group-based authentication policies
- Executive phishing-resistant MFA policy
- Application access enforcement

### 03 – SAML 2.0 Application Federation

- Custom SAML service provider
- Okta identity provider configuration
- Signed SAML assertion validation
- Employee authentication and unauthorized access testing

### 04 – OpenID Connect Authentication

- Custom OIDC web application
- Authorization Code Flow with PKCE
- State and nonce validation
- ID token validation and identity claims

### 05 – SCIM 2.0 and Identity Lifecycle Management

- Custom SCIM provisioning endpoint
- Bearer token authentication
- Secure HTTPS connectivity
- Automated employee account creation
- Employee attribute synchronization
- Automated application-level account deactivation

## Security Practices

- Dedicated fictional enterprise environment
- Group-based access management
- Environment variables for application credentials
- Temporary API token revocation
- Client secret rotation
- Temporary HTTPS tunnel termination
- Separation of authentication and provisioning workflows

## Project Outcomes

Successfully demonstrated enterprise IAM workflows across Microsoft Entra ID and Okta, including application federation, authentication policy enforcement, automated identity provisioning, and downstream identity lifecycle management.

## Lab Disclaimer

BlueCore Security is a fictional organization created for technical training and portfolio demonstration. All employee identities are fictional. Custom applications are educational implementations and are not intended for production deployment.
