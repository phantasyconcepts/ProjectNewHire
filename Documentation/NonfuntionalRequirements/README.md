# ProjectNewHire Non-Functional Requirements
This is basically any requirement that is not based on the functionality.  Contained in this document, we will find known hurdles and a scope analysis.  There will be other requirements added here as time goes on.

---

### 1. Infrastructure, Ops & Real-World Hurdles

* **Bandwidth & Egress Costs:** Video is the #1 bill-killer. A single active room with 10 people streaming 720p adds up fast on AWS/GCP egress. Hosting our SFU/TURN nodes on providers with generous or unmetered egress (like Hetzner, OVH, or DigitalOcean) keeps costs predictable.
* **Trust, Safety & Federation:** The moment we connect to Mastodon, we inherit Fediverse moderation expectations (defederation lists, spam/bot defense, CSAM scanning, and user-level blocking). We will also need automated spam/recruiter-scam filtering for the job board.
* **Enterprise Compliance:** If companies use our platform for interviews and hiring, they will eventually ask about SSO/SAML, GDPR data deletion, and SOC 2 compliance.

### 2. Realistic MVP Scope & Effort

* **Solo Developer (Part-Time):** ~4–6 months to get a working proof of concept using off-the-shelf pieces (**PostgreSQL + OIDC + LiveKit + GoToSocial sidecar + Zoom/WebEx OAuth links**).
* **Small Team (2–3 Engineers):** ~3–4 months to a polished, production-ready beta capable of handling small communities and live virtual networking events.

---
