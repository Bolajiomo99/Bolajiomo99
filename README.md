# Bolaji Jimoh Adigun

**AI Engineer · Go/Python · LLM apps** · Lagos, Nigeria

I put language models, speech and vision into products people actually use, and build the backend,
security and tests around them so they hold up. I mostly write Go, Python and TypeScript: Go and FastAPI
services on PostgreSQL, React and Next.js on the web, React Native with Expo on mobile, and Claude,
Gemini and Whisper on the AI side. I lead builds in teams and ship them to a live link.

[Portfolio](https://bolajijs.dev) · [LinkedIn](https://www.linkedin.com/in/bolajijimoh) · [X](https://x.com/bolajijimoh83)

---

## How I build AI features

- **The model never makes up the numbers.** The backend computes the facts; the model only words them.
  In NURU an output check rejects any naira figure that is not in the data. In Omi AI, Gemini only sees
  results that were already calculated.
- **Guardrails before and after the model.** Input checks for off-topic questions and prompt injection,
  masked data in the prompt, checks on the answer, and a log of every blocked attempt.
- **It still works when the AI is down.** Every AI feature has a fallback: templates, a built-in
  explainer, or free sources, so a demo or a customer never sees a broken screen.
- **People approve anything that matters.** Kin asks before anything with money or secrets. Ghost
  Protocol's AI suggestions never touch the timeline until an investigator accepts them.
- **Tested against reality.** Captured API responses instead of hand-typed fixtures, known-answer tests,
  concurrency tests for payments, and CI on every pull request.

## Featured projects

| Project | What it is | My role | Stack | Links |
|---|---|---|---|---|
| **NURU** | AI financial copilot that banks embed in their apps. Explains spending, forecasts and savings in English, Yorùbá, Igbo and Hausa, with guardrails around Claude | Lead the build of a team of eight; wrote most of the code | Go, Python, FastAPI, Claude, React, Expo, PostgreSQL | [Live demo](https://web-production-fd530.up.railway.app) · [Overview](https://github.com/Bolajiomo99/NURU-overview) |
| **Kin** | A pet fox on your phone that reads and drafts email, plans your calendar, replies to chats and answers to "Hey Kin" | Solo | React Native, Expo, Kotlin, Fastify, PostgreSQL, Claude | [kinmi.me](https://kinmi.me) · [Overview](https://github.com/Bolajiomo99/Kin-overview) |
| **Omi AI** | Weather and climate assistant: trend analysis of 45 years of NASA records for Lagos and Edo, by dashboard, text or voice. 1st place, NASA Space Apps Lagos | Team Omi; built the data engine and statistics, wrote 13 of 17 commits | Python, Flask, pandas, SciPy, NASA POWER, Gemini | [Live](https://omi-ai-production.up.railway.app) · [Code](https://github.com/SannaVanna/Omi-AI-NASA-space-apps-project) |
| **Ghost Protocol** | Evidence tool for investigators: one incident timeline from CCTV, access logs and statements, labelling every claim Supported, Contradicted, Inferred or Unresolved | Lead engineer of a team of seven | FastAPI, Next.js, TypeScript, Docker, Claude | [Demo](https://ghost-protocol-demo.onrender.com) · [Code](https://github.com/Ghost-Protocol-Team-1A/Ghost-Protocol) |
| **Kon-firm** | Store and shop counter on one inventory and one ledger; every payment confirmed by Monnify, replayed webhooks credited exactly once | My build (49 of 50 commits), API Conference Lagos 2026 developer challenge | Go, PostgreSQL, Monnify, SSE | [Live](https://konfirm.onrender.com) · [Code](https://github.com/Bolajiomo99/Kon-firm) |
| **Scoop** | Ordering platform for a Yaba food service: daily and subscription orders, live chat, admin and CEO dashboards | Client project, solo | Go, PostgreSQL, SSE, Web Push | [Live](https://scoopng.up.railway.app) · [Overview](https://github.com/Bolajiomo99/Scoop-overview) |

Each project's README has an architecture diagram, the live link and how to run its tests.
NURU, Kin and Scoop are private repositories, so their public overviews show the architecture and tests;
I'm happy to walk through the code on request.

## Hackathons

- **1st place, NASA International Space Apps Challenge 2026, Lagos**, and Lagos' Global Nominee with
  **Omi AI** (Team Omi). 16 teams presented.
- **3rd place, Bimpe AI Hackathon 2026** with **DIAL**: finish a computer task with an ordinary phone
  call, starting with a job application. My part: the project concept and testing.
  [Live](https://dial.anasmasama.dev) · [Code](https://github.com/Anasabubakar/DIAL)

## Stack

| Area | Tools |
|---|---|
| AI engineering | Claude API (Anthropic SDK), Gemini API, prompt design, prompt-injection checks, answer checking against data, retrieval with pgvector, Whisper, wake words (openWakeWord), face matching (face-api.js), pandas, NumPy, SciPy |
| Backend | Go (chi, pgx), Python (FastAPI, Flask), Node.js (Fastify), REST, WebSockets, SSE, JWT, passkeys (WebAuthn) |
| Web, mobile, desktop | TypeScript, React, Next.js, Vite, React Native, Expo, Kotlin (Android), Electron |
| Data | PostgreSQL, pgvector, Redis, AWS S3, SQL migrations, encrypted on-device storage |
| Security | Argon2id, AES-256-GCM per-user encryption, OTP sign-in, rate limiting, HMAC webhook verification |
| Shipping and testing | Docker, GitHub Actions, Railway, Render, Vercel, EAS Build, Sentry, UptimeRobot, Go tests, pytest, Vitest |

## Right now

- **Software Engineer Fellow (AI Native track)** at Learn2Earn NG, since February 2026
- **Backend AI Engineer intern** (self-paced training) at FlyRank AI, since July 2026
- **BSc Computer Science** at University of the People, 2026 – 2030

## Education and certificates

- BSc Computer Science, University of the People (2026 – 2030)
- AI Native Engineer, 01Edu (2026 – 2028) · AI Native Expert Developer, Learn2Earn (2026 – 2028)
- BSc Estate Management, University of Lagos · OND Mathematics and Statistics, Yaba College of Technology
- Building with LLMs, ATF AI School (Nov 2026) · Galactic Problem Solver, NASA Space Apps (Nov 2026)
- Code in Place 2026, Stanford University · Blockchain: Beyond the Basics, LinkedIn Learning
- Azure AI Mastery, Microsoft Imagine Cup Ambassador Challenge

## Get in touch

The quickest way is the contact form on [bolajijs.dev](https://bolajijs.dev/#contact), or
[LinkedIn](https://www.linkedin.com/in/bolajijimoh).
