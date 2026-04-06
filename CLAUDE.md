# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack (uses node-compat.cjs shim)
npm run dev:daemon   # Start dev server in background, logs to logs.txt
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (run all tests)
npx vitest run src/path/to/file.test.ts  # Run a single test file
npm run setup        # First-time setup: install + prisma generate + migrate
npm run db:reset     # Reset SQLite database
```

The `NODE_OPTIONS='--require ./node-compat.cjs'` prefix in scripts is a Node.js compatibility shim — required for bcrypt and native modules.

## Architecture

UIGen is a Next.js 15 App Router app where users chat with Claude to generate React components that render live in a browser preview. Everything runs in-memory via a **virtual file system** — no files are written to disk.

### Core data flow

1. User sends message in chat → POST `/api/chat` with messages + serialized virtual FS
2. `/src/app/api/chat/route.ts` streams Claude's response using Vercel AI SDK's `streamText()`
3. Claude calls tools to create/edit files in the virtual FS
4. `FileSystemContext` updates React state → triggers preview re-render
5. `PreviewFrame` transforms JSX via Babel standalone, builds an import map (local files → blob URLs, npm packages → esm.sh CDN), injects into an `<iframe>`

### Key systems

**Virtual File System** (`/src/lib/file-system.ts`)  
In-memory tree that Claude manipulates via tools. Serialized as JSON for DB persistence and API transmission. Tools available to Claude:
- `str_replace_editor` (`/src/lib/tools/str-replace.ts`) — create/view/edit files (mimics text editor commands)
- `file_manager` (`/src/lib/tools/file-manager.ts`) — delete/rename files

**JSX Transformation** (`/src/lib/transform/jsx-transformer.ts`)  
Takes all files from the virtual FS, transforms each via `@babel/standalone`, resolves `@/` path aliases to blob URLs of other transformed files, maps third-party imports to `esm.sh` CDN URLs, and produces a self-contained HTML document for the iframe.

**AI Integration** (`/src/lib/contexts/chat-context.tsx` + `/src/app/api/chat/route.ts`)  
Uses Vercel AI SDK. The system prompt is in `/src/lib/prompts/generation.tsx`. If `ANTHROPIC_API_KEY` is not set, falls back to a mock provider (`/src/lib/provider.ts`).

**Authentication** (`/src/lib/auth.ts`, `/src/actions/index.ts`, `/src/middleware.ts`)  
JWT cookies via `jose`, bcrypt passwords, Prisma/SQLite for user and project storage. Users can also browse anonymously — `anon-work-tracker.ts` tracks in-progress work before sign-in.

### UI layout

Three-panel resizable layout (`/src/app/main-content.tsx`):
- **Left**: Chat interface (`/src/components/chat/`)
- **Right top**: Live preview iframe (`/src/components/preview/PreviewFrame.tsx`)
- **Right bottom** (toggle): Monaco code editor + file tree (`/src/components/editor/`)

### Database

Prisma with SQLite. Schema: `User` (id, email, passwordHash) and `Project` (id, userId, name, files JSON, messages JSON). Run `npx prisma studio` to browse data.

### Tests

Test files live in `__tests__/` directories colocated with source (e.g., `src/lib/__tests__/`, `src/components/chat/__tests__/`). Uses Vitest + Testing Library.

### Path aliases

`@/*` maps to `./src/*` (configured in `tsconfig.json`).
