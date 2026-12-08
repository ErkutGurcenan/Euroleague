# Eurostepper web

The Next.js frontend (TypeScript + Tailwind). Every page reads from the FastAPI
backend in `../api`, at `API_URL` (default `http://localhost:8000`).

```bash
npm install
npm run dev              # development, hot reload, http://localhost:3000
npm run lint
./serve.sh               # production: type check, build, (re)start on :3000
./serve.sh --no-build    # restart only (e.g. after a reboot)
```

`serve.sh` type-checks first, while the old server still runs, so a type error
stops there instead of taking the site down; `next build` skips its own check
(`next.config.ts`) because it needs more memory than the server has. The server
is stopped during the build so the two don't compete for memory.

This Next.js version has breaking changes from older docs: see
[AGENTS.md](AGENTS.md).
