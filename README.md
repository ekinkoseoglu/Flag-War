# Flag-War

A YouTube live-stream game. Viewers type an English country name in the live chat and fight as that
country's flag inside a circle with a rotating gap. The last flag standing wins the round for its country.

```
YouTube live chat -> backend (reader, filters, queue) -> WebSocket -> frontend game page -> OBS Browser Source -> YouTube
```

## Monorepo layout

| Folder | What it is |
| --- | --- |
| `backend/` | Node.js + TypeScript service: reads YouTube live chat, filters names, manages the round queue, pushes events over WebSocket |
| `frontend/` | Vite + TypeScript HTML5 canvas game page; this page is what OBS captures and streams |
| `docs/` | Game rules and design notes (`docs/GAME_RULES.md` is the source of truth) |

There is no React and no NestJS. The game simulation runs in the browser page because the stream is that page's render.

## Status

Phase 0 (setup): repo skeleton, chat-read test script, blank OBS test page.
See `docs/GAME_RULES.md` for the full game specification.

## Secrets

Never commit `.env`, `client_secret*.json` or tokens. Use `.env.example` as the template.
