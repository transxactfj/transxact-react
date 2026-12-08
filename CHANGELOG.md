# @transxactfiji/react

## 0.2.0

### Minor Changes

- [`8cb624b`](https://github.com/transxactfj/transxact-react/commit/8cb624ba68450da3ec02095dd8f624efbf249cb7) Thanks [@phfj](https://github.com/phfj)! - Harden requests to the Merchant backend. URL-shorthand requests now time out (`requestTimeoutMs`, default 30 s) with a new `timeout` error code, and errors no longer include the request's query string or host. `http_error` exposes `apiCode` from `{ error: { code } }` bodies. The Return page rejects a Checkout Session whose `id` differs from the one asked for, and retries transient failures (timeout, network error, HTTP 429/5xx) up to `polling.retries` (default 3) times. `TransxactProvider` gains `allowedHostedUrlHosts` to restrict where the Customer may be sent. The unused `missing_session_id` error code is removed.

## 0.1.0

### Minor Changes

- [`d9678d1`](https://github.com/transxactfj/transxact-react/commit/d9678d15ea96403a402c1a9e54069e17d24bb04b) Thanks [@phfj](https://github.com/phfj)! - First release of `@transxactfiji/react`, the client-only React SDK for Transxact hosted Checkout Sessions.
  
  - `useCheckout` and `<CheckoutButton>` start a Checkout attempt through the Merchant backend and send the Customer to the Checkout Session's hosted URL, with an Idempotency-Key per Checkout attempt, a double-submit guard and https-only `hostedUrl` validation.
  - `useCheckoutReturn` confirms the Checkout Session status on the Return page through the Merchant backend, polling while it is `pending`.
  - `<TransxactProvider>` holds shared settings; `createSessionUrl` / `retrieveSessionUrl` shorthands cover simple Merchant backends.
  - Never takes an amount or a secret key.
