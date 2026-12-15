# Keep each piece of the index narrow in the order

**Mark: working.** It does its job, and we expect to simplify how. [Back to the overview](README.md)

## The claim

The index is not one sorted list. It is stored as a set of pieces (*segments*), because rows
keep arriving and a piece, once written, is never changed. A page is cheap only if it has to
open few pieces. That holds when each piece covers a narrow stretch of the order and the pieces
do not overlap, and it has to be made to hold, because rows do not arrive in order.

## An example

Ten million users indexed newest first, in pieces of at most 200,000 rows: about 70 pieces.

- **Side by side:** the 20 newest matches are all in the first piece. One piece is opened.
- **Each piece spanning everything**, as they are when rows arrive in no order: the 20 newest
  matches could be in any of them. All 70 are opened.

## The picture

![Pieces of the index overlapping, and side by side after a repair](img/pieces.svg)

**How to read it.** Each bar is a piece, drawn over the stretch of the order its rows cover. The
red frame is where a page of the newest rows looks.

## How the pieces are kept narrow

1. **A cap on size** (`segment_rows`, default 200,000). Pieces are merged only up to it, so a
   piece cannot grow to cover the whole order.
2. **Two kinds of pieces, never merged together.** *Fresh* pieces are what commits leave, in
   whatever order the rows came. *Ordered* pieces never overlap each other.
3. **A repair step** takes fresh rows from the stretch of the order that has the most of them
   and rewrites them into the ordered kind. It runs again and again until no fresh row is left.
4. **The repair waits its turn.** It does not run while an index is being built from a full
   scan, nor while changes from the table are arriving late. Otherwise each step of it waits
   for a pool thread the searches and the live writes do not need (see
   [Three classes of work](09-three-classes.md)). A burst of writes leaves more fresh pieces
   for a while, which searches pay for, instead of delaying the writes.
5. **A build writes its rows where they belong the first time.** An index built over a loaded
   table gets its rows in no order. Instead of committing them as they come and repairing all
   of them afterwards, the index holds them briefly, sorted into stretches of the order, and
   writes one stretch at a time as ordered pieces. Example: 10 million rows are cut into 84
   stretches; about 340,000 rows are held at any moment; each commit writes the fullest
   stretch. The number of stretches comes from an estimate of the table's size, taken from
   how densely the tokens of the first 16,000 rows lie.
6. **A load that arrives late is held the same way.** Rows that reach the index through the
   change log more than 3 seconds behind the table are held and written a stretch at a time,
   as a build's are. Rows the index keeps up with are written at once, as before, so the hold
   delays only rows that were seconds from being searchable anyway. Nothing says how large
   such a load will be, so the stretches are cut for eight times the rows seen so far, and
   each is cut in two again every time the rows have doubled. A stretch keeps its bounds
   when it is cut, so the rows written by the last two cuts before still lie where they
   belong, in a wider stretch that has room for them. Example: a load of 10 million rows is
   cut at 1.25, 2.5 and 5 million rows; the rows written before 1.25 million lie in
   stretches that are now too wide, and only those are repaired afterwards. A pause in
   the load does not end the hold: the rows stay held until five seconds pass with none
   arriving. Before, one quiet second wrote them all out, and the next cut had them all
   repaired (in a test, 150,000 rows written twice instead of 25,000).
7. **A repair step deletes the rows it moves where they are.** A moved row is deleted from its
   old piece and added to a new one. The storage library applies a delete to every piece of
   the index. Example: the index has 200 pieces and a step moves 14,500 rows that lie in two
   of them. Deleting each row by its key is 14,500 lookups in each of the 200 pieces, 2.9
   million in all, nearly all finding nothing. The step has just read the rows, so it knows
   the two pieces and the places in them: it now hands those over, and the other 198 pieces
   are passed by without a lookup. Only a piece made while the step ran (two pieces merged
   meanwhile) is searched by key, as all were before.
8. **Held rows outlive a writer.** Since the move to upstream's write sessions an index has a
   writer only while it has something to write (see
   [Three classes of work](09-three-classes.md), "Writers that come and go"). The rows held
   by rules 5 and 6 belong to the index, not to the writer. Example: a build holds 340,000
   rows when its writer gives its thread to another index; the rows stay with the index, and
   the next writer writes them, a stretch at a time as before. The tick starts a writer for
   held rows alone, so they are not left waiting for the next change to arrive.

## The evidence

| | Measured |
|---|---|
| 10 million rows loaded through the change log into three indexes | all caught up 11 minutes after the load, and settled 5 minutes later at about 72 pieces each (AWS run `9a843776`) |
| An index built over 10 million loaded rows, locally on 4 CPUs | searchable in 82 s and settled 7 s later, no row written twice; before rule 5: 58 s, then 250 s of repair |
| Three indexes built at once over 10 million loaded rows, on AWS, before the move to write sessions and after it | searchable 182 to 212 s after they were created and 142 to 172 s; either way each settled 31 s later at 84 to 86 pieces, none overlapping, no row written twice (AWS runs `a00c2c7b`, `f7dffbe6`; one run each, and the 40 s are about what two runs differ by) |
| The same load with late rows held by stretch (rule 6), the index in the table's order | caught up 591 s after the load and settled 336 s later, against 560 s and 459 s without (AWS runs `f7f4fb79`, `9c9cba9d`; one run each, and the gain is little over what two runs differ by) |
| The same again with rows deleted where they are (rule 7) | settled 147 s after catching up, against 336 s; a repair step every 0.23 s instead of every second (AWS run `9c3cdbb2` against `f7f4fb79`) |
| 10 million rows loaded through the change log into three indexes, before the move to write sessions and after it | caught up 606 to 621 s after the load and 546 to 576 s; the index in the table's order settled 94 s and 63 s later, the other two 31 s. That index ended at 80 pieces before and 118 after, all narrow (AWS runs `1152d6a9`, `bf96353b`; one run each). The pieces follow where the cuts of rule 6 fell: 160 stretches of about 62,000 rows in the first run, which merged in pairs, and 128 of about 78,000 in the second, where a pair is over the three quarters of the cap a merge may fill, so only 10 pairs merged |
| A page of 20 on a settled index, 2 million rows | 0.02 to 0.07 ms |
| The same before the repair has run | 0.15 to 0.43 ms |
| Under 5,000 writes/s, the same queries | 12,300 against 16,900 queries/s with no writes (AWS run `9a843776`) |

## Why this part is marked "working"

- **The rules for when to repair are several and were each added after a measurement went
  wrong.** They work together, but they are hard to reason about.
- **Pieces of a table that is only updated collect sorted runs, and nothing tidies them.**
  Each repair step adds its rows to a piece as one more sorted run (see
  [Reading a piece](05-reading-a-piece.md)), and a page reads a little of every run. Only a
  piece that grows past the cap is written again in one order, and on a table whose rows are
  only updated no piece grows. Example, locally: 2 million rows, 100,000 of them updated 45
  times over: the piece a page is read from went from 13 runs to 58, and a page of 200 from
  0.23 ms to 0.47 ms. A rule that writes a piece of more than 16 runs again kept that page
  at 0.24 ms, and was on the main line from 2026-12-11 to 2026-12-14. It was taken off after
  two AWS runs (10 million rows, 6.3 million of them moved to a new place in the order at
  5,000 a second; runs `39bad5dd` with the rule and `46007f8d` without). After the writes
  the rule saved 12 microseconds of a search, which no query rate showed. During the writes
  the repair wrote 14.5 million rows for 5.6 million and fell behind: 401 pieces for 89, and
  an eight-character keyword answered 1.29 million times in ten minutes for 3.50 million.
  The rule is kept on the follow-up branch in a form that waits until no fresh rows are
  left. On AWS (run `956dc0b1` against `7b8efcbd`, 2026-12-14) that form kept up with the
  writes as well as no rule, but saved only 4 microseconds of a search after them (18 for
  22) and made the index take 104 s to settle instead of 41, so it stays off the main line.
- **A row that arrives out of order is indexed twice**: once when it arrives, once when it is
  repaired. Rules 5 and 6 avoid that for a build and for most of a late load, not for
  scattered writes the index keeps up with.
- **The cuts of rule 6 are blind to how long the load goes on.** Between an eighth and a
  quarter of a late load's rows are written again, depending on where the last cut falls.
  The held rows are not counted against the node's memory limit.
  Until 2026-12-04 a cut was for eight times the rows and sent back every row written before
  it, so it was between an eighth and all. Example, two AWS runs of the same 10 million rows
  on 2026-12-03: the last cut fell at 3.7 million rows in one and at 7.4 million in the
  other, and the repair took 108 s and 351 s. With the bounds kept, a local load of 6 million
  rows had 0.78 million written again for 4.74 million, and was in order in 181 s for 247 s;
  one of 10 million had 1.57 million for 4.75 million, and was in order in 299 s for 328 s.
  The rows still held when a load ends are written a few neighbouring stretches at a time,
  the ones that end as one piece anyway. Not measured on AWS yet.
  Letting the repair run before the load has ended was tried and does not help: it finished
  7% sooner and wrote four times the rows.
- **How many pieces a late load leaves is chance too.** The stretches come out between half
  and all of what a merge may fill, depending on where the last cut fell, and two neighbours
  merge only when both fit. The same 10 million rows ended as 70, 80, 84 and 118 pieces in
  four AWS runs; a keyword that matches nothing, which looks into every piece, was answered
  59,600 times a second at 118 pieces for 68,500 at 80.
- **How fast a late load arrives is set outside the index.** The node reads each changed row
  from the table, 12 at a time for each index. A setting raises that
  (`VECTOR_STORE_CDC_FETCH_CONCURRENCY`): with 48 the same load was read in 318 s for 651 s,
  and the longer repair above took most of it back.
  Each of those rows was also read twice. The node follows the change log with two readers,
  one close behind the writes and one 30 s behind, which catches the changes that reach the
  log late. Each read the row of every change it saw, and during a late load the two see the
  same changes at the same moment. Now the reader that sees a change first reads its row, and
  the other one reads it only if that read failed. Example: a local load of 3 million rows
  into three indexes caught up in 570 s for 1,365 s; both readers saw every change, and no row
  was read twice. On AWS, with 10 million rows (runs `00172383` with it and `89f37972`
  without, 2026-12-15, at the same time), the load was caught up 349 s after it ended for
  530 s, and in order 63 s later for 94 s: 412 s from the load's end for 624 s.
- **The write path under it changed twice upstream**, to batches of changes and then to
  write sessions, and the series was moved onto each. The measurements on this page are from
  before the move to write sessions, unless a row says otherwise; the builds and the query
  phases were run again after it and came out the same (see
  [Three classes of work](09-three-classes.md), "Writers that come and go").

## Code

| What | Where |
|---|---|
| The cap, the two kinds, merging from the tick | vector-store `1d9f099`, scylladb `2bfd34512e` |
| The repair (`rewrite`) | vector-store `7cbb96c` |
| No repair during a full scan or while changes lag | vector-store `3f46669` |
| The repair gives way to writes | vector-store `1d9f099` (the writer lent between flushes), `5d93299` (a turn in the pool; replaces the rule of `c3609af`) |
| Held rows kept by the index from one writer to the next | `Hold` in [tantivy/mod.rs](../../vector-store/crates/vector-store/src/tantivy/mod.rs); vector-store `9d7c29f` |
| A build's rows held by stretch of the order | vector-store `9d7c29f` |
| A late load through the change log held by stretch | vector-store `70d3f5a` |
| The hold kept through a pause in the load | vector-store `b3349ab` |
| The setting for the row fetches of a late load | vector-store `8e085ef` |
| A changed row read once by the two readers of the change log | `CdcFetches` in [db_cdc/fetched.rs](../../vector-store/crates/vector-store/src/db_cdc/fetched.rs); vector-store `abb5fe4` |
| Cuts that keep the bounds and the rows of the two before | vector-store `37066ba` |
| The rows left at a load's end written a wider stretch at a time | vector-store `f1361b5` |
| The two runs and the repair tried during the hold | vector-store `c7b5c8d` (notes and the benchmark's switches) |
| A repair's rows deleted where they are | `MovedRows` in [tantivy/mod.rs](../../vector-store/crates/vector-store/src/tantivy/mod.rs); vector-store `07df707` |
| A piece of many runs written again, once no fresh rows wait (not on the main line) | `RUNS_REWRITE` on vector-store branch `pattern-index-poc-followup`, `e3cd7d3`; why it is off the main line: [postponed.md](../../vector-store/docs/dev/pattern/postponed.md), 9 |
| Design notes, with the measurements behind each rule | [stage-2-ordering.md](../../vector-store/docs/dev/pattern/stage-2-ordering.md), "Two tiers and a continuous repair" |
