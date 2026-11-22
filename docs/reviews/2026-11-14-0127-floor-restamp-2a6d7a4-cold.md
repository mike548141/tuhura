# Cold pass — the floor block re-stamped at `2a6d7a4` (rule 4, refs-only)

**Board:** `docs/roadmap/040-queued-reviews/050-floor-restamp-2a6d7a4.md`
(`040/050`)
**Status:** PASS 2026-11-22 (UTC) — the Fable cold pass ran under the weekly
drain order of 2026-11-23 NZDT (drain session `eca14b23`); verdict below the
divider: after act 2, 0 MAJOR, 3 MINOR, 3 NOTE. Findings are Mike's to
decide. Act 2 reconciled the held-back sibling
(`2026-11-14-0127-floor-restamp-2a6d7a4-cold.deferred.md`), now folded
below the verdict at the close.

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

`2026-11-14-0127-floor-restamp-2a6d7a4-cold.deferred.md`, folded below the
verdict at the close (it sat beside this file until then), holds 6 entries.
Open it only after your findings are durably written here;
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

## Act 2 — reconciliation with the held sibling (2026-11-22 UTC)

Opened after act 1 was committed (`90fa535`). The sibling holds six entries,
D1–D6, hypotheses by the brief-writer; only D1 was measured there. Each is
answered as *already found*, *missed* or *not held*, with the evidence. The
sibling's text is not folded in here; the orchestrator folds it.

- **D1 — already found (F1).** The same measurement, independently: six of
  nine bullets. The sibling's reading that the author counted eight
  *changes* is plausible but unevidenced here (the commit body stays unread
  by this reviewer; the orchestrator may compare). Nothing rests on the
  count; the fix stays one word in the board item.
- **D2 — already found (F5).** The tool's green is stronger than what it
  checks, exactly as the sibling asks: `fill_placeholders` captures any text
  under eight lines per placeholder and `stampscan` compares the rest. The
  fill's *content* is a judgement no tool here makes. The sibling says the
  previous pass left that fill's extra obligation with Mike; this pass did
  not open that verdict (rule 2 kept to the one released file), so that
  claim is reported as the sibling's, not confirmed.
- **D3 — not held, with one half confirmed.** G3 at the pin names
  `by=agent` as a permitted kind on every line and sets no public-repo bar
  on an agent listing a binary; the principal-only grant is `pdlistscan`'s,
  for personal data, a different rule. The bump met G3's form (C6). "Looked
  at": confirmed by this reviewer beyond the chunk walk already in C6 —
  `site/icons/icon-512.png` rendered and viewed: a flat teal triangle over a
  bar on a near-black ground, no people, text or photograph; and
  `gen_icons.py --check` proves all seven files are that generator's output,
  so the view of one is the view of all.
- **D4 — not held.** The pin's `tools/README.md` (line 630) licenses
  `<atelier-path>` as the child's fill for the hook hint, so the substitution
  is the intended act, and `../atelier` is the same value the floor's
  **Source & drift** fill uses (V5, consistent). That the value fails from a
  worktree is atelier's own open half at the pin (README line 2633,
  `320/180`), now addressed in the canonical floor at `origin/main` (F4); a
  child copying the pin verbatim could not fix it. Trust surface: the hooks
  are tracked shell under `.githooks/`, inert until a clone's owner sets
  `core.hooksPath`, run only what `floor.py`'s registry names, and add no
  credential, grant or inbound path. House machinery, documented in
  CONTRIBUTING; not a floor-class confirmation.
- **D5 — not held.** Rule 2 at the pin (lines 165–170) says in terms that
  the onramp's other reads, the board index among them, "are not on the
  barred list" and that a reviewer discloses anything there that reads as
  the author's account ("accepted, not closed", atelier's own open end). The
  clause skips exactly what doctrine bars; the brief-writer's duty to bar
  the three items by name is the same passage's. Already stated under V5.
- **D6 — one entry missed (F6, new); one claim confirmed; proportion
  answered.**
  - **F6 — MINOR — `docs/roadmap/040-queued-reviews/README.md` hand-counts
    "Two open (2026-10-26)" and names the `0a2b7a7` pass, not this item nor
    any pointer queued since.** The delta queued `050` into that folder and
    left its README's count stale: a second source for a fact the generated
    index already holds (V4), and a reader of the folder is told two open
    and misses this one (V1). Missed in act 1: my `coldsweep -i 0a2b7a7`
    returned the hit at that README's line 11 and I read it as the prior
    pass's own pointer rather than as a count. Fix: drop the hand count or
    point at the index. Mike's to decide.
  - **Confirmed:** a bare `stampscan.py --root .` over this repo prints
    `✓ stampscan clean — no stamped blocks found`, exit 0, while CLAUDE.md
    line 1 carries the floor stamp: a false green, as the sibling says. It is
    a parent-tool matter (ST3, `PROPAGATION.md` at the pin: a child's CI
    cannot resolve `source=`), unchanged by this delta and already with
    Mike per the sibling; recorded, not re-raised as a finding here.
  - **Proportion:** borne out. C1, C5 and C6 were mechanical reproductions a
    tool could own; the judgement in this pass lay in C2's count, in saying
    what `identical` means (C4), in running the hooks on fixtures (V6), and
    in the harvest (F3, F6). The next re-stamp earns a cold pass only where
    the canonical region itself moves, as the brief's *Why* already says.

**Change to the verdict, stated as such:** one new finding, F6 (MINOR). The
verdict stays **PASS**; the tally moves from 0 MAJOR · 2 MINOR · 3 NOTE to
**0 MAJOR · 3 MINOR · 3 NOTE**. Sibling entries: 2 already found (D1, D2),
1 missed (D6, in part), 3 not held (D3, D4, D5).

## Deferred sibling, folded below the verdict (orchestrator, 2026-11-22)

The text below is the held-back sibling the brief-writer (session
`89a8835d`) wrote, folded in verbatim by the orchestrator once act 2 was
saved. The orchestrator held it outside the tree from the claim until act 1
was committed (`90fa535`), then released it to the reviewer for act 2. The
orchestrator formed no finding and changed none of the sibling's words; the
file itself is removed from the tree in the same commit as this fold.

# Held back — the brief-writer's angles for the floor re-stamp pass at `2a6d7a4`

For `2026-11-14-0127-floor-restamp-2a6d7a4-cold.md`. **Open only after your
own findings are durably written in the brief** (`REVIEW.md` rule 1). Then
fold this in below the verdict and delete this file.

Written by the headless Opus 5.5 brief-writer, session `89a8835d`. These are
hypotheses and measurements, not findings. Only D1's count was measured; no
other entry was tested. Answer each: confirmed, damaged, or already covered
by your finding N.

- **D1 — "eight bullets" was measured, and it reads six.** Comparing the
  canonical `floor` region at `0a2b7a7` with the one at `2a6d7a4` bullet by
  bullet, whitespace-normalised, six bullets changed: *Always stop and
  confirm*, *Asking*, *Concurrency*, *Doctrine problems point up*, *Source &
  drift*, *Estate resources*. The author's account appears to count eight
  *changes* (two in the floor bullet, two in Concurrency). Does the item's
  "eight bullets' wording" overstate it (V1), and does the miscount matter
  for anything resting on it?
- **D2 — does `identical` cover the fills?** `pins.py` reads the copy
  `identical`, yet the visibility fill grew from the canonical two
  placeholder lines to five lines of prose, carried over unchanged from the
  previous pin. The previous pass found that fill carries a floor obligation
  the canonical floor does not, and left it with Mike. If the tool accepts
  any fill, its `identical` can't see that, and a reader of the bump record
  would take it as proof the copy is clean. Is the tool's green stronger
  than what it checks?
- **D3 — who may list a binary in a public repo.** All seven
  `.leakscanbinaries` lines are `by=agent`. The same bump says an entry in
  the personal-data list of a public repo is Mike's alone to grant. Is there
  an equivalent bar for agent-listed binaries in a public repo, in atelier's
  G3 rules or the floor, and did the bump meet it? Separately: the comment
  says the images were "looked at". Can you confirm that by looking at them
  yourself, and by listing each PNG's chunks?
- **D4 — the hook hint hardcodes `../atelier`.** `commit-msg`'s one
  substitution prints `git config hooks.atelierTools ../atelier/tools`. That
  path does not resolve from a worktree, which this repo uses by default. Is
  the hint wrong for the normal case, and is the substitution one the
  samples' stamp rules allow? Are two new tracked hooks a "new trust surface"
  under the floor's always-confirm list, or ordinary house machinery?
- **D5 — the read-order clause tells a cold reviewer to skip only the log.**
  Step 3 of the same read order sends a session to the board index, and the
  items it lists can carry prior verdicts and the author's account (this
  brief had to bar three of them by name). Does the new clause sit with
  `REVIEW.md` rule 2's barred list at `2a6d7a4`, or does it read as "the log
  is the only thing to skip"?
- **D6 — what the re-stamp left as it was.** The previous re-stamp's pass
  left owed decisions: the visibility fill, a bare `stampscan` run that
  prints a false green, and the queued-reviews README's hand count. That
  README still says "Two open" and names neither this item nor any of the
  briefs written since. The re-stamp neither applied nor re-raised them. Is
  that right (they are Mike's), or should the bump record have said they
  were still open? And on proportion: now that `pins.py` compares the copy
  by machine, what remains for a cold pass is judging the fill's content and
  the canonical change itself. Say whether this pass bore that out.

## Review log (reviewer, verbatim; private while the pass ran, opened at the fold)

# Review log — tuhura 040/050 (floor re-stamp at atelier 2a6d7a4), cold pass

Reviewer: Fable 5.1. Spawned by headless orchestrator transcript 4433fe89,
itself started by drain session eca14b23 (both Opus 5.5, off-tier, hold the
context partition only). Worktree: tuhura-040-050-2122, HEAD d68dd80.
Started 2026-11-22 (UTC). Commands run with `git -C "<worktree>"`; $ATELIER =
the atelier checkout resolved from the worktree's git common dir.

## Method
Order: brief in full -> pre-read checks (ancestry, atelier resolve) ->
REVIEW.md at pin and origin/main -> delta body-free via coldsweep.py ->
lens 1 (assumptions, named before C1-C7 attacked) -> C1-C7 by probe ->
lens 3 harvest (PROPAGATION.md stamp rules, child obligations at 2a6d7a4) ->
lens 4 security (hooks shell, manifest prose) -> V1-V7 -> gates over brief.
Left out: session log, docs/SESSIONS.md, docs/reviews/*, the three barred
board items, the deferred sibling (rule 2 / partition). Commit message body
of 1da770b barred until act 1 written.

## Steps
- S1 `git merge-base --is-ancestor 1da770b HEAD` -> exit 0. HEAD=d68dd80.
  `git status --short` -> only ` D docs/reviews/...deferred.md` (the partition).
- S2 ATELIER resolves from `rev-parse --git-common-dir`/../../atelier.
  `git -C $ATELIER fetch -q`; origin/main=dbfee57.
  `merge-base --is-ancestor 2a6d7a4 origin/main` -> exit 0 (C3 half).
  `rev-list --count 2a6d7a4..origin/main` -> 373 (brief said 4 at 2026-11-14).
- S3 REVIEW.md: `git -C $ATELIER show 2a6d7a4:docs/method/REVIEW.md` lines
  302-456 (lenses, re-run rule, V1-V7) and 457-541 (lifecycle, verdict shape:
  findings + severities below `---`, status line updated, deferred sibling
  folded by the orchestrator). `git -C $ATELIER diff 2a6d7a4 origin/main --
  docs/method/REVIEW.md`: +160/-6; adds the open-method-record requirement
  (2026-11-15 ruling: method, every check, every finding/non-finding with
  evidence), accepted-in-part, degraded/top-up, budget-never-degrades. None
  changes the verdict's shape; the method record is satisfied by this log
  being summarised into the verdict.
- S4 Delta body-free: `coldsweep.py --root <worktree> --commit 1da770b`.
  Subject "docs: bump the atelier pin to 2a6d7a4 and clear G3 before
  2026-11-18"; 6 files, +153/-32, as the brief says. Body not printed.

## Lens 1 — load-bearing assumptions named before C1-C7 (then attacked)
A1 The canonical region is exactly floor:begin..floor:end at 2a6d7a4 and the
   stamp rules below it allow exactly the fills seen (SHA, atelier path,
   visibility bullet). Probe: locate markers by grep, not the brief's lines;
   read the stamp rules; diff.
A2 pins.py `identical` is a real word-for-word comparison after fill
   normalisation, not a looser one. Probe: read pins.py's compare path.
A3 Hooks are byte copies of the samples bar one substitution. Probe: diff.
A4 Manifest digests are current and the "IHDR, IDAT, IEND only" claim holds
   for every PNG and the ICO's embedded PNG. Probe: shasum + chunk walk.
A5 `.atelier-floor.json` visibility is read by a tool and is the fact.
   Probe: grep floor.py for "visibility"; gh repo view.
A6 pre-merge-commit's hand-over target `.githooks/pre-commit` exists and is
   itself current; commit-msg's fallback `$repo_root/tools` fails closed here
   (no floor.py in this repo's tools/). Probe: ls, diff against sample, run.
A7 The added read-order clause cites REVIEW.md rule 2 correctly. Probe: read
   rule 2 at 2a6d7a4.
A8 CONTRIBUTING's "these two lines" still wire everything the three hooks
   need. Probe: read CONTRIBUTING lines 30-60; trace what commit-msg reads.
A9 Harvest: 2a6d7a4's PROPAGATION.md / tools README put no further child
   obligation the delta skipped. Probe: read stamp rules and README G3.
A10 Hook shell handles the message path and config safely. Probe: read.
- S5 C1: `git -C $ATELIER show 2a6d7a4:docs/method/PROPAGATION.md`; markers
  by anchored grep: floor:begin line 115, floor:end line 223 (as brief).
  CLAUDE.md stamp:begin line 1, stamp:end line 110. `diff <(sed -n 116,222p
  canonical) <(sed -n 2,109p CLAUDE.md)` -> exactly three hunks: heading
  `<SHA>`->`2a6d7a4`; Source & drift `<atelier-path>`->`../atelier` and
  `<SHA>`->`2a6d7a4`; visibility bullet 2 placeholder lines -> 5 lines, plus
  the canonical fence lines. Reproduces the brief's line. Word-for-word
  elsewhere. Stamp rules read at lines 223-370: floor copy verbatim, no
  narrowing; placeholders `<SHA>`, `<atelier-path>`, `<visibility fact>`,
  `<owner/repo>` are the fills. Whether a multi-line `<visibility fact>` fill
  is within the rule: the rule gives no length bound; see C4 for how pins.py
  treats it.
- S6 C2: `git -C $ATELIER show 0a2b7a7:docs/method/PROPAGATION.md`; anchored
  markers 105..201 (as brief). Region 95 lines -> 107 lines. `diff` = 11
  hunks. Bullet attribution (python difflib over bullet heads): 6 of 9 bullets
  touched: Always stop and confirm; Asking; Concurrency; Doctrine problems
  point up; Source & drift; Estate resources. Untouched: apex; Session rhythm;
  This repo's visibility. The board item's "eight bullets' wording" (quoted in
  the brief) is a miscount: 6. CANDIDATE F-C2 (MINOR, V1 overclaim in record).
- S7 C3: CLAUDE.md line 2 and line 90 name `atelier@2a6d7a4` / `2a6d7a4..origin/main`
  (seen in the C1 diff). `git -C $ATELIER merge-base --is-ancestor 2a6d7a4
  origin/main` -> 0 (S2). HOLDS.
- S8 C4: `pins.py --child <worktree>` -> "tuhura behind 2a6d7a4 375 behind";
  floor copy `✓ identical  floor moved since the pin`; exit 1 (the pin is
  behind, as the brief said; count moved 4 -> 375 because atelier's mainline
  advanced; `git -C $ATELIER log --oneline 2a6d7a4..origin/main --
  docs/method/PROPAGATION.md` names 5 commits touching the floor's file:
  978008c7, da6d8dfd, c6b1432e, 50c04052, a614678f). pins.py run from the
  atelier checkout at dc07f9d (an ancestor of origin/main); pins.py changed
  +116/-6 since the pin. Read tools/pins.py lines 228-320 and
  tools/stampscan.py 754-830: `fill_placeholders` turns each canonical line
  holding `<SHA>`, `<atelier-path>`, `<visibility fact>`, `<owner/repo>`
  (retired) or `<visibility check>` into a regex with `(.+?)` (DOTALL) and
  matches the child's lines in runs of 1..8; the captured values are
  substituted back and `stampscan._evaluate` compares rstrip'd lines exactly
  (no case-folding). So `identical` = every non-placeholder character equal;
  a fill's content is unchecked beyond "fits in 8 lines". CLAUDE.md's
  visibility fill is 5 lines of prose; `git show 2b9c623:CLAUDE.md | grep -n
  "PUBLIC (Mike's decision"` -> line 93: the fill predates the delta.
  C4 HOLDS as stated; the meaning of `identical` recorded (NOTE F5).
- S9 C5: `diff <(git -C $ATELIER show 2a6d7a4:tools/pre-merge-commit.sample)
  .githooks/pre-merge-commit` -> identical. commit-msg vs sample -> one line
  (35): `<atelier-path>/tools` -> `../atelier/tools`. Samples unchanged since
  the pin (`diff --stat 2a6d7a4 origin/main -- tools/*.sample` empty). HOLDS.
  Also diffed `.githooks/pre-commit` (not in delta) vs pre-commit.sample at
  the pin: lines 32-34 comment-only (`local` block note) + line 62 the same
  path substitution. Behaviour identical. NOTE F3. `ls tools/` of this repo:
  no floor.py, so commit-msg's `$repo_root/tools` fallback fails closed.
- S10 C6: `shasum -a 256 <file> | cut -c1-16` for all 7 lines -> 7 MATCH.
  Python chunk walk (stdlib, -I): six PNGs each [IHDR, IDAT, IEND] only;
  favicon.ico: reserved=0 type=1 count=1, one 32x32 entry, payload is a PNG
  [IHDR, IDAT, IEND], 0 trailing bytes, and its 160 bytes == favicon-32.png.
  `tools/gen_icons.py --check` (in-memory compare, writes nothing) -> exit 0:
  committed icons equal the stdlib generator's output. tools/README.md at the
  pin § Binary files (G3) read in full: file line = 16+ hex + path; reason as
  stanza above or trailing; each line carries `by= session= on=`; manifest
  conforms. `leakscan.py --root . .` -> clean, exit 0, "7 binary file(s) by
  .leakscanbinaries", 0 who/when warnings. `--binary-entries` -> 0 entries.
  HOLDS in full.
- S11 C7: `gh repo view mike548141/tuhura --json visibility` (live, read
  only; printed the one field) -> PUBLIC. `.atelier-floor.json` declares
  "public". floor.py (pin, lines 2096-2101 and 2540-2570; checkout 3722-3730):
  the key is validated at load and compared with GitHub only inside Actions
  (`ci` true); hook plane never touches the network. `.github/workflows/
  floor.yml` calls atelier's floor workflow at @main on push + PR, so the
  check does run for this repo. namescan scopes on the same key. HOLDS.
- S12 Gate re-run: `floor.py --plane ci --root <worktree>` -> exit 0; table:
  secretscan 5 advisory, leakscan partial-cover note, pdlistscan 1 advisory
  (no docs/PERSONAL-DATA.md; non-goal), all else ✅; 21 of 22 checks run
  (sweepscan not on ci plane). The brief's line said "one advisory:
  pdlistscan". The 5 secretscan advisories are [advisory/entropy]
  low-variety-entropy at .github/workflows/ci.yml:23-24, tools/deploy.json:4,
  tools/make_fixture_pmtiles.py:18,57. `git diff --stat 1da770b HEAD` on
  those files: empty (unchanged since the delta). secretscan.py at the pin
  (`git archive 2a6d7a4 tools` into scratch) run over the worktree prints
  the same 5; `git log 2a6d7a4..origin/main -- tools/secretscan.py` empty.
  So the brief under-reported at its own time. Masked view of the lines:
  two SHA-pinned GitHub actions, a hosting account identifier, two git
  revisions: identifiers, not credentials. MINOR F2 (V1/V2 on the brief).
- S13 Read-order clause (CLAUDE.md 144-146) vs REVIEW.md at the pin lines
  152-170: rule 2 says "a cold reviewer skips the session-log step ... its
  spawn prompt and the brief say so too". The clause reaches that rule. V5 ok.
- S14 CONTRIBUTING.md 36-47, 60-80: `core.hooksPath .githooks` covers all
  three hooks; `hooks.atelierTools` covers their tools path. Consistent with
  the hooks' comments. ci.yml runs only tools/check_links.py; floor.yml is the
  floor's CI. The hook comment "checked by CI only" therefore holds here.
- S15 Harvest: PROPAGATION.md at the pin lines 672-715: a pin bump replaces
  any `Pending upstream:` line the parent has landed. `coldsweep.py -i
  'Pending upstream'` and `-i 'owed upstream'` (barred paths excluded) -> 0
  and 1 hit (the floor's own sentence). Nothing owed. `-i '0a2b7a7'` -> 2
  hits, both the prior pass's pointer (legitimate history). V3 clean.
- S16 Lens 4, hooks: read both in full (S4). `$1` quoted; message passed as
  an argv element to floor.py; no `eval`, no `shell=True` in floor.py (grep).
  Fixture runs from inside the worktree, nothing committed: no arg -> exit 1
  "no message file passed"; ATELIER_TOOLS=<empty dir> -> exit 1 "floor.py not
  found"; benign message with ATELIER_TOOLS=$ATELIER/tools -> msg plane
  namescan+quotescan, exit 0; message holding `$(echo INJECTED)` and
  backticks -> exit 0, no "INJECTED" anywhere in output (not evaluated).
  pre-merge-commit copied alone to scratch -> exit 1 "no pre-commit beside
  this hook". Manifest prose: names the generator, the session id and a
  date; nothing private. `/security-review`: NOT RUN; it reads the pending
  diff, the hooks are landed, and the pending diff here is the partition's
  deletion plus this brief (REVIEW.md's SL2 caution). Grounds recorded.
- S17 Context, not a finding (non-goal: bumping): the canonical floor moved
  since the pin (S8). Of note for this repo: origin/main's Source & drift
  bullet resolves atelier from `hooks.atelierTools`, "never ../", which is
  the worktree-resolution gap this brief had to work around.

## Act 1 written (2026-11-22 UTC)
- S18 Status line updated to PASS with the tally; act 1 appended below `---`
  in docs/reviews/2026-11-14-0127-floor-restamp-2a6d7a4-cold.md: method,
  lens-1 assumptions, C1-C7, re-run lines, F1-F5 with severities, V1-V7,
  provenance. Verdict PASS: 0 MAJOR, 2 MINOR (F1 board miscount "eight"
  bullets -> 6; F2 brief's floor.py line under-reported 5 secretscan
  advisories), 3 NOTE (F3 pre-commit not refreshed, comment-only; F4 floor
  moved at origin/main, context; F5 `identical` does not read fill content).
- S19 Gates: `floor.py --plane ci --root <worktree>` first run BLOCKED by
  wrapscan on my line 248 (95 cols, a heading fix that joined two lines);
  rewrapped; re-run exit 0. My lines all <= 80 chars (python check from the
  act-1 heading to EOF). pathscan 6 warn-only findings are pre-existing
  (docs/SESSIONS.md retired by e585bca), not in the delta, not mine.
  reviewscan ✅ (9 briefs keep deferred material out). `git status`: only the
  brief modified and the sibling's deletion. Nothing committed.
- Sibling NOT opened. Waiting for its path for act 2.

## Act 2 (2026-11-22 UTC)
- S20 Orchestrator committed act 1 as 90fa535 and released the sibling's
  held path (one file, under ~/.claude/fable-held/). Read it in full: D1-D6.
- S21 D3: README@pin G3 lines 29-47: `by=agent` is a named kind; no
  public-repo bar on an agent listing a binary. Viewed site/icons/icon-512.png
  with the Read tool: flat teal triangle over a bar on near-black; no people,
  text, photo. gen_icons --check (S10) covers the other six.
- S22 D4: README@pin line 630 licenses `<atelier-path>` as the hook-hint
  fill; line 2633 names the worktree failure of that path as open (320/180).
  Trust-surface judgement from CONTRIBUTING 36-47 and the hooks' text (S4).
- S23 D5: REVIEW.md@pin 165-170 (read in S13): board index not barred;
  disclose-if-author's-account. Clause matches.
- S24 D6: `cat docs/roadmap/040-queued-reviews/README.md`: "Two open
  (2026-10-26)", names the 0a2b7a7 pass, not 050. NEW F6 (MINOR, V4/V1),
  missed in act 1 (the S15 coldsweep hit at README:11 was read as history).
  `stampscan.py --root <worktree>` -> "✓ stampscan clean — no stamped blocks
  found", exit 0, with the stamp at CLAUDE.md:1: false green confirmed;
  parent-tool matter, not a delta finding.
- S25 Act 2 appended below act 1. Tally 0 MAJOR, 3 MINOR, 3 NOTE; PASS.
  Sibling not folded, not deleted.
