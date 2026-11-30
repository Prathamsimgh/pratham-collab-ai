# Frequently Asked Questions

Short answers to common questions about Pratham Collab AI. For setup
and runtime errors, see [troubleshooting.md](troubleshooting.md).

## What is Pratham Collab AI?

A real-time collaborative text editor with an AI writing assistant.
Multiple people can edit the same document at once, with live cursors,
and ask the AI sidebar to rewrite, expand or summarise the selected
text.

## Do I need an API key to use the editor?

No. The editor and real-time collaboration work without any key. Keys
are only needed for the AI features (`OPENAI_API_KEY` or
`OPENROUTER_API_KEY`, plus `TAVILY_API_KEY` for web search in the AI
sidebar). Put them in `pratham-collab-ai/.env.local`.

## Which AI providers are supported?

OpenAI directly, or any OpenAI-compatible provider through OpenRouter.
The provider is picked by which key you set — see the AI section of
[troubleshooting.md](troubleshooting.md).

## How does collaboration work?

Documents sync over Yjs (`y-websocket`). Everyone opening the same
document URL shares one document; opening a fresh URL creates a new,
empty one.

## Where do I run the commands from?

The app lives in `pratham-collab-ai/`. Run `npm install`, `npm run
dev` and `npm run build` from inside that folder — the root
`package.json` only holds shared dev dependencies.

## What keyboard shortcuts are available?

See [keyboard-shortcuts.md](keyboard-shortcuts.md) for the full list.
