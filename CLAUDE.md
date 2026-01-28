# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI (via Anthropic API) to generate React components based on natural language descriptions. Components are created in a virtual file system (no files written to disk) and rendered in real-time with an in-browser JSX transformer.

## Development Commands

### Initial Setup
```bash
npm run setup
```
Installs dependencies, generates Prisma client, and runs database migrations.

### Development Server
```bash
npm run dev
```
Starts Next.js dev server with Turbopack at http://localhost:3000.

```bash
npm run dev:daemon
```
Starts server in background, writes logs to logs.txt.

### Testing
```bash
npm test
```
Runs Vitest tests with jsdom environment. Tests use React Testing Library and are located in `__tests__` directories alongside components.

```bash
npm test -- path/to/test.test.tsx
```
Run a single test file.

### Build & Database
```bash
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
npm run db:reset     # Reset database (force)
```

## Architecture

### Virtual File System & Component Generation

The core architecture revolves around a **VirtualFileSystem** class (`src/lib/file-system.ts`) that manages an in-memory file tree. This is crucial to understand:

- **No Disk I/O**: User-generated components exist only in memory, stored as FileNode objects with path/content
- **AI Tool Integration**: The VFS exposes two AI tools (`str_replace_editor` and `file_manager`) that Claude uses to create/edit files
- **Serialization**: Projects serialize VFS state to database as JSON for persistence

### Component Preview Pipeline

1. **User Request** → Chat API (`src/app/api/chat/route.ts`)
2. **AI Generation** → Claude creates files using VFS tools (see `src/lib/tools/`)
3. **JSX Transformation** → Babel transforms JSX to JS in-browser (`src/lib/transform/jsx-transformer.ts`)
4. **Import Map Creation** → Creates blob URLs for all modules, maps @/ aliases to root
5. **Preview Render** → Injects transformed code into sandboxed iframe with import map

The preview system (`src/components/preview/PreviewFrame.tsx`) uses:
- Blob URLs for in-memory module storage
- Import maps for module resolution (including esm.sh for third-party packages)
- Tailwind CDN for styling
- Error boundary for runtime errors
- Syntax error display for transform failures

### AI Provider System

`src/lib/provider.ts` implements a **MockLanguageModel** that provides static component generation when `ANTHROPIC_API_KEY` is not set. This allows the app to function without API access by returning pre-built Counter/Form/Card components through a multi-step tool-calling flow.

When API key is present, uses `claude-haiku-4-5` model via Vercel AI SDK.

### Authentication & Projects

- **JWT-based auth** (`src/lib/auth.ts`): Uses `jose` library, 7-day sessions stored in HTTP-only cookies
- **Anonymous mode**: Users can work without login, but projects aren't persisted
- **Project persistence**: Registered users' projects saved to SQLite (Prisma) with serialized VFS state and message history
- **Database**: Prisma with SQLite (`prisma/dev.db`), schema in `prisma/schema.prisma`
- **Prisma client**: Generated to `src/generated/prisma/` (not the default location)

### File Organization

```
src/
├── app/                    # Next.js 15 App Router
│   ├── [projectId]/       # Dynamic route for loading saved projects
│   ├── api/chat/          # Streaming chat endpoint for AI
│   └── page.tsx           # Home page with auth dialog
├── components/
│   ├── chat/              # Chat UI (MessageList, MessageInput, MarkdownRenderer)
│   ├── editor/            # Code editor with Monaco, FileTree navigation
│   ├── preview/           # PreviewFrame with iframe rendering
│   └── auth/              # SignIn/SignUp forms, AuthDialog
├── lib/
│   ├── file-system.ts     # VirtualFileSystem class (core)
│   ├── tools/             # AI tool definitions (str-replace, file-manager)
│   ├── transform/         # JSX → JS transformer with Babel
│   ├── contexts/          # React contexts (FileSystemContext, ChatContext)
│   ├── prompts/           # System prompts for AI
│   ├── auth.ts            # JWT session management
│   ├── provider.ts        # AI provider (real + mock)
│   └── prisma.ts          # Prisma client singleton
├── actions/               # Next.js server actions (create-project, get-project)
└── hooks/                 # React hooks (use-auth)
```

### Key Patterns

**@/ Import Alias**: Configured in tsconfig.json, maps to `./src/*`. The JSX transformer also handles this in the preview by creating import map entries.

**AI Tool Protocol**: Claude receives a system prompt (`src/lib/prompts/generation.tsx`) instructing it to:
- Always create `/App.jsx` as entry point
- Use `@/` for local imports
- Style with Tailwind classes
- Operate on virtual FS root (`/`)

**File System Context**: `FileSystemContext` wraps VFS instance and provides React hooks for file operations. Uses `refreshTrigger` counter to force preview re-renders.

**Streaming UI**: Chat uses Vercel AI SDK's `useChat` hook with streaming responses. Tool calls are rendered as they execute.

## Environment Variables

```bash
ANTHROPIC_API_KEY=sk-ant-...  # Optional - falls back to mock provider
JWT_SECRET=...                # Optional - defaults to "development-secret-key"
```

## Testing Notes

- Tests use Vitest with jsdom
- React Testing Library for component tests
- File system tests cover VFS operations (create, rename, delete, serialize)
- Chat context tests verify message management
- Located in `__tests__/` directories adjacent to source files
