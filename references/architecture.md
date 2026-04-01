# Fynd Extension Architecture Reference

## Table of Contents
1. [index.js — Bootstrap entry point](#indexjs)
2. [config.js — Convict schema](#configjs)
3. [app/common/connections.js — fit accessors](#connections)
4. [app/server.js — Express server](#serverjs)
5. [app/routes/app.router.js — Route example](#routes)
6. [app/middlewares/errorHandler.js](#errorhandler)
7. [app/common/logger.js](#logger)
8. [app/cron/index.js — Cron mode](#cron)
9. [app/worker/index.js — Worker mode](#worker)
10. [frontend/vite.config.js — Vite proxy](#vite)
11. [package.json — Backend deps](#packagejson)
12. [Dockerfile — Multi-stage](#dockerfile)
13. [.env.example](#env)

---

## index.js — Bootstrap entry point {#indexjs}

```javascript
"use strict";

const { logger } = require("fit/tracing");
require("dotenv").config();

const config = require("./app/common/config");
const mongo = require("fit/mongo");
const redis = require("fit/redis");

process.env.SERVER_TYPE = config.mode || "server";
process.env.PORT = String(config.port || 5080);
process.env.COOKIE_SECRET = process.env.COOKIE_SECRET || "ext.session";
process.env.SERVICE_NAME = config.application_name;

const connectionKey = config.application_name.replace(/-/g, "_").toLowerCase();
const mongoOptions = {
  [connectionKey]: {
    read: { maxPoolSize: 20, minPoolSize: 10, connectionTimeoutMS: 30000 },
    write: { maxPoolSize: 30, minPoolSize: 5, connectionTimeoutMS: 30000 },
  },
};

(async function () {
  try {
    await mongo.init(mongoOptions);
    await redis.init();
    logger.info("Connections initialized");
  } catch (err) {
    logger.error("Failed to init connections", err);
    process.exit(1);
  }

  const mode = config.mode || process.env.MODE || "server";

  if (mode === "server") {
    require("./app/init");
    require("./app/server");
  } else if (mode === "cron") {
    require("./app/cron");
  } else if (mode === "worker") {
    const { startHealthCheckDaemon } = require("fit/health-check");
    startHealthCheckDaemon();
    require("./app/worker");
  } else {
    logger.error(`Unsupported mode: ${mode}`);
    process.exit(1);
  }

  async function shutdown() {
    logger.info("Shutting down gracefully...");
    try {
      await mongo.close();
      await redis.close();
    } catch (err) {
      logger.error("Shutdown error", err);
    }
    process.exit(0);
  }

  process.on("SIGTERM", () => shutdown());
  process.on("SIGINT", () => shutdown());
})();
```

**Without fit** (no Azure DevOps SSH access):
```javascript
// Replace fit/mongo and fit/redis with direct connections
const mongoose = require("mongoose");
const Redis = require("ioredis");
await mongoose.connect(process.env.MONGO_URI);
const redisClient = new Redis(process.env.REDIS_URI);
```

---

## config.js — Convict schema {#configjs}

```javascript
"use strict";

const convict = require("fit/convict"); // or require("convict")
const _ = require("lodash");

const config = convict({
  application_name: {
    doc: "Service name — drives MONGO/REDIS env key prefix",
    format: String,
    default: "<EXTENSION_NAME>",
    env: "SERVICE_NAME",
  },
  env: {
    doc: "Node environment",
    format: ["production", "development", "test"],
    default: "development",
    env: "NODE_ENV",
  },
  mode: { format: String, default: "server", env: "MODE" },
  port: { format: "port", default: 5080, env: "PORT" },
  extension: {
    api_key: { format: String, default: "", env: "EXTENSION_API_KEY" },
    api_secret: { format: String, default: "", env: "EXTENSION_API_SECRET" },
    base_url: { format: String, default: "", env: "EXTENSION_BASE_URL" },
    cluster_url: { format: String, default: "https://api.fyndx0.de", env: "EXTENSION_CLUSTER_URL" },
  },
  sentry: {
    dsn: { format: String, default: "", env: "SENTRY_DSN" },
    environment: { format: String, default: "development", env: "SENTRY_ENVIRONMENT" },
  },
  log_level: { format: String, default: "info", env: "LOG_LEVEL" },
});

config.validate({ allowed: "strict" });
_.extend(config, config.get());
module.exports = config;
```

---

## app/common/connections.js — fit accessors {#connections}

```javascript
"use strict";

const { Fit } = require("fit");

function getConnectionKey() {
  return (process.env.SERVICE_NAME || "<EXTENSION_NAME>").replace(/-/g, "_").toLowerCase();
}

function getRedisClient() {
  const key = getConnectionKey();
  const redis = Fit.connections?.redis || {};
  return redis[key]?.write ?? Object.values(redis)[0]?.write ?? null;
}

function getMongoConnection() {
  const key = getConnectionKey();
  const mongo = Fit.connections?.mongo || {};
  return mongo[key]?.write ?? Object.values(mongo)[0]?.write ?? null;
}

module.exports = { getConnectionKey, getRedisClient, getMongoConnection };
```

---

## app/server.js — Express server {#serverjs}

```javascript
"use strict";

const { logger } = require("fit/tracing");
const { Sentry, init: initSentry } = require("fit/err/sentry");
initSentry();
const config = require("./common/config");
const cookieParser = require("cookie-parser");
const bodyParser = require("body-parser");
const path = require("path");
const fdkExtension = require("./fdk");
const { errorHandler } = require("./middlewares/errorHandler");
const Server = require("fit/server");
const { static: serveStatic } = require("express");
const appRouter = require("./routes/app.router");

const app = Server.Router();

app.use(Sentry.Handlers.requestHandler());
app.use(cookieParser(process.env.COOKIE_SECRET || "ext.session"));
app.use(bodyParser.json({ limit: "2mb" }));

// Serve built frontend
app.use(serveStatic(path.join(__dirname, "..", "dist")));

// Expose runtime env to frontend (window.env)
app.get("/env.js", (req, res) => {
  res.set("Content-Type", "application/javascript");
  res.send(`window.env = { HOST_MAIN_URL: "${config.extension.base_url}" };`);
});

// FDK auth/install/uninstall MUST come before API routes
app.use("/", fdkExtension.fdkHandler);

// Application proxy routes (storefront-level)
app.use("/api", fdkExtension.applicationProxyRoutes);

// Platform API routes (company-level, req.platformClient available)
const apiRoutes = fdkExtension.apiRoutes;
apiRoutes.use("/v1.0", appRouter);
app.use("/api", apiRoutes);

// SPA fallback
app.get("*", (req, res) => {
  res.sendFile(path.join(__dirname, "..", "dist", "index.html"));
});

app.use(Sentry.Handlers.errorHandler());
app.use(errorHandler);

Server.init({ server: app }, [], []);
Server.start();
logger.info(`Server started on port ${config.port}`);

module.exports = app;
```

---

## app/routes/app.router.js — Route example {#routes}

```javascript
"use strict";

const { Router } = require("express");
const router = Router();

// All routes here have req.fdkSession (company_id, etc.) and req.platformClient

router.get("/health", (req, res) => res.json({ status: "ok" }));

router.get("/applications", async (req, res, next) => {
  try {
    const { company_id } = req.fdkSession;
    const apps = await req.platformClient.configuration.getApplications({
      pageNo: 1,
      pageSize: 10,
    });
    res.json({ success: true, data: apps.items });
  } catch (err) {
    next(err);
  }
});

module.exports = router;
```

---

## app/middlewares/errorHandler.js {#errorhandler}

```javascript
"use strict";

const { logger } = require("../common/logger");

function errorHandler(err, req, res, next) {
  logger.error("Request error", { message: err.message, path: req.path, stack: err.stack });
  const status = err.statusCode || err.status || 500;
  res.status(status).json({
    success: false,
    message: err.message || "Internal server error",
  });
}

module.exports = { errorHandler };
```

---

## app/common/logger.js {#logger}

```javascript
"use strict";
const { logger } = require("fit/tracing");
module.exports = { logger };
// Without fit: use winston — const { createLogger, transports, format } = require("winston");
```

---

## app/cron/index.js — Cron mode {#cron}

```javascript
"use strict";

const { logger } = require("../common/logger");

async function runCron() {
  logger.info("Cron started");
  // Your scheduled logic — iterate companies, sync data, etc.
  logger.info("Cron complete");
  process.exit(0);  // CRITICAL: cron mode must exit when done
}

runCron().catch((err) => {
  logger.error("Cron failed", err);
  process.exit(1);
});
```

---

## app/worker/index.js — Worker mode {#worker}

```javascript
"use strict";

const Bull = require("bull");
const { logger } = require("../common/logger");
const config = require("../common/config");

const queue = new Bull("job-queue", {
  redis: config.redis?.host || process.env.REDIS_URI,
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: "exponential", delay: 1000 },
    removeOnComplete: true,
  },
});

queue.process(async (job) => {
  logger.info(`Processing job ${job.id}`, job.data);
  // async processing logic
});

queue.on("failed", (job, err) => logger.error(`Job ${job.id} failed`, err));
queue.on("completed", (job) => logger.info(`Job ${job.id} completed`));

logger.info("Worker started");
```

---

## frontend/vite.config.js — Vite proxy {#vite}

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  build: { outDir: "../dist", emptyOutDir: true },
  server: {
    port: 5173,
    proxy: {
      "/api": { target: "http://localhost:5080", changeOrigin: true },
      "/env.js": { target: "http://localhost:5080", changeOrigin: true },
      "/fp": { target: "http://localhost:5080", changeOrigin: true },
    },
  },
});
```

---

## package.json — Backend deps {#packagejson}

```json
{
  "name": "<EXTENSION_NAME>",
  "version": "1.0.0",
  "engines": { "node": ">=20.0.0" },
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "build": "cd frontend && npm install && npm run build",
    "test": "jest --detectOpenHandles"
  },
  "dependencies": {
    "@gofynd/fdk-extension-javascript": "^1.1.0",
    "body-parser": "^1.20.2",
    "cookie-parser": "^1.4.6",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "fit": "git+ssh://git@ssh.dev.azure.com/v3/GoFynd/CommonLibraries/fit.js#v2.5.4",
    "lodash": "^4.17.21",
    "mongoose": "^8.0.0"
  },
  "devDependencies": {
    "jest": "^29.7.0",
    "nodemon": "^3.1.0",
    "supertest": "^6.3.4"
  }
}
```

**Without fit**: replace `fit` with `convict`, `ioredis`, `winston`.

---

## Dockerfile — Multi-stage {#dockerfile}

```dockerfile
FROM node:20-alpine AS builder
RUN apk add --no-cache python3 make g++ git openssh bash

ARG SSH_PRIVATE_KEY
RUN mkdir -p /root/.ssh && \
    echo "${SSH_PRIVATE_KEY}" > /root/.ssh/id_rsa && \
    chmod 600 /root/.ssh/id_rsa && \
    ssh-keyscan ssh.dev.azure.com >> /root/.ssh/known_hosts

WORKDIR /srv/<EXTENSION_NAME>

COPY package*.json ./
RUN npm ci --legacy-peer-deps

COPY frontend/package*.json ./frontend/
WORKDIR /srv/<EXTENSION_NAME>/frontend
RUN npm ci
COPY frontend/ ./
RUN npm run build

WORKDIR /srv/<EXTENSION_NAME>
COPY . .

FROM node:20-alpine
WORKDIR /srv/<EXTENSION_NAME>
COPY --from=builder /srv/<EXTENSION_NAME> .
EXPOSE 5080
ENTRYPOINT ["node", "index.js"]
```

---

## .env.example {#env}

```bash
NODE_ENV=development
PORT=5080
MODE=server
SERVICE_NAME=<EXTENSION_NAME>
COOKIE_SECRET=ext.session
LOG_LEVEL=info

EXTENSION_API_KEY=
EXTENSION_API_SECRET=
EXTENSION_BASE_URL=https://<ngrok-id>.ngrok-free.app
EXTENSION_CLUSTER_URL=https://api.fyndx0.de

# Key formula: MONGO_<SERVICE_NAME_UPPERCASE_UNDERSCORE>_READ_WRITE
MONGO_<SERVICE_KEY>_READ_WRITE=mongodb://127.0.0.1:27017/<db_name>
REDIS_<SERVICE_KEY>_READ_WRITE=redis://localhost:6379/0

SENTRY_DSN=
SENTRY_ENVIRONMENT=development
```
