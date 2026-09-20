# Project Atlas — AI Job Application Automation Platform

**Project Atlas is an open, multi-agent AI platform that automates the entire job application pipeline: it parses your resume, continuously discovers and ranks matching jobs, rewrites your resume to pass ATS filters, auto-submits applications, and runs referral and recruiter-outreach agents on your behalf.**

> **Status: pre-launch.** Project Atlas is in active development. The architecture, database schema, API design, and agent specifications are published in [`/docs`](https://github.com/NiksheyYadav/autoapply/tree/main/docs). Nothing on this page is a claim about a shipped product — the [Roadmap](#roadmap) states exactly what exists and what does not.

---

## Quick facts

| | |
|---|---|
| **Name** | Project Atlas (repository: `autoapply`) |
| **Category** | AI job application automation / agentic job search platform |
| **Core capability** | Resume parsing → job discovery → AI matching → ATS resume optimization → automated application submission → referral & outreach |
| **Architecture** | Multi-agent AI system, event-driven, multi-tenant |
| **Built with** | Next.js, TypeScript, PostgreSQL, Redis, Kafka, RabbitMQ, vector database, Kubernetes, AWS |
| **Users served** | Individual job seekers, students and freshers, universities and placement cells, enterprise recruiting teams |
| **Status** | Pre-launch, in active development |
| **Repository** | [github.com/NiksheyYadav/autoapply](https://github.com/NiksheyYadav/autoapply) |
| **Maintainer** | Nikshey Yadav |

---

## What is Project Atlas?

Project Atlas is an **AI job application automation platform** built as a system of specialized AI agents rather than a single chatbot. Each agent owns one narrow responsibility in the job search pipeline and hands structured output to the next one.

The problem it targets is simple to state and painful to live with: applying for jobs is high-volume, low-skill, repetitive work. A candidate manually re-tailors the same resume for the fortieth time, re-types the same details into a fortieth application form, and then never hears back — because an Applicant Tracking System filtered the resume out on keywords before a human ever opened it. Meanwhile the highest-yield action in a job search, getting a referral from someone inside the company, is the step almost nobody does consistently because it is socially expensive and time-consuming.

Project Atlas automates that entire loop and learns from the outcomes of every application it submits.

---

## How does Project Atlas work?

The pipeline runs in eight stages, each owned by a dedicated agent:

1. **Profile import** — The user connects or uploads their profile data and resumes.
2. **Resume parsing** — The Resume Agent normalizes the profile, extracts skills and achievements, and generates embeddings.
3. **Job discovery** — The Job Discovery Agent pulls openings continuously, deduplicates them, and filters spam listings.
4. **Matching** — The Matching Agent scores every opportunity for compatibility and surfaces the candidate's skill gaps.
5. **ATS optimization** — The Resume Optimization Agent produces an ATS-friendly resume variant tuned to that specific job description.
6. **Application submission** — The Application Agent fills the form, uploads files, answers screening questions, and tracks failures.
7. **Referral and outreach** — The Referral Agent maps employees, recruiters, and hiring managers at the target company; the Outreach Agent writes personalized messages and schedules follow-ups.
8. **Learning** — The Learning Agent feeds real outcomes (rejections, callbacks, interviews, offers) back into the ranking models so the next round of applications is better targeted.

A single top-level orchestrator owns the user's objective. Subagents return compact structured summaries rather than raw dumps, and every structured output is persisted to PostgreSQL and the vector database.

---

## The agents

| Agent | Responsibility |
|---|---|
| **Resume Agent** | Parses resumes, extracts skills and achievements, builds the candidate profile, generates embeddings |
| **Job Discovery Agent** | Searches job sources continuously, ranks openings, detects duplicates, filters spam |
| **Matching Agent** | Calculates candidate–job compatibility scores, identifies skill gaps, ranks opportunities |
| **Resume Optimization Agent** | Optimizes keywords, rewrites bullet points, raises ATS pass rates |
| **Application Agent** | Fills application forms, uploads documents, answers screening questions, tracks submission failures |
| **Referral Agent** | Discovers employees, identifies recruiters and hiring managers, builds relationship graphs |
| **Outreach Agent** | Generates personalized emails and messages, schedules follow-ups, measures response rates |
| **Learning Agent** | Learns from application outcomes, improves ranking and application quality over time |

**Model policy:** smaller models handle extraction and classification; stronger models handle synthesis and planning. Escalation to a larger model happens only when a task genuinely needs deep reasoning or produces a high-impact output. This keeps per-application cost low enough for the automation to make economic sense at volume.

---

## Who is Project Atlas for?

### Students and freshers

For candidates working through **campus placements and off-campus drives**, Project Atlas removes the bottleneck that actually decides outcomes: application volume with per-application tailoring. Instead of applying to fifteen companies with one generic resume, a student applies to a hundred and fifty with a resume tuned to each job description, plus an outreach message to a real person at each company.

### Working professionals and career switchers

For a **career switcher**, the hard part is not finding jobs — it is framing existing experience as relevant to a different role. The Resume Optimization Agent rewrites achievements against the target job description, and the Matching Agent reports which skill gaps are closable and which are disqualifying, so effort goes where it converts.

### Universities and placement cells

Project Atlas includes a **university module** for placement offices: batch-level visibility into where students are applying, which employers are converting, where cohorts are being rejected, and which skill gaps recur across a batch. This turns **campus recruitment and placement management** from a spreadsheet exercise into measured operations.

### Enterprises and recruiting teams

The **enterprise module** targets the same pipeline from the employer side — sourcing, candidate ranking against requisitions, and outreach automation — on multi-tenant infrastructure with role-based access control and audit logging.

---

## Architecture at a glance

| Layer | Technology |
|---|---|
| Web application | Next.js, TypeScript, Tailwind CSS, shadcn/ui, React Query, Framer Motion |
| API gateway | REST, GraphQL, WebSocket |
| Core services | Auth, profiles, jobs, applications, referrals, outreach, analytics |
| AI services | Resume parsing, ranking, optimization, learning loop |
| Async layer | Kafka for durable event streams, RabbitMQ for short-lived retryable task queues |
| Data layer | PostgreSQL (system of record), Redis (cache, rate limiting, orchestration state), vector database (embeddings), S3 (raw files and generated artifacts) |
| Platform | Docker, Kubernetes, AWS, Cloudflare |
| Observability | OpenTelemetry, Prometheus, Grafana |

Full specifications live in [`/docs`](https://github.com/NiksheyYadav/autoapply/tree/main/docs): product architecture, database schema, API design, agent design, queue architecture, deployment, microservices, security model, infrastructure config, roadmap, sprints, testing, and monitoring.

---

## Frequently asked questions

### What does Project Atlas actually automate?
Resume parsing, continuous job discovery, candidate–job matching and scoring, ATS resume optimization per job description, application form submission, referral contact discovery, personalized recruiter outreach, and follow-up scheduling.

### Is Project Atlas a resume builder?
No. A resume builder produces one document from a template. Project Atlas generates a distinct ATS-optimized resume variant per job description, submits it, and then learns from whether that variant produced a callback.

### How is this different from an "easy apply" button?
An easy-apply button submits the same generic resume faster. Project Atlas tailors each submission, targets a human being at the company in parallel, and adjusts its ranking model based on which applications converted.

### Does Project Atlas help with ATS keyword optimization?
Yes. The Resume Optimization Agent reads the target job description, optimizes keyword coverage, and rewrites bullet points to raise the resume's ATS pass rate, without fabricating experience the candidate does not have.

### Can universities use Project Atlas for placements?
Yes — a university module is planned in Phase 3 of the roadmap, covering batch-level placement analytics, employer conversion tracking, and recurring cohort skill gaps.

### What is a multi-agent system, and why use one here?
A multi-agent system splits a complex task across specialized components with narrow responsibilities and explicit tool access, rather than asking one model to do everything. For the job pipeline this matters because parsing a resume, ranking a job, and writing an outreach email are genuinely different problems with different accuracy requirements and different cost profiles.

### Is Project Atlas open source?
The planning and implementation scaffold — architecture, schema, API design, and agent specifications — is public in this repository. Licensing for the application itself is being finalized before launch.

### Can I use Project Atlas today?
Not yet. Project Atlas is pre-launch. The fastest way to be notified is to **watch or star [the repository](https://github.com/NiksheyYadav/autoapply)**, or open an issue describing your use case — early use cases shape build order.

### Does automated applying get candidates blacklisted?
Automation that submits low-quality, untargeted applications at volume does damage reputations. Project Atlas is built on the opposite premise: per-application tailoring and a matching threshold, so the volume it produces is targeted volume. See [What Project Atlas is not](#what-project-atlas-is-not).

---

## What Project Atlas is not

- **Not a spam cannon.** Applications are gated on a compatibility score. Blasting every opening is an anti-goal, not a feature.
- **Not a resume fabricator.** The optimization agent reframes real experience against a job description. It does not invent employers, degrees, or skills.
- **Not a guarantee of interviews.** It automates effort and targeting. It does not manufacture qualification.
- **Not a job board.** Project Atlas discovers and ranks openings from existing sources; it does not host listings.

---

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| **Phase 1** | Repo scaffolding, auth, profile ingestion, resume parsing, basic job discovery | In progress |
| **Phase 2** | Matching, application workflow, outreach workflow, connector framework | Planned |
| **Phase 3** | University module, enterprise module, analytics and reporting, learning loop | Planned |
| **Phase 4** | Hardening, scaling, observability, compliance and admin tooling | Planned |

**Guiding principle:** ship the smallest safe version of each workflow before automating the next one.

---

## Glossary

- **ATS (Applicant Tracking System)** — Software employers use to filter and rank incoming applications, usually on keyword match, before a recruiter reads them.
- **Agent** — A component with a narrow responsibility and explicit tool access that performs one stage of the pipeline and returns structured output.
- **Embedding** — A numerical representation of text (a resume, a job description, a contact) that allows semantic similarity search rather than exact keyword match.
- **Orchestrator** — The top-level component that owns the user's objective and coordinates subagents.
- **Multi-tenant** — A single deployment serving multiple isolated customers (individuals, universities, enterprises) with separated data.
- **Vector database** — The store holding embeddings, used for matching resumes to jobs and candidates to contacts.

---

## Project links

- **Repository:** [github.com/NiksheyYadav/autoapply](https://github.com/NiksheyYadav/autoapply)
- **Technical documentation:** [`/docs`](https://github.com/NiksheyYadav/autoapply/tree/main/docs)
- **Report a bug or request a feature:** [Issues](https://github.com/NiksheyYadav/autoapply/issues)
- **Maintainer:** Nikshey Yadav

*Project Atlas is an AI job application automation platform for students, job seekers, universities, and recruiting teams. Last updated: September 2026.*
