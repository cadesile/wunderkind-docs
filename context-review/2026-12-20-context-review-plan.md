# `.context` full review — plan and the way forward

- **Date:** 2026-12-20
- **Repos covered:** `wunderkind-app` and `wunderkind-backend`, both on `master`
- **Asked for by:** Courtney. Keep the `.context` structure exactly as it is. Get the most out of it,
  especially with remote (cloud) agents: they should know the structure exists, what it is for, and
  that they must keep it up to date. Judge its long-term value.
- **Builds on:** the 2026-11-20 refresh in this folder (`context-refresh.md`,
  `context-refresh-report.md`, `BASELINE-2026-11-20.md`) and the 2026-12-19 staleness audit
  (summarised in section 1).
- **Status:** plan only. Nothing in either repo has been changed.

---

## 1. Where things stand (audit, 2026-12-19)

### 1.1 Freshness

| | App | Backend |
|---|---|---|
| Size of `.context/` (markdown) | 1,579,179 bytes | 776,195 bytes |
| `last-sync.md` commit | `068b2f0c` (2026-11-23) | `af87ee03` (2026-11-23) |
| Unreviewed non-merge commits since then | about 180 | about 105 |
| Last deliberate `.context` pass | 2026-11-25 (owner/game DB split) | 2026-11-28 to 12-01 (small route and migration notes) |
| December touches | 4 commits, a few lines each (`patterns.md`, `schema.md`, `design-system.md`) | none |
| Last `usage-savings-log.md` entry | 2026-11-10 | 2026-11-15 |

### 1.2 Gaps found against current code

**App**
- `07_synthesis/output/current-focus.md` still names the retired `new-game-save` branch and has
  budget device-testing as the top open item.
- `economy-reference.md` covers the balance waterfall and the Chairman reserve, but nothing after 23
  Nov: the club-value investor pricing with size premium, tournament round prizes, card packs, the
  FUND ceiling, club sale, owner dividends.
- `state.md` does not name 23 of the 78 stores (tournament cache, tournament card config, guide,
  feature tips, season investment, personal assistant, promises, rankings, update-required, and
  others).
- `navigation.md` is missing Staff Room and Coaching Board.
- Nothing at all on quick start, pack reveal, the Christmas theme, kit identity, NPC processing
  levels or the Rich List.
- `architecture-notes.md`, `structure.md`, `services.md`, `routes.md`, `migrations.md` and
  `git-activity.md` are stale by the same four weeks.

**Backend**
- `routes.md` is missing 14 of 41 API route groups: `/api/packs`, `/api/tournament-cards`, `/api/pa`,
  `/api/club/hub`, `/api/club/competitions`, `/api/club/matches`, `/api/club/h2h/{id}`,
  `/api/matches/{id}`, friendlies (3 groups), `/api/share-links`, `/api/rankings/summary` and
  `/api/club/friendlies/challenges`.
- `entities.md` is missing 8 of 63 entities: CountryPeoplePack, Currency, FeatureTip, GuideStep,
  IllicitActivity, InactiveAccountWarning, PaAdviceUsage, PersonalAssistant.
- `migrations.md` does not name about 200 migration files added since 23 Nov.
- `current-focus.md` is dated 23 Nov and opens with a long-settled scout question.
- `services.md`, `controllers.md` and `architecture-notes.md` are behind by the same amount.

**Still sound in both repos:** `shared/stack.md`, `01_overview` (environment, tribal knowledge,
deployment), `api-backwards-compatibility.md`, `push-notifications.md`, the design-system files and
the core of `simulation-rules.md`. These hold rules and reasoning that change slowly.

### 1.3 Why remote agents stopped using it

All work in this project since late November has been done by cloud threads. Each one starts from a
fresh clone. In that clone:

1. **The skill is invisible.** `icm-codebase-context` lives in `.agents/skills/`. Claude Code loads
   skills from `.claude/skills/`. The app already solves this for another skill with a symlink
   (`.claude/skills/refero-design -> ../../.agents/skills/refero-design`), but not for this one.
2. **The pointer file is missing.** `CLAUDE.md` is gitignored in both repos (`.gitignore`, inside the
   `icm-codebase-context` block). It exists only on Courtney's Mac. `.context/CONTEXT.md` itself says
   the binding rules are mirrored into `CLAUDE.md` "because it is the file auto-loaded into every
   agent's context". In the cloud, nothing is auto-loaded.
3. **Nothing points there from the project side.** Project memory (`MEMORY.md` and its topic files)
   is what every thread actually reads first, and it never mentions `.context`.
4. **The guard does not run.** `src/__tests__/db/contextDocSync.test.ts` (app) pins the structure,
   but neither repo runs tests in CI (app workflows are EAS build/update only; backend workflows are
   deploy only), so drift is never flagged.
5. **The guard is also nearly full.** App total is 1,579,179 bytes against a `totalBytesCap` of
   1,583,911 (4.7 KB of room), and `patterns.md` is 203,213 bytes against a `singleFileBytesCap` of
   204,051 (838 bytes of room). A thread that adds a real section will fail the guard as soon as it
   runs.

Net effect: project memory took over the job `.context` was built for. Memory is good at decisions,
rulings and status. It is poor at "how the code works", so threads re-derive that from source each
time.

---

## 2. What stays the same

- The seven stages, their names, and the `CONTEXT.md` / `output/` split in each.
- `shared/` and its four (app) or five (backend) files, with `last-sync.md` as the one staleness
  record.
- The vendored skill under `.agents/skills/icm-codebase-context/`, untouched.
- The writing rules in `.context/CONTEXT.md` (edit in place, no dated corrections, moving is not
  re-verifying).
- History keeps going to `context-archive/` in this repo.

Every step below is wiring, content refresh or habit. None of it adds, removes or renames a stage or
file inside `.context/`.

---

## 3. The plan

### Phase 1 — Make every remote agent see it (small, do first)

| # | Step | Repo | Notes |
|---|---|---|---|
| 1.1 | Symlink `.claude/skills/icm-codebase-context -> ../../.agents/skills/icm-codebase-context` | app, backend | Same pattern as `refero-design`. The skill's description then shows in every session's skill list. |
| 1.2 | Commit a short `CLAUDE.md` at the repo root | app, backend | Needs the `CLAUDE.md` line removed from `.gitignore`. Contents: what `.context/` is and why (one paragraph), the stage index pointer, the staleness check command, the "update the stage you touched before you finish" rule, and the binding-rule mirror the app test already expects. Keep it under about 3 KB. |
| 1.3 | Add a `SessionStart` hook in `.claude/settings.json` that prints the staleness count | app, backend | Runs `git log <last-sync sha>..HEAD --oneline -- . ':!.context' ':!.agents' \| wc -l` and prints one line, for example "`.context` last reviewed at 068b2f0c, 180 commits since". Read-only, never blocks. |
| 1.4 | Add a project memory note `context-docs` and a pointer in `MEMORY.md` | project memory | Says: before code work, read `.context/CONTEXT.md` in the repo; after changing behaviour, update the matching stage; memory holds decisions, `.context` holds how the code works. |
| 1.5 | Add the same rule to the daily review prompt | `sentry-review/daily-review-prompt.md` | Fix threads it spawns then inherit it. |

**Decision needed:** 1.2 changes `.gitignore`. A committed `CLAUDE.md` is shared by every clone,
including your Mac. If you prefer your local one to stay private, the alternative is `AGENTS.md`
(also ignored today) or putting the same text only in the hook output from 1.3.

### Phase 2 — Bring the content back to current (one pass per repo)

Follow the skill's own process, stage by stage, with the checkpoints it defines. Verify every fact
against current `master` (the 2026-11-20 rule: never copy a figure from a report, including this
one).

Order, highest value first:

1. **`07_synthesis`**: `current-focus.md` (rewrite as an index of what is open now, pointing at
   project memory topics rather than restating them), `economy-reference.md` (add everything from
   1.2), `simulation-rules.md` (tournaments, cards, processing levels, club-only mode, staff
   retirement, coach assignment), `architecture-notes.md`.
2. **`03_data`**: app `schema.md`, `state.md` (the 23 missing stores), `migrations.md`; backend
   `entities.md` (8 missing), `migrations.md`, `schema.md`.
3. **`04_interfaces`**: backend `routes.md` (14 groups), `controllers.md`, `services.md`; app
   `routes.md` (the API calls the app makes), `services.md`.
4. **`05_ui`**: `navigation.md` (Staff Room, Coaching Board, hub tabs, quick start), `patterns.md`
   (pack reveal, PA overlays, Christmas theme gating), `design-system.md` (check against
   `theme.ts`).
5. **`02_architecture`**, **`06_documentation`**, **`01_overview`**: check, and touch only what
   changed.
6. Close the pass: move `last-sync.md` to the reviewed commit, rotate old passes into
   `context-archive/`, update `token-savings.md`.

**Footprint:** the app guard has no room. Phase 2 must make room before it adds, using the 2026-11-20
method (move long history to `context-archive/`, cut duplicated narrative). The caps only go down.
`patterns.md` and `services.md` are the obvious places to trim.

**Size of the job:** roughly one long thread per repo, app first. Each stage ends at its checkpoint,
so you can stop between stages.

### Phase 3 — Keep it current (the habit)

| Rule | How it is enforced |
|---|---|
| A thread that changes schema, routes, stores, economy or simulation behaviour updates the matching stage in the same PR | `CLAUDE.md` rule (1.2) + memory note (1.4) + PR template checklist line "`.context` updated or not needed" |
| `last-sync.md` moves forward at each release to master | Added to the release steps already used for dev→master merges |
| The app guard runs | Add a small GitHub Actions job that runs only `contextDocSync.test.ts` on PRs touching `.context/` or `src/` (cheap, no EAS). Backend gets a matching lightweight check (sha resolves, sizes within caps). |
| A thread that used `.context` instead of re-reading source logs it | Already in the skill (`usage-savings-log.md`); the `CLAUDE.md` text reminds them. This is also the main input to Phase 4. |
| Monthly drift check | A scheduled task on the 1st of each month: count commits since `last-sync`, list stages whose sources changed, post a short report. Read-only. |

### Phase 4 — Judge the long-term value (after about four weeks)

`.context` costs real effort to keep current. Its value has to be measured, not assumed. After
Phases 1 to 3 have run for about four weeks, look at:

| Signal | Where it comes from | Good sign | Bad sign |
|---|---|---|---|
| Use | `usage-savings-log.md` entries from cloud threads | Several entries a week | Nearly none, even with the wiring |
| Drift | commits since `last-sync` at each monthly check | Under about 30 | Climbing back towards 100+ |
| Accuracy | spot-check 10 claims per repo against code | 9+ correct | Under 7 |
| Upkeep cost | share of PRs that carry a `.context` edit, and their size | Small, routine edits | Large catch-up passes |
| Mistakes avoided | threads that cite a `.context` rule that stopped a wrong change (as with the 2026-11-10 NPC churn fix) | Any | None |

**Likely outcome, stated now so it can be checked later:** the stages that hold rules and reasoning
the code cannot explain (`01_overview` tribal knowledge, `07_synthesis` economy and simulation
references, `05_ui` design system, backend API backwards compatibility) are where the value is.
Before go-live they saved 70k to 170k tokens per task and caught real defects. The inventories
(routes, services, entities, stores, migrations) are cheap to re-derive with search and drift
fastest. If Phase 4 shows the inventories are rarely read but often stale, the structure can stay as
it is while those files are kept short (a list of where to look, not a full catalogue), so upkeep
goes where the value is.

---

## 4. Decisions for Courtney

1. **Commit `CLAUDE.md`?** Recommended yes (Phase 1.2). The alternative is hook output only.
2. **Order:** Phase 1 first in both repos, then the Phase 2 refresh, app first. Recommended.
3. **CI guard:** add the small `contextDocSync` job to the app (and a lightweight backend check)?
   Recommended yes; it costs seconds per PR.
4. **Monthly drift task:** set up a scheduled check on the 1st? Recommended yes.

Each phase lands through the usual flow: feature branch off `master`, merge into `development`, and
ask before anything goes to `dev` or `master`.
