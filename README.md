# ProjectNewHire
LinkedIn has become too political and too toxic.  It is time to go in a different direction.


Building this as a single monolith would be painful, but as a **modular, service-oriented architecture**, it is completely doable with modern open-source building blocks. The hardest part isn't the code—it's **video bandwidth economics, ActivityPub moderation, and the cold-start network effect**.

Here is what it would actually take across each layer.

---

### 1. The Core Professional Graph (LinkedIn Layer)

You need a clean, structured data model separate from the social feed:

* **Identity & Auth:** A single identity provider (Keycloak, Authentik, or custom OIDC/OAuth2) that ties together a user's structured CV, messaging, video rooms, and federated handle (`@user@yourdomain.com`).
* **Core Entities:** Profiles (work history, skills, certifications), organizations/company pages, job listings, and a connection graph (bidirectional "colleagues" vs. unidirectional "followers").
* **Search & Discovery:** PostgreSQL with `pgvector` or Meilisearch/OpenSearch for filtering candidates, jobs, and posts.

### 2. The Inbuilt Mastodon / ActivityPub Layer

Embedding a full Mastodon instance (Ruby on Rails, Sidekiq, Redis, Postgres) directly inside another app is heavy and creates two competing user databases. You have two much cleaner options:

* **Option A (Recommended for MVP): Sidecar ActivityPub Server.** Run a lightweight, API-first ActivityPub implementation (like **GoToSocial** or **Takahē**) alongside your core app, synced via your OIDC provider.
* **Option B: Native ActivityPub Implementation.** Implement the core W3C protocols directly in your backend (Rust, Java, or Go): **WebFinger** (discovery), **Actor** JSON-LD objects, **Inbox/Outbox** delivery queues, and **HTTP Signatures**.
* **Key Tradeoff:** Your professional resume/job data stays strictly inside your own DB/API, while public posts, comments, and follows federate out to Mastodon, Threads, and the wider Fediverse.

### 3. The CU-SeeMe Style Video & Presentation System

What made CU-SeeMe iconic was the **reflector model**: lightweight, low-friction, drop-in multi-pane rooms where anyone could broadcast or lurk without scheduling a formal meeting. Today, that maps directly to a **WebRTC Selective Forwarding Unit (SFU)**:

* **The Modern Reflector:** Use **LiveKit**, **mediasoup**, or **Janus** instead of rolling your own WebRTC media server. An SFU receives one stream from each broadcaster and selectively forwards it to viewers (handling adaptive bitrates and simulcast automatically).
* **CU-SeeMe UX:** Persistent, topic-based rooms (e.g., `#java-architecture-lounge`, `#remote-hiring-fair`) with tiled, optionally low-framerate/low-bandwidth video grids and push-to-talk or open audio.
* **Presentations:** Use `getDisplayMedia()` for screen sharing, and push synchronized slide decks or collaborative canvas/whiteboard updates over **WebRTC Data Channels** or WebSockets (far lighter on bandwidth than streaming full 1080p video of static slides).
* **NAT Traversal:** You must run **STUN/TURN** servers (e.g., `coturn`) so users behind strict corporate firewalls can actually connect.

### 4. Interfacing with Zoom & WebEx

You have three escalating tiers of integration:

* **Tier 1 (Practical MVP — API & OAuth):** Let users link their Zoom/WebEx accounts via OAuth. Schedule meetings, generate join links, and attach them to calendar invites or job interviews inside your app. Zero media-bridging cost.
* **Tier 2 (Embedded UI — Web SDKs):** Embed the Zoom Meeting SDK or WebEx Web SDK inside your room view so users don't have to leave the browser tab.
* **Tier 3 (True Media Bridging — SIP/H.323):** Connecting your WebRTC SFU directly into a Zoom or WebEx room requires a SIP/media gateway (and paid Zoom Cloud Room Connector / WebEx enterprise licensing). Only worth doing if paying corporate clients demand it.

### 5. Infrastructure, Ops & Real-World Hurdles

* **Bandwidth & Egress Costs:** Video is the #1 bill-killer. A single active room with 10 people streaming 720p adds up fast on AWS/GCP egress. Hosting your SFU/TURN nodes on providers with generous or unmetered egress (like Hetzner, OVH, or DigitalOcean) keeps costs predictable.
* **Trust, Safety & Federation:** The moment you connect to Mastodon, you inherit Fediverse moderation expectations (defederation lists, spam/bot defense, CSAM scanning, and user-level blocking). You will also need automated spam/recruiter-scam filtering for the job board.
* **Enterprise Compliance:** If companies use your platform for interviews and hiring, they will eventually ask about SSO/SAML, GDPR data deletion, and SOC 2 compliance.

### 6. Realistic MVP Scope & Effort

* **Solo Developer (Part-Time):** ~4–6 months to get a working proof of concept using off-the-shelf pieces (**PostgreSQL + OIDC + LiveKit + GoToSocial sidecar + Zoom/WebEx OAuth links**).
* **Small Team (2–3 Engineers):** ~3–4 months to a polished, production-ready beta capable of handling small communities and live virtual networking events.

---
