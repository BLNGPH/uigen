# UIGen — AI-Powered React Component Generator

## Project Overview
Chat-based UI generation tool. Users describe React components, Claude generates them live using a virtual file system. Features a split panel: chat on the left, live preview + Monaco editor on the right.

## Tech Stack
- **Next.js 15** (App Router, Turbopack) + **React 19** + **TypeScript**
- **Tailwind CSS v4** + Radix UI components
- **Vercel AI SDK** (`ai`) + **@ai-sdk/anthropic** for Claude streaming
- **Prisma** + **SQLite** (`prisma/dev.db`)
- **JWT** (`jose`) + **bcrypt** for auth
- **Monaco Editor** for in-browser code editing
- **Babel standalone** for client-side JSX transformation
- **Vitest** + Testing Library for tests

## Commands
```bash
npm run dev        # Start dev server (Turbopack)
npm run dev:daemon # Start in background, logs to logs.txt
npm run build      # Production build
npm run test       # Run Vitest tests
npm run setup      # Install deps + generate Prisma + migrate DB
npm run db:reset   # Reset database
```

## Environment Variables
```
ANTHROPIC_API_KEY=sk-...   # Optional — falls back to MockLanguageModel if not set
JWT_SECRET=...             # Defaults to "development-secret-key" if not set
```

## Project Structure
```
src/
  app/
    page.tsx                  # Landing page; redirects auth users to their project
    [projectId]/page.tsx      # Main project page (auth required)
    main-content.tsx          # Resizable panel layout
    api/chat/route.ts         # Streaming chat endpoint (POST)
  actions/
    index.ts                  # signUp, signIn, signOut, getUser
    get-projects.ts / get-project.ts / create-project.ts
  components/
    chat/                     # ChatInterface, MessageList, MessageInput, MarkdownRenderer
    editor/                   # FileTree, CodeEditor (Monaco)
    preview/                  # PreviewFrame (sandboxed iframe)
    auth/                     # SignInForm, SignUpForm, AuthDialog
    ui/                       # Radix UI primitives
    HeaderActions.tsx          # Auth controls + project switcher
  lib/
    file-system.ts            # VirtualFileSystem class (in-memory)
    auth.ts                   # JWT session management
    prisma.ts                 # Prisma client singleton
    provider.ts               # Claude provider + MockLanguageModel fallback
    contexts/
      file-system-context.tsx # VFS state + tool call handling
      chat-context.tsx        # Chat state via useChat()
    tools/
      str-replace.ts          # str_replace_editor tool (create/view/edit files)
      file-manager.ts         # file_manager tool (rename/delete)
    transform/
      jsx-transformer.ts      # Babel JSX→JS + import map generation
    prompts/
      generation.tsx          # System prompt for Claude
  middleware.ts               # JWT protection for API routes
```

## Database Schema
```prisma
User   { id, email, password (bcrypt), projects }
Project { id, name, userId?, messages (JSON string), data (JSON string) }
```
Messages and VFS state are stored as JSON strings in the Project model.

## AI / Chat Architecture
1. User sends message → `useChat()` → `POST /api/chat`
2. `streamText()` calls Claude with system prompt + two tools:
   - `str_replace_editor`: create/view/str_replace/insert on VirtualFileSystem
   - `file_manager`: rename/delete files
3. Tool results update `file-system-context`, triggering re-render
4. `PreviewFrame` transpiles JSX (Babel) → blob URL import map → iframe render
5. On finish: project messages + VFS serialized → saved to DB

**Entry point convention:** Claude always creates `/App.jsx` as the root component.
**Import alias:** `@/` maps to virtual FS root (not disk).

## Auth Flow
- JWT stored in HTTP-only cookie (7-day expiry)
- Anonymous users: work tracked in localStorage (`anon-work-tracker.ts`)
- On sign-in: anonymous work migrated to a new persisted project

## Testing
Tests live alongside source in `__tests__/` folders. Run with `npm test`.
Key test files cover: ChatInterface, MessageList, MessageInput, FileTree, VirtualFileSystem, file-system-context, chat-context, jsx-transformer.
