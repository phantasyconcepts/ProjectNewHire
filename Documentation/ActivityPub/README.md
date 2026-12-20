# The Inbuilt Mastodon / ActivityPub Layer
Embedding a full Mastodon instance (Ruby on Rails, Sidekiq, Redis, Postgres) directly inside another app is heavy and creates two competing user databases. We have two much cleaner options:

---

### 1. **Option A (Recommended for MVP): Sidecar ActivityPub Server.** 
Run a lightweight, API-first ActivityPub implementation (like **GoToSocial** or **Takahē**) alongside our core app, synced via our OIDC provider.

### 2. **Option B: Native ActivityPub Implementation.** 
Implement the core W3C protocols directly in our backend (Rust, Java, or Go): **WebFinger** (discovery), **Actor** JSON-LD objects, **Inbox/Outbox** delivery queues, and **HTTP Signatures**.

### 3. **Key Tradeoff:** 
Professional resume/job data stays strictly inside our own DB/API, while public posts, comments, and follows federate out to Mastodon, Threads, and the wider Fediverse.

---
