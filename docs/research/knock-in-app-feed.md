# How does Knock's in-app feed fit Cadence?

Retrieved: 2026-11-16. Scope: Knock (knock.app) only. This note does not compare providers. Sources are limited to docs.knock.app, knock.app/pricing, the `@knocklabs/*` npm packages and the `knocklabs` GitHub repos. Source-code claims come from the **published npm tarballs**, which ship their `src/`: `@knocklabs/react@0.15.1`, `@knocklabs/react-core@0.17.1`, `@knocklabs/client@0.23.1` and `@knocklabs/node@1.41.1`. The GitHub links point to the same files on `main`, which may have moved on since. A claim marked *(inference)* is my reading of the code or docs and is not stated by Knock.

Cadence context used for the fit notes:

- `app/lib/session.ts` keeps `userId` (a **number**) in the `cadence_session` cookie.
- `app/routes/layout.app.tsx` has a `loader` that reads it with `getCurrentUserId(request)` and returns `currentUser` to `AppLayout`.
- `app/components/dev-ui.tsx` switches users by posting a React Router `<Form>` to `/api/switch-user?redirectTo=…`. That is a client-side navigation plus a revalidation, not a full page reload.

## Answer in brief

- **It fits, but only as a client-only island.** `@knocklabs/react` ships with a `"use client"` directive. Knock's only framework guidance is for Next.js, and it says the inbox "will need to be a client component". There is nothing on React Router. Under SSR, the provider builds the client and calls `authenticate()` during render. If you pass a `user` object, that render can fire an inline-identify request from the Node server *(inference from source)*. The fix is to identify users on the server, set `identificationStrategy="skip"`, and gate the feed with `enabled` or a mounted check.
- **Identity maps cleanly.** Use `String(user.id)` as the Knock user id. Upsert it server-side with `users.update` (`PUT /v1/users/{id}`) or inline on trigger. In the layout `loader`, sign a per-user RS256 JWT with `signUserToken` from `@knocklabs/node` (default expiry 1 hour) and pass `user` and `userToken` to `KnockProvider`. When DevUI switches user, the provider re-authenticates in place and the feed subtree remounts, because its key includes the user id.
- **Triggering is async and safe to retry.** `client.workflows.trigger(key, { recipients, data, actor, tenant, cancellation_key })` returns 200 with a `workflow_run_id`. That means *accepted*, not *delivered*. `Idempotency-Key` is honoured on the trigger endpoint only, for 24 hours. The SDK sends a key automatically and retries 408, 409, 429, 5xx and connection errors twice. The default timeout is **60 seconds**.
- **Feed semantics are rich.** Items have seen, read, interacted and archived states, with `unseen_count`, `unread_count` and `total_count` metadata for badges. Updates arrive in real time over a Phoenix websocket. Pagination is cursor-based (50 items per page by default). You can filter by status, tenant, workflow categories, source workflow, trigger data and date range. In-app feed items are kept **indefinitely**.
- **Preferences can mute "Notification Kinds".** Map each kind to a workflow or a workflow category. A `PreferenceSet` covers workflows, categories, channel types and channels, plus conditions. It merges over an environment default, then a tenant default. **Per-tenant preferences are Enterprise-only.** No prebuilt React preferences component exists. Knock offers a `usePreferences` hook and a hosted preference centre instead.
- **Environments and cost.** An account starts with production only. Development (and more environments) must be enabled, and that cannot be undone. Each environment has its own `pk_` and `sk_` keys and its own users. API triggers use only committed content. **The in-app channel has no sandbox mode**, and usage accrues in every environment. The Free plan includes up to 10,000 messages a month (USD 0). Starter is USD 250 a month for 50,000 messages, then USD 0.005 each.
- **Data residency is US-only today.** Knock says it "expect[s] to support EU data residency by the end of 2026". Availability on the retrieval date is Unknown.

---

## 1. Feed UI (`@knocklabs/react`)

**Current versions (npm `latest`):**

| Package | Version | Notes |
| --- | --- | --- |
| `@knocklabs/react` | 0.15.1 | Peers: `react`/`react-dom` ^17, ^18 or ^19, plus optional `next` and `@tanstack/react-router`. Exports `.`, `./next`, `./tanstack` and `./dist/index.css`. |
| `@knocklabs/react-core` | 0.17.1 | Headless hooks. Depends on `swr` and `@knocklabs/client`. |
| `@knocklabs/client` | 0.23.1 | Plain JS client. Pins `phoenix` 1.8.9. |
| `@knocklabs/node` | 1.41.1 | Server SDK, generated with Stainless. Depends on `jose`. |

Sources: [react](https://registry.npmjs.org/@knocklabs/react/latest), [react-core](https://registry.npmjs.org/@knocklabs/react-core/latest), [client](https://registry.npmjs.org/@knocklabs/client/latest), [node](https://registry.npmjs.org/@knocklabs/node/latest).

**Prebuilt components.** The React package provides:

- `NotificationFeedPopover`, a popover list.
- `NotificationFeed`, a full-page list.
- `NotificationIconButton`, a bell with an unread or unseen count.

You set them up with `KnockProvider` (props `apiKey` and `user`) and `KnockFeedProvider` (prop `feedId`). Sources: [React overview](https://docs.knock.app/in-app-ui/react/overview), [React feed](https://docs.knock.app/in-app-ui/react/feed).

**SSR behaviour:**

- The built ESM entry starts with `"use client";` ([unpkg dist](https://unpkg.com/@knocklabs/react@0.15.1/dist/esm/index.mjs)).
- Knock's only framework guidance is the Next.js quick start, which says "Since this file uses client-side React APIs, it will need to be a client component" ([Next.js quick start](https://docs.knock.app/getting-started/quick-start/nextjs)). The docs give no React Router or generic SSR guidance (Unknown).
- In the source, `useAuthenticatedKnockClient` constructs `new Knock(...)` and calls `knock.authenticate(...)` inside `React.useMemo`, which also runs during a server render ([source](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/hooks/useAuthenticatedKnockClient.ts)).
- `authenticate()` defaults to `identificationStrategy: "inline"`. If it receives a `user` *object*, it calls `this.user.identify(...)`, which is a network call ([knock.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/knock.ts)).
- **(inference)** Rendering `KnockProvider user={{ id }}` under SSR can therefore send an identify request from the Node render. `identificationStrategy="skip"` avoids it.
- The websocket is only created when `typeof window !== "undefined" && typeof WebSocket !== "undefined"` ([api.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/api.ts)).
- `BroadcastChannel` is only used when `self` has it ([feed.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/clients/feed/feed.ts)).
- `KnockFeedProvider` creates the feed client inside a `useState` initialiser, so that also runs on the server ([useNotifications.ts](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/feed/hooks/useNotifications.ts)). Whether the prebuilt components render cleanly on the server, without hydration mismatches, is Unknown. Knock does not document it.
- `KnockProvider` has an `enabled` prop. When it is `false`, it renders children but keeps the client idle: "no identify call, no API requests, and no websocket" ([KnockProvider.tsx](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/context/KnockProvider.tsx)).

**Styling:**

- You can override the `--rnf-` prefixed CSS variables (full list in `theme.css`), or replace Knock's CSS entirely, since every class starts with `rnf-`.
- `KnockFeedProvider` takes `colorMode="dark"`.
- `NotificationIconButton` takes `badgeCountType="unread"`.
- `NotificationFeed` takes `renderItem` to replace the cell and `renderHeader` for a custom header. `NotificationCell` takes `children` and `avatar`.
- Click handlers are `onNotificationClick` and `onNotificationButtonClick`.
- `KnockProvider` takes `i18n`. Only `en` is bundled.

The CSS import is `@knocklabs/react/dist/index.css`, "required … unless you're overriding the styling". Sources: [React feed](https://docs.knock.app/in-app-ui/react/feed), [Feed styling](https://docs.knock.app/in-app-ui/feeds/styling). The shipped CSS also defines global `:root` `--knock-*` design tokens, which come from the Telegraph dependencies ([dist/index.css](https://unpkg.com/@knocklabs/react@0.15.1/dist/index.css)).

**Headless options:**

- `@knocklabs/react` re-exports hooks including `useKnockFeed`, `useNotifications`, `useNotificationStore`, `useCreateNotificationStore`, `useFeedSettings`, `usePreferences`, `useKnockClient`, `useAuthenticatedKnockClient` and `useKnockAuthState` (export list in the [dist entry](https://unpkg.com/@knocklabs/react@0.15.1/dist/esm/index.mjs)).
- `@knocklabs/client` exposes the `FeedClient` and store directly, so you can build a custom feed UI on it ([Custom UI (headless)](https://docs.knock.app/in-app-ui/feeds/custom-ui), [JS SDK reference](https://docs.knock.app/in-app-ui/javascript/sdk/reference)).

**Fit for Cadence.** Render the bell and popover inside a client-only boundary. Either:

- render after mount, or
- pass `enabled={Boolean(userId && userToken) && isMounted}`.

Also set `identificationStrategy="skip"` and identify users on the server. Style with `--rnf-*` overrides, or drop the CSS and use `renderItem` with Cadence's shadcn/Tailwind components. Going fully headless with `useKnockFeed` and `useNotificationStore` is also viable. `@knocklabs/react` 0.x is pre-1.0, so pin the exact version.

## 2. Identity

**How users become recipients.** Knock offers three ways to upsert a user, and all of them merge with existing data:

- Direct: `PUT /v1/users/{user_id}`.
- Inline: on trigger, schedule or subscription calls server-side, or by passing `user` to `KnockProvider` client-side.
- Bulk: `POST /v1/users/bulk/identify`.

Client-side identify "should only be used with your public API key". Inline identification needs **objects** (`{ id }`), not bare id strings. Source: [Identifying recipients](https://docs.knock.app/managing-recipients/identifying-recipients).

The user id is limited to 256 characters, cannot contain `/` or `#`, and cannot be changed once set. Knock recommends using your internal primary key ([Users](https://docs.knock.app/concepts/users)). In the Node SDK, identify is `client.users.update(userId, body)`, which maps to `PUT /v1/users/{id}` ([users.ts](https://github.com/knocklabs/knock-node/blob/main/src/resources/users/users.ts)). If a user has not been identified, the feed endpoint returns an empty feed ([List feed items](https://docs.knock.app/api-reference/users/feeds/list_items)).

**Enhanced security mode.** Turn this on for production. The client must then send the public key **and** a signed user token. Without it, "a public-key request can act as any user". The token rules are:

- It is a JWT signed with RS256 using the environment's signing key (Platform > API keys, read from `KNOCK_SIGNING_KEY`).
- `sub` (the user id) is required. `iat` and `exp` are recommended.
- `grants` are optional.
- The default expiry is 3,600 seconds.

To refresh, use `onUserTokenExpiring` and `timeBeforeExpirationInMs`. Re-authenticating with a new token restarts the real-time connection. Knock suggests matching the token lifetime to the session lifetime. Source: [Security and authentication](https://docs.knock.app/in-app-ui/security-and-authentication).

`signUserToken(userId: string, { signingKey?, expiresInSeconds?, grants?, shouldGenerateJti? })` defaults to `60 * 60` seconds and sets `alg: 'RS256'`, `sub`, `iat` and `exp` ([tokenSigner.ts](https://github.com/knocklabs/knock-node/blob/main/src/lib/tokenSigner.ts), [README](https://github.com/knocklabs/knock-node/blob/main/README.md)).

**User switching** (from [useAuthenticatedKnockClient.ts](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/hooks/useAuthenticatedKnockClient.ts), [KnockFeedProvider.tsx](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/feed/context/KnockFeedProvider.tsx) and [knock.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/knock.ts)):

- When `userId` or `userToken` changes on an authenticated client, the provider calls `authenticate` again **in place**.
- The client tears down feed instances and the socket, then reinitialises them.
- `KnockFeedProvider` is keyed by `feedProviderKey(knock.userId, feedId, options)`, so the feed subtree remounts for the new user.
- Unmounting calls `teardown()`.

**Fit for Cadence:**

- Use `String(currentUser.id)` as the Knock id.
- In `layout.app.tsx`'s `loader`, call `signUserToken(String(currentUserId))` and return the token beside `currentUser`. This keeps the signing key server-only.
- DevUI's `/api/switch-user` redirect makes the loader return a new `currentUser` and token, which drives the in-place re-auth path. If you want a guaranteed clean slate, also add `key={currentUser?.id}` to `KnockProvider`.
- Cadence's cookie session has no explicit max age, so a 1-hour token needs `onUserTokenExpiring`. That callback can call a resource route that returns a fresh token. Alternatively, rely on loader revalidation.
- **(inference)** Knock environments are shared, so developers with different local seed databases will collide on ids like `"1"` in a shared development environment.

## 3. Triggering (`@knocklabs/node`)

**API shape.** `client.workflows.trigger(key, { recipients, actor?, data?, tenant?, cancellation_key?, settings? })` maps to `POST /v1/workflows/{key}/trigger` and returns `{ workflow_run_id }` with HTTP 200 ([workflows.ts](https://github.com/knocklabs/knock-node/blob/main/src/resources/workflows.ts), [Trigger workflow](https://docs.knock.app/api-reference/workflows/trigger)). The endpoint has these limits and behaviours:

- It is **async**: "All workflow runs are executed asynchronously."
- `recipients` is "Limited to 1,000 recipients" and can inline-identify users.
- `data` has a 10 MB limit.
- `settings.sandbox_mode` and `settings.skip_delay` are available.
- It sits in **Tier 5** (1,000 requests a second).

Source: [Trigger workflow](https://docs.knock.app/api-reference/workflows/trigger). Triggering an inactive workflow returns a `workflow_inactive` error ([Triggering overview](https://docs.knock.app/send-notifications/triggering-workflows/overview)).

**Idempotency.** Only `POST /workflows/:key/trigger` honours the `Idempotency-Key` header, which takes up to 255 characters. Replays within 24 hours return the original response, with the headers `idempotent-replayed: true` and `original-x-request-id`. Mismatched parameters return an error. Only 2xx responses are cached ([Idempotent requests](https://docs.knock.app/api-reference/overview/idempotent-requests)). The SDK sets `Idempotency-Key` on every non-GET request. The default value is `stainless-node-retry-<uuid>`, and you can pass your own with the per-request `idempotencyKey` option ([client.ts](https://github.com/knocklabs/knock-node/blob/main/src/client.ts)).

**Errors, retries and timeouts.** The SDK retries twice by default with exponential backoff:

- It retries connection errors, 408, 409, 429 and 5xx.
- It obeys `x-should-retry`, and reads `retry-after` and `retry-after-ms` when they are present.
- Backoff starts at 0.5 seconds and is capped at 8 seconds.
- The default timeout is 60,000 ms, and "request timeouts are retried by default".
- `maxRetries` and `timeout` can be set on the client or per request.

Sources: [README – Retries/Timeouts](https://github.com/knocklabs/knock-node/blob/main/README.md), [client.ts](https://github.com/knocklabs/knock-node/blob/main/src/client.ts).

**Rate limits.** The tiers are:

| Tier | Limit |
| --- | --- |
| 1 | 1 request a second |
| 2 | 5 requests a second |
| 3 | 60 requests a second |
| 4 | 200 requests a second |
| 5 | 1,000 requests a second |

A request over the limit gets a `429 Too Many Requests`. Limits are scoped per endpoint per environment, or per environment and signing user when a user token is used ([Rate limits](https://docs.knock.app/api-reference/overview/rate-limits)). Identify user (`PUT /v1/users/{id}`) is Tier 3. List feed items is Tier 2, "always scoped per-user and per-environment" ([Users/Feeds API](https://docs.knock.app/api-reference/users/feeds/list_items)). Whether the API sends a `Retry-After` header on 429 is Unknown.

**Cancellation.** You must pass a `cancellation_key` at trigger time. Wait at least 5 seconds before cancelling. Cancelling only affects runs paused at a batch, delay, wait-for-event or fetch-retry step. You can scope it to specific recipients ([Canceling workflows](https://docs.knock.app/send-notifications/canceling-workflows)).

**Fit for Cadence.** A 200 response only means Knock accepted the run, so the in-app message appears later through the socket. Calling `trigger` directly from a route action would block that action for up to 60 seconds × 3 attempts, plus backoff, if Knock is slow or down. If you trigger inline, set `timeout` to a few seconds and `maxRetries` to 0 or 1. Derive the `idempotencyKey` from the domain event, for example `lesson-comment:<id>`, so that retries from an outbox or job are safe for 24 hours. An outbox table in SQLite drained by a worker fits this API well, because a stable idempotency key makes the trigger safe to repeat.

## 4. Feed semantics

**States.** Each item can be seen, read, interacted or archived, with timestamps `seen_at`, `read_at`, `interacted_at` and `archived_at`:

- "Seen" means the item was retrieved for display at least once.
- Knock manages "read" implicitly when you use its React feed provider.
- "Interacted" means the notification cell was clicked.

Source: [Message statuses](https://docs.knock.app/send-notifications/message-statuses). The client exposes these mutations:

- `markAsSeen`, `markAllAsSeen` and `markAsUnseen`
- `markAsRead`, `markAllAsRead` and `markAsUnread`
- `markAsInteracted`
- `markAsArchived`, `markAllAsArchived` and `markAsUnarchived`

Each one optimistically updates `unseen_count`, `unread_count` and `total_count` ([feed.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/clients/feed/feed.ts)). The popover marks items as seen on open by default, which you can override with `onOpen`. The badge counts unseen items unless you set `badgeCountType="unread"` ([React feed](https://docs.knock.app/in-app-ui/react/feed)).

**Real time.** The real-time service is a Knock-managed websocket that handles reconnection. You can enable auto-disconnect for hidden tabs and cross-browser sync (`__experimentalCrossBrowserUpdates`) ([Socket behaviour](https://docs.knock.app/in-app-ui/feeds/socket-behavior)). The client opens a Phoenix `Socket` at `wss://…/ws/v1` ([api.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/api.ts)) and depends on `phoenix` 1.8.9 ([npm](https://registry.npmjs.org/@knocklabs/client/latest)).

**Pagination and filters.** `GET /v1/users/{user_id}/feeds/{channel_id}` returns items newest first. It supports:

- the cursors `after` and `before`, and `page_size` (default 50)
- `status`: `unread`, `read`, `unseen`, `seen` or `all`
- `archived`: `exclude`, `include` or `only`
- `source` (a workflow key), `tenant` and `has_tenant`
- `workflow_categories[]`
- `trigger_data`, as JSON
- the `inserted_at.gt`, `.gte`, `.lt` and `.lte` range filters
- `mode`: `compact` or `rich`

Source: [List feed items](https://docs.knock.app/api-reference/users/feeds/list_items). The same options exist as `defaultFeedOptions`, and they "apply to all feed results, including real-time updates" ([Filtering feeds](https://docs.knock.app/in-app-ui/feeds/filtering-in-app-feeds), [interfaces.ts](https://github.com/knocklabs/javascript/blob/main/packages/client/src/clients/feed/interfaces.ts)).

**Retention.** "In-app feed notifications are available indefinitely." Message logs expire after 30 days, or 90 days on Enterprise. Status updates still work on items whose logs have expired ([Data retention](https://docs.knock.app/manage-your-account/data-retention)). Pricing lists feed retention as "Unlimited … No limit, but can be configured" ([Pricing](https://knock.app/pricing)). How to configure it is Unknown.

**Fit for Cadence.** The states map directly to a bell with an unread badge plus an inbox. Use `workflow_categories` for tabs per Notification Kind, and `tenant` to scope a feed to a team. Only one Knock feed channel is needed. Its id is a UUID that goes into `KnockFeedProvider feedId`.

## 5. Preferences

**Model.** A `PreferenceSet` has `workflows`, `categories`, `channel_types` and `channels` keys that resolve to booleans. The default set also has `commercial_subscribed`. Anything left unset defaults to `true`. A message sends only if every applicable preference is true:

- If any of a workflow's categories is false, the message is blocked.
- A `channel` preference overrides a `channel_type` preference.

The merge order is the recipient's set, then the environment default. When a tenant is on the trigger, the order is the recipient's tenant set, then the tenant default, then the environment default. `__strategy__: "replace"` lets a tenant default override the user's own choice. Source: [Preferences overview](https://docs.knock.app/preferences/overview). Preference **conditions** add runtime expressions that must also be true ([Preference conditions](https://docs.knock.app/preferences/preference-conditions)).

**Plan gating.** Per-tenant preferences are Enterprise-only ([Knock plans](https://docs.knock.app/manage-your-account/knock-plans), [Pricing](https://knock.app/pricing)).

**APIs:**

- Server: `users.getPreferences`, `users.setPreferences` (`PUT /v1/users/{id}/preferences/{set_id}`), `users.listPreferences` and `users.unsetPreferences` ([users.ts](https://github.com/knocklabs/knock-node/blob/main/src/resources/users/users.ts)).
- Client: `usePreferences({ preferenceSet?, tenant? })` returns `preferences`, `setPreferences`, `getAllPreferences` and `isLoading` ([usePreferences.ts](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/preferences/hooks/usePreferences.ts)). The public key may read and update the user's own preferences ([Security and authentication](https://docs.knock.app/in-app-ui/security-and-authentication)).
- `setPreferences` **replaces** the whole set by default ([Custom preference center](https://docs.knock.app/preferences/custom-preference-center)). Setting preferences inline during identify deep-merges instead ([Identifying recipients](https://docs.knock.app/managing-recipients/identifying-recipients)).

**Prebuilt UI.** No React preferences component is exported ([dist entry](https://unpkg.com/@knocklabs/react@0.15.1/dist/esm/index.mjs)). Knock offers a **hosted preference centre** at `p.knock.app`, reached through a signed URL from `POST /v1/users/{user_id}/preference_center/signed_url`. It handles users only (no tenant or object preferences), and it supports no top-level channel-type rows ([Hosted preference center](https://docs.knock.app/preferences/hosted-preference-center)).

**Fit for Cadence.** Model each Notification Kind as a workflow, or as a workflow category if several workflows share a kind. A mute is then `categories.<kind> = false`, set in a Cadence settings page with `usePreferences`. Role-based defaults (Student, Instructor, Platform Admin) cannot use tenant defaults on non-Enterprise plans. **(inference)** On those plans, use the environment default plus a server-side initial `setPreferences` per role, or keep role filtering in Cadence's trigger code. Team Admin "mute for my team" behaviour relies on per-tenant preferences, so it would need Enterprise.

## 6. Environments and cost

**Environments.** An account starts with **production only**. Enabling environments adds development, and lets you add more environments and branches. This "can't [be turned] off" afterwards ([Environments](https://docs.knock.app/concepts/environments)). Users, tenants, objects and messages are separate per environment. Workflows, guides, layouts, partials and translations are version-controlled and promoted upwards (same source).

**Commits.** A saved draft is not live. The test runner uses the last *saved* version, but the API "will always use the last committed version". Production labels a commit as "Publish". You can commit with the CLI or the Management API ([Commits](https://docs.knock.app/concepts/commits), [Testing workflows](https://docs.knock.app/send-notifications/testing-workflows)).

**Keys.** Each environment has its own keys. `pk_` keys are public and safe in client code. `sk_` keys are secret and can call any endpoint. Keys cannot be scoped down ([API keys](https://docs.knock.app/developer-tools/api-keys)). The Node SDK reads `KNOCK_API_KEY`, `KNOCK_BASE_URL` (default `https://api.knock.app`) and `KNOCK_BRANCH` ([client.ts](https://github.com/knocklabs/knock-node/blob/main/src/client.ts)).

**Testing.** The dashboard test runner has sandbox mode and skip-delays settings. Both are also available on triggers as `settings.sandbox_mode` and `settings.skip_delay` ([Testing workflows](https://docs.knock.app/send-notifications/testing-workflows)). "The in-app channel doesn't support sandbox mode … Use channel conditions to manage when messages are created for in-app steps in your non-production environments" ([Knock plans FAQ](https://docs.knock.app/manage-your-account/knock-plans)). Knock offers no guidance on mocking or on unit or integration tests (Unknown). Two primitives help:

- The Node client accepts a custom `fetch` and `baseURL` ([README](https://github.com/knocklabs/knock-node/blob/main/README.md)).
- `KnockProvider enabled={false}` keeps the browser client idle ([KnockProvider.tsx](https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/context/KnockProvider.tsx)).

**Cost (USD, as listed).** A message is "a single message delivered to a single user on a single channel". Bounced or failed messages are not counted. A workflow that sends both email and in-app counts as two messages.

| Plan | Price | Messages a month | Notable limits |
| --- | --- | --- | --- |
| Free | $0 | up to 10,000 | Knock branding stays, 30-day log retention |
| Starter | $250 | 50,000, then $0.005 each | |
| Enterprise | Custom | Custom | Per-tenant preferences and branding, i18n, 90-day logs |

Unlimited environments and unlimited feed retention apply on all plans. Sources: [Pricing](https://knock.app/pricing), [Knock plans](https://docs.knock.app/manage-your-account/knock-plans). Usage "may be accrued in any Knock environment" ([Knock plans](https://docs.knock.app/manage-your-account/knock-plans)). Knock publishes no NZD pricing.

**Data residency.** The API host is `https://api.knock.app`. The hosted preference centre is at `p.knock.app`. "EU data residency is coming soon. We expect to support EU data residency by the end of 2026" ([Knock plans](https://docs.knock.app/manage-your-account/knock-plans)). Knock documents no other regions (Unknown).

**Fit for Cadence.** Enable environments, and use the development keys plus a per-developer branch or id prefix locally. Keep `KNOCK_API_KEY` (secret), `KNOCK_SIGNING_KEY` and the public key and feed channel id in env vars. Development in-app messages count toward the 10,000 Free messages. In Vitest:

- inject a fake `fetch` into `new Knock({ fetch, maxRetries: 0 })`, or
- wrap Knock behind a Cadence `Notifier` interface with an in-memory fake, and
- render `KnockProvider` with `enabled={false}`.

## Unknowns

- Whether the prebuilt React components render cleanly on the server without hydration warnings. Knock gives no SSR or React Router guidance beyond the Next.js "client component" note.
- Whether the Knock API returns `Retry-After` on 429. The SDK honours it if present.
- How "configurable" feed retention is set, and where.
- Recipients-per-call limits for client-side calls, and any Tier for preference endpoints (not checked).
- Whether EU data residency has shipped as of 2026-11-16. Knock lists no other regions.
- Official guidance on mocking Knock in automated tests.
- Whether branches isolate *data* (users and messages) or only content. The docs state that environments isolate data. Branches were not researched.
- NZD pricing. Pricing is published in USD only.

## Sources

- https://docs.knock.app/in-app-ui/react/overview
- https://docs.knock.app/in-app-ui/react/feed
- https://docs.knock.app/in-app-ui/feeds/overview
- https://docs.knock.app/in-app-ui/feeds/styling
- https://docs.knock.app/in-app-ui/feeds/custom-ui
- https://docs.knock.app/in-app-ui/feeds/filtering-in-app-feeds
- https://docs.knock.app/in-app-ui/feeds/socket-behavior
- https://docs.knock.app/in-app-ui/javascript/sdk/reference
- https://docs.knock.app/in-app-ui/security-and-authentication
- https://docs.knock.app/getting-started/quick-start/nextjs
- https://docs.knock.app/managing-recipients/identifying-recipients
- https://docs.knock.app/concepts/users
- https://docs.knock.app/api-reference/workflows/trigger
- https://docs.knock.app/api-reference/overview/idempotent-requests
- https://docs.knock.app/api-reference/overview/rate-limits
- https://docs.knock.app/api-reference/users/feeds/list_items
- https://docs.knock.app/send-notifications/triggering-workflows/overview
- https://docs.knock.app/send-notifications/canceling-workflows
- https://docs.knock.app/send-notifications/message-statuses
- https://docs.knock.app/send-notifications/testing-workflows
- https://docs.knock.app/preferences/overview
- https://docs.knock.app/preferences/preference-conditions
- https://docs.knock.app/preferences/hosted-preference-center
- https://docs.knock.app/preferences/custom-preference-center
- https://docs.knock.app/concepts/environments
- https://docs.knock.app/concepts/commits
- https://docs.knock.app/developer-tools/api-keys
- https://docs.knock.app/manage-your-account/data-retention
- https://docs.knock.app/manage-your-account/knock-plans
- https://knock.app/pricing
- https://registry.npmjs.org/@knocklabs/react/latest
- https://registry.npmjs.org/@knocklabs/react-core/latest
- https://registry.npmjs.org/@knocklabs/client/latest
- https://registry.npmjs.org/@knocklabs/node/latest
- https://unpkg.com/@knocklabs/react@0.15.1/dist/esm/index.mjs
- https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/context/KnockProvider.tsx
- https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/hooks/useAuthenticatedKnockClient.ts
- https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/feed/context/KnockFeedProvider.tsx
- https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/feed/hooks/useNotifications.ts
- https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/preferences/hooks/usePreferences.ts
- https://github.com/knocklabs/javascript/blob/main/packages/client/src/knock.ts
- https://github.com/knocklabs/javascript/blob/main/packages/client/src/api.ts
- https://github.com/knocklabs/javascript/blob/main/packages/client/src/clients/feed/feed.ts
- https://github.com/knocklabs/javascript/blob/main/packages/client/src/clients/feed/interfaces.ts
- https://github.com/knocklabs/knock-node/blob/main/README.md
- https://github.com/knocklabs/knock-node/blob/main/src/client.ts
- https://github.com/knocklabs/knock-node/blob/main/src/lib/tokenSigner.ts
- https://github.com/knocklabs/knock-node/blob/main/src/resources/workflows.ts
- https://github.com/knocklabs/knock-node/blob/main/src/resources/users/users.ts
