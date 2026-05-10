# DevMarket API Audit Report

## Scope

Audited files:

- `src/pages/ProductsPage.jsx`
- `src/pages/ProductDetailPage.jsx`
- `src/pages/CartPage.jsx`
- `src/pages/ProfilePage.jsx`

## Raw Counts

- `fetch()` call sites: `12`
- Hardcoded `https://fakestoreapi.com` usages: `13`
- Manual `localStorage.getItem('auth_token')` usages: `5`

## File Breakdown

### `src/pages/ProductsPage.jsx`

- `fetch()` call sites: `3`
- Hardcoded URL usages: `4`
- Manual token retrievals: `1`
- Endpoints:
  - `GET /products`
  - `GET /products/categories`
  - `POST /carts`

### `src/pages/ProductDetailPage.jsx`

- `fetch()` call sites: `4`
- Hardcoded URL usages: `4`
- Manual token retrievals: `2`
- Endpoints:
  - `GET /products/:id`
  - `GET /products/category/:category`
  - `POST /carts`
  - `POST /users`

### `src/pages/CartPage.jsx`

- `fetch()` call sites: `3`
- Hardcoded URL usages: `3`
- Manual token retrievals: `1`
- Endpoints:
  - `GET /carts/user/1`
  - `GET /products/:id`
  - `DELETE /carts/:id`

### `src/pages/ProfilePage.jsx`

- `fetch()` call sites: `2`
- Hardcoded URL usages: `2`
- Manual token retrievals: `1`
- Endpoints:
  - `GET /users/1`
  - `PUT /users/1`

## Architectural Findings

### 1. Base URL duplication

The FakeStore base URL is repeated across multiple files, including an unused `BASE_URL` constant in `ProductsPage.jsx`. If the backend host changes, engineers must touch many components by hand, which increases change risk and guarantees drift over time.

### 2. Authentication logic is copy-pasted

Token lookup happens directly inside components instead of being attached centrally. That couples presentational pages to authentication mechanics and makes header behavior easy to forget or implement inconsistently.

### 3. Request patterns are inconsistent

The codebase mixes `.then()` chains, `async/await`, and nested fetch flows. `ProductDetailPage.jsx` and `CartPage.jsx` both chain dependent requests inline, which makes control flow and failure paths harder to reason about than a shared service abstraction.

### 4. Error handling is fragmented

Current patterns include:

- Component state errors shown in UI
- `console.error(...)`
- silent category-load failure
- `alert(...)`
- manual `401` checks

This means identical backend failures produce different user and developer experiences depending on which page fired the request.

### 5. No global response handling

`401`, `403`, and server failures are not normalized anywhere. `ProfilePage.jsx` manually inspects `401`, `ProductsPage.jsx` ignores auth failures on cart writes, and `CartPage.jsx` collapses failures into a generic message. A centralized response interceptor is the correct place to make these failures observable and consistent.

## Refactor Goal

Move all network access into `src/services/api.js`, configure `axios` once with:

- `baseURL` from `VITE_API_BASE_URL`
- automatic `Authorization` header injection when `auth_token` exists
- shared response interception for `401`, `403`, and `5xx`

Then refactor page components so they manage UI state only and never reach into `localStorage`, hardcode the API host, or call `fetch()` directly.

## Verification Notes

- Local app verified with Vite at `http://127.0.0.1:5173` before refactor.
- Production deployment: `https://build-resilient-api-service-layer-d.vercel.app`
