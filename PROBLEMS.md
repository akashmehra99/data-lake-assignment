# Problem List

Known bugs and unfinished pieces in the Wallet Watchlist desk. Work through them with clear commit messages; assumptions and tradeoffs welcome in each commit body or PR description. The stack is fair game to change — keep the desk behavior working.

---

# Technical Direction (Decided)

The README permits rewriting the page or API "in the stack you ship with" as long as desk behavior is kept — so before fixing anything, the first decision is what we build on. **Decision:** TypeScript + Express + EJS templating, as a hybrid SSR/API app. Rationale and tradeoffs:

- **TypeScript** across server and client logic. Highest-value change: it eliminates the P9 class of bug at compile time (coercion/validation becomes a typed boundary instead of `toNumber` guessing), and enables discriminated unions for action/payload handling in the dispatcher (P15, P16).
- **Express** with a middleware chain — request logging, structured error handling (`{ok, code, message}` envelope applied centrally), and route separation replacing the inlined `createServer` callback (P14, P16, P17).
- **EJS server-side templating for the initial page render**, keeping JSON POST `/api` endpoints for interactions. SSR structurally deletes the client filtering/rendering state machinery (P2, P11); the API layer stays because issue/redeem/lookup are inherently interactive and fetch already works there. Hybrid over pure-SSR: an ops console doesn't need page navigation, it needs live data.
- **Incremental rewrite**: each commit preserves observable desk behavior, backed by tests (P12 becomes a precondition of the move, not a later cleanup). `tsx watch` in a `dev` script replaces manual restarts (P14).

**Tradeoffs considered:**
- *Hybrid vs pure SSR:* full server-side rendering fights the desk's actual behavior — live pool updates, click-to-redeem, async lookup are inherently interactive. Pure SSR would add page reloads or polling machinery for no user benefit; the JSON API layer already works and stays.
- *Express vs staying on raw `http.Server`:* Express isn't chosen because raw Node can't do it, but because its middleware chain is the idiomatic home for logging/error envelopes/route separation (P14–P17) — and reviewers know it. Considered choice, not novelty.
- *TypeScript cost:* adds toolchain weight, partially offset by `tsx watch` solving the restart loop (P14); net-neutral friction, large payoff on validation bugs (P9).

**How this maps onto the problem list:**

| Solved structurally by the rewrite | Still must be fixed explicitly on any stack |
|---|---|
| P2 (filters → query params + templates), P11 (rendering bugs), P16 (envelope via middleware), P19 (structure comes with routes/modules) | P1 (pool source of truth), P3, P4, P5→hardened static serving, P6, P7, P8, P9 (TS helps but runtime validation is still required), P10, P12 |

Dev-experience items P13–P18 apply regardless of stack choice and mostly fall out naturally from it (env config, watch mode, error envelopes, project metadata). P15 is the one DX problem that *blocks* the others — testable architecture is what makes the rewrite safe.

---

## P1 — Issued pool display always shows 0

**Where:** `public/app.js:27` (`refresh()`), `src/registry.js:22` (`remaining()`), `src/server.js:49-51` (`remaining` action)

**What happens:** The "Issued pool" readout calls `api("remaining", { holder: "pool" })`. There is no holder with id `"pool"`, and `Registry.remaining()` only looks up a holder row's `remaining` field — it never reads the instance-scoped `this.pool` that `issue()` increments. So regardless of how much you issue, the page shows `0` forever.

**Repro:** Start the server, add no holders, issue `500`. The pool line still reads `0`. Only a fresh holder's `remaining` (set at add time) ever displays.

**Expected:** Issuing an amount updates the displayed pool total; remaining lookups for real holders still work. Likely needs either a dedicated "pool" read path or a proper state split between pool and allocations.

---

## P2 — Status filters do nothing

**Where:** `public/app.js:34` (`render()`), filter buttons in `public/index.html:47-51`

**What happens:** Clicking All / Eligible / Restricted sets `statusFilter` (line 90) and toggles the `.on` class, but `render()` uses `visible = rows` verbatim — the filter is never applied to the data. The list always shows every holder.

**Repro:** Add one eligible and one restricted holder; click "Restricted". The full list still renders (only the button gets bolded).

**Expected:** Each filter shows only holders matching that status; "All" shows everything. Decide whether status changes should also exist (see P8).

---

## P3 — `redeem` crashes on unknown holder

**Where:** `src/registry.js:46-50` (`redeem()`)

**What happens:** If the holder isn't found, `row` is `null`, and the final line dereferences `row.id` → `TypeError`. The server wraps redeem in try/catch (`src/server.js:42-47`) so HTTP doesn't crash, but the response is a raw stack string rather than a useful error, and the client silently swallows everything (`app.js:71-75`).

**Repro:** Click any holder row after adding none — or call `POST /api` with `{action:"redeem", holder:"ghost", amount:10}`.

**Expected:** Unknown holder returns a clean error response; the client surfaces it instead of failing silently. Redeeming more than remaining (or negative amounts) is also unvalidated — see P9.

---

## P4 — Duplicate holders can be added

**Where:** `src/registry.js:30-39` (`addHolder()`)

**What happens:** No existence check before `holders.push()`. Adding the same id twice creates two rows with the same id; `findHolder()` returns the first, so lookups and clicks become inconsistent with what's displayed.

**Repro:** Add holder `ACME` twice. Two rows appear; `lookup ACME` shows one row's remaining while both list entries render separately.

**Expected:** Reject duplicates (or define merge behavior), and decide how case-insensitive ids (`registry.js:5`) interact with uniqueness.

---

## P5 — Path traversal hole in static file serving

**Where:** `src/server.js:95-100`

**What happens:** The guard is `full.startsWith(publicDir)` after `path.normalize`, but `publicDir` has no trailing separator. A request resolving to a sibling directory (e.g. `/..%2f..%2fetc/passwd` variants that normalize past the boundary, or any sibling dir sharing the prefix) can pass the check. Also note only GET is allowed; non-GET returns bare `405 method` text rather than JSON.

**Repro:** Craft a URL that normalizes to something starting with the publicDir string but escaping it; there is no test coverage, so nothing catches this.

**Expected:** Robust containment check (e.g. append `path.sep`, or verify each segment), and consistent error responses.

---

## P6 — No persistence; all state lost on restart

**Where:** Entire app — `src/registry.js` holds everything in memory (`holders[]` module-level, `pool` instance-scoped).

**What happens:** Restart the server and every holder, pool value, and allocation is gone. There's no storage of any kind (no file, DB, or session persistence beyond the client-side issuer name in localStorage).

**Expected:** A decision on durability — file-based JSON store, in-memory with explicit tests, etc. Also fix the structural smell: `holders` is a module-level global while `pool` is instance state; two `Registry` instances would share holders but not pool.

---

## P7 — Redeem amount hardcoded to 10 in the UI

**Where:** `public/app.js:72` (`onRedeem`)

**What happens:** Clicking a holder row always redeems exactly `10` units. There is no input for amount anywhere near the list, and no per-row control at all.

**Expected:** A way to specify (and validate) redeem amounts — either inline inputs per row or a form that targets the selected holder.

---

## P8 — Holder status can never change after creation

**Where:** `src/registry.js:30-39` (`addHolder` only), no update endpoint in `src/server.js`'s dispatcher

**What happens:** Status is set once at add time ("eligible"/"restricted") and there's no `update` action, no status toggle UI. Combined with P2, the restricted concept currently has zero effect on behavior — nothing actually blocks issuance or lookup for restricted holders.

**Expected:** Decide what "restricted" *means* in this desk (e.g. cannot be issued to / cannot redeem) and implement both the state change path and the enforcement.

---

## P9 — Numeric validation is absent or misleading

**Where:** `src/server.js:15-21` (`toNumber`), `src/registry.js` (all arithmetic), `public/app.js:58,66,72`

**What happens:**
- `toNumber()` silently coerces garbage to `0` (`NaN → 0`, empty string → `0`) instead of rejecting bad input.
- Negative amounts are accepted everywhere: `issue(-1000)` shrinks the pool; redeem can go negative.
- Client-side, `Number(input.value) || 100` / `|| 0` masks empty and invalid entries as defaults.

**Expected:** Server-side validation with real errors (4xx + JSON body), sensible bounds (no negatives where they don't make sense), and client feedback rather than silent coercion.

---

## P10 — No auth or authorization despite caller/issuer fields

**Where:** `src/server.js:27` (`caller || "ops"`), `public/app.js:50-52,82` (localStorage issuer)

**What happens:** The "issuer"/"caller" values are logged and stored but never checked. Anyone can add holders, issue, redeem, or change session identity — the server binds to localhost only for convenience, not security. Any redeploy beyond localhost exposes full control.

**Expected:** At minimum a decision: is this internal-tool-only (then say so and harden), or does it need real auth? If real, design token/session handling; if tool-only, restrict accordingly and document it.

---

## P11 — Frontend rendering bugs

**Where:** `public/app.js:36-43` (`render()`)

**What happens:**
- Row text uses `textContent` with embedded `<b>` tags, so users see literal `<b>Label</b>` instead of bolded labels.
- No XSS-safe pattern either — if this ever switches to `innerHTML`, holder labels would be an injection vector. Fix the escaping approach now while it's still harmless.
- No loading/error state anywhere; every action re-fetches everything (`refresh()` = 2 round trips) and failures are silently dropped (`app.js:71-75` catches and ignores).

**Expected:** Proper text rendering (or a real templating/escape strategy), visible error feedback, and reasonable refresh behavior.

---

## P12 — No tests

**Where:** Repo-wide — no test runner, no scripts beyond `start`, empty `PROBLEMS.md` history.

**What happens:** Every problem above exists because nothing verifies behavior. There's no way to prove a fix works other than clicking through the UI manually, and any future change risks silently breaking something else.

**Expected:** Add tests of your choice (plain `node:test`, or anything you ship with) covering the API surface — especially the pool arithmetic, redeem error paths, and duplicate handling — plus at least one regression test per problem you fix.

---

# Developer Experience & Engineering Quality

The problems above are runtime defects. These are about how it feels to *work on* this repo: the dev loop, testability, API contract, and project hygiene. They don't break anything for a user today — they make every subsequent change harder and riskier than it should be.

## P13 — Hardcoded port, no configuration surface

**Where:** `src/server.js:111-114` (`const port = 3000; server.listen(port, "127.0.0.1", ...)`)

**What happens:** The port is a literal in source. If 3000 is taken (another dev server, a leaked zombie process), the only fix is editing code. There's no `process.env.PORT`, no config module, and the host binding (`127.0.0.1`) is also hardcoded — fine for local dev but impossible to override when deploying anywhere.

**Expected:** Port from environment with a sane default (`process.env.PORT ?? 3000`), host similarly configurable if desired. Small change, big DX win — port collisions should never require a source edit.

---

## P14 — No dev loop: manual restart on every change, stale assets in the browser

**Where:** `package.json` (only `"start": "node src/server.js"`), `src/server.js:60-69` (`send()` sets only `Content-Type`)

**What happens:**
- Every backend or frontend edit requires killing and restarting Node by hand. No `node --watch` (available since Node 18, zero dependencies needed), no nodemon, no `dev` script.
- Static assets are served with **no `ETag`, `Last-Modified`, or `Cache-Control`**. Browsers cache `app.js`/`app.css` aggressively, so after editing frontend code a hard refresh is often required — and sometimes isn't even enough across tabs. This silently wastes debugging time: you stare at code that's fine while the browser runs an old copy.

**Expected:** A `npm run dev` script using `node --watch src/server.js`. Validation headers on static responses (or a cache-busting version query in `index.html`) so edits show up on plain reload. Request logging — currently the only log line in the app is one `console.log("added ...")` in `addHolder`; there's no access log, no error visibility, no way to see what a request actually did without guessing.

---

## P15 — Untestable architecture: global state and an inline HTTP handler

**Where:** `src/registry.js:1` (module-level `const holders = []`), `src/server.js:71-109` (all routing/parsing/serving inside the `http.createServer` callback)

**What happens:**
- `holders` is a module global, so **every** `Registry` instance shares one array. There's no reset function and no way to construct an isolated instance — tests would pollute each other and leak between test files.
- Domain logic can't be unit-tested without booting an HTTP server, because dispatch/routing lives inline in the request callback rather than in a function you can call with a fake request.

**Expected:** Registry takes its storage as a constructor/factory input (or exposes `reset()`), so each test gets a clean world. Extract handlers into named functions (`handleAction(action, payload)`, `serveStatic(path)`) that the server callback merely wires up — testable directly, with the HTTP layer left thin. This is also prerequisite work for P12: without it, "add tests" means end-to-end-only tests against a live port.

---

## P16 — Inconsistent API contract and silent failure modes

**Where:** `src/server.js:23-58` (`handle()`), `src/server.js:85`, per-endpoint returns in `src/registry.js`

**What happens:**
- Response shapes are arbitrary and differ per endpoint: `add` → `true`, `issue` → bare number, `remaining` → bare number, `list` → array, `redeem` → `{ok, pool, holder}`, errors only sometimes wrapped in `{ok:false}`. Client code (and any future tests) must special-case every action.
- **Unknown actions return HTTP 200 with body `null`** — `handle()` falls through to `return null` (`src/server.js:57`) and the server sends it as a successful JSON response. A typo'd action or an undocumented endpoint fails silently instead of with a clear error.
- Magic strings cross the boundary with no shared definition: the client polls pool via `{ holder: "pool" }` (`app.js:27`) even though no such holder exists (root cause of P1).

**Expected:** One envelope for every response — e.g. `{ ok, data, error }` — with proper status codes: 400 for bad/unknown action or malformed payload, never 200+`null`. Shared constants or a documented contract for actions and payloads so client and server can't drift apart.

---

## P17 — Error handling leaks internals; client swallows everything; refreshes race

**Where:** `src/server.js:43-46` (`String(error)`), `src/server.js:98,104,107` (plain-text error bodies), `public/app.js:26-31,70-75`

**What happens:**
- Server errors are stringified raw exceptions (`String(error)`) — no structure, no codes, and potentially leaking internals in the message. Static-serving failures return bare text (`"no"`, `"not found"`, `"method"`) while `/api` returns JSON; two error dialects in one app.
- The client catches and **ignores** every failure: `onRedeem` is `try { ... } catch (_error) {}` (`app.js:71-75`) — a failed redeem looks identical to a successful one after `refresh()`.
- `refresh()` has no request ordering or abort logic. Concurrent calls (add → refresh, lookup, row click) interleave; an older response can land after a newer one and render stale state.

**Expected:** Structured error responses with codes and safe messages (no raw exception strings); consistent JSON errors everywhere including static-serving failures; client surfaces real errors to the user; latest-wins semantics on refresh (track request sequence or abort in-flight requests).

---

## P18 — Missing project metadata: no engines pin, no .nvmrc, no .gitignore

**Where:** Repo root and `package.json`

**What happens:**
- No `"engines"` field and no `.nvmrc`, so nothing documents or enforces the Node version the app needs (relevant once `node --watch`, `node:test`, etc. come in — P14/P12 depend on modern Node).
- No `.gitignore`. Zero dependencies today, but the moment anyone adds a test runner, coverage output, or tooling, generated files land in commits by default.

**Expected:** Add `engines.node` (or `.nvmrc`) matching the minimum version you actually use, and a `.gitignore` covering at minimum `node_modules/`, OS/editor cruft, and any future test/coverage artifacts.

---

## P19 — Frontend is flat global code with no structure to grow into

**Where:** `public/app.js` (whole file), `public/index.html:10-54`

**What happens:** ~96 lines of top-level globals: every handler grabs DOM nodes by id at module scope, state (`rows`, `statusFilter`) is a bare mutable variable, and render/action/api logic are interleaved. It survives today because the app is tiny; every added feature (per-row redeem inputs from P7, status changes from P8, error toasts from P17) will pile more globals and cross-cutting listeners into the same file with no seams.

**Expected:** Minimal structure without introducing a framework: split into small modules (api client, state + actions, rendering), keep one render path, and use a `data-` attribute or event delegation on the list container instead of per-node listeners attached in `render()`. The point is that adding P7/P8 doesn't require untangling globals first.

---

# Time Estimate (LLM-Assisted Coding)

**Assumptions:** an LLM does the implementation with a human supervising — reviewing generated code, making product/semantics decisions, and running acceptance checks; estimates are human-hours of supervision + verification, not keystroke time. No new design work — desk behavior is preserved, not reinvented. Review-meeting cycles excluded.

**Why these numbers are lower than a hand-coded estimate:** scaffolding, mechanical migration, template writing, validation layers, and test generation are near-instant for an LLM; the residual cost is human verification of each change (AI output needs checking), iteration on subtle edge cases, and judgment calls. Verification — not writing — becomes the bottleneck, so the estimates below budget for review time rather than typing time.

## Estimate table

| Phase | Scope | Problems | Estimate (h) |
|---|---|---|---:|
| 1. Foundation | TS + Express + EJS scaffold and scripts; P15 storage DI + thin HTTP layer; P16 typed envelope + error middleware; P13/P14/P18 config, logging, cache headers, metadata. LLM generates most of this in minutes; cost is reviewing and wiring it correctly | (foundation) | 2–3 |
| 2. Migration | Port registry/server logic verbatim into the new structure; golden-path tests pin current behavior. Mechanical for an LLM; human verifies goldens match today's app | — | 1–2 |
| 3a. Validation cluster | P9 validation boundary; P1 pool source of truth; P3 redeem errors; P4 duplicates + id-case semantics; P5 static hardening. Fast to generate, but the P5 traversal test needs human eyes — plausible-looking tests are the failure mode here | P1, P3, P4, P5, P9 | 2–4 |
| 3b. Semantics cluster | P8 decide what "restricted" blocks (human judgment first), then update path + toggle UI + enforcement; P2 SSR query-param filters; P7 per-row redeem amount | P2, P7, P8 | 2–4 |
| 3c. Persistence & auth decision | P6 file JSON store — LLM writes it well but atomicity/concurrency corners need verification; P10 scope decision + documented hardening | P6, P10 | 2–3 |
| 3d. Client hardening & test suite | P17 error surfacing + latest-wins refresh (race logic deserves a careful review pass); P12 regression suite — nearly free with an LLM generating tests per fix | P12, P17 | 2–3 |
| **Total** | | **P1–P19** | **~11–18 h** |

- **Calendar:** ~**2–4 focused days**; less if running more autonomously (review-per-batch rather than per-change).
- What does *not* compress with an LLM: the three judgment calls below, verification of anything subtle (race conditions, atomic writes, security tests), and acceptance testing on the real desk.

## Excluded from this estimate (add-ons, if chosen)

| Add-on | Extra time |
|---|---:|
| Real token/session auth (P10 beyond documented hardening) | +2–5 h |
| DB-backed persistence instead of file JSON (P6) | +2–5 h |
| Deploy hardening (TLS, reverse proxy, monitoring) | +1–3 h |

## Decision risk

Resolve these as written decisions before implementation starts — an LLM can't make them, and deferring them causes rework:

1. **P8** — semantics of "restricted" (product decision, not technical)
2. **P10** — internal-tool hardening vs real auth
3. **P6** — file store vs DB vs explicit in-memory-with-tests

Execution order follows the phase numbering; phases 1–2 are behavior-preserving by construction, so every later phase diffs against known-good golden tests — which also gives the human reviewer a cheap acceptance signal for LLM-generated changes.