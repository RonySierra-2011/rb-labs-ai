# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Project: RB Labs AI

A full-stack ChatGPT + Discord hybrid AI platform with:
- Private AI chats (normal/fun mode toggle) powered by OpenAI via Replit AI integration
- Discord-style group chats with @RB mention detection for AI responses
- AI image generation gallery with search, favorites, download
- JWT-based auth (bcryptjs + jsonwebtoken), stored in localStorage as `rb_token`
- Guest login support
- Dark mode only (#0f0f0f bg, #1a1a1a cards, #3b82f6 blue accent)
- Logo at `/logo.png`, footer "© 2026 RB Labs – Created by ProyectRB"
- No emojis in UI — uses lucide-react icons

## Artifacts

- **`artifacts/rb-labs-ai`** — React + Vite frontend (port 22629)
- **`artifacts/api-server`** — Express 5 backend API (port 8080)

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
- **AI**: OpenAI via `@workspace/integrations-openai-ai-server`

## Database Schema

Tables: `users`, `chats`, `chat_messages`, `groups`, `group_members`, `group_messages`, `generated_images`

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Frontend Pages

- `/login` — Login with email/password or guest
- `/register` — Register new account
- `/chat` — AI chat welcome screen
- `/chat/:chatId` — Active AI chat with messages, fun/normal mode toggle
- `/groups` — Group chat listing and creation
- `/groups/:groupId` — Active group chat with members panel
- `/gallery` — AI image gallery with search, favorites, download, generate
- `/join/:inviteCode` — Auto-join group via invite link

## Key Files

- `artifacts/api-server/src/routes/chats.ts` — Private AI chat routes
- `artifacts/api-server/src/routes/groups.ts` — Group chat routes with @RB AI
- `artifacts/api-server/src/routes/images.ts` — Image generation routes
- `artifacts/api-server/src/routes/auth.ts` — JWT auth routes
- `artifacts/api-server/src/lib/auth.ts` — JWT middleware
- `lib/api-client-react/src/custom-fetch.ts` — Auto-attaches `rb_token` from localStorage
- `artifacts/rb-labs-ai/src/App.tsx` — Routing + auth protection

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
