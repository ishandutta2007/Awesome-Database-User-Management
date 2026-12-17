# Awesome-Database-User-Management

## Top Database User Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Database User Provisioning, RBAC/ABAC, Ephemeral Credentials, SSO/OIDC Federation & Privileged Access Management*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database User Management**. These tools centralize user authentication, enforce fine-grained Role-Based and Attribute-Based Access Control (RBAC/ABAC), automate ephemeral just-in-time (JIT) credential issuance, synchronize identities via SSO/OIDC/LDAP, and govern user lifecycle deprovisioning across relational, NoSQL, and cloud-native databases.



**Examples** include MongoDB User Management, Okta, Microsoft Entra ID, JumpCloud, Teleport, StrongDM, Cyral, Auth0, SailPoint, and Rippling (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, dynamic database credential engines, identity-aware database proxies, declarative role-as-code management, and open Identity Providers — ideal for DBAs, security engineers, IAM architects, and DevOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID](https://microsoft.com)** | Cloud-based identity and directory service offering native passwordless authentication, managed identities, and conditional access policies for Azure SQL, PostgreSQL, MySQL, and Cosmos DB. | **$7.00/user/month** (Entra ID P1, billed annually; P2 at $10/user/mo). | **Free forever:** $0/mo; basic user/group management, SSO for Azure/M365, and tenant-wide MFA via Security Defaults (no Conditional Access or PIM; External ID free up to 50,000 MAUs/mo). | **~$3.14T** market cap; **$331.84B** FY26 revenue |
| **[Okta Workforce Identity Cloud](https://okta.com)** | Enterprise Identity and Access Management (IAM) platform providing SSO, MFA, OIDC token federation, and automated user lifecycle provisioning for cloud databases and access proxies. | **$6.00/user/month** (Starter Plan, billed annually; $1,500 annual minimum spend). | **30-day free trial:** Full Workforce Identity evaluation (typically up to 100 test users; no permanent free tier). | **~$34B–$38B** market cap; **$2.92B** FY26 revenue |
| **[Auth0 (by Okta)](https://auth0.com)** | Developer-centric authentication and authorization platform providing OAuth 2.0, OIDC, machine-to-machine tokens, and custom claims for securing database APIs and developer workspaces. | **$35/month** (B2C Essentials, up to 500 MAUs) or **$150/month** (B2B Essentials, up to 500 MAUs). | **Free forever:** Up to **25,000 MAUs**, 1 custom domain, 5 organizations, 1 enterprise connection, 1-day log retention, and 2 req/sec Management API cap. | **~$34B–$38B** parent (Okta) market cap; **$2.92B** FY26 revenue |
| **[MongoDB Atlas Database User Management](https://mongodb.com)** | Managed identity and access control system for MongoDB supporting SCRAM-SHA-256, X.509 certificates, AWS IAM federation, OIDC/OAuth 2.0 workforce identity, and custom role-based privileges. | **~$0.011/hour** (~$8–$30/mo Flex Tier); Dedicated M10+ starts at **$0.08/hour** (~$57+/mo). | **Free forever (M0):** 512 MB storage, 100 ops/sec, 500 concurrent connections, 10 GB in/out per 7 days, 1 cluster/project, pauses after 30 days of inactivity. | **~$18B–$27B** market cap; **$2.46B** FY26 revenue |
| **[Rippling IT & Identity Management](https://rippling.com)** | Unified workforce directory that automatically provisions and revokes database roles, SSO app assignments, and SSH/database proxy permissions based on HR role changes. | **$8/employee/month** base platform + **$40/mo** base fee + **~$6+/user/month** for IT/IAM add-on. | **No public free tier or self-serve trial:** Sales-led demo only (eligible VC-backed US startups may qualify for up to 6 months free via Startup Program). | **$16.8B** valuation (Series G); **$1B+** ARR |
| **[SailPoint Identity Security Cloud](https://sailpoint.com)** | Enterprise Identity Governance and Administration (IGA) platform automating database access certifications, separation-of-duties (SoD) checks, and role mining. | **~$6–$9/identity/month** (Business tier est.; ~$75,000/year typical minimum enterprise spend). | **No public free tier or self-serve trial:** Requires enterprise/partner tenant or SailPoint Developer Community ambassador qualification (400+ contribution points). | **~$13.8B–$14.2B** market cap; **~$1.16B** FY26 revenue |
| **[JumpCloud](https://jumpcloud.com)** | Open directory platform unifying cloud LDAP, RADIUS, SSO, and user lifecycle management to centrally authenticate engineers across Linux servers and database environments. | **$9/user/month** (Device Mgmt, billed annually) or **$11/user/month** (SSO, billed annually). | **30-day free trial:** Full platform evaluation for new accounts (legacy "Free for 10 users & 10 devices" tier discontinued for signups after Feb 1, 2024). | **~$2.6B** valuation (Series F); **$150M–$200M+** est. revenue |
| **[Teleport (Enterprise / Cloud)](https://goteleport.com)** | Identity-native infrastructure access plane replacing static database usernames and passwords with short-lived X.509 certificates, SSO integration, and granular role mappings. | **~$50,000/year** starting enterprise contracts (25-user minimum; custom quote by MAUs & protected resources). | **14-day free trial:** Auto-provisioned, full-featured Teleport Enterprise Cloud tenant (`*.teleport.sh`). | **$1.1B** valuation (Series C); **~$27M+** est. ARR |
| **[StrongDM](https://strongdm.com)** | Zero-trust Privileged Access Management (PAM) platform connecting IdPs (Okta, Entra ID, Google Workspace) directly to databases for automated user onboarding, temporary access grants, and instant offboarding. | **~$50–$70/user/month** (historical entry-level, billed annually, 10–20 seat minimum; now custom quote). | **14-day free trial:** Proof-of-concept evaluation period available upon request via sales (no self-serve signup). | **~$16M** pre-acq est. revenue (acquired by Delinea, **$400M+** ARR, Mar 2026) |
| **[Cyral](https://cyral.com)** | Stateless database security and access governance control plane enforcing SSO-backed identity mapping, dynamic role assignment, and fine-grained policy checks without modifying database user tables. | **$50/month** starting paid tier (Professional tiers scale from ~$525/DB/month). | **Free forever (basic):** $0/mo limited to 1 user with unlimited databases for discovery; **14-day free trial** for On-Call Access Management. | **$25M** acquisition price (acquired by Varonis, Mar 2025) |



## Open-Source GitHub Projects



- **[OpenBao](https://github.com)**  

  Linux Foundation-backed open-source secrets engine that dynamically generates short-lived, unique database users and passwords on demand and automatically revokes them when leases expire.



- **[Teleport (Community Edition)](https://github.com)**  

  Open-source identity-aware access proxy supporting PostgreSQL, MySQL, MongoDB, CockroachDB, and Redis with SSO login, short-lived certificates, and RBAC.



- **[Keycloak](https://github.com)**  

  Flagship open-source Identity and Access Management (IAM) server supporting OAuth 2.0, OIDC, SAML, and LDAP federation to manage users and groups for database proxies and GUIs.



- **[Authentik](https://github.com)**  

  Modern, flexible open-source Identity Provider (IdP) supporting OAuth2/OIDC, SAML, LDAP, and SCIM for centralizing database proxy authentication and user lifecycle workflows.



- **[Boundary (HashiCorp)](https://github.com)**  

  Open-source identity-based access controller providing audited, just-in-time user sessions to private databases without sharing static credentials or exposing network endpoints.



- **[pg_ldap_sync](https://github.com)**  

  Open-source utility for synchronizing users, groups, and role memberships from LDAP or Active Directory directly into PostgreSQL database roles.



- **[ldap2pg](https://github.com)**  

  Declarative command-line tool written in Go that synchronizes PostgreSQL roles, privileges, and default permissions from YAML configurations and LDAP directories.



- **[Percona PAM Authentication Plugin (Percona Server)](https://github.com)**  

  Open-source Pluggable Authentication Module (PAM) plugin allowing MySQL and Percona Server to authenticate database users against Linux PAM, LDAP, Kerberos, and 2FA systems.



- **[Infisical](https://github.com)**  

  Open-source secrets management platform featuring dynamic database credential leases, automated password rotation, and role-based team access controls.



- **[Apache Ranger](https://github.com)**  

  Centralized open-source security framework providing fine-grained user and group access policies, dynamic column masking, and row-level filtering across data platforms.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF declarative policy engine used to evaluate user roles, JWT claims, and fine-grained database authorization rules in real time.



- **[Cerbos](https://github.com)**  

  Open-source, stateless authorization engine enabling fine-grained role-based and attribute-based access control (RBAC/ABAC) policies for database queries and user roles.



- **[SpiceDB](https://github.com)**  

  Open-source, Google Zanzibar-inspired permissions database for modeling and querying fine-grained, relationship-based user permissions (ReBAC) across multi-tenant data stores.



- **[OpenLDAP](https://github.com)**  

  Battle-tested open-source implementation of the Lightweight Directory Access Protocol (LDAP) widely used as a centralized enterprise user directory for PostgreSQL, MySQL, and Oracle.



- **[FreeIPA](https://github.com)**  

  Integrated open-source identity and authentication solution for Linux/Unix environments combining LDAP, Kerberos, DNS, and a Certificate Authority for database user authentication.



- **[ZITADEL](https://github.com)**  

  Cloud-native open-source identity infrastructure offering OIDC, OAuth 2.0, SAML, passkeys, and multi-tenant user/role management with an immutable audit trail.



- **[Casdoor](https://github.com)**  

  Open-source UI-first Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, and LDAP for database admin portals.



- **[Terraform / OpenTofu Database Providers](https://github.com)**  

  Open-source Infrastructure-as-Code CLI and providers (`postgresql`, `mysql`, `mongodb`) enabling GitOps-driven declarative management of database users, roles, and grants.



- **[Bytebase](https://github.com)**  

  Open-source database DevSecOps workspace featuring a centralized user access control panel, just-in-time database permission requests, and approval workflows.



- **[MidPoint (Evolveum)](https://github.com)**  

  Comprehensive open-source Identity Governance and Administration (IGA) platform automating user provisioning, role-based access control, and periodic database access reviews.



### Additional Strong Open-Source Options



- **[Authelia](https://github.com)** — Open-source authentication and authorization server providing SSO and multi-factor authentication (MFA) in front of self-hosted database web GUIs.

- **[oauth2-proxy](https://github.com)** — Reverse proxy providing OIDC/OAuth2 authentication via Google, GitHub, or Keycloak for internal database dashboards like pgAdmin or Adminer.

- **[psql / PostgreSQL Row-Level Security (RLS)](https://github.com)** — Native PostgreSQL fine-grained user access mechanism restricting which rows individual database users can query or modify.

- **[ProxySQL](https://github.com)** — High-performance MySQL/MariaDB proxy supporting frontend/backend user mapping, connection limits per user, and SSL/TLS authentication.

- **[PgBouncer](https://github.com)** — Lightweight PostgreSQL connection pooler supporting centralized `auth_query` user lookups, SCRAM-SHA-256, and HBA user access rules.
