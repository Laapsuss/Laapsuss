### Mohamed El Mhamdi

Software Engineer · Agentic AI · Full-Stack · AI Reliability

I build and run complete products with AI coding agents: I write the specs and the rules, run several agents in parallel on separate branches and worktrees, and own the review, testing, integration and release of what they produce. Four years in regulated HealthTech taught me to treat validation and traceability as part of the product.

**Now** — Co-founder & CTO at [Klastay](https://klastay.com) (since June 2026), a vacation-rental marketplace for Morocco with direct price negotiation. Lead engineer of the web platform and sole developer of the Flutter app: architecture, PostgreSQL/Supabase backend, authentication, internal CRM, integrations (payments, KYC, maps, push, WhatsApp), CI/CD, and 90+ TestFlight builds through App Store and Google Play review — built with up to four Claude Code / Codex agents working in parallel.
→ **[Klastay engineering case study](https://github.com/Laapsuss/klastay-engineering-case-study)** — architecture, agent workflow, QA and releases.

**Also** — Velaris, a cross-platform VPN: Flutter app, native Swift iOS Network Extension, FastAPI/PostgreSQL control plane and Xray-based infrastructure (pre-launch, private beta).
→ **[Velaris engineering case study](https://github.com/Laapsuss/velaris-engineering-case-study)**

**Also** — [Dossina](https://dossina.com), a CRM with a multilingual client portal. In launch, with no real clients yet.

**Open source** — [Jarvis](https://github.com/Laapsuss/jarvis-agent), a personal assistant agent that runs on Hermes Agent (Nous Research) or offline. My part is the layer around the model: validated memory, human approval for sensitive actions, prompt-injection defences, tracing, and an 82-case eval suite that gates CI. Synthetic data, no production users.

**Before** — GENinCode, predictive genetics (HealthTech). AI Platform & Internal Tooling, Jul 2022 – Oct 2026.
- Built an LLM agent platform for regulated HealthTech — outputs used in FDA submission documentation, ~80% less manual effort, running fully automatically for non-technical teams.
- Agent orchestration with structured-output validation, evals and audit trails; browser execution with self-healing as the platform's foundation.

**What I work with**

- Agentic engineering: Claude Code, Codex, parallel agents, git worktrees, PR review, repository instruction files
- Backend & data: Python, FastAPI, PostgreSQL (RLS, RPCs), Supabase, REST APIs, auth, audit logs
- Web & mobile: TypeScript, Next.js, React, Flutter, Swift (iOS integration), Kotlin / Jetpack Compose
- Testing & delivery: Playwright, pytest, Selenium, Azure DevOps, GitHub Actions, Codemagic, Docker, CI/CD

**How I work with agents**

- Rules before code: each repository carries the invariants agents must not break (server-side pricing, forward-only migrations, privacy constraints).
- One task, one branch, one worktree; up to four in parallel.
- Evidence over claims: analysis, tests, build output and a run on staging before I integrate a change.
- Staging first, production through a promotion pull request — never directly.

[LinkedIn](https://www.linkedin.com/in/mohamed-el-mhamdi-8b889824b) · [klastay.com](https://klastay.com)
