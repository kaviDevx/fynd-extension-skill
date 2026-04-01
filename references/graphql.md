# GraphQL Integration Reference

Fynd Platform provides a GraphQL API for storefront (application-level) operations.
It's particularly useful for building rich frontend experiences with custom data fetching.

## Table of Contents
1. [When to use GraphQL vs REST](#when-to-use)
2. [GraphQL SDK setup](#setup)
3. [Query patterns](#queries)
4. [Mutation patterns](#mutations)
5. [Using GraphQL from the frontend](#frontend-graphql)
6. [Using GraphQL from the backend](#backend-graphql)

---

## When to use GraphQL vs REST {#when-to-use}

| Use case | Prefer |
|---|---|
| Fetching product details, catalog, cart in storefront | GraphQL (Application) |
| Company-level operations (orders, logistics config) | REST Platform SDK |
| Background jobs and webhooks | REST Platform SDK |
| Complex nested data fetching in one request | GraphQL |
| Mutations like adding to cart, checkout | GraphQL |
| Admin / company management | REST Platform SDK |

---

## GraphQL SDK setup {#setup}

The Fynd GraphQL SDK is for application-level (storefront) operations.

### Installation
```bash
npm install @gofynd/fdk-client-javascript
```

### Initialize ApplicationClient with GraphQL
```javascript
const { ApplicationConfig, ApplicationClient } = require("@gofynd/fdk-client-javascript");

const config = new ApplicationConfig({
  applicationID: "your_application_id",
  applicationToken: "your_application_token",
  domain: "https://api.fynd.com",  // or fyndx0.de for dev
});

const applicationClient = new ApplicationClient(config);
```

### Getting credentials
- `applicationID` and `applicationToken` come from the Fynd Partners panel under your extension's Application settings
- In an extension context, these can be retrieved from `req.fdkSession` or the FDK platformClient

---

## Query patterns {#queries}

### Basic product query
```javascript
// Using GraphQL client (application-level)
const result = await applicationClient.catalog.getProductDetailBySlug({
  slug: "product-slug",
});
```

### Raw GraphQL query (using fetch/axios against Fynd GraphQL endpoint)
```javascript
const PRODUCT_QUERY = `
  query GetProduct($slug: String!) {
    product(slug: $slug) {
      uid
      name
      slug
      description
      medias {
        url
        type
      }
      price {
        effective {
          min
          max
          currency_code
        }
      }
      sizes {
        sizes {
          display
          quantity
          is_available
        }
      }
    }
  }
`;

async function fetchProduct(slug, applicationToken) {
  const response = await fetch("https://api.fynd.com/service/application/catalog/v1.0/graphql/", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-application-token": applicationToken,
    },
    body: JSON.stringify({
      query: PRODUCT_QUERY,
      variables: { slug },
    }),
  });

  const { data, errors } = await response.json();
  if (errors) throw new Error(errors[0].message);
  return data.product;
}
```

### Cart query
```javascript
const CART_QUERY = `
  query GetCart($id: String, $assign_card_id: Int) {
    cart(id: $id, assign_card_id: $assign_card_id) {
      id
      items {
        key
        quantity
        article {
          uid
          price {
            effective {
              currency_code
              currency_symbol
              min
              max
            }
          }
        }
        product {
          name
          slug
          images {
            url
          }
        }
      }
      breakup_values {
        display {
          key
          value
          display
          currency_code
        }
      }
    }
  }
`;
```

---

## Mutation patterns {#mutations}

### Add to cart
```javascript
const ADD_TO_CART_MUTATION = `
  mutation AddItemsToCart($i: AddCartRequest, $b: Boolean, $areaCode: String, $buyNow: Boolean, $id: String, $orderType: String) {
    addItemsToCart(i: $i, b: $b, areaCode: $areaCode, buyNow: $buyNow, id: $id, orderType: $orderType) {
      partial
      result {
        item_id
        status
        size
        quantity
        message
        article_id
      }
      cart {
        id
        items {
          key
          quantity
        }
      }
    }
  }
`;

async function addToCart({ cartId, itemId, size, quantity, articleId }, applicationToken) {
  const variables = {
    id: cartId,
    i: {
      items: [{ item_id: itemId, item_size: size, quantity, article_id: articleId }],
    },
  };

  const response = await fetch("https://api.fynd.com/service/application/cart/v1.0/graphql/", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-application-token": applicationToken,
    },
    body: JSON.stringify({ query: ADD_TO_CART_MUTATION, variables }),
  });

  const { data, errors } = await response.json();
  if (errors) throw new Error(errors[0].message);
  return data.addItemsToCart;
}
```

---

## Using GraphQL from the frontend {#frontend-graphql}

In the frontend, make GraphQL requests through your extension's backend (avoids CORS, keeps token server-side):

```javascript
// frontend/src/api/catalog.js
export async function getProduct(slug) {
  const API_BASE = window?.env?.HOST_MAIN_URL ?? "";
  const response = await fetch(`${API_BASE}/api/v1.0/product/${slug}`, {
    credentials: "include",
  });
  if (!response.ok) throw new Error("Failed to fetch product");
  return response.json();
}
```

Then in the backend route, proxy to Fynd GraphQL:
```javascript
// app/routes/catalog.router.js
router.get("/product/:slug", async (req, res, next) => {
  try {
    // Use application-level fdk client (applicationProxyRoutes) or make GraphQL call directly
    const product = await req.applicationClient.catalog.getProductDetailBySlug({
      slug: req.params.slug,
    });
    res.json(product);
  } catch (err) {
    next(err);
  }
});
```

---

## Using GraphQL from the backend {#backend-graphql}

For backend GraphQL calls (e.g., in cron jobs or webhooks), use the ApplicationClient directly:

```javascript
const { ApplicationConfig, ApplicationClient } = require("@gofynd/fdk-client-javascript");

async function getProductsForApplication(applicationId, applicationToken) {
  const config = new ApplicationConfig({
    applicationID: applicationId,
    applicationToken: applicationToken,
    domain: process.env.EXTENSION_CLUSTER_URL || "https://api.fynd.com",
  });

  const client = new ApplicationClient(config);

  // Use the client's built-in methods (which use GraphQL underneath)
  return await client.catalog.getProducts({
    f: "",
    sortOn: "popularity",
    pageNo: 1,
    pageSize: 20,
  });
}
```

> Reference: https://docs.fynd.com/partners/commerce/sdk/latest/graphql/application/client-libraries
