# Substring search with a pattern index: how it works

`WHERE name LIKE '%ali%'` normally reads every row of the table. This proof of concept answers
it from an index on a separate node, in a chosen order, one page at a time. The work for a page
follows the size of the page, not the size of the table.

These pages explain the ideas behind it, one idea per page. They are meant to be read by a
person who has not seen the code.

![The path of a query](img/path-of-a-query.svg)

## How to read these pages

Every page has the same five parts:

1. **The claim**, in one or two sentences.
2. **An example** small enough to follow by hand.
3. **A picture** of the mechanism.
4. **The evidence**: what was measured, on which run, and how far to trust it.
5. **Limits and code**: what the idea does not cover, and where it lives.

Each idea carries one of three marks:

| Mark | Meaning |
|---|---|
| **settled** | Measured on a cluster, and we do not expect the design to change. |
| **working** | Implemented and measured, but we expect to change how it is done. |
| **open** | A known gap, or a result we cannot explain yet. |

## The ideas

| # | Idea | What it buys | Mark | Page |
|---|---|---|---|---|
| 1 | Index every short piece of a value, then check the candidates | A substring is found without reading the table | settled | [Index the pieces of a value](01-pieces-of-a-value.md) |
| 2 | Keep the index in the order the query asks for | A page is the first rows met, not a sort of all matches | settled | [The index in the query's order](02-the-index-in-query-order.md) |
| 3 | A cursor names a place in that order | The next page starts where the last one stopped, with no row skipped or repeated | settled | [A cursor](03-a-cursor.md) |
| 4 | Keep each piece of the index narrow in that order, also while it is built or loaded | A page touches a few pieces, not all of them | working | [Narrow pieces](04-narrow-pieces.md) |
| 5 | Read a piece from the end the page needs, and skip what cannot match | The work follows the size of the page, not of the index | settled | [Reading a piece](05-reading-a-piece.md) |
| 6 | Write each commit in the order of its keys | Fresh rows are as cheap to read as old ones | settled | [Sorted commits](06-sorted-commits.md) |
| 7 | Give a request a budget of time | No single query can hold the index node | settled | [A budget of time](07-a-budget.md) |
| 8 | Scatter the partitions | The rows of a page are read from every shard, not from one | settled | [Where the rows of a page are read](08-where-rows-are-read.md) |
| 9 | Three classes of work on the index node | Building one index does not stall the searches of another | working | [Three classes of work](09-three-classes.md) |
| 10 | Keep no order when the query wants none | Any matches at a fraction of the cost: nothing written twice, fewer pieces | working | [No order](10-no-order.md) |

## Results at a glance

One ScyllaDB node and one index node, 4 vCPUs each, 10 million names, a page of 20, 64 clients
(AWS runs `0818814c` and `9a843776`, 2026-11-23 and 24). Differences under about 20% between
runs are noise.

| Query | Throughput | What limits it |
|---|---|---|
| A frequent two-character keyword, any order | 16,800 to 17,500 queries/s | ScyllaDB reading the 20 rows |
| The same with 5,000 writes/s to the table | 12,300 to 13,600 queries/s | ScyllaDB, reads and writes together |
| An eight-character keyword | 11,300 to 11,500 queries/s | the index node |
| A keyword that matches nothing | 47,000 to 54,000 queries/s | the index node |

Since those runs (2026-12-01 and 02): a keyword that matches nothing reaches 76,000 to 81,000
queries/s (idea 5, the pieces prepared once; AWS runs `f7f4fb79`, `9c3cdbb2`), and an index
loaded with 10 million rows settles 147 s after it catches up, where it took 459 s (idea 4,
rules 6 and 7; runs `9c3cdbb2`, `9c9cba9d`).

On 2026-12-03 the series was moved onto upstream's current code, where each pool thread runs
its long jobs on a thread of its own
([vector-store #722](https://github.com/scylladb/vector-store/pull/722)). The numbers on these
pages were measured before that. Measured locally since: a load of 10 million rows and its
repair take the same time; four indexes built at once beside searches take 26 to 29 s where
they took 19 to 21 s, and the searches beside them keep 98% of their rate where they kept 92%.

On 2026-12-19 the series was moved onto upstream's code again, with the writers sharing the
indexing threads ([vector-store #727](https://github.com/scylladb/vector-store/pull/727)).
Since then (2026-12-16 to 23): a long keyword's pieces ranked once a search, +23% to +26% for
keywords of 16 and 32 characters (idea 1, run `13fbcc25`); an index that keeps no order,
+85% to +126% for keywords with few matches (idea 10, run `b9c2768f`); two ways the index node
could freeze fixed (idea 9); and the fixes of a review of the series (ideas 2, 3, 4, 9, 10).
These are not on AWS together yet.

## What is not solid yet

- **How the index is kept in shape as rows arrive** (idea 4). It works, but it is the most
  intricate part, with several rules about when to tidy up and when to wait. We expect to
  simplify it.
- **How the index node shares its threads** (idea 9). The measured gain is modest, and the
  same question is being discussed for the vector index.
- **The index lives in memory.** About 0.3 GB per million names. Nothing here addresses an
  index larger than the node's memory.
- **Reading the rows is now the slowest step** for frequent keywords, and nothing in this work
  makes it cheaper yet.
- **Two writes with the same timestamp are settled differently from ScyllaDB**, for every kind
  of index the node keeps, not only this one: a delete at a write's timestamp is ignored, and
  of two writes the index can keep the one that lost
  ([VECTOR-1282](https://scylladb.atlassian.net/browse/VECTOR-1282),
  [VECTOR-1283](https://scylladb.atlassian.net/browse/VECTOR-1283)). Found in upstream's
  code, so the series has it too; not fixed yet.

## Where the code is

| Repository | Branch | What is there |
|---|---|---|
| [vector-store](../../vector-store) | `pattern-index-poc-linear` | the index: `crates/vector-store/src/pattern_index/` |
| [scylladb](../../scylladb) | `pattern-index-poc-upstream-split` | the query path: `cql3/statements/external_search/` |
| [scylla-cluster-tests](../../scylla-cluster-tests) | `pattern-index-poc-upstream` | the benchmark: `substring_test.py` |

The engineering notes, with every measurement and dead end, are in
[vector-store/docs/dev/pattern](../../vector-store/docs/dev/pattern). These pages are the short
version.
