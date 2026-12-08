# Diligentify — case study

A live, solo-built AI voice-interview SaaS: a real-time AI interviewer that adapts to the candidate, scores answers in ~500 ms, and never asks the same question twice.

🔗 **Live:** [diligentify.vercel.app](https://diligentify.vercel.app)

> This is a **case study**, not the source. Diligentify is a live commercial product, so the codebase stays private. This repo documents the architecture and the engineering decisions behind it.

---

## What it does
Users hold a real-time spoken conversation with an AI interviewer (not a chatbot): the AI listens, scores each answer, adapts difficulty and follow-up depth, and runs a full mock-interview flow end-to-end — across 230+ profession templates and multiple languages (EN/ES/RU+), with subscriptions and token-based billing.

## Architecture

```
Browser (mic/voice)
   │  WebRTC / audio stream
   ▼
OpenAI Realtime API  ◄──►  WebSocket state-machine server (Node.js, Railway)
   │  sub-second voice                     │  orchestrates flow, scoring, AI turn-taking
   ▼                                       ▼
GPT-4o reasoning                  Postgres + pgvector (Supabase, RLS)
                                  └─ RAG: question dedup + cross-session memory

Next.js frontend (Vercel)  ──►  Stripe (subscriptions, token packs, setup intents)
```

## Engineering highlights
- **Real-time voice engine** — OpenAI Realtime API with sub-second response latency; users talk to the AI like a real interviewer. Turn-taking, interruption handling, and streaming managed by a WebSocket state machine.
- **62-node adaptive decision graph (9 AI action types)** — dynamically routes the interview on answer quality, adjusting difficulty, mood, and follow-up depth in real time.
- **RAG over pgvector** — vector-similarity dedup so no question repeats within or across sessions; cross-session memory of the candidate.
- **Billing** — Stripe subscriptions + token packs + setup intents; freemium model (~75% gross margin).
- **Breadth** — 230+ profession templates, multi-language (EN/ES/RU+), gamification (XP, streaks, leaderboards), session recovery.
- **Solo, end-to-end** — product design, frontend, Node.js WebSocket backend, AI orchestration, payments, and deployment.

## Stack
Next.js · TypeScript · Node.js · WebSocket · OpenAI Realtime API · GPT-4o · pgvector · Supabase / PostgreSQL (RLS) · Stripe · Vercel · Railway

---
*Built by Maksims Vološčuks — [LinkedIn](https://www.linkedin.com/in/maksims-volo%C5%A1%C4%8Duks-13152656/) · [github.com/maxeq](https://github.com/maxeq)*
