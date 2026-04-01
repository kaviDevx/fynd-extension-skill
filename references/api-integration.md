# API Integration Reference

## Table of Contents
1. [Platform SDK (company-level)](#platform-sdk)
2. [Application SDK (storefront-level)](#application-sdk)
3. [Pagination patterns](#pagination)
4. [Error handling](#error-handling)
5. [Using platformClient outside of request context](#outside-request)
6. [Common API namespaces and methods](#api-namespaces)

---

## Platform SDK (company-level) {#platform-sdk}

The Platform SDK gives access to company-level operations. `req.platformClient` is an instance
of the Platform SDK client, already authenticated for the current company.

```javascript
// Available in routes mounted under fdkExtension.apiRoutes
router.get("/data", async (req, res, next) => {
  try {
    const client = req.platformClient;
    const { company_id } = req.fdkSession;

    // Everything under client.* is a Platform API namespace
    const result = await client.someNamespace.someMethod(params);
    res.json(result);
  } catch (err) {
    next(err);
  }
});
```

### Getting an application-scoped Platform client
```javascript
// For operations on a specific sales channel (application)
const appClient = req.platformClient.application(application_id);

// Now appClient has application-scoped APIs
const appDetails = await appClient.configuration.getAppBasicDetails();
const products = await appClient.catalog.getProducts({ pageNo: 1, pageSize: 10 });
```

---

## Application SDK (storefront-level) {#application-sdk}

The Application SDK is for storefront/customer-facing operations.
`req.applicationClient` is available in routes under `fdkExtension.applicationProxyRoutes`.

```javascript
// Routes under fdkExtension.applicationProxyRoutes
app.use("/api/application", fdkExtension.applicationProxyRoutes);

router.get("/catalog", async (req, res, next) => {
  try {
    const appClient = req.applicationClient;
    const products = await appClient.catalog.getProductDetailBySlug({ slug: "product-slug" });
    res.json(products);
  } catch (err) {
    next(err);
  }
});
```

---

## Pagination patterns {#pagination}

Most Fynd list APIs are paginated. Always handle pagination — never assume one page is complete.

### Simple paginated fetch
```javascript
async function getAllApplications(platformClient) {
  const items = [];
  let pageNo = 1;
  const pageSize = 100;

  while (true) {
    const result = await platformClient.configuration.getApplications({
      pageNo,
      pageSize,
    });

    items.push(...(result.items || []));

    // Check if more pages exist
    if (!result.page?.has_next || result.items?.length < pageSize) break;
    pageNo++;
  }

  return items;
}
```

### Page object structure (common across APIs)
```javascript
{
  items: [...],
  page: {
    type: "number",
    size: 100,
    current: 1,
    has_next: true,
    item_total: 450
  }
}
```

---

## Error handling {#error-handling}

Fynd API errors throw structured error objects. Always handle them explicitly.

```javascript
try {
  const result = await client.catalog.getProducts({ pageNo: 1, pageSize: 10 });
} catch (err) {
  if (err.status === 401 || err.statusCode === 401) {
    // Auth error — token expired or invalid
    logger.error("Platform API auth error", { company_id, err: err.message });
    return res.status(401).json({ success: false, message: "Unauthorized" });
  }

  if (err.status === 404) {
    return res.status(404).json({ success: false, message: "Resource not found" });
  }

  if (err.status >= 500) {
    // Upstream Fynd API error
    logger.error("Fynd API server error", { status: err.status, body: err.response?.data });
    return res.status(502).json({ success: false, message: "Upstream error" });
  }

  throw err; // Let global error handler deal with it
}
```

### Common error shapes from Fynd APIs
```javascript
// HTTP error shape
{
  status: 400,        // or statusCode
  message: "...",
  code: "ERROR_CODE",
  response: {
    data: { message: "...", code: "...", errors: [...] }
  }
}
```

---

## Using platformClient outside of request context {#outside-request}

For cron jobs, workers, and webhooks that need to call Fynd APIs without an HTTP request:

```javascript
const { PlatformClient } = require("@gofynd/fdk-extension-javascript/express");
// or from the fdk extension instance:

async function callFyndAPIForCompany(fdkExtension, company_id) {
  // Get a platformClient for a specific company using stored tokens
  const platformClient = await fdkExtension.getPlatformClient(company_id);
  
  const apps = await platformClient.configuration.getApplications({
    pageNo: 1,
    pageSize: 10,
  });
  
  return apps;
}
```

In cron and worker contexts, import `fdkExtension` from `app/fdk/index.js` and call `getPlatformClient(company_id)` directly.

---

## Common API namespaces and methods {#api-namespaces}

These are the most frequently used Platform SDK namespaces:

### Configuration
```javascript
// List all sales channels (applications)
await client.configuration.getApplications({ pageNo: 1, pageSize: 50 });

// Get app basic details (scoped client)
await client.application(appId).configuration.getAppBasicDetails();

// Get store configs
await client.application(appId).configuration.getAppStores({ pageNo: 1, pageSize: 50 });
```

### Catalog
```javascript
// Products (company-level)
await client.catalog.getProducts({ pageNo: 1, pageSize: 50 });
await client.catalog.getProductDetailByIdentifier({ identifier_type: "sku", identifier: "SKU123" });

// Products (app-level)
await client.application(appId).catalog.getProductDetailBySlug({ slug: "product-slug" });
await client.application(appId).catalog.getProducts({ f: "", sortOn: "popularity", pageNo: 1 });
```

### Orders
```javascript
// Get orders
await client.order.getOrders({ pageNo: 1, pageSize: 20 });

// Get shipments
await client.order.getShipments({ pageNo: 1, pageSize: 20 });

// Get specific shipment
await client.order.getShipmentById({ shipment_id: "SHIP123" });
```

### Company Profile
```javascript
// Get company basic info
await client.companyProfile.cbsOnboardGet();

// Get company locations (warehouses / stores)
await client.companyProfile.getLocations({ pageNo: 1, pageSize: 50 });
```

### Logistics
```javascript
// Get courier partner accounts
await client.logistics.getCourierPartnerAccounts({ pageNo: 1, pageSize: 50 });

// Create courier partner account
await client.logistics.createCourierPartnerAccount({ body: accountPayload });

// Update account
await client.logistics.updateCourierPartnerAccount({ account_id: "ACC123", body: updatePayload });
```

### User (application-level)
```javascript
// Get users (app-level)
await client.application(appId).user.getCustomers({ pageSize: 50, pageNo: 1 });
```

> For the full API reference, see: https://docs.fynd.com/partners/commerce/sdk/latest/platform/client-libraries
