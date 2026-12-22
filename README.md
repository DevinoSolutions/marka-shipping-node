# Marka Shipping

Shipping SDKs from [Marka](https://joinmarka.com). Each carrier ships as its own focused npm package, and `@joinmarka/shipping` bundles every carrier in one install.

| Package                                                                                                                   | What it is                                                                   |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [`@joinmarka/canada-post`](https://github.com/DevinoSolutions/marka-shipping-node/tree/main/packages/canada-post)         | Canada Post REST APIs: rates, shipments, PDF/ZPL labels, manifests, tracking |
| [`@joinmarka/canada-post-mcp`](https://github.com/DevinoSolutions/marka-shipping-node/tree/main/packages/canada-post-mcp) | MCP server (stdio) for Canada Post: quotes, tracking, labels; opt-in writes  |
| [`@joinmarka/shipping`](https://github.com/DevinoSolutions/marka-shipping-node/tree/main/packages/shipping)               | Every Marka carrier SDK in one package (currently Canada Post)               |

`@joinmarka/canada-post` is an unofficial TypeScript SDK for the [Canada Post Developer Program](https://www.canadapost-postescanada.ca/information/app/drc/home) REST APIs: rating, non-contract and contract shipping, manifests, labels (PDF and ZPL) and tracking.

> **Not affiliated with Canada Post.** This is an independent, community-maintained SDK. "Canada Post" and related marks belong to Canada Post Corporation. Always check the [official documentation](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/default.jsf) for the authoritative behaviour of the API.

> **Documentation:** [Canada Post](https://docs.joinmarka.com/docs/sdks/canada-post) · [Canada Post MCP](https://docs.joinmarka.com/docs/sdks/canada-post-mcp) · [Shipping](https://docs.joinmarka.com/docs/sdks/shipping) · [all Marka SDKs](https://docs.joinmarka.com/docs/sdks)

- Typed, camelCase inputs and outputs mapped to and from Canada Post's XML. The parsed XML stays available on every response (`raw`) for fields the SDK does not map.
- Follows Canada Post's `link` elements with the correct versioned media type.
- Robust parsing: lists that arrive as one object or an array, numbers sent as strings, `<messages>` error bodies (even on HTTP 200).
- Safe by default: **sandbox environment unless you ask for production**, GET-only retries, writes are never retried, and an ambiguous shipment creation is reported as _indeterminate_ instead of being silently retried (and billed twice).
- One small runtime dependency (`fast-xml-parser`), built-in `fetch` (injectable), Node 22.12+.

## Install

```bash
npm install @joinmarka/canada-post
```

## Environments and money (read this first)

|                                | Host                              | Notes                                                               |
| ------------------------------ | --------------------------------- | ------------------------------------------------------------------- |
| `"development"` (**default**)  | `https://ct.soa-gw.canadapost.ca` | Sandbox. Validates your schema; responses are not real data.        |
| `"production"` (explicit only) | `https://soa-gw.canadapost.ca`    | **Creating a shipment or transmitting a manifest charges postage.** |

- Use a _development_ API key with the sandbox and a _production_ key with production. A mismatch returns HTTP 403 (`AA002`).
- Test the calls that cost nothing first (rating, tracking). In production, `shipments.create` followed by `shipments.transmit`, `shipments.create` with `transmitShipment: true`, and `ncShipments.create` all bill real postage.
- If you create test shipments in production, void them (`shipments.void`) before transmitting.

## Quick start

```ts
import { createCanadaPostClient } from "@joinmarka/canada-post";

const canadaPost = createCanadaPostClient({
  username: process.env.CANADAPOST_USERNAME!,
  password: process.env.CANADAPOST_PASSWORD!,
  customerNumber: process.env.CANADAPOST_CUSTOMER_NUMBER!,
  // contractId: "...",            // contract customers only
  // mobo: "...",                  // mailing on behalf of another customer
  // environment: "production",    // default is "development" (sandbox)
});
```

### 1. Get a rate quote (sandbox, free)

```ts
const { quotes } = await canadaPost.rating.getRates({
  originPostalCode: "K2B8J6",
  destination: { type: "domestic", postalCode: "J0E1X0" },
  parcel: { weightKg: 1, dimensionsCm: { length: 20, width: 15, height: 10 } },
});

for (const q of quotes) {
  console.log(q.serviceCode, q.priceDetails.due, q.serviceStandard.expectedDeliveryDate);
}
```

Other rating calls: `rating.discoverServices({ country })`, `rating.getService("DOM.EP")`, `rating.getOption("SO")`.

### 2. Create a non-contract shipment and download the label

Non-contract shipping is for customers without a commercial contract; the credit card saved on your Canada Post profile is charged (in production).

```ts
import { findLink } from "@joinmarka/canada-post";

const shipment = await canadaPost.ncShipments.create({
  serviceCode: "DOM.EP",
  sender: {
    company: "Example Co",
    contactPhone: "555-555-5555",
    address: {
      addressLine1: "100 Example Street",
      city: "Ottawa",
      provState: "ON",
      postalZipCode: "K1A0B1",
    },
  },
  destination: {
    name: "Jane Example",
    address: {
      addressLine1: "200 Sample Avenue",
      city: "Toronto",
      provState: "ON",
      postalZipCode: "M5V2T6",
    },
  },
  parcel: { weightKg: 1.2, dimensionsCm: { length: 20, width: 15, height: 10 } },
  preferences: { showPackingInstructions: true },
});

console.log(shipment.shipmentId, shipment.trackingPin);

// Follow the label link: PDF (or ZPL for thermal printers).
const labelLink = findLink(shipment.links, "label")!;
const label = await canadaPost.artifacts.get(labelLink); // { contentType, data: Uint8Array }
await canadaPost.artifacts.saveToFile(labelLink, "./label.pdf");
```

`artifacts.get` returns raw bytes, so ZPL works the same way (`new TextDecoder().decode(label.data)`). Right after creation the label may still be rendering (HTTP 202); the SDK polls a few times for you.

### 3. Track a parcel

```ts
const summary = await canadaPost.tracking.getSummary({ pin: "1234567890123456" });
const detail = await canadaPost.tracking.getDetails({ pin: "1234567890123456" });
// or by Delivery Notice Card number: { dnc: "315052413796541" }
```

In the sandbox every tracking query answers "No Pin History" (a `CanadaPostApiError` with code `004`); use production PINs in production to test the full range.

### Contract shipping and manifests

```ts
const created = await canadaPost.shipments.create({
  customerRequestId: "order-1001", // makes a lost create recoverable, see below
  groupId: "2030-01-15-warehouse",
  requestedShippingPoint: "K2B8J6",
  cpcPickupIndicator: true,
  serviceCode: "DOM.EP",
  sender: {/* ... */},
  destination: {/* ... */},
  parcel: { weightKg: 2 },
  preferences: { showPackingInstructions: true },
});

await canadaPost.shipments.void(created.links.find((l) => l.rel === "self")!); // before transmit only

const { manifestLinks } = await canadaPost.shipments.transmit({
  groupIds: ["2030-01-15-warehouse"],
  requestedShippingPoint: "K2B8J6",
  cpcPickupIndicator: true,
  manifestAddress: { company: "Example Co", phoneNumber: "555 555 5555", address: {/* ... */} },
});
const manifest = await canadaPost.manifests.get(manifestLinks[0]!); // may be pending, see below
await canadaPost.artifacts.saveToFile(manifest.artifactLink!, "./manifest.pdf");
```

### Following links yourself

Every response keeps its `links`. `canadaPost.followLink(link)` performs a GET with the link's own `media-type` as `Accept` and returns either the parsed XML (`{ kind: "xml", raw, text }`) or bytes (`{ kind: "binary", data, contentType }`). Links must point at the configured environment host, so credentials never leave it.

## REST/OAuth client (new Developer Portal)

Canada Post's new Developer Portal serves JSON over OAuth2. `createCanadaPostRestClient` covers
it: contract shipments (Shipping v1), quotes (Rating v3), tracking, customer information, returns,
pickups, post offices and service messages. It is an additional transport; the XML client above is
unchanged.

```ts
import { createCanadaPostRestClient } from "@joinmarka/canada-post";

const canadaPost = createCanadaPostRestClient({
  clientId: process.env.CANADAPOST_CLIENT_ID!,
  clientSecret: process.env.CANADAPOST_CLIENT_SECRET!,
  customerNumber: process.env.CANADAPOST_CUSTOMER_NUMBER!,
  app: "test", // "test" (default) or "production": YOU declare which kind of app these are
});

const quotes = await canadaPost.rating.getPrices({
  originPostalCode: "K1A0B1",
  destination: { domestic: { postalCode: "M5V2T6" } },
  parcelCharacteristics: { weight: 1.2 },
});

const shipment = await canadaPost.shipments.create({
  customerRequestId: "ORDER-1001", // always set it: it is how an indeterminate create is found again
  transmitShipment: true,
  deliverySpec: {
    /* serviceCode, sender, destination, parcelCharacteristics, preferences, settlementInfo */
  },
});
const label = await canadaPost.shipments.getLabel(shipment); // { contentType, data }
await canadaPost.shipments.void(shipment.links.find((l) => l.rel === "self")!);
```

| App            | Answers                                      | Money                                  |
| -------------- | -------------------------------------------- | -------------------------------------- |
| `"test"`       | Static stubs; the request payload is ignored | Free                                   |
| `"production"` | Real rates and labels                        | `shipments.create` **charges postage** |

- Both apps use the same host and token URL, so the SDK cannot tell them apart. `app` is what you
  declare (default `"test"`, never read from an environment variable). To prove credentials are a
  Test app before writing anything, call `await canadaPost.assertTestApp()`: it sends two very
  different quotes and only passes if both answers are byte-identical stubs
  (`CanadaPostTestAppRequiredError` otherwise; `probeTestApp()` reports instead of throwing). A client
  declared `"production"` always refuses.
- The access token is cached, refreshed a minute before it expires and fetched once for concurrent
  callers. Reads retry 5xx/429 and replay once after a 401; **writes (`create`, `void`) are sent
  exactly once**, and a timeout or gateway error is `CanadaPostIndeterminateError` (look the shipment
  up with `shipments.list({ requestId })` before retrying).
- Errors: `CanadaPostApiError` (JSON error bodies mapped to `messages`, `title`, `detail`),
  `CanadaPostAccessDeniedError` (HTTP 403; `emptyBody` when an app is not linked to the account yet),
  `CanadaPostAuthError` (the token endpoint refused: wrong client id or secret).
- Links (`label`, `details`, `price`, ...) are followed as given, only on
  `api.canadapost-postescanada.ca`, so the bearer token cannot leak. The client secret and tokens never
  appear in errors or in `onDebug` events.
- The Test app's stubs deviate from Canada Post's OpenAPI documents in a few places (for example
  `details` and `price` come back as one-element arrays); the SDK accepts both shapes. See section 10
  of the contracts document.

### The rest of the Developer Portal

The same client also covers the other portal APIs (`docs/research/canadapost-api-contracts.md`,
section 10.7). **Writes** are marked; every other call is a read.

| Namespace     | Methods                                                                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `shipments`   | also `getReceipt`, `getQrCode`, `getGroups`, **`requestRefund`**, **`transmit`** (bills the shipments)                                                              |
| `manifests`   | `list`, `get`, `getDetails`                                                                                                                                         |
| `tracking`    | `getSummaryByPin`, `getSummaryByDnc`, `getSummaryByReference`, `getDetailsByPin`, `getDetailsByDnc`, `createCertificate` (a read: it only renders a PDF)            |
| `customers`   | `get`, `getMobo`, `getPaymentReadiness`                                                                                                                             |
| `returns`     | **`createAuthorized`**, **`createOpen`**, `listOpen`, `getOpen`, `getOpenDetails`, **`deleteOpen`**, **`getOpenArtifact`** (consumes a label), `getAuthorizedLabel` |
| `pickup`      | **`create`** (can bill), **`update`**, **`cancel`**, `list`, `getDetails`, `getPrice`, `getAvailability`                                                            |
| `postOffices` | `find`, `getDetails`                                                                                                                                                |
| `serviceInfo` | `getMessages`                                                                                                                                                       |

```ts
// Is the account ready to pay for labels? Card data is never exposed: only counts and flags.
const readiness = await canadaPost.customers.getPaymentReadiness();
// { hasCreditCard: true, contracts: 2, authorizedPayers: 1, paymentMethods: ["Account", "CreditCard"] }

const [latest] = await canadaPost.tracking.getSummaryByPin("7023210215628702");
const offices = await canadaPost.postOffices.find({ postalCode: "K1A 0B1", maximum: 3 });
```

- Tracking works without a linked customer number; everything else needs the account to be linked
  to the app. An app is subscribed API by API: calling one it is not subscribed to answers HTTP 401
  ("Cannot find valid subscription").
- `customers.*` drops the credit-card aliases Canada Post returns (only `creditCardCount` and
  `getPaymentReadiness()` survive) and scrubs them from errors and debug events.
- All writes follow the same rule as `shipments.create`: sent once, never replayed, and an ambiguous
  failure is `CanadaPostIndeterminateError` with a hint on how to look the object up.

Run the live suite against your own Test app with
`CANADAPOST_TEST_APP_LIVE=true npm run test:live:test-app` (needs `CANADAPOST_CLIENT_ID`,
`CANADAPOST_CLIENT_SECRET` and `CANADAPOST_CUSTOMER_NUMBER` of the **Test** app in `.env`).

### MCP server

[`@joinmarka/canada-post-mcp`](https://github.com/DevinoSolutions/marka-shipping-node/tree/main/packages/canada-post-mcp)
exposes this REST client to an AI assistant over the Model Context Protocol (stdio): 20 read tools
(quote, tracking, shipment lookups, labels saved to a file, payment readiness, post offices,
pickups) always, and 8 write tools (create or void a shipment, refund, transmit a manifest, book or
cancel a pickup, create a return) only with `CANADAPOST_MCP_ALLOW_WRITES=true`, always through
preview then apply with a single-use confirm token. A Production app additionally needs
`CANADAPOST_MCP_ALLOW_PRODUCTION_WRITES=true`. See `docs/adr/0004-canada-post-mcp-server.md`.

## API surface

| Namespace     | Methods                                                                                                           |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| `rating`      | `getRates`, `discoverServices`, `getService`, `getOption`                                                         |
| `ncShipments` | `create`, `get`, `getDetails`, `getReceipt`, `list`, `requestRefund`                                              |
| `shipments`   | `create`, `get`, `getDetails`, `getPrice`, `getReceipt`, `void`, `requestRefund`, `transmit`, `getGroups`, `list` |
| `manifests`   | `get`, `list`, `getDetails`                                                                                       |
| `artifacts`   | `get`, `saveToFile`                                                                                               |
| `tracking`    | `getSummary`, `getDetails`                                                                                        |
| `client`      | `followLink`, `environment`, `baseUrl`                                                                            |

Versioned media types: rating `application/vnd.cpc.ship.rate-v4+xml`, non-contract `application/vnd.cpc.ncshipment-v4+xml`, contract `application/vnd.cpc.shipment-v8+xml`, manifests `application/vnd.cpc.manifest-v8+xml`, tracking `application/vnd.cpc.track-v2+xml`.

Client options: `username`, `password`, `customerNumber`, `mobo?`, `contractId?`, `environment?`, `fetch?`, `timeoutMs?` (30 s), `retries?` (2), `retryDelayMs?` (250), `language?` (`en-CA`/`fr-CA`), `onDebug?`.

Not covered yet: reference-number tracking, signatures and delivery certificates, Find a Post Office, Pickup, Returns, merchant registration, SOAP. See [docs/research/canadapost-api-contracts.md](https://github.com/DevinoSolutions/marka-shipping-node/blob/main/docs/research/canadapost-api-contracts.md) for the verified wire shapes and every assumption.

## Error handling

Everything the SDK throws extends `CanadaPostError`.

```ts
import {
  CanadaPostApiError,
  CanadaPostIndeterminateError,
  CanadaPostNetworkError,
  CanadaPostTimeoutError,
} from "@joinmarka/canada-post";

try {
  await canadaPost.rating.getRates(input);
} catch (err) {
  if (err instanceof CanadaPostApiError) {
    console.error(err.status, err.codes, err.descriptions, err.requestId);
    if (err.hasCode("9111")) {
      /* no service fits this parcel */
    }
    if (err.isPending) {
      /* HTTP 202: not ready, poll again */
    }
  } else if (err instanceof CanadaPostTimeoutError || err instanceof CanadaPostNetworkError) {
    // a read or a quote: safe to repeat
  } else if (err instanceof CanadaPostIndeterminateError) {
    // a write may or may not have happened, see below
  }
}
```

- `CanadaPostApiError` carries the HTTP `status`, every message `code`/`description` from the `<messages>` body, and a request id if the gateway sent one. Canada Post sometimes returns a business-rule failure with HTTP 200; the SDK throws for those too.
- Retries: only idempotent `GET`s are retried, on HTTP 5xx and 429, with exponential backoff (honouring `Retry-After`). `POST` and `DELETE` are **never** retried, not even the read-only `getRates` quote.
- Credentials are only sent in the `Authorization` header. They never appear in errors, and the optional `onDebug` hook receives headers with `Authorization` redacted.

### Indeterminate creates (read this before retrying)

If a `create`, `transmit`, `void` or refund request **times out, loses its connection, or hits a 502/503/504**, the server may have processed it, and in production a created label may already be billed. The SDK throws `CanadaPostIndeterminateError` and does not retry. Before you try again, look the object up:

```ts
try {
  await canadaPost.shipments.create({ customerRequestId: "order-1001", groupId: "g1" /* ... */ });
} catch (err) {
  if (err instanceof CanadaPostIndeterminateError) {
    // Contract shipments: search by the id you chose, by group, or by day.
    const byId = await canadaPost.shipments.list({ requestId: "order-1001" });
    const byGroup = await canadaPost.shipments.list({ groupId: "g1" });
    const today = await canadaPost.shipments.list({ noManifest: true, date: new Date() });
    // Non-contract shipments: search by creation time (Eastern time).
    const recent = await canadaPost.ncShipments.list({ from: new Date(Date.now() - 15 * 60_000) });
    // Only create again if none of them contains the shipment.
  }
}
```

Always set `customerRequestId` on contract shipments (Canada Post rejects duplicates with code `7314`): it makes the recovery search exact and protects against double creation. A `requestId` search that answers HTTP 202 means the shipment is still being created; poll again.

## Testing your own code

```ts
import { createMockFetch } from "@joinmarka/canada-post/testing";

const mock = createMockFetch({ status: 200, body: "<price-quotes/>" });
const client = createCanadaPostClient({ /* ... */ fetch: mock.fetch });
```

## Development

```bash
npm install
npm run build && npm test
```

Live sandbox smoke tests are opt-in and strictly read-only (quotes, discovery, tracking): copy `.env.example` to `.env`, then `CANADAPOST_LIVE_TESTS=true npm run test:live`. The suite refuses to run unless the environment is `development`. See [CONTRIBUTING.md](https://github.com/DevinoSolutions/marka-shipping-node/blob/main/CONTRIBUTING.md).

## Official Canada Post documentation

- [Developer Program home](https://www.canadapost-postescanada.ca/information/app/drc/home) (sign up and get API keys)
- [Service directory](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/default.jsf)
- [REST fundamentals](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/fundamentals.jsf)
- [Rating](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/rating/default.jsf) · [Non-contract shipping](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/onestepshipping/default.jsf) · [Contract shipping](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/shippingmanifest/default.jsf) · [Tracking](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/tracking/default.jsf)
- [Official code samples](https://www.canadapost.ca/cpo/mc/business/productsservices/developers/codesamples.jsf), [API throttle limits](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/throttlelimits.jsf), [release notes](https://www.canadapost-postescanada.ca/info/mc/business/productsservices/developers/services/versioning.jsf)

Prefer not to write the integration yourself? Marka (https://joinmarka.com) is the hosted product from the same team.

## License

MIT, copyright Devino Solutions.
