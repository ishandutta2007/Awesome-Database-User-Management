<div align="center">

![Awesome Database User Management Banner](assets/banner.svg)

# 🔐 Awesome Database User Management

**Curated List of Top SaaS Platforms & Open-Source GitHub Projects for Database User Provisioning, RBAC/ABAC, Ephemeral Credentials, SSO/OIDC Federation & Privileged Access Management (PAM)**

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

*Last updated: December 2026*

</div>

---

This repository is a comprehensive, SEO-friendly directory of **SaaS/commercial platforms** and **open-source projects** for **Database User Management**, **Identity & Access Management (IAM)**, and **Privileged Access Management (PAM)**. These tools centralize user authentication, enforce fine-grained Role-Based and Attribute-Based Access Control (RBAC/ABAC), automate ephemeral just-in-time (JIT) credential issuance, synchronize identities via SSO/OIDC/LDAP, and govern user lifecycle deprovisioning across PostgreSQL, MySQL, MongoDB, SQL Server, and cloud-native databases.

**Ideal for:** DBAs, Security Engineers, IAM Architects, DevSecOps Teams, and Cloud Infrastructure Builders.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)

---

## 📊 Sector Overview & Market Dynamics

The global **Identity and Access Management (IAM)** market is valued at **$25.3B–$29.7B in 2026** (growing at ~10–15% CAGR), while the **Privileged Access Management (PAM)** segment—critical for database access—is estimated at **$4.5B–$5.3B in 2026** (~12–22% CAGR). Rather than being a winner-take-all market, the sector is **moderately to highly fragmented** across specialized sub-segments (workforce IAM, IGA, and database PAM), though it is steadily consolidating as major vendors (e.g., Delinea acquiring StrongDM, Varonis acquiring Cyral) absorb niche JIT and database security startups into unified platforms.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Flagship open-source Identity and Access Management (IAM) server supporting OAuth 2.0, OIDC, SAML, and LDAP federation to manage users and groups for database proxies and GUIs.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-standard secrets management platform with dynamic database secrets engines that generate short-lived, least-privilege credentials for PostgreSQL, MySQL, MongoDB, and Oracle.

- **[Infisical](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Open-source secrets management platform featuring dynamic database credential leases, automated password rotation, and role-based team access controls.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server providing SSO and multi-factor authentication (MFA) in front of self-hosted database web GUIs.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Modern, flexible open-source Identity Provider (IdP) supporting OAuth2/OIDC, SAML, LDAP, and SCIM for centralizing database proxy authentication and user lifecycle workflows.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware access proxy supporting PostgreSQL, MySQL, MongoDB, CockroachDB, and Redis with SSO login, short-lived certificates, and RBAC.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Cloud-native open-source identity infrastructure offering OIDC, OAuth 2.0, SAML, passkeys, and multi-tenant user/role management with an immutable audit trail.

- **[oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers)  
  Reverse proxy providing OIDC/OAuth2 authentication via Google, GitHub, or Keycloak for internal database dashboards like pgAdmin or Adminer.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  Open-source UI-first Identity and Access Management (IAM) / Single Sign-On (SSO) platform supporting OAuth 2.0, OIDC, SAML, CAS, and LDAP for database admin portals.

- **[Bytebase](https://github.com/bytebase/bytebase)** [![GitHub_Stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers)  
  Open-source database DevSecOps workspace featuring a centralized user access control panel, just-in-time database permission requests, and approval workflows.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF declarative policy engine used to evaluate user roles, JWT claims, and fine-grained database authorization rules in real time.

- **[Dex](https://github.com/dexidp/dex)** [![GitHub_Stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  
  Open-source OpenID Connect (OIDC) identity hub that federates authentication from LDAP, SAML, and GitHub to database proxies and Kubernetes-hosted data tools.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation-backed open-source secrets engine that dynamically generates short-lived, unique database users and passwords on demand and automatically revokes them when leases expire.

- **[SpiceDB](https://github.com/authzed/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers)  
  Open-source, Google Zanzibar-inspired permissions database for modeling and querying fine-grained, relationship-based user permissions (ReBAC) across multi-tenant data stores.

- **[ProxySQL](https://github.com/sysown/proxysql)** [![GitHub_Stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance MySQL/MariaDB proxy supporting frontend/backend user mapping, connection limits per user, and SSL/TLS authentication.

- **[Ory Keto](https://github.com/ory/keto)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/keto?style=social&color=white)](https://github.com/ory/keto/stargazers)  
  Open-source Zanzibar-based access control server for managing fine-grained RBAC and ReBAC permissions across microservices and database APIs.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity-aware zero-trust access proxy that enforces context-aware authorization policies for internal web apps, database admin UIs, and TCP services.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Open-source, stateless authorization engine enabling fine-grained role-based and attribute-based access control (RBAC/ABAC) policies for database queries and user roles.

- **[PgBouncer](https://github.com/pgbouncer/pgbouncer)** [![GitHub_Stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white)](https://github.com/pgbouncer/pgbouncer/stargazers)  
  Lightweight PostgreSQL connection pooler supporting centralized `auth_query` user lookups, SCRAM-SHA-256, and HBA user access rules.

- **[Boundary (HashiCorp)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access controller providing audited, just-in-time user sessions to private databases without sharing static credentials or exposing network endpoints.

- **[Percona Server (PAM Auth Plugin)](https://github.com/percona/percona-server)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Open-source Pluggable Authentication Module (PAM) plugin allowing MySQL and Percona Server to authenticate database users against Linux PAM, LDAP, Kerberos, and 2FA systems.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Centralized open-source security framework providing fine-grained user and group access policies, dynamic column masking, and row-level filtering across data platforms.

- **[MidPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Comprehensive open-source Identity Governance and Administration (IGA) platform automating user provisioning, role-based access control, and periodic database access reviews.

- **[ldap2pg](https://github.com/dalibo/ldap2pg)** [![GitHub_Stars](https://img.shields.io/github/stars/dalibo/ldap2pg?style=social&color=white)](https://github.com/dalibo/ldap2pg/stargazers)  
  Declarative command-line tool written in Go that synchronizes PostgreSQL roles, privileges, and default permissions from YAML configurations and LDAP directories.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-User-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-User-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database User Management**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your engineering and security teams

☕ **Buy me a coffee:** [Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are always welcome! Open a Pull Request to add or update SaaS platforms and open-source projects. Please keep descriptions factual, include official links, and follow the existing formatting.
