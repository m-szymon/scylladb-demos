# Read a piece from the end the page needs

**Mark: settled.** [Back to the overview](README.md)

## The claim

Opening the right piece is not enough: a piece of 200,000 rows may hold 40,000 matches, and the
page wants 20. Inside a piece the rows lie in a few sorted stretches (*runs*). The index reads
each run from the end the page needs and stops when the page is full, so the work follows the
size of the page, not of the piece.

## An example

One piece written by four threads. Each thread wrote its share of the rows in order, so the
piece is four runs, each rising from the lowest place in the order to the highest.

A page of the 20 highest rows needs only the top of each run. The index:

1. Reads a short stretch from the high end of every run.
2. Draws a line under the lowest row it can already be sure of.
3. If the page is not full, reads a wider stretch, but only from the runs that still reach
   above the line.
4. Stops when the page is full. Everything under the line was never read.

## The picture

![One piece of four sorted runs, and what a page reads of it](img/walk.svg)

## Refinements

Each was added because the measurement of a page over many shapes of data showed one shape
costing far more than the rest.

- **A stretch is sized by how common the keyword is,** so a rare keyword starts wide and a
  common one narrow.
- **Rows in no order are read in blocks.** A block that cannot reach the page, by its highest
  row, is skipped.
- **A block of rows in no order does not hold the other runs back.** The line of step 2 is
  drawn from what each run may still hold. A run of rows in no order may hold anything, so
  it used to pull the line up to its top, and the sorted runs beside it gave almost nothing
  each pass. Such a run now draws no line. Example: a piece of 150,000 sorted rows with
  2,000 rows updated a few at a time, which end up as one such run at the end of the piece:
  a page of 200 read 2,541 index entries where 400 would do, and reads 718 now.
- **Runs with no match are found in one sweep** and left out, after a pass that met nothing.
  Where the runs lie among one another, the sweep also counts the matches it passes: if they
  stay few, it has read the whole piece and the search of that piece ends there; if they come
  fast, it stops counting after 16.
- **A piece with very few matches is read whole,** in one go. It is cheaper than visiting each
  run for one row.
- **What a search needs to know about the pieces is prepared once, not for every search.**
  Which pieces there are, their columns, and the two orders a page visits them in change only
  when the index is reloaded after a commit. Every search used to fetch and sort them itself,
  about 0.22 microseconds for every piece the index has, opened or not. Example: an index of
  126 pieces and a keyword no row holds, 27.8 microseconds a page before and 10.0 now.
- **The stored names are kept in small blocks.** Where the index entries cannot say whether
  a row matches, the row's stored name is read and compared. Names are stored compressed in
  blocks, and reading one name unpacks its whole block. The blocks were 16 KB, the library's
  default, so a keyword in few rows unpacked 16 KB for each name it checked, 5 to 6
  microseconds each, and that was most of its page. The blocks are 4 KB now. Example: a
  keyword of 8 letters found in 18 of 2 million names: a page took 184 microseconds, 115 of
  them reading 21 stored names; it takes 129 now.

## The evidence

10 million rows, one index, 4 cores, time inside the index for a page of 20, over twelve
keywords and three kinds of page (the page-cost matrix in the vector-store tests):

| | Before | Now |
|---|---|---|
| Index entries read for a keyword in every row | 720 to 3,160 | 43 |
| Median page, pieces of 1 million rows | 0.12 ms | 0.019 ms |
| Slowest ordinary page, pieces of 1 million rows | 1.0 ms | 0.28 ms |
| A page of 1,000 | 0.85 to 2.5 ms | 0.4 to 0.55 ms |

On the cluster, the same change took a frequent keyword from 7,300 entries read per query (AWS
run `7a300b9d`) to about 50 (run `9a843776`).

A larger piece no longer costs a page anything, which it did before.

Rows updated a few at a time (the example above, locally on 4 CPUs): a page of 200 took
0.39 ms before the run of rows in no order stopped drawing the line and 0.20 ms after,
against about 0.2 ms on the piece before the updates. Over the page-cost matrix on 2 million
rows the change costs nothing where it does not apply (0.99 to 1.00 of the time) and is up
to three times faster for single pages on an index not yet tidied.

Preparing the pieces once took the time inside the index for a query to about a third on the
cluster (AWS run `3a8a400c` against `9c9cba9d`, 10 million rows, one run each): a keyword that
matches nothing gave 38% and 55% more queries a second, an eight-character keyword under
writes 28% and 30% more. Queries limited by the client or by ScyllaDB did not change.

Small blocks for the stored names (AWS run `7b8efcbd` against `46007f8d`, 10 million rows, one
run each): for a keyword of 8 letters common in the names, the time inside the index for a
page of 20 went from 0.32 to 0.23 ms and for a page of 200 from 1.59 to 1.10 ms, with 26%
and 25% more searches answered, and 27% more while 5,000 rows a second were being moved. A
keyword of 2 letters, which reads no stored name, did not change. The index is 2.8% larger.
Locally, smaller blocks than 4 KB gain a little more for such keywords and cost the keywords
that read many names in a row 15 to 19%, against 6 to 11% at 4 KB.

The same run also tried pieces of up to 400,000 rows instead of 200,000: half as many
pieces, the same writing during updates, and 15 to 17% more searches for that keyword on a
page of 20 but 8% fewer on a page of 200. That is within what two runs differ by, so the
default stays at 200,000.

## Limits

- **A rare keyword in a piece of many runs** costs a visit to each run before the index knows
  it is rare. On 2 million rows in no order: 0.9 to 1.0 ms a page where reading the pieces
  whole takes 0.55 ms (1.9 ms before the two rules above). The threshold between the two ways
  is not tuned.
- **The index reads one piece at a time.** Where pieces overlap, a piece used to be finished
  before the next was opened, even if the next held better rows. It now stops a piece that
  has checked many candidates without filling the page, reads the other pieces down to the
  same point in the order, and goes on from there in rounds. Example: 2 million rows not yet
  tidied, a keyword where one candidate in a thousand is a real match: 64 to 70 ms a page of
  20 instead of 151 to 190 ms. It is still not one merged read: each round opens every
  overlapping piece again.
- **False candidates** are not helped by any of this: each one is a stored value read.

## Code

| What | Where |
|---|---|
| The runs of a piece, read as a merge by key | `walk_runs` in [tantivy.rs](../../vector-store/crates/vector-store/src/pattern_index/tantivy.rs); vector-store `d1030d6` |
| How much a pass takes from each run | vector-store `c6cb8f9`, `604025e` |
| The sweep after a pass with no match | vector-store `644db53`; counting, `d016585` |
| Reading a piece whole | vector-store `550ea3f` |
| Overlapping pieces read in rounds | vector-store `28b1264` |
| A run of rows in no order draws no line | `scattered` in [tantivy.rs](../../vector-store/crates/vector-store/src/pattern_index/tantivy.rs); vector-store `d61ae37` |
| Stored names in blocks of 4 KB | `STORE_BLOCK_BYTES` in [tantivy.rs](../../vector-store/crates/vector-store/src/pattern_index/tantivy.rs); vector-store `5730b9c` |
| The pieces of the index prepared once for all searches | `Layout` in [tantivy.rs](../../vector-store/crates/vector-store/src/pattern_index/tantivy.rs); vector-store `945d124` |
| The page-cost matrix | vector-store `bc9e7e6` |
