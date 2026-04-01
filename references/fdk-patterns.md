# FDK Patterns Reference

## Table of Contents
1. [setupFdk — full config reference](#setupfdk)
2. [Callback patterns](#callbacks)
3. [Storage options](#storage)
4. [Server middleware order](#middleware)
5. [Access modes: offline vs online](#access-modes)
6. [Extension types and their FDK differences](#extension-types)
7. [Frontend: reading env + making API calls](#frontend)

---

## setupFdk — full config reference {#setupfdk}

```javascript
const fdkExtension = setupFdk({
  // Required
  api_key: "your_extension_api_key",
  api_secret: "your_extension_api_secret",
  base_url: "https://your-extension.example.com",  // must match Partners panel Launch URL
  cluster: "https://api.fyndx0.de",                 // Fynd API cluster

  // Required: callbacks
  callbacks: {
    auth: async (req) => { /* return redirect URL string */ },
    install: async (req) => { /* return launch URL or undefined */ },
    uninstall: async (req) => { /* cleanup, no return needed */ },
    auto_install: async (req) => { /* optional: for auto-provisioned extensions */ },
  },

  // Required: token storage
  storage: new MultiLevelStorage(redisPrefix, redisClient, mongoConnection, {}),

  // access_mode: "offline" (default) or "online"
  access_mode: "offline",

  // Optional: webhook config
  webhook_config: {
    api_path: "/v1.0/company/webhook",         // must be publicly reachable
    notification_email: "team@example.com",
    subscribe_on_install: true,                // auto-subscribe on install
    event_map: { /* see webhooks.md */ },
  },

  // Optional: enable debug logging in fdk
  debug: process.env.NODE_ENV !== "production",
});
```

---

## Callback patterns {#callbacks}

### auth callback
Called after OAuth completes. Must return a URL string that Fynd will redirect to.

```javascript
auth: async (req) => {
  const company_id = req.query.company_id;
  const application_id = req.query.application_id;

  // Company-level extension
  let url = `${req.extension.base_url}/company/${company_id}`;

  // App-level extension (include application_id)
  if (application_id) {
    url = `${req.extension.base_url}/company/${company_id}/application/${application_id}`;
  }

  // Optionally initialize company data on first auth
  await ensureCompanyRecord(company_id);

  return url;
},
```

### install callback
Called the first time an extension is installed on a company.

```javascript
install: async (req) => {
  const company_id = req.body.company_id;
  logger.info(`Installing extension for company ${company_id}`);
  // Initialize DB records, seed config, queue setup jobs
  await initializeCompany(company_id);
  return `${req.extension.base_url}/company/${company_id}`;
},
```

### uninstall callback
Called when extension is removed. No return value needed.

```javascript
uninstall: async (req) => {
  const company_id = req.body.company_id;
  logger.info(`Uninstalling for company ${company_id}`);
  // Cleanup: delete company data, cancel subscriptions, etc.
  await cleanupCompanyData(company_id);
},
```

### auto_install callback (logistics/payments extensions)
Used by specialized extension types (e.g., logistics) for auto-provisioning.

```javascript
auto_install: async (req) => {
  const company_id = req.body.company_id;
  // Set up logistics commercial configuration, etc.
  await setupLogisticsDefaults(company_id);
  return req;  // return req object
},
```

---

## Storage options {#storage}

### MultiLevelStorage (recommended — uses both Redis + MongoDB)
```javascript
const { MultiLevelStorage } = require("@gofynd/fdk-extension-javascript/express/storage");

const storage = new MultiLevelStorage(
  redisPrefix,   // string — becomes Redis key namespace (use extension slug or name)
  redisClient,   // ioredis client instance
  mongoConnection, // mongoose connection (or mongoose object itself)
  {}             // options (usually empty)
);
```

This stores FDK tokens in Redis (fast, TTL-managed) with MongoDB as fallback/persistence.

### RedisStorage (Redis-only, simpler)
```javascript
const { RedisStorage } = require("@gofynd/fdk-extension-javascript/express/storage");
const storage = new RedisStorage(redisClient, redisPrefix);
```

### MemoryStorage (development only — tokens lost on restart)
```javascript
const { MemoryStorage } = require("@gofynd/fdk-extension-javascript/express/storage");
const storage = new MemoryStorage();
```

---

## Server middleware order {#middleware}

The ORDER of middleware registration in `server.js` is critical. Wrong order = broken auth.

```javascript
// 1. Global middleware (body parsing, cookies, static files)
app.use(cookieParser(COOKIE_SECRET));
app.use(bodyParser.json());
app.use(serveStatic(distPath));

// 2. /env.js endpoint (before FDK)
app.get("/env.js", (req, res) => { /* window.env */ });

// 3. FDK handler FIRST (handles /fp/... OAuth routes, sets req.fdkSession)
app.use("/", fdkExtension.fdkHandler);

// 4. Application proxy routes (req.applicationClient available)
app.use("/api", fdkExtension.applicationProxyRoutes);

// 5. Platform API routes (req.platformClient available)
const apiRoutes = fdkExtension.apiRoutes;
apiRoutes.use("/v1.0", yourRouter);
app.use("/api", apiRoutes);

// 6. SPA fallback LAST
app.get("*", (req, res) => res.sendFile("dist/index.html"));

// 7. Error handler LAST
app.use(errorHandler);
```

**What each FDK-provided router gives you:**

| Property | What it does | Session available |
|---|---|---|
| `fdkHandler` | OAuth flow, session creation | — |
| `apiRoutes` | Company-level routes | `req.fdkSession`, `req.platformClient` |
| `applicationProxyRoutes` | App/storefront-level routes | `req.fdkSession`, `req.applicationClient` |

---

## Access modes: offline vs online {#access-modes}

### offline (default — use for most extensions)
- The extension acts as an independent company-level service
- Tokens are stored and refreshed automatically
- `req.platformClient` works even when no user is logged in
- Use for: background syncs, cron jobs, webhooks, company-level management

### online
- The extension acts on behalf of the currently authenticated user
- Token is bound to the user's session
- `req.platformClient` only works during an active user session
- Use for: user-specific actions, UI-driven flows where you need user context

```javascript
setupFdk({
  access_mode: "online",  // for user-context extensions
  // ... rest of config
});
```

---

## Extension types and their FDK differences {#extension-types}

### General / Private Extension
Standard extension. Use `setupFdk` as shown. Company-level by default.

### Logistics Extension
Uses `auto_install` callback for courier-partner account setup.
```javascript
auto_install: async (req) => {
  // Configure logistics commercial defaults for the company
  await setupCourierPartnerDefaults(req.body.company_id);
  return req;
},
```
Key webhook events: `application/courier-partner/assign`, `application/courier-partner/cancel`, `company/logistics-configuration/update`

### Payment Extension
Requires additional payment-specific configuration in Partners panel.
Auth flow is similar but may include payment gateway onboarding in install callback.

### Checkout Extension
Extension that modifies the checkout flow. Uses application-level APIs extensively.
```javascript
// Checkout extensions often use applicationProxyRoutes for storefront API calls
app.use("/api", fdkExtension.applicationProxyRoutes);
// req.applicationClient is available in these routes
```

---

## Frontend: reading env + making API calls {#frontend}

### index.html — load env.js before your bundle
```html
<head>
  <script src="/env.js"></script>  <!-- must be BEFORE main.jsx -->
</head>
```

### Reading BASE_URL in React
```javascript
const API_BASE = window?.env?.HOST_MAIN_URL ?? "";

// In a component
const response = await fetch(`${API_BASE}/api/v1.0/applications`, {
  credentials: "include",  // required — sends FDK session cookie
});
```

### Route structure
- Company-level: `/company/:company_id`
- Application-level: `/company/:company_id/application/:application_id`

```jsx
// App.jsx
<Routes>
  <Route path="/company/:company_id" element={<CompanyView />} />
  <Route path="/company/:company_id/application/:application_id" element={<ApplicationView />} />
</Routes>
```

### Getting company_id and application_id
```jsx
import { useParams } from "react-router-dom";
const { company_id, application_id } = useParams();
```
