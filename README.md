# The Growing Guide

A personalized garden-planning app. Users pick crops and enter a ZIP code; a scheduling algorithm (built on seed-supplier maturity data and local frost dates) generates a succession planting schedule and a 20+ page printable PDF planner. An LLM layer writes plan summaries, growing tips and companion-planting suggestions.

**Live:** https://thegrowingguide.com

![Plan overview](docs/plan-overview.png)

**Stack:** React, TypeScript, Vite, Mantine · AWS Amplify Gen 2 (AppSync, Lambda, Cognito, S3, SES) · OpenAI · Stripe · react-pdf · Vitest

## Development

```bash
# Frontend only
npm run dev

# Frontend accessible on local network (mobile testing)
npm run dev -- --host

# Backend sandbox with streaming logs
npx ampx sandbox --stream-function-logs
```

## Testing

- **Framework**: Vitest + React Testing Library
- **Setup file**: `src/test/setup.ts` (jsdom polyfills for Mantine)
- **Test location**: co-located with source (`*.test.ts` / `*.test.tsx`)
- **Pattern**: wrap components in `MemoryRouter` + `MantineProvider` for rendering tests

```bash
# Watch mode (re-runs on file changes)
npm test

# Single pass (CI-friendly)
npm run test:run
```

## Build

```bash
npm run build    # TypeScript compilation + Vite build
npm run lint     # ESLint
npm run preview  # Preview production build locally
```
