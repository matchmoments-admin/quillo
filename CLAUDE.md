# CLAUDE.md — Quillo (tax-agent) working agreement

> How Claude Code should work in this repo. The build spec for the v2 feature work lives in
> the commit history / `/Users/brendanmilton/.claude/plans/`. This file is the **operating
> manual**: orientation + the ship workflow. Keep it short; link out, don't inline.

## What this is
Quillo is an Australian tax-evidence assistant on **Cloudflare**: a Worker (`src/`) + a
per-tenant `TaxAgent` Durable Object, D1 (`tax-agent-db`), R2 (`tax-agent-receipts`), KV
(`RULES`), and a React/Vite SPA (`web/`) served by the same Worker. It captures receipts,
bank lines, income, assets/depreciation and documents; categorises with Claude; and produces
a tax-position report. **General information only — never tax advice.**

> Architecture note: the DO is a **write-coordinator**, D1 is the store **and the scale ceiling**
> (the per-DO SQLite holds alarm-trigger continuations only — `bankSyncContinue`/`categoriseContinue` —
> no tenant data). See [`docs/adr-0001`](docs/adr-0001-do-write-coordinator-d1-ceiling.md).

## Commands
- `npm run typecheck` — server (tsc). `npm --prefix web exec tsc -- --noEmit` — SPA.
- `npm test` — full suite: unit goldens (`scripts/check-units.ts`), mobile shell, raw-colour guard (`scripts/check-no-raw-colors.ts` — SPA colours only via `design/tokens.mjs` roles), theme token test (`scripts/check-theme-contrast.ts` — every theme maps every role, legacy pinned for flag-OFF parity, WCAG AA in the Direction A themes), persona goldens, e2e journey, first-timer e2e (`scripts/e2e-first-timer.ts` — the 4-step journey with every journey flag ON + a byte-identical flag-OFF baseline; `UPDATE_SNAPSHOT=1` re-captures it), AU snapshot, statement reconciliation, schema drift, receipt storage (`scripts/check-receipt-storage.ts` — R2 gzip/byte-exact round-trip, missing-object handling). `npm run test:units` for just units.
- `npm run eval` / `npm run eval:gate` — promptfoo categorisation eval (what `.github/workflows/evals.yml` runs).
- `npm run qa:browser` — new-user browser QA (Chromium vs a local `wrangler dev` at 1280px + 390px, journey flags ON, AI stubbed, scratch D1; `--only=journeys,routes,legacy,personas`; what `.github/workflows/qa.yml` runs). Known defects live in `scripts/qa/known.ts`. `npm run qa:smoke-prod` — read-only (GET-only) smoke of `app.quillo.au`.
- `npm run web:build` — build the SPA. `npm run deploy` (`npm run web:build && wrangler deploy --message "<short sha>" && npm run rulepack:push && npm run security:push-docs`) — build the SPA, deploy the Worker tagged with the commit, push the rule pack + security docs.
- Migrations: `npx wrangler d1 execute tax-agent-db --remote --file=migrations/NNNN_x.sql` (in order).
- `npm run rulepack:push` — push `src/rulepacks/au-v1.json` to KV `rulepack:au-v1` (**do this whenever the rule pack changes** — KV wins key-by-key over the bundled default). A stale KV copy no longer hides new top-level sections: `src/lib/rulepack.ts` fills missing keys from the bundle and logs `rulepack:au-v1 KV copy is stale…`, so local dev needs no `wrangler kv key put --local` — but an EDITED existing key still needs a push (`--local` for `wrangler dev`).

## Non-negotiable invariants
- **Multi-tenant**: every table has `user_id`; identity is derived server-side (verified HMAC key / Clerk; the receipt mailbox is retired behind `mailbox_retired`), **never** a client header.
- **One canonical money source per account** (`cdr_feed` XOR `statement` XOR `qbo_feed`) — never double-count. Enforced in ONE place, `assertCanonicalSource` (`src/lib/queries.ts`), which every writer must call: the rule previously lived half in each of two functions and a bank feed plus a statement upload on the same account counted every overlapping dollar twice (they fingerprint differently, so no downstream dedup catches it). QBO is reader/reconciler; never auto-post what a feed already provides.
- **APP-8 consent gate**: any US/`anthropic` inference on personal data needs recorded consent; the gate runs **before** any model call. It is enforced in ONE place, `aiCall` (`src/lib/ai-call.ts`: consent → budget → getLLM → audit), which every model call must go through (a raw `getLLM(` in agent.ts fails check-units). Bedrock/AU is the residency path and the default since 2026-10-24; rolling the default back needs CONFIG.md §3's procedure, not a one-line var edit.
- **Migrations are additive + apply-once**: `CREATE TABLE/INDEX IF NOT EXISTS`, `ALTER TABLE ADD COLUMN`, idempotent backfills (`INSERT OR IGNORE`, guarded `UPDATE`). New migrations continue the `00NN_` sequence; keep `schema.sql` in lockstep. Every new table MUST get an entry in the table manifest (`src/lib/table-manifest.ts`): tenant key, purge/export, retention class, secret columns. `PURGE_TABLES` is derived from it, and check-units fails on a table without an entry. Tenant SQL goes through `tenantDb(env, userId)` (ADR-0005); never bind the tenant yourself.
- **Persona coverage is a contract**: the 11 taxpayer personas ([`docs/personas.md`](docs/personas.md), P11 novated lease added 2026-10-24) are the coverage lens. **Any change to the data model, the money/tax-position pipeline (`report.ts`/`ledger-totals.ts`), or the user workflow MUST keep `npm run test:personas` green for every persona** and update `docs/personas.md` if coverage changes. A new tax feature lands **additive + feature-flag-gated** (flag OFF ⇒ byte-identical) and **adds or flips a persona golden in the same PR**. Shipping an engine is not "done" until the front end lets the relevant persona enter the data and see the result (engine ✓ + UI ✓ + display ✓) — track the UI/API gap if you defer it, don't silently call it complete.
- **GENERAL-INFO framing** on every suggestion; `defer_to_agent` rules say "confirm with a registered tax agent"; never predict a refund amount.
- **Life situations plug in through one registry** ([ADR-0004](docs/adr-0004-life-situation-modules.md)): a new situation (novated lease, Div 7A, HELP, …) is one `src/lib/situations/<key>.ts` module + one registry line, flag-gated; `composePosition` (`src/lib/position.ts`) is the only place money is combined. Add its persona golden before the module.
- **Design to the standard**: before building a new feature or planning a database/data-model change, sanity-check the design against how the established players model it — **Xero / MYOB / QuickBooks** for bookkeeping / GL / invoicing / payroll shapes; the **ATO Standard Distribution Statement / AMMA** + SMSF-admin tools (**Simple Fund 360, BGL**) for tax-specific structures. **Don't drift from the standard unless our design is clearly better** — and when it is, prefer the simpler, more scalable, future-proof shape (generalise the mechanism rather than special-case it). Composes with the additive / flag-gated / persona-coverage / jurisdiction-neutral invariants above.
- **`wrangler dev` WORKS locally** — verified 2026-08-03 on macOS 26.2 (the old "deploy-only, macOS 12.6 can't run workerd" note was years stale and was the stated reason money-writing paths shipped untested; the same premise already cost a prod-only React crash). `npx wrangler dev --port 8788` binds D1/R2/KV/DO locally and serves the SPA. Local D1 is seeded (`wrangler d1 execute tax-agent-db --local --file=schema.sql`). Two gotchas: `CLERK_ISSUER` is set in `wrangler.toml`, so override it (`--var CLERK_ISSUER:`) to reach the `DEV_AUTH_BYPASS=1` path; and flags come from `wrangler.toml`, so add one with `--var FEATURES:...`. Still run typecheck + `npm test` before deploy — but "I couldn't run it" is no longer true.

---

## Ship workflow — default to shipping (the autonomy contract)

**When a unit of work is complete and green, drive it all the way to production without
pausing for step-by-step approval.** The owner wants to test working changes in prod, not
babysit branching. Do the due diligence below, then ship.

### The loop (run end-to-end, autonomously)
1. **Branch** off `main` for anything non-trivial: `git checkout main && git pull --ff-only && git checkout -b <scope>/<short-name>`. (Trivial one-line fixes may go straight on a branch too — just never commit on `main`.)
2. **Build green** — `npm run typecheck` + web tsc + `npm test` (which includes `test:personas` — every persona). All must pass before going further. If you touched the data model, the position pipeline or the workflow, confirm the persona goldens still hold (and add/flip one for the change). If a change touches the rule pack, also reason about the eval gate.
3. **Quick review, proportional to risk** — read your own diff; for anything touching **money/tax math, migrations, auth, or the ingest/report path**, run `/code-review` (high effort, like the v2 pass). For small UI/copy/config, a self-read is enough.
4. **Fix confirmed findings** in the same branch; re-run the gates. Note genuinely low/edge deferrals in the PR body rather than fixing everything.
5. **Commit** — explicit, descriptive message (WHY, not just what), end with the `Co-Authored-By: Claude Opus 4.8 (1M context) <noreply@anthropic.com>` trailer. Prefer staging the specific files you changed.
6. **Push + open a PR** — `git push -u origin <branch>` then `gh pr create --base main`. PR body: what changed, migrations touched + whether applied, the review verdict, and any deferred items.
7. **Migrate** — apply new migrations to remote D1 **in order**, then verify (`SELECT name FROM sqlite_master …`, spot-check a backfill). Migrations must be additive/idempotent.
8. **Merge** — `gh pr merge --squash --delete-branch` (or a fast-forward merge to `main`), then push `main`.
9. **Deploy** — `npm run deploy` from the merged `main` (it builds the SPA first, tags the Worker version with `git rev-parse --short HEAD` so `wrangler deployments list` maps a version to its commit, then pushes the rule pack + security docs to KV); `curl -s https://app.quillo.au/healthz` and smoke-test the touched surface.
10. **Report** — a tight summary: what shipped, what's live (note the single-user Clerk gate + APP-8 consent), migrations applied, review findings fixed/deferred, and any follow-ups.

CI runs four PR workflows: `tests.yml` (typecheck + full `npm test`; skipped for docs-only PRs), `web-lint.yml` (SPA typecheck + hooks lint on `web/` changes), `evals.yml` (categorisation eval when the rule pack / prompt / eval files change), and `qa.yml` (`npm run qa:browser` on `src/`, `web/`, migration or config changes; only NEW failures go red). CodeQL and the weekly ZAP baseline run separately. The eval is a signal, not a deploy gate (deploys are manual via wrangler) — don't block a merge on an unrelated pre-existing eval drift; flag it instead.

### Issue hygiene (keep the backlog honest)
The backlog lives in **GitHub Issues** (`gh` CLI); epics are tracking issues labelled `epic`, with
children linked to their epic (no issue gets two epics). Labels already in use: `severity:{blocker,
high,medium,low}`, `area:*`, `priority:{p1,p2,p3}`, `epic`, `needs-decision` (owner sign-off — touches
money/tax output or is net-new). Treat triage as part of the loop, not a separate chore:
- **Sweep** at the start of any new wave/epic, and whenever a PR closes issues: bucket each open issue
  as **keep / done / superseded / wontfix / needs-decision**. Cross-check against recent commits,
  closed issues, and the code before deciding — don't guess from the title.
- **Every closure cites evidence** (commit, PR, closed-issue #, or code path) in a one-line closing
  comment. Set the reason: `state_reason=completed` for shipped work, `not_planned` for superseded /
  won't-do (name the successor): `gh issue close N --reason "completed"|"not planned" -c "<evidence>"`
  (installed `gh` supports `--reason`; the old comment-then-PATCH workaround is no longer needed).
- **Epics:** when an epic's headline item ships, re-evaluate the umbrella for closure — don't leave
  parking issues open once their core item lands.
- **`needs-decision` is never auto-closed.** Surface the fork via `AskUserQuestion` and hold — this
  composes with "When to STOP and ask" below.

### When to STOP and ask (do not auto-ship)
- A migration is **destructive or non-additive** (DROP/rename/data rewrite) — needs an explicit go + a reverse plan.
- The change would alter **money/tax outputs** in a way that's a genuine product/judgement call, not a clear bug fix.
- A review finding is real but the **fix is ambiguous** or trades off behaviour the owner should choose.
- An **outward-facing action beyond deploy** (emailing users, public marketing/landing changes, anything touching the waitlist or third-party registrations).
- A **due-diligence gate fails** and you can't resolve it cleanly.

In those cases, surface the decision crisply (use AskUserQuestion for real forks) and hold. Otherwise: ship, then tell me what you did.

## Agent skills

### Issue tracker
GitHub issues via the `gh` CLI — the **Issue hygiene** section above stays authoritative for
backlog management. See `docs/agents/issue-tracker.md`.

### Triage labels
The canonical roles map onto this repo's existing taxonomy (`ready-for-human` →
`needs-decision`). See `docs/agents/triage-labels.md`.

### Domain docs
Single-context: `GLOSSARY.md` at root (lazily created; renamed from `CONTEXT.md` upstream) + ADRs flat as `docs/adr-NNNN-*.md`.
See `docs/agents/domain.md`.

## Memory

`memory/MEMORY.md` is curated cross-session memory. Read it at session start — it holds
gotchas and build facts learned the hard way. When you learn something durable (a command
quirk, a constraint that caused a mistake, a stated preference), append a one-line entry
tagged `[src: <session-id>]`. Bulk reorganisation happens only through `/dream`, which opens
a PR for human review — never merged by the agent that wrote it.
