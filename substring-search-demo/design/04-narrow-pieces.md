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

## The evidence

| | Measured |
|---|---|
| 10 million rows loaded through the change log into three indexes | all caught up 11 minutes after the load, and settled 5 minutes later at about 72 pieces each (AWS run `9a843776`) |
| An index built over 10 million loaded rows, locally on 4 CPUs | searchable in 82 s and settled 7 s later, no row written twice; before rule 5: 58 s, then 250 s of repair |
| The same load with late rows held by stretch (rule 6), the index in the table's order | caught up 591 s after the load and settled 336 s later, against 560 s and 459 s without (AWS runs `f7f4fb79`, `9c9cba9d`; one run each, and the gain is little over what two runs differ by) |
| The same again with rows deleted where they are (rule 7) | settled 147 s after catching up, against 336 s; a repair step every 0.23 s instead of every second (AWS run `9c3cdbb2` against `f7f4fb79`) |
| A page of 20 on a settled index, 2 million rows | 0.02 to 0.07 ms |
| The same before the repair has run | 0.15 to 0.43 ms |
| Under 5,000 writes/s, the same queries | 12,300 against 16,900 queries/s with no writes (AWS run `9a843776`) |

## Why this part is marked "working"

- **The rules for when to repair are several and were each added after a measurement went
  wrong.** They work together, but they are hard to reason about.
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
- **How fast a late load arrives is set outside the index.** The node reads each changed row
  from the table, 12 at a time for each index. A setting raises that
  (`VECTOR_STORE_CDC_FETCH_CONCURRENCY`): with 48 the same load was read in 318 s for 651 s,
  and the longer repair above took most of it back.
- **The write path under it will change** when rows are sent in batches (VECTOR-1186).

## Code

| What | Where |
|---|---|
| The cap, the two kinds, merging from the tick | vector-store `48952a8`, scylladb `2bfd34512e` |
| The repair (`rewrite`) | vector-store `e2e8725` |
| No repair during a full scan or while changes lag | vector-store `edc0ffd` |
| The repair gives way to writes | vector-store `1eb67b7` (between its holds), `c5e36d5` (a turn in the pool; replaces the rule of `b00104e`) |
| A build's rows held by stretch of the order | vector-store `945ff3b` |
| A late load through the change log held by stretch | vector-store `2268fcd` |
| The hold kept through a pause in the load | vector-store `c7e6f4e` |
| The setting for the row fetches of a late load | vector-store `34e3641` |
| Cuts that keep the bounds and the rows of the two before | vector-store `63bf3f3` |
| The rows left at a load's end written a wider stretch at a time | vector-store `45f1790` |
| The two runs and the repair tried during the hold | vector-store `60415e6` (notes and the benchmark's switches) |
| A repair's rows deleted where they are | `MovedRows` in [tantivy/mod.rs](../../vector-store/crates/vector-store/src/tantivy/mod.rs); vector-store `1421fab` |
| Design notes, with the measurements behind each rule | [stage-2-ordering.md](../../vector-store/docs/dev/pattern/stage-2-ordering.md), "Two tiers and a continuous repair" |
