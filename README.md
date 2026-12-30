# 🆓 Free Developer Resources (Compute, Databases, Storage & Auth)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Zero Dollar Architecture](https://img.shields.io/badge/Cost-%240%20%2F%20%E2%82%B90%20Month-success.svg)](https://dropoutdeveloper.in/free-developer-resources/)
[![Maintained by Dropout Developer](https://img.shields.io/badge/Maintained%20By-Dropout%20Developer-orange.svg)](https://dropoutdeveloper.in)

> **Curated directory of genuine, permanent always-free cloud tiers, serverless databases, zero-egress object storage, compute VMs, authentication, and full-stack architecture recipes to host and scale production apps for $0 / ₹0 without surprise bills.**

*Official Companion to the deep-dive guide: [Best Free Developer Resources to Host Full-Stack Apps](https://dropoutdeveloper.in/free-developer-resources/)*.

> [!TIP]
> ### 🚀 Supercharge Your Learning & Development with Dropout Developer
> - 🎓 **[Dropout Developer Learn](https://learn.dropoutdeveloper.in)**: Free, structured learning paths and roadmaps to master modern web development, backend engineering, and cloud deployment from scratch.
> - ⚡ **[Dropout Developer AI Platform](https://app.dropoutdeveloper.in)**: Complete AI workspace equipped with **Dropout Agent**, **AI App Builder**, automated code generators, error debuggers, and interactive AI coding exams.

---

## 📌 Table of Contents

- [Why This Repository Exists](#-why-this-repository-exists)
- [Quick Allowance Matrix](#-quick-allowance-matrix)
- [1. Compute & Virtual Machines](#1-compute--virtual-machines)
- [2. Serverless Containers & Microservices](#2-serverless-containers--microservices)
- [3. Frontend Hosting & Edge CDNs](#3-frontend-hosting--edge-cdns)
- [4. Managed Serverless Databases](#4-managed-serverless-databases)
- [5. Zero-Egress Object Storage](#5-zero-egress-object-storage)
- [6. Authentication & User Identity](#6-authentication--user-identity)
- [7. Caching & Message Queues](#7-caching--message-queues)
- [8. CI/CD & Automated Cron Jobs](#8-cicd--automated-cron-jobs)
- [9. Monitoring, Uptime & Error Tracking](#9-monitoring-uptime--error-tracking)
- [10. Browser-Based Developer Tools](#10-browser-based-developer-tools)
- [11. Transactional Email & Messaging](#11-transactional-email--messaging)
- [12. Vector Databases & AI Embeddings](#12-vector-databases--ai-embeddings)
- [13. NoSQL & Document Databases](#13-nosql--document-databases)
- [14. Local Tunneling, Webhooks & Ingress](#14-local-tunneling-webhooks--ingress)
- [15. High-Speed Search & Autocomplete](#15-high-speed-search--autocomplete)
- [16. Multi-Tenant Auth Alternatives](#16-multi-tenant-auth-alternatives)
- [17. Scale-to-Zero Container Hosting](#17-scale-to-zero-container-hosting)
- [🚀 Explore the Dropout Developer Platforms](#-explore-the-dropout-developer-platforms)
- [🏗️ $0 Production Architecture Recipes](#️-0-production-architecture-recipes)
  - [Recipe A: The Modern Full-Stack App](#recipe-a-the-modern-full-stack-web-app)
  - [Recipe B: Heavy Backend & Background Workers](#recipe-b-heavy-backend--docker-workers)
  - [Recipe C: Edge-First Microservice API](#recipe-c-edge-first-microservice-api)
  - [Recipe D: The Free AI Agent & RAG Stack](#recipe-d-the-free-ai-agent--rag-stack)
- [🛡️ The "Never Get Billed" Survival Checklist](#️-the-never-get-billed-survival-checklist)
- [🤖 Machine-Readable Data](#-machine-readable-data)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 💡 Why This Repository Exists

Most cloud tutorials instruct beginners to spin up AWS EC2 instances, AWS RDS, or paid cloud clusters. Within weeks, unexpected settings, unmonitored egress traffic, or unattached volumes generate painful bills ($50 to $500+).

**You do not need to spend money to deploy real software.** Over the past few years, the cloud ecosystem has matured with genuine **Always-Free** tiers (not just 30-day trials). If architected correctly, you can deploy full-stack production software with high availability, global CDNs, automated backups, and SSL for **literally $0 / ₹0 per month**.

---

## 📊 Quick Allowance Matrix

| Provider | Category | Verified Permanent Free Tier | Credit Card Required? | Ideal Role in Your Stack |
| :--- | :--- | :--- | :---: | :--- |
| **[Oracle Cloud (OCI)](https://www.oracle.com/cloud/free/)** | Cloud VMs / Compute | Up to 4 ARM OCPUs, 24 GB RAM, 200 GB Disk, 10 TB Egress | Yes (Verification) | Heavy APIs, Docker daemons, background workers |
| **[Google Cloud Run](https://cloud.google.com/run)** | Serverless Containers | 2,000,000 requests/mo, 180k vCPU-sec, 360k GiB-sec | Yes (Verification) | Scale-to-zero microservices and REST/GraphQL APIs |
| **[Google Compute Engine](https://cloud.google.com/free)** | Cloud VM | 1 e2-micro VM (1 GB RAM, 30 GB HDD) in US regions | Yes (Verification) | Bastion host, reverse proxy, or lightweight uptime monitor |
| **[Cloudflare Pages](https://pages.cloudflare.com/)** | Edge Frontend | Unlimited bandwidth, unlimited requests, 500 builds/mo | **No** | React, Next.js (SSG), Angular, Vue, Astro sites |
| **[Cloudflare Workers](https://workers.cloudflare.com/)** | Edge Compute | 100,000 requests/day, 10ms CPU time | **No** | Fast global edge redirects, webhooks, auth middleware |
| **[Supabase](https://supabase.com/)** | PostgreSQL Database | 2 databases, 500 MB storage, built-in Auth (50k MAUs) | **No** | Core relational DB, Auth, Realtime WebSockets |
| **[Neon](https://neon.tech/)** | Serverless Postgres | 0.5 GB storage, 100 CU-hrs/mo, 10 branching copies | **No** | Production SQL with instant git-like schema branching |
| **[Turso](https://turso.tech/)** | Distributed SQLite | 5 GB storage, 100 DBs, 500M row reads/mo | **No** | Ultra-low latency edge data & multi-tenant setups |
| **[Cloudflare R2](https://www.cloudflare.com/developer-platform/r2/)** | S3 Object Storage | 10 GB storage, 10M read / 1M write ops, **$0 Egress** | Yes (Verification) | User file uploads, profile avatars, PDFs, videos |
| **[Upstash](https://upstash.com/)** | Serverless Redis | 500,000 commands/mo, 256 MB memory | **No** | Session storage, rate limiting, and API caching |
| **[Clerk](https://clerk.com/)** | Auth & Identity | 10,000 Monthly Active Users (MAU) | **No** | Drop-in social login, passwordless OTP, MFA |
| **[Kinde](https://kinde.com/)** | Auth & B2B Orgs | 10,500 MAUs, 5 Organizations, MFA, RBAC | **No** | B2B SaaS auth, multi-tenancy, enterprise SSO |
| **[Resend](https://resend.com/)** | Transactional Email | 3,000 emails/mo (100/day cap), 3 domains | **No** | Auth verification emails, alerts, React Email |
| **[Brevo](https://www.brevo.com/)** | Email / SMTP Relay | 300 emails/day (~9,000/mo), unlimited contacts | **No** | SMTP relay, notifications, newsletter lists |
| **[Qdrant Cloud](https://qdrant.tech/)** | Vector Database (AI) | 1 GB RAM, 0.5 vCPU, 4 GB Disk (~1M vectors) | **No** | RAG search, LLM embeddings, AI memory store |
| **[Pinecone](https://www.pinecone.io/)** | Serverless Vector DB | 2 GB index storage, 2M writes/mo, 1M reads/mo | **No** | Serverless semantic search & AI agent retrieval |
| **[MongoDB Atlas](https://www.mongodb.com/)** | Document NoSQL | 512 MB storage, shared RAM, 3-node replica set | **No** | JSON document storage, catalog data, Mongoose |
| **[Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/)** | Ingress & Tunneling | 1,000 tunnels, unlimited bandwidth, zero open ports | **No** | Secure webhook ingress, exposing localhost safely |
| **[Algolia](https://www.algolia.com/)** | Search Engine | 10,000 search requests/mo, 50,000 records | **No** | Instant autocomplete, product search, fast filters |
| **[Koyeb](https://www.koyeb.com/)** | Container Compute | 1 Web Service (512 MB RAM, 2 GB SSD), 100 GB egress | **No** | Scale-to-zero Docker web services & microservices |
| **[GitHub Actions](https://github.com/features/actions)** | CI/CD | 2,000 free runner minutes/mo (Unlimited on public repos) | **No** | Automated tests, linting, and continuous deployment |
| **[Zipline](https://zipline.fast/pricing)** | CI/CD | 12,000 vCPU-minutes/mo on Linux runners for GitHub Actions | **No** | GitHub Actions builds and tests on 2 to 64 vCPU machines |

---

## 1. Compute & Virtual Machines

### [Oracle Cloud Infrastructure (OCI) Always Free](https://www.oracle.com/cloud/free/)
- **Allocation**:
  - Up to **4 ARM Ampere A1 OCPUs** and **24 GB of RAM** (configurable across 1 to 4 VMs).
  - 2 x AMD-based micro VMs (1/8 OCPU, 1 GB RAM each).
  - **200 GB** standard block volume storage.
  - **10 TB** monthly outbound network transfer.
- **Why it matters**: This is by far the most generous compute tier in the entire cloud industry. 24 GB of RAM is enough to run dozens of Docker containers, background queues, and worker processes 24/7/365.
- **Pro Tip**: Upgrade to a "Pay-As-You-Go" account after verification. As long as you stay within the Always-Free limits, you pay nothing, but Oracle will not reclaim your idle instances.

### [Google Compute Engine (GCE) e2-micro](https://cloud.google.com/free)
- **Allocation**:
  - 1 non-preemptible `e2-micro` VM instance per month in supported US regions (`us-central1`, `us-east1`, or `us-west1`).
  - 1 GB RAM, 2 vCPUs (shared-core).
  - 30 GB standard persistent disk (HDD).
  - 1 GB network egress per month to most destinations.
- **Best Use**: Small cron-job runner, reverse proxy, or VPN/wireguard tunnel. Avoid SSD options to remain within the 100% free allowance.

---

## 2. Serverless Containers & Microservices

### [Google Cloud Run](https://cloud.google.com/run)
- **Allocation**:
  - 2,000,000 requests per month.
  - 360,000 GiB-seconds of memory.
  - 180,000 vCPU-seconds of compute time.
  - 1 GB outbound data transfer per month.
- **Why it matters**: Package your backend (Node.js, Go, Python FastAPI, Rust) into a Docker container and deploy. It scales automatically to zero when there is no traffic, ensuring you consume zero resources when idle.

### [Cloudflare Workers](https://workers.cloudflare.com/)
- **Allocation**:
  - 100,000 requests per day.
  - Up to 10ms CPU runtime per request.
  - Deployed instantly across 300+ global data centers.
- **Best Use**: Edge routing, API gateways, payload validation, and serverless webhooks.

---

## 3. Frontend Hosting & Edge CDNs

### [Cloudflare Pages](https://pages.cloudflare.com/)
- **Allocation**:
  - **Unlimited bandwidth** and unlimited total requests.
  - 500 builds per month.
  - 100 custom domains with automatic SSL.
  - Native integration with Cloudflare Workers for edge server-side functions.
- **Why it matters**: Eliminates bandwidth metering anxiety. Whether your static site gets 1,000 or 1,000,000 visits, your bill is $0.

### [Vercel](https://vercel.com/)
- **Allocation**:
  - 100 GB bandwidth per month.
  - Automatic preview deployments on every Git pull request.
  - Edge network with first-class Next.js, Svelte, and React support.

### [Netlify](https://www.netlify.com/)
- **Allocation**:
  - 100 GB bandwidth per month.
  - 300 build minutes per month.
  - Built-in form handling and instant rollback capabilities.

---

## 4. Managed Serverless Databases

### [Supabase (PostgreSQL)](https://supabase.com/)
- **Allocation**:
  - 2 free projects with dedicated PostgreSQL databases.
  - 500 MB database storage each.
  - 1 GB file storage with 2 GB egress.
  - 50,000 Monthly Active Users with built-in Auth.
  - Realtime subscriptions and PostgreSQL extensions (pgvector, PostGIS).
- **Keep-Alive Notice**: Supabase pauses free databases after 7 days of inactivity. Simply issue an automated weekly SQL query or health check ping to prevent hibernation.

### [Neon (Serverless Postgres)](https://neon.tech/)
- **Allocation**:
  - 0.5 GB storage with autoscaling compute.
  - 100 Compute Unit (CU) hours per month.
  - Instant git-like database branching (up to 10 branches).
- **Why it matters**: Create isolated schema branches for every git pull request without paying a cent. Scale compute down to 0 after 5 minutes of inactivity.

### [Turso (Distributed SQLite / libSQL)](https://turso.tech/)
- **Allocation**:
  - 5 GB total storage.
  - Up to 100 individual databases.
  - **500 Million row reads** per month.
  - No credit card required at sign-up.
- **Best Use**: Multi-tenant architectures, edge-native microservices, and mobile app backends.

---

## 5. Zero-Egress Object Storage

Traditional cloud storage (like AWS S3) charges heavy penalties for outbound bandwidth (egress). A viral image can cost hundreds of dollars in bandwidth alone. These zero-egress options protect you completely:

### [Cloudflare R2](https://www.cloudflare.com/developer-platform/r2/)
- **Allocation**:
  - **10 GB** storage per month.
  - 10 Million Class B operations (reads) per month.
  - 1 Million Class A operations (writes) per month.
  - **$0.00 Egress Fees**: Never pay for data downloaded by users.
  - 100% S3 API compatibility.

### [Backblaze B2](https://www.backblaze.com/cloud-storage)
- **Allocation**:
  - 10 GB free persistent storage.
  - Free outbound egress when paired with Cloudflare CDN via the Bandwidth Alliance.

---

## 6. Authentication & User Identity

Do not spend weeks hand-rolling JWT handling, bcrypt hashing, and password resets with vulnerabilities.

### [Clerk](https://clerk.com/)
- **Allocation**:
  - 10,000 Monthly Active Users (MAUs).
  - Pre-built, customizable UI login components.
  - Social Logins (Google, GitHub, Apple, Discord, etc.).
  - Multi-Factor Authentication (MFA) and bot protection.
  - "First-Day-Free" policy ensures bounced visitors don't consume your quota.

### [Supabase Auth](https://supabase.com/auth)
- **Allocation**:
  - 50,000 MAUs on the free tier.
  - Direct PostgreSQL Row-Level Security (RLS) integration.
  - Magic links, phone OTPs, and OAuth providers.

---

## 7. Caching & Message Queues

### [Upstash (Serverless Redis & Kafka)](https://upstash.com/)
- **Allocation**:
  - 500,000 commands per month.
  - 256 MB max memory.
  - REST/HTTP API access (can be queried directly from edge functions without connection pooling).
- **Best Use**: API rate limiting, session cache, leaderboard sorting, and preventing expensive database spikes.

### [Upstash QStash](https://upstash.com/docs/qstash/overall/getstarted)
- **Allocation**:
  - 500 messages per day.
  - Serverless HTTP task scheduler and message queue for asynchronous jobs.

---

## 8. CI/CD & Automated Cron Jobs

### [GitHub Actions](https://github.com/features/actions)
- **Allocation**:
  - 2,000 runner minutes per month for private repositories.
  - **Unlimited runner minutes** for public open-source repositories.
  - Linux, Windows, and macOS runners available.

### [cron-job.org](https://cron-job.org/)
- **Allocation**:
  - Unlimited scheduled HTTP requests down to 1-minute intervals.
  - Execution history, failure alerts, and email notifications.
- **Best Use**: Database keep-alive pings, RSS ingestion, and cleanup routines.

### [Zipline](https://zipline.fast/pricing)
- **Allocation**:
  - 12,000 vCPU-minutes per month on Linux runners for GitHub Actions (6,000 minutes on the 2 vCPU size).
  - 500 GiB of GitHub Actions cache. Entries not used for 7 days are removed.
  - No credit card required. Once the minutes are used up, jobs wait until a card is added.
- **Best Use**: GitHub Actions builds and tests that need more CPU or memory.

---

## 9. Monitoring, Uptime & Error Tracking

### [Better Stack (Better Uptime & Logtail)](https://betterstack.com/)
- **Allocation**:
  - 10 uptime monitors with 3-minute check intervals.
  - Free status page with custom domain.
  - Email and push incident alerts.
  - 1 GB monthly log ingestion.

### [Sentry](https://sentry.io/)
- **Allocation**:
  - 5,000 error events and 10,000 performance transactions per month.
  - Full stack-trace diagnostics for JavaScript, Python, Go, and Mobile.

---

## 10. Browser-Based Developer Tools

Eliminate local CLI overhead and test payloads directly inside the browser using free utilities:

- **[Free Online JSON Formatter](https://dropoutdeveloper.in/json-formatter)**: Validate, inspect, beautify, and minify JSON payloads locally in your browser.
- **[LLM Token Counter & Estimator](https://dropoutdeveloper.in/token-counter)**: Calculate input/output tokens and cost estimates across GPT-4o, Claude 3.5, and Gemini before making batch API calls.
- **[Free Developer Utilities Suite](https://dropoutdeveloper.in/tools)**: Browser-based utilities for web developers and DevOps engineers.

---

## 11. Transactional Email & Messaging

Every production application needs reliable email delivery for signup confirmations, OTPs, and alerts:

### [Resend](https://resend.com/)
- **Allocation**:
  - **3,000 emails per month** with a hard daily cap of **100 emails per day**.
  - Up to 3 verified custom domains.
  - 1,000 marketing contacts.
  - 30-day log and event retention.
- **Why it matters**: Exceptional developer experience with native React Email support. You build email templates using modern React components instead of ancient table-based HTML.
- **Credit Card Required**: No.

### [Brevo (formerly Sendinblue)](https://www.brevo.com/)
- **Allocation**:
  - **300 emails per day** (approximately 9,000 emails per month).
  - Unlimited contacts storage.
  - SMTP relay and REST API support.
- **Gotcha**: Free plan emails include a "Sent by Brevo" badge in the footer.
- **Credit Card Required**: No.

---

## 12. Vector Databases & AI Embeddings

If you are building AI agents, retrieval-augmented generation (RAG), or semantic search, specialized vector storage is required:

### [Qdrant Cloud](https://qdrant.tech/)
- **Allocation**:
  - 1 permanent free single-node cluster.
  - **1 GB RAM, 0.5 vCPU, 4 GB SSD storage**.
  - Capacity to store and query roughly **1,000,000 vector embeddings** (at 768 dimensions).
- **Inactivity Policy**: Free clusters suspend after 7 days of inactivity. You can reactivate them with one click from the dashboard (data is preserved for 4 weeks before deletion).
- **Credit Card Required**: No.

### [Pinecone (Serverless Starter Plan)](https://www.pinecone.io/)
- **Allocation**:
  - Up to **2 GB** of index storage.
  - 2,000,000 write units and 1,000,000 read units per month.
  - Up to 5 serverless indexes in AWS `us-east-1`.
- **Inactivity Policy**: Inactive indexes are archived after 7 days into collections that can be recreated quickly.
- **Credit Card Required**: No.

---

## 13. NoSQL & Document Databases

For projects that require schema flexibility and JSON document storage:

### [MongoDB Atlas (M0 Cluster)](https://www.mongodb.com/)
- **Allocation**:
  - **512 MB** permanent storage.
  - Shared RAM and shared vCPU across a 3-node replica set.
  - MongoDB 8.0 support with native drivers for Node.js, Python, Go, and Java.
- **Gotcha**: Automated backups are not included in M0. Clusters without traffic for 60 consecutive days may pause automatically.
- **Credit Card Required**: No.

---

## 14. Local Tunneling, Webhooks & Ingress

Test external webhooks and share local development instances without router port forwarding or subscription fees:

### [Cloudflare Tunnel (`cloudflared`)](https://www.cloudflare.com/products/tunnel/)
- **Allocation**:
  - 100% Free with **zero bandwidth limits**.
  - Up to 1,000 active tunnels per account.
  - Automatic Let's Encrypt SSL and DDoS protection on your custom domain.
- **Why it matters**: Safely expose local development servers, private home servers, or internal Docker containers to the public internet through Cloudflare without opening any incoming firewall ports.
- **Credit Card Required**: No.

### [smee.io](https://smee.io/)
- **Allocation**:
  - Free open-source webhook payload delivery proxy provided by GitHub.
  - Forwards external webhooks (Stripe, GitHub, Clerk) directly to your local development environment via simple CLI or client library.
- **Credit Card Required**: No.

---

## 15. High-Speed Search & Autocomplete

### [Algolia (Build Plan)](https://www.algolia.com/)
- **Allocation**:
  - **10,000 search requests per month**.
  - 50,000 searchable records.
  - Up to 10 distinct indices.
  - Instant typo tolerance, geo-search, and ranking rules.
- **Best Use**: Instant product search, documentation autocomplete, and lightning-fast search bars.
- **Credit Card Required**: No.

---

## 16. Multi-Tenant Auth Alternatives

### [Kinde](https://kinde.com/)
- **Allocation**:
  - **10,500 Monthly Active Users (MAUs)**.
  - Up to 5 Monthly Active Organizations (MAOs).
  - Social logins, passwordless magic links, Multi-Factor Authentication (MFA), and custom domains.
  - Built-in Role-Based Access Control (RBAC) and user management.
- **Best Use**: B2B SaaS platforms and applications requiring multi-tenant organizational structure.
- **Credit Card Required**: No.

---

## 17. Scale-to-Zero Container Hosting

### [Koyeb (Hobby Tier)](https://www.koyeb.com/)
- **Allocation**:
  - 1 free Web Service with **512 MB RAM, 0.1 vCPU, and 2 GB SSD**.
  - **100 GB outbound bandwidth per month**.
  - Automatic scale-to-zero when there is no incoming traffic.
  - Deployed in Frankfurt or Washington, D.C.
- **Best Use**: Docker microservices, background queues, and lightweight APIs.
- **Credit Card Required**: No.

---

## 🚀 Explore the Dropout Developer Platforms

Level up your engineering career without spending money on expensive bootcamps or coaching centers:

### 🎓 [Dropout Developer Learn (learn.dropoutdeveloper.in)](https://learn.dropoutdeveloper.in)
Free, high-impact learning paths tailored for self-taught developers, college students, and engineers looking to upskill:
- **Zero-Cost Roadmaps**: Step-by-step guides covering Full-Stack, Backend, DevOps, and AI Engineering.
- **Hands-On Projects**: Build real production systems backed by permanent free-tier cloud architectures.
- **Career & Interview Prep**: Practical tips to bypass mass-recruiter traps and land high-paying software roles.
👉 Start learning at **[learn.dropoutdeveloper.in](https://learn.dropoutdeveloper.in)**.

### ⚡ [Dropout Developer AI Platform (app.dropoutdeveloper.in)](https://app.dropoutdeveloper.in)
An integrated web workspace combining intelligent developer tooling, code generators, and autonomous coding agents:
- **Dropout Agent**: Autonomous conversational assistant tuned for real-world programming challenges.
- **AI App Builder**: Visual stepper that scaffolds full-stack applications with clean architecture.
- **AI Code Tools**: Generate boilerplate, pinpoint syntax or runtime bugs, and review pull requests instantly.
- **AI Exams & Quizzes**: Practice algorithmic problem-solving and test your coding skills under real conditions.
👉 Launch the workspace at **[app.dropoutdeveloper.in](https://app.dropoutdeveloper.in)**.

---

## 🏗️ $0 Production Architecture Recipes

### Recipe A: The Modern Full-Stack Web App
*Best for: SaaS MVPs, portfolio products, internal portals, client prototypes.*

```
[Users]
   │
   ▼
[Cloudflare DNS + SSL + DDoS Shield]
   │
   ├─► [Cloudflare Pages] (Frontend: React / Next.js SSG / Angular / Vue)
   │
   ├─► [Google Cloud Run] (Backend: Node.js / Go / FastAPI Docker Container)
   │      │
   │      ├─► [Clerk / Supabase Auth] (JWT Token Verification)
   │      ├─► [Supabase / Neon Postgres] (Primary Relational SQL Database)
   │      └─► [Upstash Redis] (Session Cache & Rate Limiting)
   │
   └─► [Cloudflare R2] (Presigned URLs for direct file uploads & downloads)
```
- **Monthly Cost**: **$0.00**
- **Traffic Capacity**: Hundreds of thousands of monthly visitors within free tier quotas.

---

### Recipe B: Heavy Backend & Docker Workers
*Best for: Scrapers, Discord/Telegram bots, background task queues, long-running daemons.*

- **Compute**: Oracle Cloud Always Free (ARM 4 OCPUs, 24 GB RAM, 200 GB Storage).
- **Reverse Proxy**: Caddy or Nginx with automated Let's Encrypt SSL certificates.
- **Database**: Self-hosted PostgreSQL on the 200 GB volume OR Neon/Turso.
- **Queue/Cache**: Upstash Redis or local Redis container.
- **Automated Backup**: Rclone cron job syncing snapshots to Cloudflare R2.
- **Monthly Cost**: **$0.00**

---

### Recipe C: Edge-First Microservice API
*Best for: High-speed global REST endpoints, webhook relays, geo-distributed lookup APIs.*

- **Edge Worker**: Cloudflare Workers (100,000 requests/day).
- **Database**: Turso libSQL (500M row reads/mo distributed globally).
- **Scheduled Jobs**: Upstash QStash (500 requests/day).
- **Monthly Cost**: **$0.00**

---

### Recipe D: The Free AI Agent & RAG Stack
*Best for: Autonomous AI agents, semantic document retrieval, and chatbot backends.*

```
[Users]
   │
   ▼
[Cloudflare Pages] (Chat UI / Web Interface)
   │
   ▼
[Google Cloud Run] (FastAPI / LangChain / LlamaIndex / Agentic Backend)
   │
   ├─► [Qdrant Cloud / Pinecone] (Vector Embeddings Store for RAG Search)
   ├─► [Supabase Postgres] (User Records, Auth & Chat History Sessions)
   ├─► [Upstash Redis] (Rate Limiting & Agent Short-Term Memory)
   ├─► [Resend] (Transactional Alerts & Email Magic Links)
   └─► [Cloudflare Tunnel] (Secure Webhook Ingress from Third-Party Providers)
```
- **Monthly Cost**: **$0.00**
- **Capabilities**: Up to 1,000,000 searchable vector embeddings, 2 million monthly API requests, and 3,000 monthly notification emails.

---

## 🛡️ The "Never Get Billed" Survival Checklist

1. **Set $0 Budget Alerts**: Configure hard billing alerts inside the Google Cloud Console and Oracle Cloud Console at $0.01 threshold. You will receive an immediate email notification if any service exceeds free tier parameters.
2. **Never Store Media on Cloud VM Disks**: Keep your compute disks clean. Send images, PDFs, and videos directly to **Cloudflare R2** using presigned upload links.
3. **Avoid VM Egress Traps**: Google Compute Engine e2-micro only includes 1 GB of egress. Put Cloudflare CDN in front of your domain to cache static files.
4. **Prevent Supabase Hibernation**: Supabase free projects pause after 7 consecutive days of zero database queries. Set up a free 5-minute ping using [cron-job.org](https://cron-job.org/) to keep it alive.
5. **Prune Docker Containers**: Run a weekly cron job on self-managed VMs:
   ```bash
   0 3 * * 0 docker system prune -af --volumes
   ```

---

## 🤖 Machine-Readable Data

Looking to consume this directory inside your own application, CLI tool, or dashboard?
All entries are maintained as structured JSON in [`data/resources.json`](data/resources.json).

You can fetch it via raw CDN:
```bash
curl -s https://raw.githubusercontent.com/dropout-developer/free-developer-resources-compute-db/main/data/resources.json
```

---

## 🤝 Contributing

Contributions from the developer community are warmly welcome!
- Discovered a new permanent free tier for compute, databases, or hosting?
- Notice a cloud provider changed or reduced their free limits?
- Want to add a new architecture blueprint?

Please read our [Contributing Guide](CONTRIBUTING.md) and submit a Pull Request.

---

## 📄 License

This repository and all curated datasets are open source and available under the [MIT License](LICENSE).

Maintained with ❤️ by [Dropout Developer](https://dropoutdeveloper.in). *Empowering developers with free tools, guides, and roadmaps.*
