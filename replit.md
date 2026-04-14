# AI Search Engine

## Overview

AI-powered search engine that takes user questions, searches the web via Tavily, and generates comprehensive AI answers using OpenAI GPT-5.2. Results are displayed with sources in a side panel.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui
- **AI**: OpenAI GPT-5.2 via Replit AI Integrations
- **Web Search**: Tavily API
- **Markdown**: react-markdown + remark-gfm

## Architecture

1. User enters a question in the frontend
2. Frontend calls `POST /api/search` with the query
3. Backend searches Tavily for 5 web results
4. Backend sends the question + search results to OpenAI GPT-5.2
5. AI generates an answer citing sources [1], [2], etc.
6. Frontend displays the markdown answer + source cards in a side panel

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Environment Variables

- `TAVILY_API_KEY` — Tavily API key for web search
- `AI_INTEGRATIONS_OPENAI_BASE_URL` — OpenAI proxy URL (auto-configured)
- `AI_INTEGRATIONS_OPENAI_API_KEY` — OpenAI proxy key (auto-configured)

## Key Files

- `artifacts/ai-search/` — React frontend (Vite)
- `artifacts/api-server/src/routes/search/index.ts` — Search API endpoint
- `lib/api-spec/openapi.yaml` — OpenAPI spec
- `lib/integrations-openai-ai-server/` — OpenAI integration library
