# ProjectNewHire - Documentation - DataStorage
This is a collection of the database design documents used in this project.  It provides a clean, structured data model 



---

### 1. Identity & Auth:
*  A single identity provider (Keycloak, Authentik, or custom OIDC/OAuth2) that ties together a user's structured CV, messaging, video rooms, and federated handle (`@user@yourdomain.com`).
	* Overview of each option good and bad
		
		| Platform |	License | Best Use Case	| Key Protocols / Features |
		| -------- | ------- | ------------- | ------------------------ |
		| [Keycloak](https://www.keycloak.org/downloads)	| Apache 2.0 | Full enterprise IAM & SSO | OIDC, OAuth 2.0, SAML, WebAuthn, LDAP federation |
		| [Authelia](https://github.com/authelia) | Apache 2.0	| Homelabs & reverse-proxy protection | OIDC, WebAuthn, TOTP, granular proxy access rules |
		| [Zitadel](https://zitadel.com/login) |	Apache 2.0	| Multi-tenant SaaS applications | Native passkeys/WebAuthn, OIDC, audit trails |
		| [Ory Kratos](https://www.ory.com/resources/assets/ory-kratos) | Apache 2.0 | Custom UI / API-first apps | Headless WebAuthn, TOTP, REST APIs |
		| [Hanko](https://www.hanko.io/)		| AGPL	| Rapid passkey integration in web apps	Passkey-first login, embeddable UI components |
		| [privacyIDEA](https://www.privacyidea.org/about/demo-site/login/)	| AGPL | Server, VPN, and network MFA | RADIUS, PAM, LDAP, hardware token management |

	* Decision
*  Potential for blockchain-based security in a later release

### 2. Core Entities:
* Profiles (work history, skills, certifications), 
	* Person info (name, address, email, etc. though *address will be displayed as city, state/province, country only* )
	* Work history (job title, employer, dates or length, accomplishments)
	* Skills list
	* certifications
	* awards
	* education
* Organizations/company pages, 
	* Company information (name, address, contact information)
	* Industry Profiles
	* Awards, etc.
	* Link to job listings for company
	* Link to HR chatroom/forum
* Job listings
	* Company name (linked to company page)
	* Job title
	* Job description 
	* List of skills required
	* **Salary/pay line is mandatory**
	* education required
	* level of experience required.
	* AI interviews not allowed on website
* Connection graph (bidirectional "colleagues" vs. unidirectional "followers").

### 3. Search & Discovery:
* PostgreSQL with `pgvector` or Meilisearch/OpenSearch for filtering candidates, jobs, and posts.


