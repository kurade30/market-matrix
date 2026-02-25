# Market Matrix

> **AI Agent Intelligence Platform** — Eight autonomous agents that monitor markets, research assets, analyze patterns, and notify you. 24/7. No sleep.

![Status](https://img.shields.io/badge/status-live-00ff87?style=flat-square&labelColor=030507)
![Claude](https://img.shields.io/badge/powered%20by-Claude%20claude--opus--4--6-00aaff?style=flat-square&labelColor=030507)
![Inngest](https://img.shields.io/badge/orchestration-Inngest-f5a623?style=flat-square&labelColor=030507)
![Next.js](https://img.shields.io/badge/framework-Next.js%2015-white?style=flat-square&labelColor=030507)
![License](https://img.shields.io/badge/license-MIT-004d28?style=flat-square&labelColor=030507)

---

## Live Demo

Open `index.html` directly in your browser — no build step needed for the UI prototype.

For the full Next.js app with real agents, follow the [Quick Start](#quick-start) below.

---

## The Idea

**The user defines goals. The agents do the work.**

Market Matrix is not a chatbot with market data bolted on. It's an agent-first platform where every feature is powered by a specialized AI agent running autonomously in the background via Inngest.

```
User sets goal → Goal Agent plans → Research Agent gathers →
Analysis Agent finds insights → Memory Agent learns →
Notify Agent emails you
```

---

## Eight Agents

| Agent | Trigger | Purpose |
|-------|---------|---------|
| 🔍 **Research Agent** | Manual / Scheduled | Web search + URL reading → structured markdown report |
| 📊 **Analysis Agent** | Post data collection | DB queries + pattern detection + confidence scoring |
| 🚨 **Monitor Agent** | Cron every 5 min | Price thresholds, volume spikes, metric deviations |
| ✉️ **Notify Agent** | Event: alert triggered | HTML email delivery via Resend — throttled 10/hr |
| 💬 **Chat Agent** | User message | Contextual Q&A with memory + watchlist + reports |
| 📝 **Summary Agent** | Cron daily/weekly | Executive briefing sent every Monday 8am |
| 🧠 **Memory Agent** | After each chat | Extracts persistent user facts, injects into all agents |
| 🎯 **Goal Agent** | New goal created | Decomposes goals into executable sub-tasks |

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Framework | Next.js 15 (App Router) | Server Actions, streaming, edge-ready |
| AI / LLM | Anthropic Claude (claude-opus-4-6) | Tool use, multi-step reasoning |
| Orchestration | Inngest | Steps, retries, crons, event fan-out |
| Database | PostgreSQL + Drizzle ORM | Agent state, memory, run history |
| Auth | Better Auth | Sessions, OAuth (GitHub, Google) |
| Email | Resend | Transactional email for Notify Agent |
| UI | shadcn/ui + Tailwind CSS | Component system |
| Deploy | Vercel + Neon DB | Serverless, edge, zero-config |

---

## Quick Start

### 1. Clone

```bash
git clone https://github.com/YOUR_USERNAME/market-matrix.git
cd market-matrix
npm install
```

### 2. Environment Variables

```bash
cp .env.example .env.local
```

Fill in your `.env.local`:

```env
ANTHROPIC_API_KEY=sk-ant-...
INNGEST_EVENT_KEY=evt-...
INNGEST_SIGNING_KEY=signkey-...
DATABASE_URL=postgresql://user:pass@host/db
RESEND_API_KEY=re_...
EMAIL_FROM=noreply@yourdomain.com
BETTER_AUTH_SECRET=your-32-char-secret
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 3. Database

```bash
npx drizzle-kit push
```

### 4. Run

```bash
# Terminal 1 — Next.js app
npm run dev

# Terminal 2 — Inngest dev server
npx inngest-cli@latest dev
```

Open [http://localhost:3000](http://localhost:3000) · Inngest dashboard at [http://localhost:8288](http://localhost:8288)

---

## Project Structure

```
market-matrix/
├── index.html                    # UI Prototype (open directly in browser)
├── app/
│   ├── (auth)/login · register
│   ├── (dashboard)/
│   │   ├── page.tsx              # Dashboard
│   │   ├── agents · goals · alerts · chat · reports · settings
│   └── api/inngest/route.ts      # Inngest webhook (required)
├── lib/
│   ├── agents/                   # 8 agent implementations
│   ├── inngest/client.ts         # Typed Inngest client + Events
│   ├── claude/client.ts          # Anthropic client + tools
│   ├── db/index.ts               # Drizzle singleton
│   └── email/index.ts            # Resend templates
├── database/schema.ts            # Full Drizzle schema
├── .env.example
└── drizzle.config.ts
```

---

## How Agents Communicate

Agents fire typed Inngest events — never call each other directly:

```typescript
// Monitor Agent fires → Notify Agent picks up
await step.sendEvent('trigger-notify', {
  name: 'agent/notify',
  data: { userId, subject: '⚡ BTC Alert', body: '...', type: 'alert' },
});
```

---

## Memory System

Every agent gets user context injected automatically:

```typescript
const memories = await getUserMemoryContext(userId);
// → "Prefers bullet summaries (0.91) · Crypto + AI stocks (0.95) · Moderate risk (0.88)"
```

---

## License

MIT — built with [Claude](https://anthropic.com) · orchestrated by [Inngest](https://inngest.com) · 2026
