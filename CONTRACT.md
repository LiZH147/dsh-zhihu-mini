# dsh-zhihu-mini — implementation contract

Reference plugin: dsh-bili-mini (extracted at `.ref/package/`). Official DSH plugin guide: `.ref/skill/`.
Deliverable directory: `plugin/` (package name `dsh-zhihu-mini`, panel id `zhihu-mini`, route prefix `/zhihu-mini`).

## Product goal
A "mini Zhihu" sidebar for DSH: hot list, recommendations, search, question/answer reader — and, crucially,
DSH can *talk about what is on the panel right now* (panel state snapshot + read tools + panel navigation).

## Hard rules (from the official guide)
- Panel is a React component registered in the harness slots. NEVER an iframe / served HTML page.
- Use `window.__ModuleLoader__.load({ id, factory(require) {...} })`; React via `require('react')`; no other DSH client package imports.
- Style with host theme tokens (`--dsw-alias-*` only); no literal colors except the icon artwork.
- Host half: `export const name`, `export const inject`, `export function apply(ctx, config)`; register everything inside `apply` with `ctx.effect`/`ctx.on` or return a disposer.
- Node >= 20, zero npm runtime dependencies, zero build step, plain ESM JavaScript (JSDoc only).
- Every route must pass the loopback trust fence (copy `.ref/package/trust.js` semantics).

## Host routes (all under `/zhihu-mini`, JSON unless noted)
- `GET  /api/hot?limit=30&refresh=1` → `{ ok:true, source:'hot', fetchedAt, items:[HotItem] }`
- `GET  /api/feed?limit=12&refresh=1` → `{ ok:true, source:'feed', fetchedAt, items:[HotItem] }`
- `GET  /api/search?q=<query>&offset=0&limit=20` → `{ ok:true, items:[HotItem] }` (needs login)
- `GET  /api/question?id=<qid>&answerLimit=5` → `{ ok:true, question:Question, answers:[Answer] }` (answer bodies need login, like search: anonymous → `code:'login-required'`; the client keeps the list item's title and shows the login gate)
- `GET  /api/login/status` → `{ ok:true, loggedIn:boolean, user?:{name,headline,avatarUrl}, savedAt?:number }`
- `POST /api/login/cookie` body `{ cookie:"SESSDATA=...; z_c0=..." }` → validate against Zhihu, store locally, `{ ok:true, user }` or `{ ok:false, error }`
- `DELETE /api/login` → `{ ok:true }`
- `GET  /api/panel` → `{ ok:true, panel:PanelState }`
- `POST /api/panel` body PanelState → `{ ok:true }` (panel reports what the user is looking at)
- `GET  /api/events` (text/event-stream) → SSE, each message is `data: <json>\n\n`; event objects `{type:'open', view, questionId?, query?}` and `{type:'ping'}` every 25s
- Missing login on a login-only route → HTTP 200 with `{ ok:false, code:'login-required', error:"..." }` (never a 500; the panel shows the login card).
- **Two gates, two questions.** Every route first runs the loopback trust fence (Host is a loopback
  authority, no `Sec-Fetch-Site: cross-site`, Origin/Referer same-origin when present). Routes that
  act on the stored Zhihu credentials — `/api/feed`, `/api/search`, `/api/question`, `/api/login`,
  `/api/login/status`, `/api/login/cookie`, `/api/login/qr`, `/api/login/qr/status` — additionally
  require an authenticated DSH browser session. The check tries every documented harness shape,
  newest first: `connection.authentication.authenticate(req)` (0.2.3+, `PeerAdmission`),
  `connection.admit(req)` (`{ peer }` or `{ rejection }`, present in both generations), then 0.2.2's
  `connection.requestRejection(req)` (bare status). A request without that session answers HTTP
  **401** with `{ ok:false, code:'session-required', error }`.
  `/api/hot` stays anonymous (the panel browses without login), and `/api/panel` + `/api/events`
  carry no credentials and stay on the fence alone.
- **The session check fails closed.** A profile that exposes no `connection` service, a service
  without `requestRejection`, or a check that throws is *not* treated as permission: those routes
  answer HTTP **503** with `{ ok:false, code:'session-unavailable', error }` instead of degrading to
  the fence. `session-required` (401) means "authenticate"; `session-unavailable` (503) means "this
  profile cannot verify at all". `/api/hot` keeps working in both cases.
- **On DSH 0.3.0+ the harness gates plugin routes before this handler runs**: an unauthenticated
  caller gets the harness 401 `unauthorized`, so the checks above are defence in depth there and
  `/api/hot` also needs a DSH session (still no Zhihu login required).

## Data shapes
```ts
type HotItem = { id:string, kind:'question'|'article'|'zvideo'|'unknown', title:string, excerpt?:string,
  answerCount?:number, heat?:string, imageUrl?:string, url:string, created?:number }
type Question = { id:string, title:string, detailText?:string, answerCount:number, followerCount?:number,
  commentCount?:number, created?:number, url:string, topics?:string[] }
type Answer = { id:string, questionId:string, author:{name:string, headline?:string, url?:string},
  voteupCount:number, commentCount:number, created?:number, updated?:number,
  contentHtml:string, contentText:string, url:string, isCollapsed?:boolean }
type PanelState = { view:'hot'|'feed'|'search'|'reader', query?:string, questionId?:string, title?:string,
  visibleItems?:{id:string,title:string}[], selectionText?:string, answerId?:string, updatedAt:number, loggedIn?:boolean }
```
`contentHtml` is sanitized on the HOST (allowlist tags: p,br,strong,em,b,i,a,h1-h6,ul,ol,li,blockquote,code,pre,img,figure,figcaption,hr,table,thead,tbody,tr,th,td; allow href https? and img https; strip scripts/styles/ons*), and `contentText` is the plain-text projection.

## Agent tools (registered with `ctx.tools.register`)
| tool | params | returns |
|---|---|---|
| `zhihu_panel` | — | `{ view, questionId?, title?, query?, selectionText?, visibleItems?, loggedIn, updatedAt, hint }` — "what the user is looking at right now" |
| `zhihu_hot` | `{ limit?:number }` | hot list (compact, title+heat+answerCount+url) |
| `zhihu_feed` | `{ limit?:number }` | recommended feed |
| `zhihu_search` | `{ query:string, limit?:number }` | search results |
| `zhihu_read` | `{ questionId:string, answerLimit?:number }` | question meta + top answers (text excerpts) |
| `zhihu_open` | `{ view:'hot'|'feed'|'search'|'reader', query?:string, questionId?:string }` | `{ delivered:boolean, view }` — navigates the panel via SSE |
Every tool: JSON-Schema `parameters`, `timeoutMs`, `isConcurrencySafe`, `output.schema`, `output.render` text projection, `presentCall` generic card.
Tools must work when the panel is closed (they read the host cache / fetch fresh); `zhihu_open` reports `delivered:false` when no panel is connected.

## Client panel
- Registers `sidebar.panellist` (id `zhihu-mini`, order 61, label from locale) + `main` slot (key `zhihu-mini`).
- Tabs: 热榜 / 推荐 / 搜索 / 阅读. Card grid for lists, reader for question+answers.
- Every view change POSTs `/api/panel` (debounced 300ms); a `selectionchange`/selection on answer text updates `selectionText`.
- Subscribes `/api/events` (EventSource) and applies `open` commands.
- Login card: paste cookie string (SESSDATA / z_c0 / d_c0) → POST `/api/login/cookie`; shows user name + 退出.
- "问 DSH" button on the reader: if a client-side way to start a user message exists, use it; otherwise copy a prompt to clipboard + toast. Never fake it.
- All visible text via `ctx.locale` (`zh` + `en` dictionaries).

## File ownership (write scopes)
- host-core: `plugin/index.js`, `plugin/zhihu.js`, `plugin/trust.js`, `plugin/sanitize.js`, `plugin/store.js`
- client-ui: `plugin/client.js`, `plugin/locale/zh.json` (ui keys only), `plugin/locale/en.json` (ui keys only)
- packaging: `plugin/package.json`, `plugin/cordis.patch.yml`, `plugin/icon.svg`, `plugin/README.md`, `plugin/locale/*.json` meta keys, install + verification scripts under `tools/`, and `plugin/NOTES.md`
