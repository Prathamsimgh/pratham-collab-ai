# Troubleshooting

Common setup and runtime issues for Pratham Collab AI, and how to fix
them. The app lives in `pratham-collab-ai/` — run all commands from
there, not from the repo root.

## Install and build

### `npm install` fails or `next` is not found

The root `package.json` only holds shared dev dependencies (Tailwind,
PostCSS). Install inside the app folder:

```bash
cd pratham-collab-ai
npm install
```

### Turbopack build errors after a dependency upgrade

Clear the Next.js cache and rebuild:

```bash
rm -rf .next
npm run build
```

## AI features

### AI chat or toolbar returns an error

The AI sidebar needs an API key. Set one of these in
`pratham-collab-ai/.env.local` and restart the dev server:

```bash
OPENAI_API_KEY=sk-...
# or, as an alternative provider:
OPENROUTER_API_KEY=sk-or-...
```

Web search in the AI sidebar additionally needs `TAVILY_API_KEY`.
Without a key the editor still works — only the AI features are
unavailable.

### AI suggestions are slow or time out

The request goes to the provider's API, not to the local server.
Check the provider's status page and your network connection first;
a cold start on a free tier can also add a few seconds.

## Real-time collaboration

### Two browser tabs don't sync

Collaboration runs over Yjs (`y-websocket`). Make sure both tabs
open the same document URL (same document id in the address bar).
Opening a fresh document creates a new, empty shared doc — it will
not show the other tab's content.

### Cursor of the other user is missing

Cursor sharing is a separate Yjs awareness channel from the document
text. If text syncs but cursors don't, reload the tab; a stale
websocket connection keeps the document but drops awareness updates.

## Dev server

### Port 3000 already in use

```bash
npm run dev -- -p 3001
```

### Changes not showing after editing a component

Turbopack usually picks changes up instantly. If a component looks
stale, hard-refresh the browser (`Ctrl` + `Shift` + `R`) — the editor
state is kept in the shared Yjs document, so a refresh doesn't lose
your text.
