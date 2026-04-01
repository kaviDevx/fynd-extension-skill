# 🟠 fynd-extension — Fynd Extension Developer

A skill for Claude Code that acts as your **expert Fynd Platform extension engineer** — helping you build, debug, extend, and deploy Fynd extensions the right way.

## What it does

Gives you a specialized assistant that knows Fynd extensions inside out:

- **Debugging** — diagnoses `req.platformClient` undefined, fit connection failures, webhook silently not firing, auth loops, and more
- **Feature development** — adds REST/GraphQL API calls, new routes, Bull workers, cron jobs using the correct patterns
- **Webhooks** — sets up `webhook_config` in `setupFdk`, correct event names, handler signatures, and local testing
- **Scaffolding** — generates a full production-ready extension from scratch (server + cron + worker + React frontend)
- **SDK guidance** — knows Platform SDK, Application SDK, GraphQL SDK — recommends `fdk`-first always
- **Checklists** — development, testing, and deployment checklists built from real production extensions

**Key rule it enforces:** always uses `@gofynd/fdk-extension-javascript` (`fdk`) patterns before any manual implementation — correct `apiRoutes` mounting, `webhook_config` event maps, `MultiLevelStorage`, proper handler signatures.

## Install

```bash
npx skills add kaviDevx/fynd-extension-skill
```

Installs for all detected agents. Use `--agent` to target a specific one:

```bash
npx skills add kaviDevx/fynd-extension-skill --agent claude-code
```

## Usage

In any Claude Code session:

```
/fynd-extension
```

Or just ask any Fynd extension question — the skill triggers automatically.

## Example

> **"Why is `req.platformClient` undefined in my extension route?"**

```
Root cause: your route is mounted with plain `app.use('/api/v1.0', router)` instead
of under `fdkExtension.apiRoutes`. The FDK middleware only injects req.platformClient
for routes registered on apiRoutes — not arbitrary app.use paths.

Fix in server.js:

  // ✅ Correct
  const apiRoutes = fdkExtension.apiRoutes;
  apiRoutes.use('/v1.0', require('./routes/app.router'));
  app.use('/api', apiRoutes);

  // ❌ Wrong — FDK middleware never runs here
  app.use('/api/v1.0', require('./routes/app.router'));

Also make sure fdkHandler is registered BEFORE your routes:
  app.use('/', fdkExtension.fdkHandler);  // must be first
```

## Author

Built by [@kaviDevx](https://github.com/kaviDevx)
