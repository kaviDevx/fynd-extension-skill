# Debugging Reference

Common errors with root causes and step-by-step fixes.

## Table of Contents
1. [Auth / session errors](#auth-errors)
2. [fit library errors](#fit-errors)
3. [Webhook errors](#webhook-errors)
4. [Frontend / env errors](#frontend-errors)
5. [FDK middleware errors](#fdk-errors)
6. [MongoDB / Redis errors](#db-errors)
7. [Deployment errors](#deploy-errors)
8. [Debugging workflow](#workflow)

---

## Auth / session errors {#auth-errors}

### "Invalid extension" or 401 on all requests
**Root cause**: `EXTENSION_API_KEY` or `EXTENSION_API_SECRET` doesn't match what's registered in Partners panel.
**Fix**: Go to Partners panel → Extensions → your extension → Settings. Copy exact key/secret to `.env`.

### Redirect loop after OAuth
**Root cause**: `EXTENSION_BASE_URL` doesn't match the Launch URL registered in Partners panel exactly.
**Fix**: Both must be identical (same protocol, no trailing slash, same domain). Update both `.env` and Partners panel to match.

### `req.fdkSession` is undefined
**Root cause**: Route is not mounted under `fdkExtension.apiRoutes`.
**Fix**: Ensure the route is registered under `apiRoutes`, not plain `app.use`:
```javascript
// WRONG
app.use("/api/v1.0", yourRouter);

// CORRECT
const apiRoutes = fdkExtension.apiRoutes;
apiRoutes.use("/v1.0", yourRouter);
app.use("/api", apiRoutes);
```

### `req.platformClient` is undefined
**Root cause 1**: Same as above — route not under `apiRoutes`.
**Root cause 2**: `fdkHandler` registered AFTER the API routes.
**Fix**: Register `fdkHandler` before ALL other routes:
```javascript
app.use("/", fdkExtension.fdkHandler);  // MUST be first
// Then your routes...
```

### Token refresh fails silently
**Root cause**: `MultiLevelStorage` constructor receives wrong arguments (e.g., wrong mongoose object).
**Fix**: Pass the mongoose connection object (not the mongoose module):
```javascript
// WRONG
new MultiLevelStorage(prefix, redis, require("mongoose"), {})

// CORRECT — pass the actual connection
const { mongoose } = require("fit/mongo");
new MultiLevelStorage(prefix, redis, mongoose, {})
// or for direct mongoose:
mongoose.connect(uri);  // connect first
new MultiLevelStorage(prefix, redis, mongoose, {})
```

---

## fit library errors {#fit-errors}

### `Cannot read properties of undefined (reading 'write')` in connections
**Root cause**: fit connection key doesn't match environment variable.
**Fix**: The key formula is critical:
- `SERVICE_NAME=my-ext` → key = `my_ext` (replace `-` with `_`, lowercase)
- Env var must be: `MONGO_MY_EXT_READ_WRITE=<connection_string>`

```javascript
// Debug: log the key your code is generating
const key = process.env.SERVICE_NAME.replace(/-/g, "_").toLowerCase();
console.log("Expected mongo env var:", `MONGO_${key.toUpperCase()}_READ_WRITE`);
```

### `fit/mongo` connected but models fail
**Root cause**: Models are required before `mongo.init()` completes.
**Fix**: Only require model files after `await mongo.init()`:
```javascript
// index.js
await mongo.init(mongoOptions);
// THEN require files that import Mongoose models:
require("./app/server");
```

### `fit/redis` timeout errors
**Root cause**: `REDIS_<KEY>_READ_WRITE` env var not set or Redis not running.
**Fix**: Verify env var matches key formula and Redis is accessible:
```bash
redis-cli ping  # should return PONG
```

### fit module not found
**Root cause**: No SSH access to GoFynd Azure DevOps.
**Fix**: Either set up SSH keys for `ssh.dev.azure.com` OR replace fit with direct equivalents:
- `fit/mongo` → `mongoose` directly
- `fit/redis` → `ioredis`
- `fit/tracing` → `winston`
- `fit/convict` → `convict`
- `fit/server` → plain `express()`
- `fit/err/sentry` → `@sentry/node`

---

## Webhook errors {#webhook-errors}

### Webhook events not received
**Step 1**: Check subscription status in Partners panel → your extension → Webhooks tab.
**Step 2**: Verify `api_path` is publicly reachable:
```bash
curl -X POST https://your-ngrok-url/v1.0/company/webhook
# Should get a response (even an error is fine — it means it reached your server)
```
**Step 3**: Check `subscribe_on_install: true` in webhook_config OR manually subscribe.

### Handler invoked but errors silently swallowed
**Root cause**: Uncaught error in handler — fdk silently catches it.
**Fix**: Wrap every handler in try/catch and log:
```javascript
async function myHandler(eventData, company_id) {
  try {
    // your logic
  } catch (err) {
    logger.error("myHandler failed", { err: err.message, company_id });
    // Add Sentry capture here if needed
    Sentry.captureException(err);
  }
}
```

### Webhook fires but wrong handler called
**Root cause**: Event name mismatch in `event_map`.
**Fix**: Event names are case-sensitive and slash-separated. Check exact spelling:
- Correct: `"application/shipment/create"` 
- Wrong: `"application/shipment/created"` or `"Application/Shipment/Create"`

---

## Frontend / env errors {#frontend-errors}

### `window.env is undefined`
**Root cause**: `/env.js` script tag is missing from `index.html` or loads after the main bundle.
**Fix**: Ensure `/env.js` is loaded BEFORE `main.jsx`:
```html
<script src="/env.js"></script>   <!-- BEFORE main bundle -->
<script type="module" src="/src/main.jsx"></script>
```

### Frontend can't reach `/api` routes in development
**Root cause**: Vite proxy not configured.
**Fix**: Add proxy config to `vite.config.js`:
```javascript
server: {
  proxy: {
    "/api": { target: "http://localhost:5080", changeOrigin: true },
    "/env.js": { target: "http://localhost:5080", changeOrigin: true },
    "/fp": { target: "http://localhost:5080", changeOrigin: true },
  },
}
```

### CORS errors on API calls
**Root cause**: Frontend calling Fynd APIs directly instead of through backend proxy.
**Fix**: Always route API calls through your extension backend (`/api/...`), not directly to `api.fynd.com`. The backend holds the session token.

### `credentials: "include"` missing
**Root cause**: Fetch calls don't send the FDK session cookie.
**Fix**: Add `credentials: "include"` to all API calls from the frontend:
```javascript
fetch("/api/v1.0/data", { credentials: "include" })
```

---

## FDK middleware errors {#fdk-errors}

### "Extension not found" error
**Root cause**: `cluster` URL doesn't match the environment your extension is registered in.
**Fix**: Use `https://api.fyndx0.de` for dev/sandbox, `https://api.fynd.com` for production.

### `fdkHandler` throws on startup
**Root cause**: Missing required fields in `setupFdk` call.
**Fix**: All of these are required: `api_key`, `api_secret`, `base_url`, `cluster`, `callbacks`, `storage`.

### Routes work locally but fail after deployment
**Root cause 1**: `EXTENSION_BASE_URL` still points to ngrok URL.
**Fix**: Update to your production domain.
**Root cause 2**: Cookies blocked due to missing `Secure` flag or SameSite policy.
**Fix**: Ensure the extension is served over HTTPS in production.

---

## MongoDB / Redis errors {#db-errors}

### Mongoose: "Model already compiled"
**Root cause**: Module being required multiple times (e.g., in tests or hot-reload).
**Fix**:
```javascript
// In model files, always check before compiling:
module.exports = mongoose.models.MyModel || mongoose.model("MyModel", schema);
```

### Redis: "Error: connect ECONNREFUSED"
**Root cause**: Redis is not running locally.
**Fix**: Start Redis with `redis-server` or `brew services start redis`.

---

## Deployment errors {#deploy-errors}

### Docker build fails on `npm ci` (fit library SSH issue)
**Root cause**: Docker doesn't have SSH keys for Azure DevOps.
**Fix**: Pass SSH key as build arg:
```dockerfile
ARG SSH_PRIVATE_KEY
RUN mkdir -p /root/.ssh && echo "${SSH_PRIVATE_KEY}" > /root/.ssh/id_rsa && \
    chmod 600 /root/.ssh/id_rsa && \
    ssh-keyscan ssh.dev.azure.com >> /root/.ssh/known_hosts
```
```bash
docker build --build-arg SSH_PRIVATE_KEY="$(cat ~/.ssh/id_rsa)" .
```

### Extension works in dev but 500 errors in production
**Root cause**: Environment variables not set in production.
**Fix**: Check every variable in `.env.example` is set in production.

---

## Debugging workflow {#workflow}

When given an error, follow this sequence:

1. **Read the full error** — check stack trace for first non-node_modules line
2. **Check the category** — auth? fit connection? webhook? frontend?
3. **Find the root cause** — don't patch symptoms, fix the actual issue
4. **Check env vars** — most Fynd extension errors trace back to missing/wrong env vars
5. **Trace the middleware chain** — is fdkHandler registered before your route?
6. **Add targeted logging** — add `logger.info(...)` at the exact failure point to confirm assumptions
7. **Verify with curl/ngrok inspector** — for webhook issues, inspect raw HTTP traffic

**Quick diagnostic checklist:**
```bash
# Are all env vars set?
cat .env | grep -E "EXTENSION_|MONGO_|REDIS_"

# Is MongoDB reachable?
mongosh --eval "db.runCommand({ ping: 1 })"

# Is Redis reachable?
redis-cli ping

# Is the server running?
curl http://localhost:5080/api/v1.0/health

# Is the FDK tunnel active?
curl https://your-ngrok-url/api/v1.0/health
```
