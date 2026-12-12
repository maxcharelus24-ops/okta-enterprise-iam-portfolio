
# Enterprise Identity & Access Management – Okta

## Project Overview

A hands-on enterprise Identity and Access Management (IAM) project designed to simulate a fictional organization, BlueCore Security.

This project demonstrates Microsoft Entra ID and Okta integration, automated identity provisioning, centralized authentication policies, application federation, access enforcement, and identity lifecycle management.

## Technologies Used

- Okta Identity Platform
- Microsoft Entra ID
- Microsoft Graph PowerShell
- Okta REST API
- SAML 2.0
- OpenID Connect (OIDC)
- OAuth 2.0 Authorization Code Flow with PKCE
- SCIM 2.0
- Python, Flask, and Authlib
- Cloudflare Tunnel
- Windows 11 and VirtualBox

## Enterprise Identity Architecture

Microsoft Entra ID serves as the source directory for scripted user and group provisioning into Okta using Microsoft Graph PowerShell and the Okta REST API.

Okta provides centralized authentication, group-based application access, MFA enforcement, and automated downstream application provisioning.

Custom Python applications simulate enterprise service providers and downstream identity systems.

| Component | Function |
|---|---|
| Microsoft Entra ID | Source identity directory |
| Microsoft Graph PowerShell | Identity retrieval and automation |
| Okta | Centralized identity and access management |
| SAML 2.0 | Application federation and single sign-on |
| OIDC | Modern application authentication |
| SCIM 2.0 | Automated downstream identity provisioning |
| Cloudflare Tunnel | Temporary HTTPS connectivity for SCIM |

---

## Phase 1 – Identity Integration and Automation

### 1. Automated Group Provisioning

Retrieved departmental security groups from Microsoft Entra ID and provisioned corresponding groups in Okta using PowerShell and REST API automation.

![Automated Group Provisioning](screenshots/01-Entra-to-Okta-Automated-Group-Provisioning.png)

### 2. Automated User Provisioning

Retrieved fictional employee identities from Microsoft Entra ID and created corresponding Okta user accounts through API-based automation.

![Automated User Provisioning](screenshots/02-Entra-to-Okta-Automated-User-Provisioning.png)

### 3. Automated Group Membership

Assigned employees to their corresponding departmental security groups and the organization-wide employee group, establishing a foundation for group-based access management.

![Automated Group Membership](screenshots/03-Entra-to-Okta-Automated-Group-Membership.png)

---

## Phase 2 – Authentication and Access Security

### 4. Employee MFA Enrollment Policy

Configured a dedicated authenticator enrollment policy requiring employees to enroll in Okta Verify and maintain password authentication.

![Employee MFA Enrollment Policy](screenshots/04-Okta-Employee-MFA-Enrollment-Policy.png)

### 5. Group-Based Application Authentication Policy

Implemented a centralized application authentication policy with separate security requirements for executive and standard employee groups.

Executive authentication rules require phishing-resistant MFA, while standard employees are subject to multi-factor authentication requirements.

![Group-Based Application Authentication Policy](screenshots/05-Okta-Group-Based-Application-Authentication-Policy.png)

### 6. Employee MFA Enrollment Enforcement

Validated MFA enrollment enforcement by authenticating as a fictional employee and completing the required authenticator enrollment process.

![Employee MFA Enrollment Enforcement](screenshots/06-Okta-Employee-MFA-Enrollment-Enforcement.png)

---

## Phase 3 – SAML 2.0 Application Federation

### 7. Successful SAML Single Sign-On

Developed a custom Python-based SAML service provider and integrated it with Okta as the identity provider.

Successfully authenticated an assigned employee and validated the signed SAML assertion.

![Successful SAML SSO Authentication](screenshots/07-Okta-SAML-SSO-Successful-Authentication.png)

### 8. Authentication and System Log Verification

Reviewed Okta System Logs to validate successful application authentication and MFA events, demonstrating authentication monitoring and audit visibility.

![System Log and MFA Verification](screenshots/08-Okta-System-Log-MFA-and-SAML-Verification.png)

### 9. Executive Phishing-Resistant Authentication Policy

Validated that an executive employee's authentication request matched the dedicated phishing-resistant MFA policy.

Reviewed Okta System Logs to confirm evaluation of the appropriate authentication rule.

![Executive Phishing-Resistant Policy Evaluation](screenshots/09-Okta-Executive-Phishing-Resistant-Policy-Evaluation.png)

### 10. Unauthorized Application Access Denied

Removed an employee's group-based application assignment and attempted authentication.

Verified that Okta denied application access because the employee was no longer assigned to the application.

![Unauthorized Application Access Denied](screenshots/10-Okta-Unauthorized-Application-Access-Denied.png)

---

## Phase 4 – OpenID Connect Authentication

### 11. Authorization Code Flow with PKCE

Developed a custom Python web application using Flask and Authlib to demonstrate modern identity federation through OpenID Connect.

Implemented:

- OAuth 2.0 Authorization Code Flow
- Proof Key for Code Exchange (PKCE) using S256
- State and nonce validation
- ID token signature and claims validation
- Secure client credential handling through environment variables
- Authenticated employee identity claims

Successfully authenticated an assigned employee through Okta and validated the resulting identity token.

![OIDC Authorization Code with PKCE Authentication](screenshots/11-Okta-OIDC-Authorization-Code-PKCE-Authentication.png)

---

## Phase 5 – SCIM 2.0 and Identity Lifecycle Management

### 12. SCIM API Integration

Developed a custom SCIM 2.0 endpoint using Python and Flask to simulate a downstream enterprise application.

Configured bearer token authentication and established temporary HTTPS connectivity through Cloudflare Tunnel.

Integrated the endpoint with Okta to support automated user creation, attribute synchronization, and account deactivation.

![SCIM API Integration Configuration](screenshots/12-Okta-SCIM-API-Integration-Configuration.png)

### 13. Joiner – Automated User Provisioning

Assigned an employee to the SCIM-integrated application in Okta.

Verified that Okta automatically created the corresponding downstream user account without manual intervention.

The downstream account was created with an active status.

![SCIM Automated User Provisioning](screenshots/13-Okta-SCIM-Automated-User-Provisioning.png)

### 14. Mover – Employee Attribute Synchronization

Updated an employee's job title within Okta to simulate an internal promotion.

Verified that the updated employee attribute automatically synchronized to the downstream SCIM application.

![SCIM Employee Attribute Synchronization](screenshots/14-Okta-SCIM-Employee-Attribute-Synchronization.png)

### 15. Leaver – Automated User Deactivation

Removed the employee's application assignment in Okta to simulate application-level offboarding.

Verified that Okta automatically updated the downstream account status to inactive, demonstrating automated application deprovisioning.

![SCIM Automated User Deactivation](screenshots/15-Okta-SCIM-Automated-User-Deactivation.png)

---

## Security Practices

- Dedicated fictional enterprise lab environment
- Group-based application access management
- Multi-factor authentication enforcement
- Phishing-resistant authentication policy configuration
- Signed SAML assertion validation
- OIDC ID token validation
- PKCE, state, and nonce protection
- Bearer token authentication for SCIM requests
- Application credentials stored in environment variables
- Temporary API token revocation
- OIDC client secret rotation
- Temporary HTTPS tunnel termination

## Implementation Results

| Capability | Result |
|---|---|
| Entra ID to Okta group provisioning | Successful |
| Entra ID to Okta user provisioning | Successful |
| Automated group membership | Successful |
| Employee MFA enrollment | Successful |
| Executive authentication policy evaluation | Successful |
| SAML 2.0 single sign-on | Successful |
| Unauthorized application access denial | Successful |
| OIDC authentication with PKCE | Successful |
| SCIM API integration | Successful |
| Joiner – Account creation | Successful |
| Mover – Attribute synchronization | Successful |
| Leaver – Application account deactivation | Successful |

## Skills Demonstrated

- Enterprise Identity and Access Management
- Microsoft Entra ID and Okta administration
- Identity provisioning automation
- PowerShell and REST API integration
- Group-based access control
- Authentication policy engineering
- SAML and OIDC application integration
- SCIM provisioning and deprovisioning
- Identity lifecycle management
- Authentication troubleshooting
- Security monitoring and audit log analysis
- Credential and secret management

## Lab Disclaimer

BlueCore Security is a fictional organization created for technical training and portfolio demonstration. All employee identities are fictional.

Entra ID to Okta provisioning was implemented through scripted API automation rather than native continuous directory synchronization.

The custom SAML, OIDC, and SCIM applications are educational implementations and are not intended for production deployment.
