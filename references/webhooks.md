# Webhooks Reference

## Table of Contents
1. [How Fynd webhooks work](#how-webhooks-work)
2. [Registering webhooks via fdk (correct way)](#registering-via-fdk)
3. [Event map file structure](#event-map)
4. [Handler signature and patterns](#handlers)
5. [Common event names](#event-names)
6. [Local testing with ngrok](#local-testing)
7. [Debugging webhook issues](#debugging)

---

## How Fynd webhooks work {#how-webhooks-work}

1. Your extension registers interest in specific event types via `webhook_config.event_map` in `setupFdk`
2. Fynd Platform sends HTTP POST requests to your `api_path` when those events occur
3. The `fdk` package handles signature verification and routing to the correct handler
4. You never need to implement signature verification manually — fdk does it

**Key rule**: Always use `webhook_config` in `setupFdk`, never create plain Express POST routes for platform events. Doing so bypasses fdk's signature verification and breaks subscription management.

---

## Registering webhooks via fdk {#registering-via-fdk}

```javascript
// app/fdk/index.js
const eventMap = require("../webhook/event-map");

const fdkExtension = setupFdk({
  // ...other config...
  webhook_config: {
    api_path: "/v1.0/company/webhook",   // publicly accessible endpoint
    notification_email: "team@example.com",
    subscribe_on_install: true,           // auto-subscribe when extension installs
    event_map: eventMap,
  },
});
```

The `api_path` must:
- Be publicly reachable (not behind auth)
- Return 200 for valid events (fdk handles this)
- Be the same across all companies (fdk routes to correct handler by company_id in payload)

---

## Event map file structure {#event-map}

Separate the event map into its own file for clarity:

```javascript
// app/webhook/event-map.js
const handlers = require("./handlers");

module.exports = {
  // Application-level events
  "application/order/placed": {
    handler: handlers.orderPlaced,
    version: "1",
  },
  "application/order/cancelled": {
    handler: handlers.orderCancelled,
    version: "1",
  },
  "application/shipment/create": {
    handler: handlers.shipmentCreate,
    version: "1",
  },
  "application/shipment/update": {
    handler: handlers.shipmentUpdate,
    version: "1",
  },

  // Company-level events
  "company/courier-partner/account-status": {
    handler: handlers.accountStatus,
    version: "1",
  },
  "company/logistics-configuration/update": {
    handler: handlers.logisticsConfigUpdate,
    version: "1",
  },
};
```

---

## Handler signature and patterns {#handlers}

```javascript
// app/webhook/handlers.js

// Handler signature: (eventData, company_id, application_id)
// application_id is undefined for company-level events

async function orderPlaced(eventData, company_id, application_id) {
  // eventData = the full webhook payload body from Fynd Platform
  // Always wrap in try/catch — fdk silently swallows uncaught handler errors
  try {
    const { order } = eventData;
    logger.info(`Order placed: ${order.id}`, { company_id, application_id });

    // Process async — queue to Bull if heavy
    await processOrder(order, company_id, application_id);
  } catch (err) {
    logger.error(`orderPlaced handler failed`, { err: err.message, company_id });
    // Don't re-throw unless you want fdk to log the error
  }
}

async function shipmentCreate(eventData, company_id, application_id) {
  try {
    const { shipment } = eventData;
    // Push to queue for async processing
    await shipmentQueue.add({ shipment, company_id, application_id });
  } catch (err) {
    logger.error("shipmentCreate handler failed", err);
  }
}

// For heavy processing, push to Bull queue instead of processing inline
async function orderCancelled(eventData, company_id, application_id) {
  await bullQueue.add("process-cancellation", { eventData, company_id, application_id });
}

module.exports = { orderPlaced, shipmentCreate, orderCancelled };
```

**Defensive handler pattern** — always log, always catch, queue heavy work:
```javascript
function createHandler(name, processFunc) {
  return async (eventData, company_id, application_id) => {
    try {
      logger.info(`Webhook received: ${name}`, { company_id });
      await processFunc(eventData, company_id, application_id);
      logger.info(`Webhook handled: ${name}`, { company_id });
    } catch (err) {
      logger.error(`Webhook handler failed: ${name}`, {
        error: err.message,
        company_id,
        application_id,
      });
    }
  };
}
```

---

## Common event names {#event-names}

### Application-level events (have application_id)
```
application/order/placed
application/order/cancelled
application/order/refund
application/shipment/create
application/shipment/update
application/shipment/cancelled
application/courier-partner/assign
application/courier-partner/cancel
application/courier-partner/ndr
application/catalog/product/create
application/catalog/product/update
application/catalog/product/delete
application/user/register
application/user/login
application/cart/checkout
```

### Company-level events (no application_id)
```
company/courier-partner/account-status
company/logistics-configuration/update
company/catalog/product/create
company/catalog/product/update
company/profile/update
```

### Format
- All event names use lowercase, forward-slash separated paths
- Pattern: `<scope>/<domain>/<action>`
- `scope` is either `application` or `company`

---

## Local testing with ngrok {#local-testing}

1. Start your extension server: `npm run dev` (runs on port 5080)
2. Start ngrok: `ngrok http 5080`
3. Copy the ngrok HTTPS URL to `.env`:
   ```
   EXTENSION_BASE_URL=https://abc123.ngrok-free.app
   ```
4. Update the Launch URL in Fynd Partners panel to match
5. The `api_path` becomes `https://abc123.ngrok-free.app/v1.0/company/webhook`
6. Inspect incoming webhook requests in the ngrok web UI: `http://127.0.0.1:4040`

**FDK CLI tunnel alternative:**
```bash
fdk extension preview
```
This uses Cloudflare tunnel automatically. Custom tunnel: `--tunnel-url https://your-ngrok-url`.

**Manual webhook trigger for testing** (use Fynd Partners panel):
- Go to Partners panel → Your extension → Webhooks
- Find the event and click "Replay" or trigger a test order in your dev store

---

## Debugging webhook issues {#debugging}

**Webhook handler not called:**
- Confirm `subscribe_on_install: true` OR manually subscribe via Partners panel
- Check the `api_path` is correct and publicly reachable (test with `curl -X POST <your_webhook_url>`)
- Verify the fdk version supports your event type (check `@gofynd/fdk-extension-javascript` changelog)

**Handler called but errors silently:**
- Always add try/catch in handlers — fdk will not surface uncaught errors to logs by default
- Add explicit logger.error calls to catch and surface failures

**Duplicate events:**
- Fynd may deliver webhooks more than once (at-least-once delivery)
- Make handlers idempotent: check if the event was already processed before acting
```javascript
async function shipmentCreate(eventData, company_id) {
  const { shipment } = eventData;
  const exists = await ShipmentModel.findOne({ shipment_id: shipment.id });
  if (exists) {
    logger.info("Duplicate webhook, skipping", { shipment_id: shipment.id });
    return;
  }
  // Process...
}
```

**Webhook signature verification failure:**
- Never manually implement webhook signature verification — let fdk handle it
- If you see auth errors, confirm `EXTENSION_API_SECRET` is correct
