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

## The evidence

| | Measured |
|---|---|
| 10 million rows loaded through the change log into three indexes | all caught up 11 minutes after the load, and settled 5 minutes later at about 72 pieces each (AWS run `9a843776`) |
| An index built over 10 million loaded rows, locally on 4 CPUs | searchable in 82 s and settled 7 s later, no row written twice; before rule 5: 58 s, then 250 s of repair |
| A page of 20 on a settled index, 2 million rows | 0.02 to 0.07 ms |
| The same before the repair has run | 0.15 to 0.43 ms |
| Under 5,000 writes/s, the same queries | 12,300 against 16,900 queries/s with no writes (AWS run `9a843776`) |

## Why this part is marked "working"

- **The rules for when to repair are several and were each added after a measurement went
  wrong.** They work together, but they are hard to reason about.
- **A row that arrives out of order is indexed twice**: once when it arrives, once when it is
  repaired.
- **The write path under it will change** when rows are sent in batches (VECTOR-1186).

## Code

| What | Where |
|---|---|
| The cap, the two kinds, merging from the tick | vector-store `0576b52`, scylladb `2bfd34512e` |
| The repair (`rewrite`) | vector-store `dfd6196` |
| No repair during a full scan or while changes lag | vector-store `fe95a4a` |
| The repair gives way to writes | vector-store `0836be9` (between its holds), `703dde6` (a turn in the pool; replaces the rule of `b237f45`) |
| A build's rows held by stretch of the order | vector-store `3f8cc0c` |
| Design notes, with the measurements behind each rule | [stage-2-ordering.md](../../vector-store/docs/dev/pattern/stage-2-ordering.md), "Two tiers and a continuous repair" |
