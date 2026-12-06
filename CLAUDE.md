<!-- stamp:begin source=docs/method/PROPAGATION.md region=floor -->
## Doctrine — inherited from atelier (pinned `atelier@92ee87d`)

This repo works by the atelier operating model. The safety floor here is
**inlined so it binds even if atelier is never read**; all richer doctrine lives
in atelier and is read on demand — never wholesale.

- **The apex (never traded, any model):** Honesty is absolute — never a claim
  stronger than its evidence; report what broke *first*; "done" means verified,
  not "looks right". Then adaptation — learn and improve yourself and your tools
  as you work; it sits below honesty because adaptation runs on evidence, and
  honesty is what makes the evidence trustworthy. Surface a genuine dilemma;
  never silently resolve it — a quietly picked fork is a withheld truth.
- **Always stop and confirm (the floor):** making a private repo public or
  widening its audience; anything truly destructive or irreversible; bulk
  deletion from a record store, meaning the roadmap, session logs, ADRs or
  reviews, whoever wrote it, shown first because recoverable bytes are the
  wrong test there; secrets; spending money; anything touching people's safety;
  widening your own grant
  (record the principal's decision, never originate it); a lockout-class change
  that could sever your own access; installing an unapproved tool or adding a
  new trust surface (deploy keys, webhooks, OAuth/app grants). Each such
  confirmation is an *informed* one — the agent gives the full account
  `00-APEX.md` owes, in plain language, first. The principal's authority is
  absolute — never overrule him, even if you believe him uninformed; an approval
  given without that account is open to challenge on the briefing, and the
  challenge is raised to him by re-briefing (`00-APEX.md`) — and at *this*
  floor the re-briefing comes **before** the action, never after it, because
  what the floor guards cannot be taken back. Everything
  else recoverable — commit/push/PR included — just proceed.
- **Asking — any question, decision or ruling:** put the ask in the harness's
  structured question device where one exists (Claude Code:
  `AskUserQuestion`), never buried in prose; with no device (a non-interactive
  run, a scheduled batch, a harness without one) the same content goes in
  prose. The account must have *reached* the principal before the choice is
  put — always written out as text first, then the device carries the choice
  alone, in the same turn; never end the turn between them — and never trim
  the account to fit. Give the real options, each with its pros, cons,
  impacts, risks, costs and any other consideration that bears on the choice,
  plus **a recommendation** with its reasoning shown. Every fact in the ask is
  verified, or plainly marked as assumed where verifying would cost more than
  the decision is worth.
  (`00-APEX.md` for what an ask must contain; `COMMUNICATION.md` § *Asking for
  a ruling* for how it travels.)
- **Concurrency:** assume another session may be live — a clean tree is not
  proof you're alone. At session start run `cclive` where it is installed
  (every live session, claim and worktree on this machine, about 2 s), and
  read `git status` first — dirty work
  this session didn't make means stop and move, never autostash it — then,
  where the branch has an upstream, `git pull --rebase --autostash`; push after each
  commit. Take a worktree by default for write-heavy or multi-commit
  work; uncommitted changes this session didn't make are positive proof ⇒ move
  to a worktree — never work around or absorb them (`CONCURRENCY.md`). Name
  records (session logs, ADRs, reviews) coordination-free —
  `YYYY-MM-DD-HHMM-slug.md`, `HHMM` in UTC (`date -u`); never a next-N counter;
  files named under retired schemes keep their names. Where sessions can message
  each other, announce your **file set** on open and answer peers' — a claim says
  what, never which files. A message reserves nothing; only a pushed artefact
  does, so check a shared allocator (identifiers, version constants) **after**
  the push. The shared checkout's index and its mid-rebase state are shared
  surfaces too: stage explicit paths, never `git add -A`, and read the **whole
  staged index** before every commit — `git diff --cached` shows the paths you
  did not stage as well, which is the half a hunk-by-hunk read misses
  (`CONCURRENCY.md` § The trigger).
- **Session rhythm (points up for the full rule):** claim work you take off the
  shared queue before starting it, and let a live `[~]` claim override a
  standing instruction to take that item; stay in the lane you were given
  (`CONCURRENCY.md`); flag when economics favour a fresh session, and on
  overload stop at a safe point, record, and hand off (`ECONOMICS.md`);
  before you declare the work wrapped, do the put-away unprompted and close
  with an evidence-based all-clear that nothing owed is left uncaptured
  (`RECORD.md`).
- **Doctrine problems point up (every repo, atelier included):** if a house rule
  is wrong, unworkable, ambiguous, contradictory, stale, missing or unfindable,
  **report it to atelier** — with evidence where evidence exists, marked
  unevidenced where it does not. Consideration and remediation are atelier's;
  the reporting session stops at the report and never silently works around a
  rule it thinks is wrong, because the workaround destroys the only evidence the
  house would get. Check the parent's actual file first — this block is a lossy
  summary and is not evidence about what the house says. File it in atelier's
  board directly, or hand it over the peer channel, or — where neither is
  reachable — hold it in this repo's record marked owed upstream. Describe the
  problem by its class only: atelier is public and a push cannot be retracted,
  so a private repo never names itself or its contents (hosts, clients,
  secrets) on the branch, PR title, commit subject, PR body or item. Filing
  without harming the parent: name the branch `report-` plus a subject and
  the time as HHMM (no repo token, never `handup-`), say it is a hand-up in the
  first line, open the PR before you stop, and touch nothing but your own item.
  (`PROPAGATION.md` § *Pointing up*.)
- **Source & drift:** canonical doctrine is `../atelier/docs/method/`. At
  session start run `A="${ATELIER_TOOLS:-$(git config hooks.atelierTools)}/..";
  git -C "$A" fetch -q && git -C "$A" log --oneline 92ee87d..origin/main` — the
  parent's published mainline (its remote is assumed to be `origin`), never
  whatever branch its checkout is parked on. The path comes from the hooks'
  tools setting, never `../`, so it resolves from a worktree too. A failed
  command is *no result*, not *no drift*; any output means the house doctrine
  moved — read it, then bump the pin above deliberately.
- **Estate resources — one home, the estate root:** providers & account plans,
  financial constraints & plan entitlements, licences, credentials and the
  estate inventory live in the operator's **private estate-root repo**
  (atelier's private counterpart) and nowhere else. Every other repo reads them
  there, never re-derives them or copies the root's contents down, and writes a
  fact of this kind it learns (an invoice, a mail, a provider's page, the
  principal's word; never a secret's value) up to the root with its source and
  date; where the root cannot be reached, it holds the fact in its own record
  marked owed to the root. The **expected toolbox** (which tools to expect, and
  how to find them) is atelier's: `method/TOOLBOX.md`. The root is a private
  repo like any other: it may be named, and in a public tree what it holds and
  its condition go by type only (`RECORD.md` § *The record is public*).
- **This repo's visibility:** PUBLIC (Mike's decision, 2026-08-08) — every push
  is publication, instantly and irreversibly: assume anything committed is
  mirrored and archived the moment it lands. Narrowing back to private is a
  floor action and does not un-publish what already went out.
  Verify: `gh repo view mike548141/tuhura --json visibility`.
<!-- stamp:end -->

---

# tūhura — session onramp

tūhura (te reo Māori: to explore, discover) is an offline-first mobile PWA map
app for the New Zealand outdoors, **on land and on the water in equal measure**
(owner directive 2026-08-09) — off-road driving, tramping, mountaineering,
hunting, birding, fishing, boating, diving. It must work **perfectly with zero
connectivity** for days in the backcountry or offshore, and take opportunistic
advantage of a connection when one appears.
Accountless, like its sibling `../faves`; a future end-to-end-encrypted backend
syncs and shares waypoints, tracks, and preferences between a user's own devices
and with other users — the server must never be able to read user data.

## Read order at session start

1. `docs/STRATEGY.md` — what tūhura is for and the non-goals.
2. `docs/ARCHITECTURE.md` — current truth: the stack and why.
3. `docs/ROADMAP.md` — what's open. It is a **generated index** over the board
   (`docs/roadmap/`, one file per item — ADR 2026-08-17-0545): read the index,
   then open only the items you need. Never hand-edit it; edit the item file and
   rebuild **in the same commit**, with the command the index prints at its own
   top (atelier's `board.py`, via the `hooks.atelierTools` wiring the scan hook
   already uses). The `board` floor check blocks a stale index, and after a merge
   conflict on it rebuilding *is* the resolution. Work from `docs/WORKPLAN.md`.
4. The newest few files in `docs/sessions/` — where the last session left
   off (`ls docs/sessions/[0-9]* | tail -5`). The folder is the session log
   and its own index: one file per session, named
   `<date>-<HHMM>-<slug>.md` so the names sort by start time; open an older
   one only when a thread leads there. A last commit
   then silence with no closing session file means the last session either died
   mid-flight or is still live — run the read-first recovery sweep
   (`../atelier/docs/method/CONCURRENCY.md` § Surviving an interrupted
   session) before assuming either. A cold reviewer skips this step: the log
   is on the review rules' barred list (`../atelier/docs/method/REVIEW.md`
   rule 2).

## Hard constraints

- **Offline is the primary mode, not a degraded one.** Every feature is
  designed no-coverage-first: full functionality — maps, waypoints, tracks,
  recorded data — with the radio dead for days. Connectivity is the
  enhancement. A feature that needs the network to be useful in the bush or
  out of VHF range does not ship.
- **Zero build step, one sanctioned dependency class.** `site/` is served
  as-is: vanilla HTML + CSS + ES-module JavaScript, no bundlers, no
  frameworks, no CDN dependencies, no npm at runtime. The one deliberate
  departure from Faves' ADR 0001 (recorded in this repo's ADRs): a **vendored**
  map-rendering library and tile-format support, committed into `site/vendor/`
  with its licence carried in `NOTICE`. Vendored means pinned bytes in the
  repo — still no build step, no CDN, no package manager at runtime.
- **Accountless.** No sign-up, no email, no password, no PII. Future sync is
  E2E-encrypted against a dumb ciphertext store (Faves ADR 0017 is the design
  precedent: passkey+PRF headline, bearer sync-code fallback, client-side
  merge, per-user keypair from day one so sharing comes later cheaply).
- **Mobile first.** Phones (390 px) first, then tablets, then desktop. Every
  interactive target ≥ 44 px; designed for gloves, glare, and one hand.
- **Safety-adjacent data is presented honestly.** Land boundaries, hunting
  areas, tides, track grades can bear on people's safety and legality. Show
  data with its source, currency, and licence; never present stale or
  uncertain data as authoritative; degrade visibly (a layer that may be out
  of date says so).
- **Respect data licences.** Offline caching is redistribution — every layer
  cached to the device must have a licence that permits it, with attribution
  carried in-app. A source whose terms forbid it is linked out to, never
  cached.
- **No personal / instance data.** No health, family, financial, or
  personal-estate context enters this repo. Publication-bound: treat every
  commit as if the repo were public; run the leak/secret scans as hooks.
- **Hooks don't travel.** The scan hook and its `hooks.atelierTools` config are
  per-clone — git transports neither, so a fresh clone commits **unscanned**
  until they're reinstalled. Before the first commit on any new clone or
  machine, rewire them (commands in CONTRIBUTING — Development setup).
- **New Zealand English**; correct macrons (tohutō) on te reo Māori — the app
  is **tūhura** in prose and UI, `tuhura` in the repo name, URLs, and code
  identifiers.
- **Accessibility is non-negotiable.** WCAG 2.2 AA, semantic HTML, visible
  focus, prefers-reduced-motion, dark mode (a true-dark map style is a feature:
  night vision at a campsite).

## Layout

- `site/` — the deployable artefact (never mixed with root scaffolding);
  `site/vendor/` — the pinned map library (the sanctioned dependency)
- `docs/` — strategy, architecture, roadmap, decisions, session log
- `tools/` — dev/CI helpers (stdlib-only Python 3, argparse'd)

## Dev loop

```sh
python3 tools/serve.py        # laptop + phone on same Wi-Fi; prints both URLs
python3 tools/check_links.py  # doc link integrity
python3 tools/vendor_check.py # site/vendor/ pins, NOTICE coverage, no-CDN/no-npm rule
node --test                   # unit tests (tests/); pass NO path —
                              # `node --test tests/` resolves the dir as a
                              # module and dies, which reads as a red suite
# further checks (validate.py) arrive with the code they gate
```

Exercise changes in a real browser at 390 px, and offline (DevTools → Network
→ Offline) before calling them done.

## Conventions

- NZ English; macrons on te reo Māori.
- Comments say *why*, not *what*; ADR the re-litigable decisions
  (`docs/decisions/`); before finishing, write this session's own file,
  `docs/sessions/<date>-<HHMM>-<slug>.md`, `HHMM` the session's start time in
  UTC (`date -u`); there is no index to append to. A session file ends
  with an identifiers block (session id, commits, PRs, board items,
  worktrees, agents): atelier `RECORD.md` § *The session log*.
- Commit messages: `area: imperative subject`, why-dense body. Areas in play:
  `map`, `layers`, `waypoints`, `tracks`, `offline`, `sync`, `css`, `pwa`/`sw`,
  `a11y`, `data`, `docs`, `tools`, `deploy`.
- `#!#` TODO markers; more `#` = higher priority (`#!####` blocking).
- Lockstep rules live in `docs/ARCHITECTURE.md` once the service worker lands —
  keep them current there, in one place.
