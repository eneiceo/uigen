# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps + prisma generate + prisma migrate
npm run dev          # Start dev server with Turbopack
npm run build        # Build for production
npm run lint         # Run ESLint
npm run test         # Run all Vitest tests
npm run db:reset     # Reset the SQLite database
```

Run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

## Environment

Copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY`. Without it, the app falls back to a mock language model that returns static responses.

## Architecture

UIGen is a Next.js 15 (App Router) application where users describe React components in natural language, Claude generates the code via tool calls, and the result is previewed live in the browser.

### Request Flow

1. User submits a prompt in `ChatInterface`
2. POST to `/api/chat` (streaming) with messages + current virtual filesystem state
3. Claude (`claude-haiku-4-5`) runs with two tools: `str_replace_editor` (create/view/edit files) and `file_manager` (directory ops)
4. Tool calls update the **VirtualFileSystem** — an in-memory tree, never written to disk
5. `FileSystemProvider` propagates changes via context to `CodeEditor` and `PreviewFrame`
6. `PreviewFrame` renders the component by running `App.jsx` through Babel standalone in an iframe
7. On stream completion, the project (messages + filesystem snapshot as JSON) is persisted to SQLite via Prisma if the user is authenticated

### Key Directories

- `src/app/` — Next.js pages and API routes. `[projectId]/` handles saved projects; `api/chat/route.ts` is the sole AI endpoint
- `src/components/` — UI split into `chat/`, `editor/`, `preview/`, `auth/`, and `ui/` (shadcn)
- `src/lib/` — Core logic:
  - `file-system.ts` — VirtualFileSystem class (in-memory, serializable to JSON)
  - `provider.ts` — Wraps `@ai-sdk/anthropic`; returns a mock when no API key is set
  - `contexts/` — `ChatProvider` and `FileSystemProvider` React contexts
  - `tools/` — AI tool definitions passed to the model
  - `prompts/` — System prompt (instructs Claude to target `App.jsx`, use `@/` imports, Tailwind CSS)
  - `transform/` — Code transforms applied before preview rendering
- `src/actions/` — Server actions for auth (`signUp`, `signIn`, `signOut`, `getUser`) and project CRUD
- `prisma/schema.prisma` — Two models: `User` (email/password) and `Project` (stores `messages` and `data` as JSON columns)

### AI Integration Details

- Model: `claude-haiku-4-5` via `@ai-sdk/anthropic`
- **Prompt caching** is enabled on the system message (Anthropic ephemeral cache) to reduce costs on repeated calls
- The system prompt mandates `/App.jsx` as the component entry point and `@/` for non-library imports
- The mock provider (`lib/provider.ts`) is activated automatically when `ANTHROPIC_API_KEY` is absent — useful for UI development without API costs

### Authentication

JWT sessions (7-day expiry, HttpOnly cookies) via the `jose` library. Anonymous users can generate components but cannot save projects. `anon-work-tracker.ts` monitors anonymous session activity.

### Testing

Vitest + React Testing Library with a jsdom environment. Tests live in `__tests__/` directories co-located with the components they test.

### Path Alias

`@/*` maps to `./src/*` (configured in `tsconfig.json` and respected by both Next.js and Vitest).
