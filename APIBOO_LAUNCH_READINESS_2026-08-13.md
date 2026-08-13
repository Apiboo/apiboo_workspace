# Apiboo — Consolidated Launch Readiness Review

**Date:** 13.08.2026
**Scope:** every `.md` file across `apiboo_backend_phoenix`, `apiboo_client`, `apiboo_admin`, `apiboo_idp`, `suite-landingpage` (~230 files), read against the actual code on `pre_development`.
**Question asked:** are we production-ready for a Product Hunt launch?

---

## 0. The verdict

**No — not yet. But the gap is small and mostly operational, not architectural.**

Five things stand between you and a launch you would not regret. Four are less than a day's work each.

| # | Blocker | Why it blocks a *launch* specifically | Effort |
|---|---|---|---|
| 1 | **Nothing is deployed** | The running release was built 12.08 07:58 UTC, before every fix merged since. Production is running code that still contains the inverted key-rotation gate and the backup-panel crashers. | hours |
| 2 | **No error monitoring anywhere** | Verified: no Sentry/AppSignal/Honeybadger in `mix.exs`, `mix.lock` (0 hits) or the client. A Product Hunt spike is precisely when you need to see errors, and you would be blind. | ~2h |
| 3 | **Stale pricing in the live UI** | `SettingsModal.js` renders **$9/seat Pro** and **$15/seat Team** with team bullets Free/Pro cannot use. Real prices are **€10/licence** and **€20/seat**. See §4. | ~1h |
| 4 | **Recovery bundle never run** | Off-box backups are done and verified. The `age` passphrase escrow is not. Today the backups exist but you cannot prove you can decrypt them from a cold start. | owner, ~15min |
| 5 | **Load ceiling unknown** | Measured floor is ~2–3k concurrent WS per region with the server idle. The 80–120k figures in the docs are arithmetic, never measured. A PH front page can exceed a floor you have not tested past. | ~half day |

Everything else — topology, replication, backups, encryption, key rotation, organisations — is in genuinely good shape and better documented than most funded startups.

---

## 1. Launch readiness scorecard

### Infrastructure

| Item | Status | Evidence |
|---|:--:|---|
| ws-de1 (Germany) serving + co-located Postgres 18.4 | ✅ | REST 200, WS 101 |
| ws-us1 (Manassas) serving `ws-us1.apiboo.com` | ✅ | valid cert, live since 13.08 |
| Streaming replication DE → US, slot `ws_us1_slot` | ✅ | `state=streaming`, 0 bytes lag |
| Cross-region PubSub | ✅ | Fixed 13.08 — WireGuard mesh completed |
| WireGuard full mesh (every BEAM reaches every BEAM) | ✅ | verified all 4 nodes |
| Nightly encrypted backups | ✅ | `age`, restore-verified every run |
| Off-box backup copy (DigitalOcean Spaces) | ✅ | pulled, decrypted, 628 entries verified |
| **Recovery bundle / passphrase escrow** | ❌ | never run — §0 blocker 4 |
| Cloak key rotation performed end-to-end | ✅ | 13.08, both nodes 2 ciphers V2+V1 |
| Legal pages (Impressum, Privacy, Terms) | ✅ | `suite-landingpage/src/pages/` |
| **Error monitoring / alerting** | ❌ | none — §0 blocker 2 |
| Decommission old boxes (Dallas, old DB, CX43) | ⏳ | ready, owner billing action |

### Code and release

| Item | Status | Evidence |
|---|:--:|---|
| Backend suite green | ✅ | 1218 tests, 0 failures |
| Admin suite green | ✅ | 156 tests, vacuous tests replaced |
| Backup panel crashers (B2/B3/B4) fixed | ✅ | merged in #56 |
| Key-rotation drop gate un-inverted (B1) | ✅ | merged in #56 |
| Admin frontend criticals | ✅ | merged in apiboo_admin#5 |
| **Deployed to production** | ❌ | §0 blocker 1 |
| `pre_development` → `development` → `main` promoted | ❌ | both behind |
| Desktop builds: Win / macOS ×2 / Linux | ✅ | all four active on self-hosted runners |
| **Re-encryption migrator** | ❌ | rotation can start but not complete |
| ETS cache layer | ❌ | none — every read hits Postgres |

### Product / commercial

| Item | Status | Evidence |
|---|:--:|---|
| Plans seeded by migration (free/pro/team/enterprise) | ✅ | not by `seeds.exs` |
| Plan limits enforced server-side | ✅ | 6 checks in `plans.ex` |
| `/api/plans` returns DB-derived copy | ✅ | `encode_public_plan/1` |
| **Plan cards consistent across the app** | ❌ | §4 — two fallbacks disagree |
| Personal Stripe billing | ✅ | live path |
| **Organisation billing against real Stripe** | ❌ | 0 orgs hold a `stripe_customer_id` |
| Organisations: entity, teams, profile, domains | ✅ | Phases 1–7 shipped |
| SSO / SCIM | ❌ | deliberately not built — but **advertised on the Enterprise card** (§4.4) |
| Self-hosted / Docker offering | ❌ | documented at length, not built |

### Scale

| Item | Status | Evidence |
|---|:--:|---|
| 2,000 concurrent WS per region | ✅ | zero failures, load 0.91 |
| 100k encrypted rows / 500 MB DB | ✅ | backup 49s, restore-verify 12s |
| Replication survives full re-encryption | ✅ | peak lag 627 kB |
| **Real concurrency ceiling** | ❌ | untested — client-bound at 6k, not server-bound |

---

## 2. Stale markdown files

Dates below are **real** last-commit dates (I un-shallowed the clones — a `--depth 1` clone reports today's date for every file, which is why this needed doing properly).

### 2.1 Delete — safe to remove now

Twelve of these are from **2025** and predate the entire current architecture.

| File | Last touched | Why stale |
|---|---|---|
| `apiboo_client/IMPLEMENTATION_COMPLETE.md` | 2025-06-23 | "complete" marker, 14 months old |
| `apiboo_client/WORKSPACE_FEATURES_COMPLETE.md` | 2025-06-23 | same |
| `apiboo_client/VARIABLE_TOOLTIPS_READY.md` | 2025-06-23 | same |
| `apiboo_client/TEST_INSTRUCTIONS.md` | 2025-06-23 | superseded by the suites in `outstanding/README.md` |
| `apiboo_client/TAURI_SETUP.md` | 2025-06-23 | superseded |
| `apiboo_client/TAURI_HTTP_INTEGRATION.md` | 2025-06-26 | superseded |
| `apiboo_client/CORS_SOLUTION.md` | 2025-06-26 | one-off fix note |
| `apiboo_client/BACKEND_PERSISTENCE_TEST.md` | 2025-06-28 | one-off |
| `apiboo_client/LOGIN_ERROR_FIX.md` | 2025-06-28 | one-off |
| `apiboo_client/NOTIFICATION_TEST.md` | 2025-06-28 | one-off |
| **`apiboo_client/REMOTE_SERVER_CONFIGURATION.md`** | 2025-07-07 | ⚠️ **actively dangerous** — documents server config from before the Netcup migration. Anyone following it configures the wrong boxes. |
| `apiboo_client/fable_fixes.md` | 2026-07-03 | one-off agent fix log |
| `apiboo_client/src-tauri/fable_fixes.md` | 2026-07-03 | duplicate of the above |
| `apiboo_client/summary_27_06_2026.md` | 2026-06-27 | point-in-time summary, superseded |
| `apiboo_client/plans/11_07_2026/drag-fix-status.md` | 2026-07-12 | 17 lines, status of a shipped fix |

### 2.2 Archive — move to `docs/archive/`, don't delete

Historical value, but no longer describes the system. The Laravel→Phoenix migration is **done**; these describe the journey.

| Group | Files | Last touched |
|---|---|---|
| `documentation/phoenix/*` | 8 files | 2026-05-25 → 06-16 |
| `documentation/02-capacity-phoenix-vs-laravel.md`, `11-laravel-phoenix-parity.md` | 2 | 2026-06-16 |
| `documentation/agents/*` | 8 one-shot agent briefs | 2026-05-25 → 06-16 |
| `agent-refactor-phases/*` | 10 | 2026-06-26 |
| `agent/optimization-phases/*` | 8 | 2026-06-27 |
| `plans/2026-06-07`, `2026-06-08`, `15_06_2026`, `22_06_2026` | 6 | Jun 2026 |
| `plans/06_07_2026/*` | 12 (SQLite foundation, shipped) | 2026-07-06 |
| `plans/11_07_2026`, `12_07_2026`, `16_07_2026`, `19_07_2026` | ~18 | Jul 2026 |
| `documents/2026-07-14_*` | 8 | 2026-07-14 |
| `plans/25_07_2026/passkeys/*` | **28 files**, incl. 8 superseded `rev2-*` options and 4 competing proposals | 2026-07-25 |
| `problems.md`, `to-do-tests.md`, `mac_passs_integration.md` | 3 | Jun–Jul 2026 |

The passkeys folder is the single biggest cleanup win: 28 files, ~20k lines, of which the four `proposal-*` and eight `rev2-option-*` files are **rejected alternatives**. Keep `DESIGN.md`, `CONTRACTS.md` and the three `W2345-SPEC-*`; archive the rest.

### 2.3 Do NOT delete — fix, they contradict the code

These are live documents that are wrong. Deleting loses information; correcting is the job.

| File | Problem |
|---|---|
| **`apiboo_client/documentation/07-pricing-plans.md`** | Contradicts the database on **every single number** — see §4.1 |
| `apiboo_client/documentation/03-hosting-comparison.md` | Costs everything on Hetzner; you are on Netcup RS2000 |
| `apiboo_client/documentation/06-deployment-checklist.md` | 2026-05-25, predates the two-node topology entirely |
| `apiboo_client/documentation/09-revenue-and-costs-forecast.md` | Built on the stale prices and Hetzner costs |
| `backend/plans/12_08_2026_known_problems.md` **#13** | Says macOS/Linux builds are disabled. **False** — all four platforms are active on self-hosted runners (restored 12.08) |
| `backend/plans/11_08_2026/organisations/PLAN.md` **§13** | Says the logo/banner drop zone "is still missing: the service methods exist and nothing calls them". **False** — `OrganizationImages.js:22,28` calls both, with a test asserting it |
| `backend/plans/11_08_2026/organisations/PLAN.md` **§13** | Says auto-join-from-signup is "a product decision". **It was decided** 12.08 (offered, not silent) and implemented via `GET /organizations/joinable` + `join_by_domain` |
| **`backend/plans/13_08_2026_state_of_play.md`** ADDENDUM B1–B8 | All eight marked as open blockers; **all eight are fixed and merged**. `13_08_2026_road_to_production.md` is the current one — state_of_play should point at it and stop listing blockers |

**Rule worth adopting:** one file is the live to-do (`road_to_production.md`), everything else is history and says so in its first line. You already do this well — `road_to_production.md` opens with "This is the one to work from." The problem is that `state_of_play.md`, written the same day, still reads as current.

### 2.4 Summary count

| Category | Files |
|---|---:|
| Delete | ~15 |
| Archive | ~105 |
| Fix (contradict code) | 8 |
| Keep as-is (current) | ~100 |

---

## 3. Partial code review

I reviewed the code I touched while verifying doc claims. Not a full audit.

### 3.1 `lib/backend_pheonix/plans.ex` — good, one dead clause

The module is well built: limits resolve DB-first with a hardcoded fallback, `-1` means infinity consistently, and `encode_public_plan/1` derives **all** display copy — price label, sub-label, description, feature bullets — from the database. That is the right design and it is why the client's hardcoded fallbacks are the only thing that can drift.

**Finding (minor, dead code):** `teams_feature_label/1` at line 567 —

```elixir
defp teams_feature_label(%{teams_limit: 0}), do: nil                       # line 564
...
defp teams_feature_label(%{name: "free", teams_limit: teams, team_members_limit: members})
     when is_integer(members) and members > 0 do                            # line 567 — unreachable
```

Free has `teams_limit = 0` since migration `20260720000003`, so line 564 always matches first and the free-specific clause can never run. Harmless, but it is the kind of clause someone later "fixes" a bug in without noticing it never executes. Either delete it or add a comment saying it is retained for a possible free-team trial.

### 3.2 `Plans.limits_for/1` fallback drift

The hardcoded `@fallback_plans` map still has `"free" => %{team_members: 3}` while the DB path reads `team_members_limit`. If the `plan_configs` row is ever missing, Free silently gets a 3-member team allowance it cannot use (`teams: 0`). Inconsistent rather than broken — worth aligning.

### 3.3 Landing page has no pricing section

`suite-landingpage` contains **no pricing page at all** — no per-seat copy, no plan cards. For a Product Hunt launch this is a genuine gap: PH visitors overwhelmingly want to see price before downloading. The plan copy in §4.5 is written to drop straight in.

### 3.4 Positive findings worth recording

- `Organizations.join_by_domain/2` carries an excellent comment documenting a real bug that was caught and fixed: the first version joined you to whichever org matched your domain, then returned `{:error, :no_match}` — "membership of a company nobody asked for, delivered as an error". The resolve-first-join-second rewrite is correct.
- `seats_for_org/1` de-duplicates users across teams. The reasoning in the docstring — that summing per team "would bill a company more for organising itself into smaller teams" — is the right call and rare to see stated.
- `Plans.check_ai_token_quota/1` does a pre-flight read *and* an authoritative post-increment check to catch races. Correct.
- The backup verifier restores into a scratch database and asserts table counts every night, and was adversarially tested (corrupted ciphertext, valid-`age`-wrapping-garbage). That is a real backup, not a `pg_dump` in cron.

---

## 4. Subscription plans — the stale cards, and new copy

### 4.1 What is actually true (database = source of truth)

From the migrations, after all updates:

| Plan | Price | Teams | Workspaces | Collections/ws | Requests/coll | Members/team | AI tokens | Channels |
|---|---|---|---|---|---|---|---|---|
| **free** | €0 | **0** | 3 | 5 | 50 | 3 | 10K one-time | 1 |
| **pro** | **€10** / licence / mo | **0** | 20 | ∞ | ∞ | 10 | 500K/mo | 5 |
| **team** | **€20** / seat / mo | ∞ | ∞ | ∞ | ∞ | ∞ | 1M/mo | ∞ |
| **enterprise** | Custom | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ | ∞ |

### 4.2 The bug — two plan-card fallbacks that disagree

There are **two** hardcoded plan tables in the client:

| Location | Free | Pro | Team |
|---|---|---|---|
| `PlanUpgradeModal.js:28` `DEFAULT_PLANS` | €0 | **€10** / licence / mo | **€20** / seat / mo | ✅ correct |
| `SettingsModal.js:140` `BILLING_DEFAULT_PLANS` | $0, *"1 team (3 members max)"* | **$9 / seat / mo**, *"5 teams (10 members / team)"* | **$15 / seat / mo** | ❌ stale |

`SettingsModal.js` is wrong four ways at once: wrong currency (`$` vs `€`), wrong amounts ($9/$15 vs €10/€20), wrong billing model (Pro shown as *per seat*; it is a *per licence* solo plan), and **wrong entitlements** — it advertises teams on Free and Pro, which both have `teams_limit = 0` and will be refused by `check_team_limit/1`.

**Why it reaches users** (`SettingsModal.js:1293` and `:1352`):

```js
const [plans, setPlans] = useState(BILLING_DEFAULT_PLANS);   // initial render
...
  .catch(() => setPlans(BILLING_DEFAULT_PLANS));             // and on fetch failure
```

So the stale prices are shown **on every first paint of the Billing tab** before `/api/plans` resolves, and **permanently** if that call fails. A user seeing "$9 per seat" and being charged €10 per licence is a billing-expectation mismatch on day one of a launch.

**Fix:** delete `BILLING_DEFAULT_PLANS` and import `DEFAULT_PLANS` from `PlanUpgradeModal.js` — one fallback, one place to drift. Better still, render a skeleton until `/api/plans` resolves and drop the hardcoded copy entirely; the API already returns everything needed.

### 4.3 `documentation/07-pricing-plans.md` is stale in full

| Doc says | Code says |
|---|---|
| Pro €8/seat | €10/licence |
| Team €14/seat (min 3 seats) | €20/seat, no minimum |
| Business €22/seat (min 10) | no such plan — it is `enterprise`, Custom |
| Free: 1 team, 3 members | Free: **0 teams** |
| Hosted on Hetzner DE/FI | Netcup RS2000 DE + US |
| Self-hosted tiers €49–€399/mo | not built |

It also still describes a whole self-hosted Docker business that does not exist. Keep it as a *strategy* doc if you like the direction, but it must stop reading as a description of the product.

### 4.4 The packaging problems worth fixing before launch

**a) The Enterprise card advertises things that do not exist.** `public_features(%{name: "enterprise"})` returns `["SSO / SAML", "Audit logs", ..., "Self-hosted deployment", ...]`. SSO and SCIM are deliberately not built (PLAN.md §9, §10, §12b) and self-hosting is not built at all. On a "Custom / talk to us" tier this is arguably a roadmap conversation — but it is on a public pricing card, and a security-conscious buyer who asks for SSO on the strength of it will find nothing there. Either mark them "on request" or remove them until a customer triggers the build.

**b) There is no self-serve organisation tier.** Organisations are fully built — entity, teams, org-level billing, verified domains, public profiles — and the switcher is gated to *enterprise*, which is priced "Custom". So a 25-person company arriving from Product Hunt cannot buy organisation features; they have to email you. That is exactly backwards for a self-serve launch. **This is the single biggest revenue gap.**

**c) Nobody can experience collaboration before paying €20/seat.** Free has `teams_limit = 0`, Pro has `teams_limit = 0`. The jump from solo to team is a cold €20/seat decision with no trial. The old pricing doc's "1 free team, 3 members" hook was removed by migration `20260720000003` — deliberately, to stop giving away sync infrastructure, which is a fair concern. But the conversion cost is real.

**Recommended middle path:** keep `teams_limit = 0` permanently, and add a **14-day Team trial** on signup. You get the collaboration hook without a permanent free-team liability, and trials expire on their own — no ongoing infra giveaway.

**d) 10K one-time AI tokens is too small to convert.** That is roughly one or two conversations. A user who tries the AI at launch and hits the wall immediately learns "the AI doesn't work" rather than "the AI is good, I want more". The down-migration value in `20260610000003` was 50K. Recommend **50K one-time**, or 25K/month recurring.

### 4.5 New plan copy — ready to use

Written against **what actually exists**. No SSO, no SCIM, no self-hosting promised anywhere.

---

#### FREE — €0, forever

*Everything you need to build and test APIs on your own machine.*

- 3 workspaces, 5 collections each, 50 requests per collection
- Unlimited local sending — your requests never touch our servers
- Encrypted cloud sync across your devices
- Vault for secrets, passwords and keys
- 50K AI tokens to try the assistant *(recommend raising from 10K)*
- 1 chat channel
- Community support

> **Positioning line:** *Free is not a trial. Sending requests is free forever, because your traffic never reaches us in the first place.*

---

#### PRO — €10 / month, per licence

*For the developer who lives in the tool all day.*

**Everything in Free, plus:**

- **20 workspaces** — one per client, project or environment
- **Unlimited collections and requests** — no counting, ever
- **500K AI tokens every month** — generate tests, explain responses, debug failures
- **5 chat channels**
- Full request history and response diffing
- Email support, 48h

> **Why per licence, not per seat:** Pro is a personal tool. You pay once for yourself, not per person — because there is nobody else on it. The moment you need a second person, Team is the honest answer.

> **The upgrade trigger to write on the card:** *"Hit 3 workspaces? That's the wall Pro removes."*

---

#### TEAM — €20 / seat / month

*For a team that needs one shared source of truth.*

**Everything in Pro, plus:**

- **Unlimited teams, workspaces, collections and requests**
- **Shared team vault** — credentials and keys, encrypted, with per-folder grants
- **Shared boards and documents** with real-time collaboration
- **Unlimited chat channels** for your team
- **1M AI tokens / month**
- Roles: owner, admin, member
- Priority email support, 24h

> **The honest seat definition:** a seat is a person in one of your teams. Someone in three of your teams is **one seat**, not three — we do not charge you for organising yourself well.

> **Upgrade trigger:** *"You cannot create a team on Free or Pro. Team is where collaboration starts."*

---

#### ORGANISATION — €35 / seat / month *(new tier — recommended)*

*For a company running several teams that should be billed and administered as one.*

**Everything in Team, plus:**

- **One organisation over many teams** — attach existing teams, nothing moves or breaks
- **One invoice for the whole company** — billing moves from individual owners to the organisation
- **Distinct-seat billing across the organisation** — a person in four teams is billed once
- **Verified email domains** — everyone at `@yourcompany.com` is offered membership automatically
- **Organisation admins** who can administer every team from one place
- **Public organisation profile** at `apiboo.com/orgs/your-company` — logo, banner, links
- Organisation-wide member directory and invitations
- Priority support

> **Why this tier should exist:** all of this is already built and shipped (Phases 1–7). Today it is reachable only through a "Custom" Enterprise plan that requires emailing you. Every self-serve company between 10 and 100 people is currently a lost sale.

> **On the €35 price:** it is 1.75× Team. Organisation buyers are buying *administration and consolidated billing*, which is a finance-department want, not a developer want — and finance budgets are less price-sensitive than individual developers. If you would rather validate first, launch at €30 and raise it.

---

#### ENTERPRISE — Custom

*For procurement, security review and contractual commitments.*

- Everything in Organisation
- Custom AI token quotas
- Custom contracts, invoicing and payment terms
- Named support contact
- **On request:** SSO (SAML/OIDC), SCIM provisioning, self-hosted deployment

> **Say "on request" and mean it.** SSO and SCIM are deliberately unbuilt until a named customer needs them — that is a defensible engineering decision (a speculative SSO implementation is a speculative way into every customer's data). But the card must not imply they ship today.

---

### 4.6 What to limit, and why

| Limit | Free | Pro | Team | Organisation | Reasoning |
|---|---|---|---|---|---|
| Workspaces | 3 | 20 | ∞ | ∞ | The clearest, most-hit upgrade trigger |
| Collections / workspace | 5 | ∞ | ∞ | ∞ | Removing this entirely at Pro is the "no more counting" moment |
| Requests / collection | 50 | ∞ | ∞ | ∞ | as above |
| Teams | **0** | **0** | ∞ | ∞ | The single paywall that defines Team |
| Members / team | — | — | ∞ | ∞ | Priced by seat; a second cap would double-charge |
| AI tokens | 50K once | 500K/mo | 1M/mo | 2M/mo | Real marginal cost — meter it honestly |
| Chat channels | 1 | 5 | ∞ | ∞ | Cheap, low-signal; do not over-restrict |
| Organisations | — | — | — | ✓ | The Organisation paywall |
| Vault records | ∞ | ∞ | ∞ | ∞ | **Never cap the vault.** Losing access to a password because of a plan limit is unforgivable, and the trust cost far exceeds any revenue |

**Two things never to paywall:** sending HTTP requests, and reading your own vault. Both are the product's trust promise.

---

## 5. Consolidated "not done" list

Everything the documents say is outstanding, deduplicated, with the doc claims I verified marked.

### Launch-blocking

1. **Deploy both nodes** — promote `pre_development` → `development` → `main`, check out the production branch first (`deploy.sh` tar-syncs the source tree, not git)
2. **Error monitoring** — *verified absent*
3. **Fix `SettingsModal.js` pricing fallback** — *verified*
4. **Run and verify the recovery bundle**, confirm the passphrase is escrowed
5. **Fix the Enterprise card's unbuilt-feature bullets** — *verified*

### Should do before a traffic spike

6. **Real load test** with a distributed generator (k6/artillery) — current numbers are a floor, not a ceiling
7. **ETS cache + PubSub invalidation** — no cache layer exists; every read hits Postgres
8. **Add a self-serve Organisation tier** (§4.4b)
9. **Landing-page pricing section** — *verified absent*
10. Notification prune runs a `DELETE` on every insert — move to a periodic Oban job

### Known gaps, not blocking

11. Re-encryption migrator — rotation can start but cannot complete
12. Organisation billing never exercised against real Stripe (0 orgs with a customer id)
13. Phase 4c `BillingTab` payer split
14. Organisation invitations cannot be resent, only revoked
15. No preview of the public organisation profile from inside the app
16. Recovery-bundle button needs a recipient-based redesign (`age -p` needs a terminal)
17. Ambiguous Stripe customer silently drops the webhook (latent — 0 occurrences in prod)
18. Boards: no assignee field — blocks real team use of Boards
19. Uncommitted security dependency pins on `29_07_2026_ai_terminal_tools`
20. Stale wasm sidecar — 3 permanently-red tests

### Deliberately not built

21. Enterprise SSO (Phase 8, ~8–10d) — on customer demand
22. SCIM (Phase 9, ~5d) — only after SSO
23. Self-hosted / Docker offering — documented, never built
24. ReadRepo scaffolding — US reads intentionally stay on the DE primary

---

## 6. Recommended order

**Before launch (1–2 days):**

1. Deploy both nodes and verify `Node.list()` symmetric + cross-node PubSub
2. Add Sentry to backend and client
3. Fix `SettingsModal.js`; delete the duplicate fallback
4. Run the recovery bundle; escrow the passphrase
5. Correct the Enterprise card

**Launch week:**

6. Distributed load test to find the real ceiling
7. Add the Organisation tier and a landing-page pricing section
8. Cancel Dallas, the old DB box, and the CX43

**After:**

9. ETS cache, re-encryption migrator, org billing against test-mode Stripe
10. Documentation cleanup per §2

---

## 7. A note on the documentation itself

Having read all ~230 files: the quality is unusually high. Documents record what was *verified* versus *assumed*, corrections are made in place rather than hidden ("#2's severity was **wrong when first written**"), and rejected alternatives are kept with their reasoning. The `road_to_production.md` / `state_of_play.md` split — one live list, one history — is the right pattern.

The one weakness is **volume**: 230 files where perhaps 100 are current, and no convention marking which is which. The 15 deletions and ~105 archivals in §2 would fix it in an afternoon, and the rule to adopt is simply that every historical document says so in its first line.

---

*Prepared 13.08.2026 against `pre_development` — backend `27cb6ef`, client `daca6a7`, admin `63100d0`.*
