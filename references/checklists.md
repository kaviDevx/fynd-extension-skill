# Extension Checklists

## Development Checklist

Work through this before considering a feature "done":

### Code quality
- [ ] Code follows existing patterns in the extension (same error handling, logging, naming conventions)
- [ ] No hardcoded API keys, secrets, or URLs — all in env vars
- [ ] `fit`-first: using `fit/mongo`, `fit/redis`, `fit/tracing`, `fit/convict` where available
- [ ] FDK patterns used correctly: `setupFdk`, `fdkHandler`, `apiRoutes`, `applicationProxyRoutes`
- [ ] Error handling in all async route handlers with `try/catch` + `next(err)`
- [ ] All webhook handlers wrapped in try/catch with explicit error logging
- [ ] No console.log statements — use `logger.info/error/warn` from `fit/tracing` or winston

### Security
- [ ] No SQL/NoSQL injection risk (use parameterized queries/Mongoose methods, never string concatenation)
- [ ] Input validation on all user-facing API endpoints
- [ ] No sensitive data in logs (no API keys, tokens, or PII)
- [ ] COOKIE_SECRET set and not default
- [ ] Sentry configured for error tracking in production
- [ ] All external webhooks (non-Fynd) validate an auth token before processing

### API design
- [ ] Routes return consistent shape: `{ success: true, data: ... }` or `{ success: false, message: ... }`
- [ ] Pagination implemented for all list endpoints (don't return unbounded arrays)
- [ ] HTTP status codes are accurate (200/201/400/401/404/500)
- [ ] `req.platformClient` used for Fynd API calls, not manual REST calls with hardcoded tokens

### Extension-specific
- [ ] `fdkHandler` registered BEFORE all API routes in `server.js`
- [ ] `auth` callback returns a URL with correct `company_id` (and `application_id` if applicable)
- [ ] `uninstall` callback cleans up company data
- [ ] Connection key matches `SERVICE_NAME` with dashes-to-underscores conversion
- [ ] `.env.example` updated with any new env vars

---

## Testing Checklist

### Functional testing
- [ ] Extension installs successfully from Partners panel (triggers `install` callback)
- [ ] OAuth flow completes and redirects to correct URL (tests `auth` callback)
- [ ] Extension uninstalls cleanly (triggers `uninstall` callback, data removed)
- [ ] All API routes return correct responses with valid session
- [ ] All API routes return 401 without session
- [ ] Each webhook event reaches its handler (verify with ngrok inspector)
- [ ] Frontend loads correctly at `/company/:company_id`
- [ ] `window.env.HOST_MAIN_URL` is set on page load

### Edge cases
- [ ] What happens when a company uninstalls and reinstalls? (clean state)
- [ ] What happens when Fynd API returns a 429 (rate limit)?
- [ ] What happens when MongoDB is temporarily unavailable?
- [ ] What happens with duplicate webhook events? (idempotency check)
- [ ] What happens when the auth token expires mid-session? (fdk should handle refresh)

### Load testing (pre-production)
- [ ] Identify expected peak load (concurrent companies × request rate)
- [ ] Run load test against staging (use k6 or similar)
- [ ] Monitor MongoDB connection pool during load
- [ ] Verify Redis handles concurrent MultiLevelStorage reads/writes

### Automated testing
- [ ] Unit tests for all business logic helpers (not just routes)
- [ ] Integration tests for key API routes (use supertest)
- [ ] Test webhook handlers directly with fixture data
- [ ] Tests run with `npm test` and all pass before merging

```javascript
// Example: testing a webhook handler directly
const { orderPlaced } = require("../app/webhook/handlers");
const mockEventData = require("./fixtures/orderPlacedPayload");

describe("orderPlaced webhook handler", () => {
  it("processes order without throwing", async () => {
    await expect(orderPlaced(mockEventData, "123", "app123")).resolves.not.toThrow();
  });
});
```

### Cross-environment testing
- [ ] Test on fyndx0 (dev sandbox) before staging
- [ ] Test on fyndx1 (staging) before production
- [ ] Verify cluster URL is correct for each environment

---

## Deployment Checklist

### Pre-deployment
- [ ] All tests pass (`npm test`)
- [ ] Frontend built successfully (`npm run build` — check dist/ is populated)
- [ ] No leftover debug code or `console.log` statements
- [ ] `.env.example` is up to date and matches production env vars needed
- [ ] Docker image builds locally: `docker build .`

### Environment configuration
- [ ] All env vars from `.env.example` are set in production environment
- [ ] `NODE_ENV=production`
- [ ] `EXTENSION_CLUSTER_URL=https://api.fynd.com` (not fyndx0.de)
- [ ] `EXTENSION_BASE_URL` points to production domain (HTTPS, no trailing slash)
- [ ] `SENTRY_DSN` configured
- [ ] MongoDB and Redis connection strings point to production instances

### Infrastructure
- [ ] Health check endpoint implemented and accessible: `GET /api/v1.0/health`
- [ ] Docker health check configured in Dockerfile or orchestration config
- [ ] Process restarts automatically on crash (Docker restart policy or PM2)
- [ ] Log aggregation configured (logs from `fit/tracing` should route to your log system)
- [ ] Sentry error tracking receiving events in production

### Observability
- [ ] Key metrics tracked: request rate, error rate, API latency
- [ ] Alerts configured for: high error rate, pod restarts, connection pool exhaustion
- [ ] Webhook processing lag monitored (if using Bull queue)

### Rollback plan
- [ ] Previous Docker image tagged and accessible for immediate rollback
- [ ] Database migrations (if any) are backward-compatible
- [ ] Rollback tested in staging

### Post-deployment verification
- [ ] Health check returns 200: `curl https://your-extension.example.com/api/v1.0/health`
- [ ] Extension installs from Partners panel successfully
- [ ] Auth flow works end-to-end
- [ ] At least one webhook event processed successfully
- [ ] Sentry showing no unexpected errors in first 30 minutes
- [ ] Monitor Grafana/dashboards for anomalies in first hour

---

## FDK CLI Quick Reference

```bash
# Install FDK CLI globally
npm install -g @gofynd/fdk-cli

# Login to your Fynd Partners account
fdk login

# Create a new extension (generates boilerplate)
fdk extension init

# Preview locally (starts Cloudflare tunnel automatically)
fdk extension preview

# Preview with custom tunnel (e.g., ngrok already running)
fdk extension preview --tunnel-url https://abc123.ngrok-free.app

# Seed your dev store with sample products
fdk populate
```
