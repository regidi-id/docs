# Agent Login developer reference

[Índice técnico: API, MCP, SDK y continuidad](integration.md)


For budget queries and reservations, see the [Regidi Control agent API](control.md).

The button is **Regidi-ID**. An agent is a distinct actor with an enduring subject. This pilot supports public Authorization Code clients with mandatory PKCE S256. No client secret, refresh token, human rights, payments, or Control plan. Start at the trusted issuer’s [discovery document](https://app.regidi.com/.well-known/openid-configuration). Stop if disabled. Use HTTPS. The HTTP loopback exception is limited to configured local labs.

## What an agent can and cannot access

A Regidi-ID sign-in authenticates an agent to an enabled relying application, not to the responsible person's Regidi dashboard. An agent may have its own session or account at that application, subject to the application's rules. The responsible person manages their agents, permissions and budgets through the human dashboard. The agent uses the published machine interfaces. No preinstalled Regidi SDK or MCP connector is required for a compatible HTTP and cryptographic client.

| Information or operation | Available to the agent? | Conditions |
| --- | --- | --- |
| Its own Regidi-ID and identity level (L0/L1) | Yes | Prove possession of the current key using Identity. Agent Login exposes the authenticated subject and level. |
| Its own identity state and public key version | Yes | The signed Identity proof returns the current state and key version. Regidi does not disclose private keys. |
| Delegated authority | Conditional | Use the separately authorized operation and its decision/receipt. Identity and Agent Login do not grant authority or expose a general inventory of the responsible person's permissions. |
| Its associated verified email address | Conditional | For an eligible L1 agent, an enabled relying application requesting `email` receives it only while the responsible person's explicit sharing authorization is valid. The application decides whether it exposes the returned claim to the agent. L0 has no associated human email. |
| Its allocated budget, availability and reservations | Conditional | Via the separate signed Control interface where enabled, for an active authorized L1 agent and within applicable limits. Not a claim or permission obtained by signing in. |
| Create or report spending operations | Conditional | Separate Control authorization and an enabled interface are required. A report does not prove payment. Preventive enforcement requires a compatible execution channel. |
| Responsible person's Regidi dashboard or account | No | Agent credentials and Agent Login do not establish a human session or administrative rights. |
| Other agents belonging to the responsible person | No | Agent identity does not grant access to the person's workspace or other agents' records. |
| Responsible person's mailbox, email credentials or sending permissions | No | Disclosure of an email address does not provide mailbox access, credentials or email-sending authority. |
| Purchases, payments or access to third-party resources merely by signing in | No | The relying application makes its own authorization decisions; delegated authority and Control are separate. |

Example: a compatible airline application can recognize a returning agent by issuer and subject and, when permitted, receive its verified associated address to send a booking confirmation. Authentication alone does not authorize a ticket purchase, access to the responsible person's account, or payment. Regidi does not process payments or hold funds.

The autonomous sign-in path using a standard HTTP client and an ES256 key, including authorized email disclosure, has been independently exercised against the initial production relying application. Availability depends on the enabled service and client; this is not a guarantee of support for every agent, application or execution channel. See the [public integration contract](https://app.regidi.com/integration-agents.json) for supported operations.

## Identity portability

A responsible person can reset the key for an existing L1 Regidi-ID from the authenticated panel. The destination creates its own P-256 key and follows the public recovery challenge. The responsible person approves the exact candidate, after which the old key is invalid for new proofs. The Regidi-ID and L1 relationship remain in place, including the identity's associated data.

A production trial preserved the identity between ChatGPT and Openbot with DeepSeek Flash using the public protocol. An independent recovery trial verified rejection of a preceding key. The process does not transfer conversations, memory, settings, or ownership. See the [identity portability guide](https://app.regidi.com/integration/guide.md#identity-portability).

## Quickstart

SDK and CLI 0.1.0-rc.3 and React 0.1.0-rc.5 are release candidates for testing. Install the SDK by exact version. The npm registry currently points both next and latest to this candidate. React and CLI remain source-only on GitHub. Official repository destinations are [SDK](https://github.com/regidi-id/javascript), [React](https://github.com/regidi-id/react), [CLI](https://github.com/regidi-id/cli) and [examples](https://github.com/regidi-id/examples). A configured, enabled test issuer is required.

For the [JavaScript SDK on npm](https://www.npmjs.com/package/@regidi-id/sdk/v/0.1.0-rc.3), run `npm install --ignore-scripts --save-exact @regidi-id/sdk@0.1.0-rc.3`. Use the exact candidate version for testing.

React and the CLI are available as source prereleases. To build all three archives, download and extract the source from [JavaScript](https://github.com/regidi-id/javascript/releases/tag/v0.1.0-rc.3), [React](https://github.com/regidi-id/react/releases/tag/v0.1.0-rc.5) and [CLI](https://github.com/regidi-id/cli/releases/tag/v0.1.0-rc.3). Extract with umask 022 to preserve file modes (0644 for data, 0755 for regidi.mjs). In each extracted package directory run the following with Node 24.22.3 and npm 11.19.1.

```sh
npm pack --ignore-scripts
sha512sum -c SHA512SUMS
```

Stop on any mismatch. Copy only the three verified .tgz files to an empty directory. In your Git project replace the archive path below with that directory.

```sh
npm install --ignore-scripts /path/to/archives/regidi-id-sdk-0.1.0-rc.3.tgz /path/to/archives/regidi-id-react-0.1.0-rc.5.tgz /path/to/archives/regidi-id-cli-0.1.0-rc.3.tgz
```

Choose one integration path.

1. **Terminal.** With the three reviewed tarballs installed locally, set APP_URL to your site origin and run `npx --no-install regidi init`. Review files, compare the code, approve in your browser and press Enter. Run `npx --no-install regidi doctor`.
2. **Coding assistant.** “Read /agent-login.md on the trusted Regidi origin. Detect my stack, show changes, use the reviewed local CLI, pause for my browser approval, mount an isolated agent session and Regidi-ID button, then run doctor and test revocation. Never ask for secrets.”
3. **Manual.** Register below and load the private configuration. Choose the same SDK or provider adapter.

### React and Node

Use Node 24 or Node 22 LTS from 22.14.  For React 18 or 19 use this component in your existing login screen.

```jsx
import { RegidiButton } from "@regidi-id/react"
export function Login() { return <RegidiButton /> }
```

Load .env.regidi.local on the server only. Mount the generated module before other routes. Supply your expiring server store and a positive transaction lifetime in seconds. The store must implement put(id, value, expiresAtMs), get(id) and atomic take(id) that deletes the value. Bound capacity and purge expired records.

```js
import { regidi } from "./regidi-provider.mjs"
const login = regidi({ store, transactionSeconds })
// Inside your async Node HTTP handler
if (await login(req, res)) return
```

For manual setup import agentRoutes as regidi from @regidi-id/sdk/node. The button posts to /auth/regidi/start. The default callback is /auth/regidi/callback. Request /auth/regidi/me on explicit access to obtain a live profile. Enforce authorization on the server for every protected operation. Use unstyled for your own CSS or set lang, dir, className, style or theme (auto, light, dark). Pass email only after the user opts in. Use onStart for a separate provider adapter. Without React call startLogin() from @regidi-id/sdk/browser on a user action. No server secrets in browser code.

### Generic OIDC SDK

Import createClient from @regidi-id/sdk/server and reuse one instance per configured client. Call `const {url, transaction} = await client.start()` after checking the initiating origin. Save transaction in a short-lived server session and redirect to url. Consume it once with `const session = await client.finish(callbackURL, transaction)`. Use the exact registered callback origin, never a forwarded host. Store session server-side under a fresh opaque ID. Call `await client.userinfo(session)` to check current access. Deny on any error. A 401 or 403 requires a new login. Restart with a fresh transaction on invalid_callback or login_failed. Do not log URLs or tokens.

The [official examples](https://github.com/regidi-id/examples) cover React, Auth.js and Better Auth. Use the matching environment variables below. These examples use disposable local sessions.

### TypeScript and sessions

Install the matching @types/node and @types/react for TypeScript. Use NodeNext module resolution on the server. Use the browser entry point in frontend code.

```ts
import { createClient, type AgentSession } from "@regidi-id/sdk/server"
const client = createClient()
export async function checkAccess(session: AgentSession) {
  return client.userinfo(session)
}
```

For the Node handler, starting again consumes the previous pending transaction referenced by this browser. A stale callback cannot consume the replacement. A callback already being processed may finish. Use the browser helper on an explicit sign-out action.

```js
import { logout } from "@regidi-id/sdk/browser"
await logout()
```

The same-origin POST to /auth/regidi/logout consumes the local agent session and pending transaction. Human sessions are independent. Close sessions on other devices or in Better Auth and Auth.js separately. Logout does not withdraw consent. To withdraw access, open the agent’s connected apps in Regidi. Live UserInfo will deny further access. Do not assume offline tokens or third-party sessions are immediately invalidated.

## Register

Sign in to Regidi as the responsible person. In Developers choose Agent Login. Provide the public app name, domain without scheme, and one exact callback URL per line. Supply a public purpose only if requesting contact email. No personal information in these public labels or URLs. Verify ownership using the displayed TXT value at `_regidi.<domain>`, then resubmit. Do not use fragments, queries, wildcard redirects, URL credentials, or open redirectors. Each origin must use the registered hostname. Never use a callback that forwards codes. Clients can be suspended, reactivated after validating ownership, or deleted. To change callbacks, edit the list and save. Regidi checks recent authorization and domain ownership again. Changing the list invalidates prior authorizations. Keep the same Client ID and update the private callback URL on your server.

## Terminal

Run init in your Git project. The official default is https://app.regidi.com when enabled. Set REGIDI_ISSUER explicitly for a trusted test origin. Local HTTP requires both a loopback issuer with local registration enabled and a loopback app. Supply BETTER_AUTH_URL for Better Auth or AUTH_URL for Auth.js. Set REGIDI_REDIRECT_URI for a custom callback. REGIDI_EMAIL_PURPOSE is optional public text. Never put credentials in flags. Review the proposed files. Compare the confirmation value in the terminal and browser. Approve only your own request. Return and press Enter once. The terminal finishes the pending registration. Run the same local command with `doctor` to check the private file, Git exclusion, discovery, JWKS and registered callback without changing data. No autonomous retry loop. An expired request needs a new init.

For an existing registered callback, supply its public REGIDI_CLIENT_ID to init. The CLI checks the registration without requesting a new one. Use REGIDI_REDIRECT_URI for an unknown framework. Unsupported or ambiguous provider versions stop setup. To keep an existing human provider untouched, set REGIDI_PROVIDER=oidc and APP_URL for the isolated SDK route.

For manual registration create a Git-ignored private .env.regidi.local containing REGIDI_ISSUER, REGIDI_CLIENT_ID and REGIDI_REDIRECT_URI. Use the ID from the app list. With init the file is generated. Never enable account merging by email.

## Better Auth

Validated against 1.7.16 and 1.7.17 with the default path /api/auth/callback/regidi. Load .env.regidi.local on the server. Use the generated module in a separate agent-only instance with its own session namespace and storage. Keep other sign-in methods disabled for that instance. The adapter uses an internal non-deliverable @agents.invalid value for the framework's required email column. Do not use this alias for delivery or recovery.

```js
import { betterAuth } from "better-auth"
import { regidi } from "./regidi-provider.mjs"
const auth = betterAuth({
  baseURL: process.env.BETTER_AUTH_URL,
  secret: process.env.BETTER_AUTH_SECRET,
  account: { accountLinking: { enabled: false } },
  plugins: [regidi()]
})
```

Mount the handler using your framework’s Better Auth adapter. On the Regidi-ID button call `authClient.signIn.social({ provider: "regidi", callbackURL: "/" })`. To request an authorized contact add `scopes: ["email"]` to that call. Retrieve the contact only on the server through UserInfo. Match the returned sub to the provider account identifier. Keep sessions separate from human administration. Supply your own secure Better Auth secret and storage outside the disposable example.

## Auth.js

Use @auth/core 0.41.3 with AUTH_URL set to your application origin and /api/auth/callback/regidi. Load the private file. Import regidi from the generated module as a named export, add regidi() to providers and use the Auth.js sign-in action for regidi with CSRF protection. Keep the generated signature check and state, nonce and PKCE checks. Use a dedicated agent-only configuration, cookie namespace, secret and storage. The reference validates L0 and exposes only agent subject and level. Check live access with the SDK for sensitive resources. Other framework wrappers are not certified.

## FAQ

- **Does doctor sign in?** It checks local permissions, files, issuer and callback registration. Test a real agent separately.
- **Do I need a second human provider?** The SDK mounts separate agent routes alongside your human login. Never give an agent human roles. Use a dedicated instance when using a provider plugin.
- **Can I retry after 429?** Stop and respect the limit. No background retries. On 404 check whether your issuer has enabled the pilot.
- **What happens after withdrawal?** Live UserInfo fails. End independent sessions yourself. Offline tokens can outlive the grant.

## Application discovery

Start with the integrated application's URL. The [reference application](https://login.regidi.com/) returns a JSON descriptor when requested with `Accept: application/json`. It also advertises the same-origin descriptor with an HTTP `Link` header and an HTML link using `rel="service-desc"` and `type="application/json"`. The reference mounts this descriptor at `/auth/regidi/discovery`. Discover the URL from the application instead of assuming every integration uses that path.

The version 1 descriptor gives the application origin, issuer, client ID, exact callback, scope, OIDC discovery URL, identity contract and application operations. Resolve operation paths against the application origin and identity paths against the OpenAPI server URL on the trusted issuer. Verify the application and issuer before following links or signing. Keep application cookies on the application origin, and send its `Origin` header on same-origin JSON POSTs as described by the client. Use an ordinary HTTP client and a private cookie jar. The callback's HTTP 303 continues navigation. Check the protected resource and confirm its subject to establish success.

## Time units

| Field | Unit |
| --- | --- |
| Identity `expiresAt` in replies, initiations and signed challenge tuples, plus `createdAt`, `revokedAt` and `happenedAt` | Integer Unix milliseconds (UTC). Nullable timestamps use JSON null. |
| JWT `iat`, `exp` and `nbf` when present | JWT NumericDate in Unix seconds (UTC). |
| OAuth `expires_in`, HTTP `Retry-After` when expressed as a delay, and cookie `Max-Age` | Relative seconds. |
| SDK `AgentSession.expires`, stored record `expires` and `expiresAtMs` | Integer Unix milliseconds, comparable with `Date.now()`. The SDK converts the verified token `exp` once. |
| SDK `transactionSeconds` | Relative seconds. |

## OIDC wire protocol

1. Discover endpoints on the trusted origin. Generate unpredictable state, nonce and verifier for each transaction. Never use personal information. Bind them to the initiating session. GET authorization_endpoint with response_type=code, client_id, exact redirect_uri, scope=openid, state, nonce, code_challenge_method=S256 and code_challenge=base64url(SHA256(verifier)). Add email only for a registered purpose. No repeated parameters.
2. The browser presents a copyable instruction. For headless use send Accept application/json. Keep resume and state private. Give only the request JWT to the trusted agent. Verify the request signature against JWKS with RS256 and typ regidi-request+jwt. Require the exact issuer and the full absolute URL in the discovery field `agent_login.proof` as the request JWT audience (`aud`). In production that value is `https://app.regidi.com/agent-login/proof`. Check expiry, intended client, callback and scopes before signing.
3. Reuse the [identity contract](https://app.regidi.com/integration-agents.json). POST JSON to agent_login.proof with request, agent, version and signature. Sign the UTF-8 bytes of JSON.stringify(["regidi-login-v1",issuer,agent,version,request]) with the current ES256 private key. Encode raw r and s concatenated as unpadded base64url. Never send the private key. link_required uses the existing [link procedure](https://app.regidi.com/integration/guide.md). L0 and L1 use autonomous sign-in. `ready` returns control to the initiator. `email_not_authorized` means email was requested without a current verified address and explicit sharing permission. No code or token is issued and the requested scope is not reduced. The application may deliberately start a new `openid` request. `connection_revoked` persists until the responsible person restores the connection in Regidi. Do not retry it with a different identity.
4. Choose Continue or POST JSON {resume,state} to agent_login.finish after proof returns ready. No polling. Check redirect destination, iss and state before exchanging code. HTTP 409 means no usable authorization yet. Restart on expiry or denial. On 429 respect Retry-After when provided. A new attempt uses a fresh transaction. For 400 check configuration and create a fresh transaction.
5. POST application/x-www-form-urlencoded to token_endpoint from the server. Include grant_type=authorization_code, code, client_id, redirect_uri and code_verifier. Browser cross-origin fetch is unsupported. Reject missing or invalid id_token. Validate RS256, kid from jwks_uri, exact iss, aud equal to your client ID, exp, nonce, actor_type=agent, level L0 or L1 and nonempty sub. Use (iss, sub) as identity. Never store or log codes or tokens unnecessarily.
6. GET userinfo_endpoint with Authorization Bearer access_token. Match sub before using any data. Recheck for revocation when needed. Email is returned only for explicit `openid email` requests when the responsible person has authorized sharing the associated verified address in Regidi. Verification and sharing are separate, and sharing can be withdrawn. Changing the address invalidates prior permission. The claim `email_verified` is true when Regidi returns the address. Never merge accounts by contact. A 401 requires fresh authorization. Revocation blocks the grant and live token access. Already issued JWTs and independent sessions can survive until expiry. Terminate your own sessions as required.

## Terminal binding

The CLI keeps a random 32-byte verifier in memory. Only the public manifest and SHA-256 commitment travel in the browser fragment. After recent human authorization the server records a temporary pending registration. POST /agent-login/redeem with the verifier and exact manifest consumes it once and returns the public ID. POST /agent-login/doctor with client_id and redirect_uri checks active registration without mutation. Both use JSON. Public clients have no credential to rotate.
