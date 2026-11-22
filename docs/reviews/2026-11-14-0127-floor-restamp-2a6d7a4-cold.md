# Cold pass — the floor block re-stamped at `2a6d7a4` (rule 4, refs-only)

**Board:** `docs/roadmap/040-queued-reviews/050-floor-restamp-2a6d7a4.md`
(`040/050`)
**Status:** PASS 2026-11-22 (UTC) — the Fable cold pass ran under the weekly
drain order of 2026-11-23 NZDT (drain session `eca14b23`); verdict below the
divider: 0 MAJOR, 2 MINOR, 3 NOTE. Findings are Mike's to decide. Act 2 (the
held-back sibling, `2026-11-14-0127-floor-restamp-2a6d7a4-cold.deferred.md`)
follows once the orchestrator releases it.

## Provenance

Written by a headless Claude Opus 5.5 brief-writer, session `89a8835d`,
started inside this repo by an estate health sweep (orchestrator session
`58027096`). It wrote none of the delta, ran no review, used no Fable model
and formed no finding. It wrote the held-back sibling named above.

**Barred from taking this pass** (`REVIEW.md` rule 4):

- session `2402c2a3`, which authored the bump, and its dispatching
  orchestrator `e820bff5`;
- this brief-writer (`89a8835d`) and its orchestrator `58027096`.

**Tier: Fable, checked at selection.** A session not on Fable stops; it
neither takes the item on a lower tier nor proceeds hoping the pass is
accepted. An off-tier orchestrator, if any, holds the context partition only:
it forms no finding, writes no severity, and is disclosed in the claim, the
pointer and the verdict. The verdict repeats this provenance (V7).

**Fable-gated:** the pass runs only on Mike's explicit approval of Fable work
at the time. Until then this brief waits.

## Before you read anything

1. **Skip the session-log step of `CLAUDE.md`'s read order.** The log is on
   rule 2's barred list; reading its tail puts the author's words in front
   of you before this brief does.
2. **Check your tree has the delta:**
   `git merge-base --is-ancestor 1da770b HEAD` must exit 0. If it does not,
   stop; an orchestrator merges `origin/main` into the review branch before
   it spawns you.
3. **Resolve atelier.** From a worktree, `../atelier` does not resolve. Use
   `ATELIER="$(git rev-parse --git-common-dir)/../../atelier"`; every command
   below assumes it.

## Subject

- **Delta:** `2b9c623..1da770b`, one commit. The board item's own recipe
  resolves it:
  `git log --diff-filter=A -- docs/roadmap/040-queued-reviews/050-floor-restamp-2a6d7a4.md`
  returns `1da770b`.
- **Read it body-free:**
  `/usr/bin/python3 "$ATELIER/tools/coldsweep.py" --root . --commit 1da770b`
  (add `--path CLAUDE.md` to scope it). That prints the subject, the stat and
  the diff of six files — `.atelier-floor.json`, `.githooks/commit-msg`,
  `.githooks/pre-merge-commit`, `.leakscanbinaries`, `CLAUDE.md`,
  `CONTRIBUTING.md` — and never the message body. Plain `git show` is barred
  until phase 2: it prints the body ahead of the diff, and reading is atomic
  (`REVIEW.md` rule 1).
- **The canonical text:** atelier `docs/method/PROPAGATION.md` at `2a6d7a4`,
  the region between `<!-- floor:begin -->` (line 115) and
  `<!-- floor:end -->` (line 223), and that file's stamp rules directly
  below it. Read with `git -C "$ATELIER" show 2a6d7a4:docs/method/PROPAGATION.md`.
  The previous pin's region is the same file at `0a2b7a7`, lines 105–201.
- **The other canonical sources the delta copies:** atelier
  `tools/commit-msg.sample` and `tools/pre-merge-commit.sample` at `2a6d7a4`;
  the `.leakscanbinaries` rules in atelier `tools/README.md` § *Binary files
  (G3)* at `2a6d7a4`.
- **Intent record** (phase 2 only):
  `docs/sessions/2026-11-13-0624-estate-health-pin-2a6d7a4.md`. It is a claim
  to test, not settled scope.

## Type

Self-authored doctrine by function (`REVIEW.md` rule 3). The floor block is
the safety floor every session here reads first; the two hooks and the
binary-exemption manifest are gates, which count as doctrine by function. The
findings are Mike's to decide; the reviewer applies nothing.

## Why it earns a review

The inlined floor is what binds a session that never opens atelier. A copy
that narrows, widens or garbles the canonical text changes the floor in
silence, and this repo is public, so every byte of it is published. This time
the canonical region itself moved, not just a fill, which is the case the
previous re-stamp pass said still earns a cold pass.

The worst failure modes:

- **A floor obligation lost or altered in the copy**, read as verbatim
  because a tool printed `identical`.
- **A gate that passes when it should block:** a hook that exits 0 when it is
  miswired, or a `.leakscanbinaries` line that exempts bytes nobody looked
  at. The manifest is a silent-failure surface: a listed file is never
  scanned for metadata again while its digest matches.

## Scope and the four lenses — run all four

The whole commitment: the floor copy against its canonical source at the pin,
the fills a child may make, the pin line, the read-order clause the delta
adds, the two added hooks against their samples, the visibility declaration
in `.atelier-floor.json`, and the seven `.leakscanbinaries` entries with the
claims their comment makes. Non-goals are listed below and are the only
narrowing.

- **Approach & assumptions** (most important): name the load-bearing
  assumptions yourself before you read the list below, and attack each by
  probe.
- **Correctness & quality:** does the copy say what the canonical text says,
  no more and no less; are the hooks what their samples are, with only the
  allowed substitution; does each manifest entry hold for the bytes it
  names.
- **Completeness / harvest:** what the re-stamp should have carried and did
  not (an obligation the new canonical text puts on a child, outside the
  floor block, that the delta leaves undone).
- **Security & privacy:** the block and the manifest are public prose; say
  whether anything in them discloses what a public repo must not. The hooks
  are shell: check them for unsafe handling of the commit message they read.
  Run `/security-review` over the two hook files only if the harness ships
  it; a clean pass over markdown is empty by the scanner's own exclusions,
  so weigh it as nothing there.

Run the standing checklist (V1–V7) unasked.

## Load-bearing claims to attack

- **C1** — The inlined block (`CLAUDE.md` lines 2–109, inside the
  `stamp:begin` / `stamp:end` pair) matches the canonical `floor` region at
  `2a6d7a4` word for word, apart from the fills the stamp rules allow.
- **C2** — The board item says the canonical region moved in "eight bullets'
  wording" between `0a2b7a7` and `2a6d7a4`. Measure it.
- **C3** — The pin line names `2a6d7a4`, and `2a6d7a4` is an ancestor of
  atelier's `origin/main`.
- **C4** — `pins.py` reads this repo's floor copy `identical` to the floor
  text at its own pin, and that verdict means what a reader would take it to
  mean (say what the tool actually compares, and how it treats the fills).
- **C5** — `.githooks/commit-msg` and `.githooks/pre-merge-commit` are
  atelier's samples at `2a6d7a4`, with only the atelier-path substitution.
- **C6** — Each of the seven `.leakscanbinaries` lines names the current
  bytes of its file (first 16 hex of SHA-256), and each file carries no
  metadata set, as the manifest's comment states.
- **C7** — `.atelier-floor.json`'s `"visibility": "public"` is the fact.

## Grounding — re-run lines

Each run once by this brief-writer on 2026-11-14 (UTC), from a detached
worktree of `origin/main` at `1da770b`, with `/usr/bin/python3` (Python
3.9.6). Re-run every one; a line that no longer reproduces is a finding,
unless the change is explained by a later commit you can name.

- `/usr/bin/python3 "$ATELIER/tools/floor.py" --plane ci --root .` → exit 0,
  with one advisory: `pdlistscan` (no `docs/PERSONAL-DATA.md`).
- `git -C "$ATELIER" show 2a6d7a4:docs/method/PROPAGATION.md | sed -n '116,222p'`
  diffed against `sed -n 2,109p CLAUDE.md` → three hunks: the heading's
  `<SHA>`; the **Source & drift** bullet's `<atelier-path>` and `<SHA>`; the
  **This repo's visibility** bullet (two placeholder lines become five) and
  the canonical region's own ```` ```markdown ```` fence lines.
- `/usr/bin/python3 "$ATELIER/tools/pins.py" --child .` → the floor copy
  reads `identical`; the pin reads `4 behind` and the run exits 1, because
  atelier's `origin/main` has moved four commits past `2a6d7a4` since the
  bump. None of the four touches `docs/method/PROPAGATION.md`
  (`git -C "$ATELIER" diff --stat 2a6d7a4 origin/main -- docs/method/PROPAGATION.md`
  is empty). Re-measure the count; it will have moved again.
- `git -C "$ATELIER" merge-base --is-ancestor 2a6d7a4 origin/main` → exit 0.
- `git -C "$ATELIER" show 2a6d7a4:tools/pre-merge-commit.sample` diffed
  against `.githooks/pre-merge-commit` → identical. The same for
  `commit-msg.sample` → one changed line (line 35, the
  `hooks.atelierTools` hint: `<atelier-path>/tools` → `../atelier/tools`).
- `/usr/bin/python3 "$ATELIER/tools/leakscan.py" --root . .` → exit 0;
  `7 binary file(s) by .leakscanbinaries`, `0 G3 finding(s)`.
- `shasum -a 256 <file> | cut -c1-16` for each of the seven listed paths →
  each matches its manifest line.
- `gh repo view mike548141/tuhura --json visibility` → `PUBLIC` (a read of a
  live system; read-only).

## Rule 2 — what is barred until your findings are committed

- The landing commit's message body (see *Subject*).
- The session record and `docs/SESSIONS.md`.
- Prior verdicts in `docs/reviews/`, and the board items that carry a prior
  verdict or the author's account of this delta:
  `docs/roadmap/040-queued-reviews/050-floor-restamp-2a6d7a4.md` (this
  pass's pointer; its C2 wording is quoted above, which is all you need),
  `docs/roadmap/040-queued-reviews/040-floor-restamp-0a2b7a7.md` (the
  previous re-stamp's verdict and its owed decisions), and
  `docs/roadmap/010-v1-committed-spine/005-g3-blocks-ci-from-2026-11-18-strip-or-list-binaries.md`
  (the author's done-note on the binaries).
- The held-back sibling.

Search the tree only through `coldsweep.py`, with every barred path excluded:

```sh
/usr/bin/python3 "$ATELIER/tools/coldsweep.py" --root . \
  --also-exclude docs/roadmap/040-queued-reviews/050-floor-restamp-2a6d7a4.md \
  --also-exclude docs/roadmap/040-queued-reviews/040-floor-restamp-0a2b7a7.md \
  --also-exclude docs/roadmap/010-v1-committed-spine/005-g3-blocks-ci-from-2026-11-18-strip-or-list-binaries.md \
  --also-exclude docs/reviews/2026-11-14-0127-floor-restamp-2a6d7a4-cold.deferred.md \
  -i '<pattern>'
```

Its default bar already covers `docs/SESSIONS.md`, `docs/sessions/`,
`docs/ROADMAP-DONE.md` and `docs/reviews/`; the four `--also-exclude` lines
cover the rest. Atelier's own board and doctrine are the parent's state, not
this repo's prior verdicts, and may be read; disclose any atelier item you
read that bears on a finding.

## Non-goals

- Bumping the pin again, or judging whether this repo should be on atelier's
  newer commits.
- The rest of the 340-commit doctrine catch-up beyond the surfaces in
  *Scope*: in scope only where it changed one of them, or where it puts an
  obligation on this repo that the delta should have met (the harvest lens).
- `pdlistscan`'s advisory on the missing `docs/PERSONAL-DATA.md`: an entry
  there in a public repo is Mike's to grant. Note it only if the delta
  misstates it.
- The four earlier owed decisions from the previous re-stamp's pass: in
  scope only where this delta changed what they bear on.

## No live writes

The pass needs no write to any live system. The one live read is
`gh repo view … --json visibility` (read-only). Any step that would write
outside this repo's working tree is NOT RUN.

## The held-back sibling

`2026-11-14-0127-floor-restamp-2a6d7a4-cold.deferred.md`, beside this file,
holds 6 entries. Open it only after your findings are durably written here;
then fold it in below your verdict and delete it (`REVIEW.md` rule 1).

---

# Verdict — act 1 (Fable 5.1, cold, 2026-11-22 UTC)

**PASS. 0 MAJOR · 2 MINOR · 3 NOTE.** The floor copy is the canonical text at
`2a6d7a4` word for word outside the fills; the two hooks are their samples;
the manifest's seven lines name the current bytes and the metadata claim
holds for every file; the pin and the visibility declaration are the facts.
The two MINORs are record-accuracy defects (a miscount in the board item, a
re-run line in this brief that under-reported), not defects in the delta.
Findings are Mike's to decide (`REVIEW.md` lifecycle step 4, doctrine by
function); the reviewer applied nothing.

## Method — the open record

(`REVIEW.md` at `origin/main`, § *A verdict is only as trustworthy as the
method behind it*.) Order: this brief in full;
`git merge-base --is-ancestor 1da770b HEAD` (0);
atelier resolved from `git rev-parse --git-common-dir`/../../atelier, fetched;
`REVIEW.md` at `2a6d7a4` (lenses, V1–V7, lifecycle) and its diff to
`origin/main` (+160/−6: the method-record rule, accepted-in-part, top-ups;
the verdict's shape unchanged); the delta body-free with `coldsweep.py
--commit 1da770b`; lens 1 assumptions written down before any claim was
probed; C1–C7 each by command; harvest over `PROPAGATION.md`'s stamp and
pin-bump rules at the pin and `tools/README.md` § G3 at the pin; lens 4 over
both hook scripts by reading and by fixture runs; V1–V7. Left out: the
session log, prior verdicts, the three barred board items, the held sibling
and the commit body (rule 2; the partition). Every command, file range and
result is in the reviewer's running log, kept outside the repo; the lines
below are the ones a finding or a claim rests on. Every run used
`/usr/bin/python3` and `nice -n 10`; nothing was committed, pushed or written
to any live system; the one live read was `gh repo view … --json visibility`.
The atelier tools ran from the checkout at `dc07f9d` (an ancestor of
`origin/main`, 375 commits past the pin); where a result could depend on tool
drift, the pin's own tool was run from a scratch `git archive 2a6d7a4 tools`.

## Lens 1 — assumptions named first, then attacked

- A1 the canonical region is exactly `floor:begin`..`floor:end` at
  `2a6d7a4` and the fills are the only licensed difference → located by
  anchored grep (lines 115/223), stamp rules read (lines 223–370): held.
- A2 `pins.py`'s `identical` is a strict comparison after fill
  normalisation → read `fill_placeholders` and `stampscan._evaluate`:
  strict on every non-placeholder character; fills unchecked (C4, F5).
- A3 the hooks are byte copies bar one substitution → diffed: held.
- A4 the manifest digests are current and "IHDR, IDAT, IEND only" holds for
  each file → shasum, chunk walk, generator re-run: held.
- A5 the `visibility` key is read by something and is the fact → floor.py
  validates it at load, compares it with GitHub inside Actions, and
  `floor.yml` runs that workflow on every push and PR; `gh` says PUBLIC: held.
- A6 `pre-merge-commit`'s hand-over target exists and `commit-msg` fails
  closed without a tools dir → `.githooks/pre-commit` present; fixture runs
  exit 1 on both failure paths: held.
- A7 the read-order clause cites rule 2 correctly → rule 2 at the pin
  (lines 152–170) says exactly that a cold reviewer skips the step: held.
- A8 CONTRIBUTING's two config lines wire all three hooks → `core.hooksPath`
  covers the directory, `hooks.atelierTools` the tools: held.
- A9 no further child obligation at this bump was skipped → the pin-bump
  duty (replace landed `Pending upstream:` lines) has nothing to act on:
  `coldsweep -i 'Pending upstream'` → 0 hits.

## Claims C1–C7

- **C1 HOLDS.** `diff <(sed -n 116,222p PROPAGATION.md@2a6d7a4)
  <(sed -n 2,109p CLAUDE.md)` → three hunks and only three: the heading's
  `<SHA>`; `<atelier-path>`/`<SHA>` in **Source & drift**; the visibility
  bullet's two placeholder lines against five filled lines, plus the
  canonical fence lines. Word for word elsewhere.
- **C2 DOES NOT HOLD AS WRITTEN (F1).** Region at `0a2b7a7` (lines 106–200,
  95 lines) against `2a6d7a4` (107 lines): 11 hunks touching **6 of the 9
  bullets** — *Always stop and confirm*, *Asking*, *Concurrency*, *Doctrine
  problems point up*, *Source & drift*, *Estate resources*. Untouched: the
  apex, *Session rhythm*, *This repo's visibility*. "Eight" is a miscount.
- **C3 HOLDS.** CLAUDE.md names `2a6d7a4` at both sites (lines 2 and 90);
  `git -C "$ATELIER" merge-base --is-ancestor 2a6d7a4 origin/main` → 0.
- **C4 HOLDS, with its meaning stated (F5).** `pins.py --child .` → floor
  copy `identical`, pin `375 behind`, exit 1 (the brief's `4 behind` moved
  because atelier's mainline advanced; five of those commits touch
  `PROPAGATION.md`: `978008c7 da6d8dfd c6b1432e 50c04052 a614678f`). What
  the tool compares: each canonical line holding a placeholder becomes a
  regex with `(.+?)` per placeholder, matched against runs of one to eight
  child lines; the captured text is substituted back and the two texts are
  compared line by line after `rstrip()` only. So `identical` vouches for
  every canonical word and for nothing inside a fill: a fill may hold any
  prose up to eight lines and still read `identical`.
- **C5 HOLDS.** `pre-merge-commit` byte-identical to its sample at the pin;
  `commit-msg` differs at line 35 only (`<atelier-path>/tools` →
  `../atelier/tools`). Neither sample changed between the pin and
  `origin/main`.
- **C6 HOLDS IN FULL.** 7/7 digests match (`shasum -a 256 | cut -c1-16`).
  Chunk walk (stdlib): each PNG is `IHDR, IDAT, IEND` and nothing else; the
  ICO is one 32×32 entry whose payload is a PNG with the same three chunks,
  no trailing bytes, and byte-equal to `favicon-32.png`. Stronger than eyes:
  `tools/gen_icons.py --check` (in-memory compare) exits 0, so the committed
  bytes are what the stdlib generator draws. The manifest meets G3's form at
  the pin: stanza reason, 16-hex digests, `by= session= on=` on every line;
  `leakscan.py` → clean, 7 binaries accepted, 0 who/when warnings.
- **C7 HOLDS.** `gh repo view mike548141/tuhura --json visibility` → PUBLIC
  (live, read-only; one field printed). The key is consumed: floor.py checks
  it against GitHub inside Actions, and `.github/workflows/floor.yml` runs
  atelier's floor on every push and PR.

## Re-run lines (V2)

Every line re-run. `floor.py --plane ci` → exit 0 (reproduces) but with
**six** advisory findings, not one: `pdlistscan` ×1 and `secretscan` ×5
(F2). `pins.py` → `identical`, exit 1 (reproduces; count moved, explained
above). `merge-base` → 0. Hook diffs → as stated. `leakscan` → as stated.
Digests → 7/7. `gh` → PUBLIC.

## Findings

- **F1 — MINOR — the board item's "eight bullets' wording" is a miscount.**
  Six bullets changed (C2). A pointer that overstates the delta's spread is
  a claim stronger than its evidence (V1). Fix: one word in
  `docs/roadmap/040-queued-reviews/050-floor-restamp-2a6d7a4.md`, Mike's or
  his delegate's.
- **F2 — MINOR — this brief's `floor.py` re-run line under-reported.** It
  says "exit 0, with one advisory: `pdlistscan`". The same command prints
  five `secretscan` `[advisory/entropy] low-variety-entropy` lines as well
  (`.github/workflows/ci.yml:23–24`, `tools/deploy.json:4`,
  `tools/make_fixture_pmtiles.py:18,57`). Those files are unchanged since
  `1da770b`, `secretscan.py` is unchanged since the pin, and the pin's own
  `secretscan.py` (scratch `git archive`) prints the same five, so they were
  there when the brief was written. The lines are two SHA-pinned actions, a
  hosting account identifier and two git revisions: identifiers, not
  credentials, and all outside the delta; the finding is the record's
  accuracy (V1, V2 on the brief; `REVIEW.md` § *Re-run every "live-proven"
  claim*: the brief-writer owes the same care). No change to the verdict.
- **F3 — NOTE — `.githooks/pre-commit` was not refreshed at the bump.**
  Against `tools/pre-commit.sample` at `2a6d7a4` it differs by two comment
  lines (the note on a repo's `local` block, which this repo uses) and the
  same path substitution. Behaviour identical; harvest lens only.
- **F4 — NOTE — context for the next bump (non-goal here).** The canonical
  floor has moved at `origin/main`: *Asking* now says same turn, not one
  extra turn; *Source & drift* resolves atelier from `hooks.atelierTools`,
  "never `../`", which is the worktree gap this brief's *Before you read*
  step 3 works around; *Estate resources* gains a write-up duty; the
  visibility check gets its own placeholder. None of it bears on whether this
  delta copied the pin's text; all of it bears on when the next bump is due.
- **F5 — NOTE — what `identical` does not say.** The floor block carries a
  five-line visibility fill (present since before the delta: `2b9c623`
  line 93) that `pins.py` and `stampscan` never read for content. The fill
  is true (C7) and in the floor's spirit, but the mechanism would read any
  fill under eight lines as `identical`, so a child could put doctrine of its
  own inside the floor block unseen. A matter for atelier's tools, not this
  delta; recorded for pointing up if Mike wants it raised.

## Standing checklist V1–V7

- **V1** F1, F2. The delta's own files make no claim their bytes do not keep
  (manifest stanza verified chunk by chunk; hook comments verified by run).
- **V2** every re-run line re-run; one did not reproduce as written (F2).
- **V3** the pin SHA is at both CLAUDE.md sites; no stale `0a2b7a7` outside
  the prior pass's own pointer (`coldsweep -i 0a2b7a7` → 2 hits, both it);
  CONTRIBUTING names all three hooks. Clean.
- **V4** the hooks are stamped copies that name no scanner (the registry in
  `floor.py` decides); the floor block is a stamped copy of one source. Clean.
- **V5** cross-references reach their rules: the read-order clause →
  `REVIEW.md` rule 2, lines 152–170 at the pin ("a cold reviewer skips the
  session-log step"); the hook's "checked by CI only" → `floor.yml` runs the
  floor on every push and PR; CONTRIBUTING's two lines ↔ the hooks' own
  install hints. No contradiction found.
- **V6** hooks read in full and run on fixtures: `$1` quoted, the message
  travels as an argv element into `floor.py` (no `eval`, no `shell=True`), a
  message holding `$(…)` and backticks is not evaluated; fail-closed paths
  exit 1. Manifest prose discloses a generator name, a session id and a
  date, all permitted by G3. `/security-review` NOT RUN: it scans the
  pending diff, the hooks are landed, and this worktree's pending diff is
  the partition's deletion plus this brief (the SL2 caution). Nothing in the
  delta exposes what a public repo must not.
- **V7** provenance below.

## Provenance (V7)

Reviewer: Claude Fable 5.1, tier checked at selection. Spawned by a headless
orchestrator (transcript `4433fe89`), itself started by drain session
`eca14b23`; both Opus 5.5, off-tier orchestrators holding the context
partition only — they formed no finding and wrote no severity, and neither
wrote the brief, the sibling or the delta. Barred sessions (`2402c2a3`,
`e820bff5`, `89a8835d`, `58027096`) neither started nor instructed this pass.
Run under Mike's weekly drain order of 2026-11-23 NZDT, verbatim: *"Start a
fable drain or whatever it is called now. Target 100% of weekly budget by
11.30am NZT todat"*. Rule 2 kept: the session log, prior verdicts, the three
barred board items, the commit body and the held sibling were not opened
before this act was written. One atelier read bears on a finding: the
`PROPAGATION.md` commits named under C4 (F4).
