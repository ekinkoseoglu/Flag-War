# Flag-War - project guide for Claude Code

- Monorepo with two folders: `backend/` (Node.js + TypeScript, no NestJS) and `frontend/` (Vite + TypeScript, canvas, no React). Never use the words "server" / "client" for folders.
- Game rules: `docs/GAME_RULES.md` is the source of truth. Keep code and docs consistent.
- All in-game text and the profanity filter are English only. Unknown-alphabet nicknames show as "Player".
- Never commit secrets (`.env`, `client_secret*.json`, tokens). Add new secret patterns to `.gitignore`.
- YouTube quota is limited (10,000 units/day by default); every API call should be counted and logged.
- Keep commits small, with clear messages.
