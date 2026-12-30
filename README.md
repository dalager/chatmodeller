# chatmodeller

Chat-driven form builder. Experiment.

An LLM edits a JSON form definition through tool calls. The form renders next to the chat.

## Architecture

<img src="docs/architecture.png" alt="Architecture: browser, Next.js server, LLM endpoint" width="560">

## Run

```bash
cp .env.example .env.local
npm install
npm run dev
```

Requires an OpenAI-compatible endpoint with tool calling. Set `OPENAI_BASE_URL`
to its API root (for example, `http://localhost:11434/v1`). The SDK appends
`/chat/completions`. Omit the variable to use OpenAI. An explicitly blank
value stops the request before any messages or credentials are sent.

## Stack

Next.js, Vercel AI SDK, zod, Tailwind.

## Docs

`/architecture` in the running app.
