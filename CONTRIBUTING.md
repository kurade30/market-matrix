# Contributing to Market Matrix

## Dev Setup

```bash
git clone https://github.com/YOUR_USERNAME/market-matrix.git
cd market-matrix
npm install
cp .env.example .env.local
# Fill in your API keys
npx drizzle-kit push
npm run dev
# In a second terminal:
npx inngest-cli@latest dev
```

## Adding a New Agent

1. Create `lib/agents/your-agent.ts`
2. Follow the Inngest function pattern:

```typescript
import { inngest } from '@/lib/inngest/client';

export const yourAgent = inngest.createFunction(
  { id: 'your-agent', retries: 3 },
  { event: 'agent/your.event' },
  async ({ event, step }) => {
    const runId = await step.run('create-run', () => createAgentRun(...));
    const result = await step.run('execute', () => callClaude(...));
    await step.run('save', () => saveResult(...));
    await step.sendEvent('next', { name: 'agent/notify', data: {...} });
  }
);
```

3. Register it in `lib/inngest/functions.ts`
4. Add the event type to `lib/inngest/client.ts`

## Code Style

- TypeScript strict mode
- Drizzle for all DB access — no raw SQL
- All agent runs must log to `agentRuns` table
- Use `getUserMemoryContext(userId)` in every agent system prompt

## Pull Requests

- One feature per PR
- Include a short description of what the agent does
- Test with `npx inngest-cli@latest dev` locally before submitting
