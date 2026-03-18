# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps + generate Prisma client + run migrations
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run test         # Run Vitest unit tests
npm run lint         # ESLint via Next.js config
npm run db:reset     # Reset database (destructive)
```

## Environment Variables

- `ANTHROPIC_API_KEY` — Required for real AI responses; omit to use mock responses
- `JWT_SECRET` — Defaults to `"development-secret-key"` in dev

## Architecture

**UIGen** is an AI-powered React component generator. Users describe components in natural language; Claude generates and iteratively edits them with a live preview.

### Data Flow

1. User submits a prompt in `ChatInterface`
2. `chat-context.tsx` (Vercel AI SDK) streams to `/api/chat/route.ts`
3. The API route calls Claude with two tools: `str_replace_editor` (modify files) and `file_manager` (create/delete files)
4. Tool calls update the **virtual file system** (`lib/file-system.ts`) held in `FileSystemContext`
5. `PreviewFrame` transforms the virtual FS files via `lib/transform/jsx-transformer.ts` and renders them in an iframe
6. On save, the file tree + message history are persisted to SQLite via Prisma

### Key Modules

| Module | Purpose |
|--------|---------|
| `app/api/chat/route.ts` | Streaming AI endpoint; applies tool calls to file system and persists project |
| `lib/contexts/file-system-context.tsx` | In-memory virtual file system state shared across components |
| `lib/contexts/chat-context.tsx` | Vercel AI SDK integration; sends files + messages; handles tool-call side effects |
| `lib/tools/` | AI tool definitions (`str_replace_editor`, `file_manager`) |
| `lib/prompts/generation.tsx` | System prompt for component generation |
| `lib/transform/jsx-transformer.ts` | Transforms JSX for direct browser execution inside the preview iframe |
| `lib/auth.ts` | JWT session management (jose + bcrypt) |
| `actions/` | Server actions for auth and project CRUD |

### Database Schema (SQLite via Prisma)

- **User** — email, hashed password, owns projects
- **Project** — name, `messages` (JSON), `data` (JSON file tree), optional `userId` (null = anonymous)

### Authentication

JWT cookies via `lib/auth.ts`. Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem`. Anonymous users can generate components without signing in; projects are not persisted for anonymous sessions.

### Tech Stack

Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · Prisma/SQLite · Anthropic Claude + Vercel AI SDK · Monaco Editor · Shadcn/ui · Vitest
