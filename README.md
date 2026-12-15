# Nebula AI

Nebula AI is a space-themed chat application built with React, TanStack Start, Vite, Tailwind CSS, and Framer Motion. It supports Gemini and OpenRouter conversations and can augment responses with documents stored in a Supabase vector database.

## Features

- Cinematic intro sequence and animated cosmic workspace.
- Responsive sidebar with new-chat and saved-chat flows.
- Gemini and OpenRouter model selection.
- Streaming assistant responses.
- Optional Knowledge Base search using document embeddings and Supabase pgvector.
- PDF, text, Markdown, JSON, and CSV document ingestion.
- Google OAuth through Supabase Auth.
- Chat persistence in the Supabase `chats` table.

## Requirements

- Node.js 20.19 or newer (or Node.js 22.12 or newer).
- npm.
- A Google Gemini API key.
- A Supabase project for authentication, chat persistence, and vector search.
- An OpenRouter API key if OpenRouter models are enabled.

## Setup

1. Install dependencies:

   ```sh
   npm install
   ```

2. Create `.env.local` in the project root:

   ```dotenv
   VITE_GEMINI_API_KEY=your-gemini-api-key
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
   VITE_OPENROUTER_API_KEY=your-openrouter-api-key
   ```

   `VITE_OPENROUTER_API_KEY` is optional when using Gemini only. Do not commit `.env.local` or expose service-role keys in frontend code. Vite `VITE_*` variables are delivered to the browser.

3. Configure Supabase:

   - Create the `chats` table with the columns used by `src/services/chatStorage.ts`: `id`, `title`, `messages`, `model_used`, `user_id`, `created_at`, and `updated_at`.
   - Run [`supabase_rag_setup.sql`](supabase_rag_setup.sql) in the Supabase SQL Editor to enable pgvector, create `document_chunks`, create `match_document_chunks`, and configure API-role grants and RLS policies.
   - The ingestion UI supports unauthenticated and authenticated clients, so the migration explicitly allows both `anon` and `authenticated` roles. Re-run it against the live project if ingestion reports an RLS error.

## Development

Start the local development server:

```sh
npm run dev
```

Vite normally serves the app at `http://localhost:5173`. If that port is occupied, Vite selects another available port and prints the URL in the terminal.

Other commands:

```sh
npm run build       # Production build
npm run build:dev   # Development-mode build
npm run preview     # Preview the production build
npm run lint        # ESLint check
npm run format      # Format supported files with Prettier
```

## Project Structure

```text
src/
  components/       Reusable UI, chat, workspace, and ingestion components
  config/           Available model definitions
  hooks/             Chat state and authentication-aware persistence flow
  lib/               Gemini, OpenRouter, Supabase, PDF, RAG, and error utilities
  routes/            TanStack Router route definitions
  services/         Supabase chat storage helpers
  router.tsx        Router configuration
  start.ts          TanStack Start middleware configuration
```

The root route in `src/routes/index.tsx` switches from `IntroSequence` to `NebulaWorkspace`. `useChatStore` owns active messages, threads, model selection, authentication state, RAG retrieval, provider requests, and chat persistence.

## Chat Flow

1. The user selects a model and submits a message from `ChatInput`.
2. `useChatStore` optionally calls `searchKnowledgeBase` when RAG is enabled.
3. Gemini or OpenRouter receives the prompt and conversation history.
4. Response text is appended to the active message as provider output arrives.
5. The completed thread is saved to Supabase when an active thread ID exists.

## RAG Flow

`DocumentIngestModal` extracts document text, `chunkText` splits it into approximately 500-character chunks with 50-character overlap, and Gemini generates 768-dimensional embeddings. The chunks are inserted into `document_chunks`. During a RAG-enabled chat, the query is embedded and sent to the `match_document_chunks` Supabase RPC, which returns the three highest-scoring matches above the configured similarity threshold.

## Deployment Notes

- Configure all required environment variables in the deployment platform.
- Apply the Supabase SQL migration to the target project before enabling document ingestion.
- Use a server-side proxy or server-only secrets for production applications that require API keys to remain private. The current provider integrations run in the browser because they use `VITE_*` variables.
