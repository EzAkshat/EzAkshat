<div align="center">

# Akshat Naik

**Backend developer · APIs, queues & databases · AI integrations**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naik-akshat)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:Akshatnaik94@gmail.com)

</div>

BCA graduate based in Surat, India. I build backend systems: REST APIs, authentication, job queues, relational and document databases, and the infrastructure that runs them. I like designing for failure, so retries, idempotency, isolation and tests are part of how I work.

## Featured projects

### [DeployMe](https://github.com/EzAkshat/deployme): static-site deployment platform

A Vercel-style hosting platform built as a TypeScript monorepo (Next.js 16 frontend, Express 5 API). Sites deploy from a connected GitHub repository or a browser folder upload, and go live on their own subdomain.

- **Job pipeline:** a transactional outbox feeds a BullMQ worker, so a build is never lost between the database commit and the queue. Live build logs stream over SSE using PostgreSQL `LISTEN`/`NOTIFY`.
- **Isolated builds:** repository builds run in non-root Docker containers with no network access, a read-only filesystem, and CPU, memory and time limits.
- **Data model:** a 26-model PostgreSQL schema managed with Prisma migrations, covering users, teams, projects, deployments, upload sessions and audit history.
- **Auth and teams:** email OTP, GitHub and Google OAuth, team invitations with role-based project permissions, HMAC-verified GitHub webhooks, and encrypted project secrets.
- **Delivery and ops:** artifacts stored on Cloudflare R2 and served per subdomain, instant rollbacks, an admin portal with audit logs, and CI running unit and integration tests against Postgres and Redis.

`TypeScript` `Node.js` `Express` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Docker` `Cloudflare R2` `GitHub Actions` `Next.js`

*Status: in active development. It is not publicly deployed yet.*

### Nuera: AI desktop assistant

A voice-driven assistant split into three independent services.

| Repository | Role |
|:---|:---|
| [Nuera_backend](https://github.com/EzAkshat/Nuera_backend) | FastAPI + WebSocket backend: Gemini chat, ElevenLabs text-to-speech, speech-to-text, scheduled reminders, JWT-protected, async MongoDB |
| [Nuera_auth](https://github.com/EzAkshat/Nuera_auth) | Node.js auth service: email/OTP registration, Google OAuth 2.0, JWT sessions, password reset |
| [Nuera_App](https://github.com/EzAkshat/Nuera_App) | Electron desktop client: wake-word detection, chat UI, reminders, deep-link login |

`FastAPI` `Node.js` `Express` `MongoDB` `WebSockets` `JWT` `Gemini API` `ElevenLabs` `Electron`

### [NER-NLP](https://github.com/EzAkshat/NER-NLP): local named-entity recognition

A privacy-focused tool that extracts text from `txt`, `md`, `html`, `docx` and `pdf` files and runs entity recognition locally, reporting each entity with its label and exact character offsets. It has a CLI and a local FastAPI web UI.

- Two model backends: Flair by default, or GLiNER, including a variant I fine-tuned on a filtered part of the NuNER dataset.
- Evaluation and error-analysis scripts, plus a pytest suite. The README reports results with their limitations rather than as a benchmark.

`Python` `FastAPI` `Flair` `GLiNER` `pytest`

## Tech stack

**Languages** `TypeScript` `Python` `JavaScript`

**Backend** `Node.js` `Express` `FastAPI` `REST` `WebSockets` `SSE` `JWT` `OAuth 2.0`

**Data & queues** `PostgreSQL` `Prisma` `MongoDB` `Redis` `BullMQ`

**Infrastructure** `Docker` `GitHub Actions` `Cloudflare R2`

**Testing** `Node test runner` `Supertest` `pytest`

**Frontend (supporting)** `Next.js` `React` `Tailwind CSS` `Electron`

**AI integrations** `Gemini API` `ElevenLabs` `Flair` `GLiNER`

## Contact

[LinkedIn](https://www.linkedin.com/in/naik-akshat) · [Email](mailto:Akshatnaik94@gmail.com)
