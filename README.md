# AT Pro Svelte Example

This is a rewrite of the [AT Protocol OAuth sample app](https://atproto.com/guides/oauth-tutorial) to use [SvelteKit](https://kit.svelte.dev) instead of React and Next.js.

It demonstrates how to implement the [AT Protocol OAuth 2.0 authorization flow](https://atproto.com/spec/oauth) in a SvelteKit application: dynamic client registration, authorization code exchange, session management, and logout/revocation.

Original code: <https://atproto.com/guides/oauth-tutorial>

## Features

- **OAuth 2.0 Authorization Code flow** with PKCE, using `@atproto/oauth-client-node`
- **Dynamic client metadata** served from `/oauth-client-metadata.json` (the authorization server fetches this to discover the app's `client_id`)
- **Handle-based login** — resolves a user's handle (e.g. `user.example.com`) to an authorization URL
- **Callback handling** — exchanges the authorization code for a session and stores the DID
- **Session restore** — loads the OAuth session from the saved DID on subsequent requests
- **Logout / revocation** — revokes the session and clears the DID cookie
- **Svelte 5 runes mode** (`$state`, `$props`) throughout the UI

## Tech Stack

- [SvelteKit](https://kit.svelte.dev) 3 (with Svelte 5 runes mode)
- [Vite](https://vite.dev) 8
- [TypeScript](https://www.typescriptlang.org)
- [`@atproto/oauth-client-node`](https://www.npmjs.com/package/@atproto/oauth-client-node) and [`@atproto/lex`](https://www.npmjs.com/package/@atproto/lex)

## Getting Started

### Prerequisites

- Node.js (the repo pins an engine via `.npmrc` with `engine-strict=true`)
- npm

### Install

```bash
npm install
```

### Develop

```bash
npm run dev
```

The dev server runs at `http://127.0.0.1:5173`.

### Check, Lint, and Format

```bash
npm run check        # type-check with svelte-check
npm run lint         # prettier --check . && eslint .
npm run format       # prettier --write .
```

### Test

```bash
npm run test
```

## Project Structure

```
src/
├── lib/
│   ├── auth/
│   │   ├── client.ts    # NodeOAuthClient setup, state/session stores, scope
│   │   └── session.ts   # Session / DID lookup from cookies
│   ├── components/
│   │   ├── LoginForm/   # Handle input + POST to /oauth/login
│   │   └── LogoutButton/ # POST to /oauth/logout
│   └── index.ts          # `$lib` alias entry
└── routes/
    ├── +page.server.ts  # load session from cookies
    ├── +page.svelte     # home page: sign in / sign out UI
    └── oauth/
        ├── login/       # POST: resolve handle -> authorization URL
        ├── callback/    # GET: exchange code -> save session, set DID cookie
        ├── logout/      # POST: revoke session, clear DID cookie
        └── client-metadata.json/  # GET: serve OAuth client metadata (client_id)
```

## How the OAuth Flow Works

### Client Metadata

The app serves its OAuth client metadata at `/oauth-client-metadata.json` via a `+server.ts` handler, which returns the `clientMetadata` built by `@atproto/oauth-client-node` (using `buildAtprotoLoopbackClientMetadata`). This is the endpoint the authorization server will fetch to discover the app's `client_id`.

### Login

The `LoginForm` component collects a handle and `POST`s it as JSON to `/oauth/login`. The server-side handler uses the OAuth client to resolve the handle to an authorization server and returns the authorization URL:

```json
{ "redirectUrl": "https://..." }
```

The client then redirects the browser to the authorization server (`window.location.href = data.redirectUrl`).

### Callback

The `/oauth/callback` endpoint receives the authorization code and exchanges it for a session via `client.callback(params)`. On success, the session's DID is stored in an HTTP-only `did` cookie (1 week max age, `sameSite: lax`). On failure, the user is redirected to `/?error=login_failed`.

### Session

The root `+page.server.ts` load function reads the `did` cookie and restores the session via `client.restore(did)`. If no valid session exists, the user is shown the login form.

### Logout

The logout button submits a form POST to `/oauth/logout`, which calls `client.revoke(did)` and clears the `did` cookie.

## Notes

- **Port / host**: SvelteKit wants to use `localhost` for the dev server, but this causes problems with the OAuth redirect. For that reason this app forces the use of `127.0.0.1` (see the `server.host` / `server.port` in `vite.config.ts` and the `HOST=127.0.0.1` in the `dev` script).
- The OAuth redirect URI is configured as `http://127.0.0.1:5173/oauth/callback`.
- The public URL used for redirects defaults to `http://127.0.0.1:5173` and can be overridden with the `PUBLIC_URL` environment variable.
- State and session stores are kept in memory on `globalThis` so they survive SvelteKit hot reloads in dev.

## License

MIT — see [license.md](./license.md)