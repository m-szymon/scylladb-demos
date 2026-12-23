# Three classes of work on the index node

**Mark: working.** The measured gain is modest, and the question is open upstream too.
[Back to the overview](README.md)

## The claim

The index node has a few threads, and three kinds of work want them: searches, writes that keep
an index up to date, and the writes that build a new index. Served first come first served,
they hurt each other. Each kind now waits in its own queue, and a thread that comes free picks
by a few rules, so that new rows become searchable quickly and building one index does not
stall the searches of another.

## An example

A node with four threads serves searches on index A while index B is being built from the table.

- **Before:** B's rows were served ahead of A's searches, for as long as the build took.
- **Now:** B's rows wait for A's searches. They run when no search is waiting, and otherwise
  get a tenth of the threads' time, so that the build still finishes on a busy node.

## The picture

![Three classes of work sharing the index node's threads](img/classes.svg)

## The rules

| Kind of work | Rule |
|---|---|
| **Live writes** (a row added or removed, a commit) | First. A row a client just wrote should not wait behind searches. |
| **Searches** | Never less than a quarter of the threads' recent time while any are waiting, whatever the writes do. |
| **Rows of a build**, with its commits and the reloads that follow them | Only when nothing else waits, or while they have had less than a tenth of the recent time. On at most half of the threads at once. |

The three numbers are settings, and they take effect without a restart. The two floors
together must stay under 100%: live writes get a thread only while searches and build rows
both have their share, so floors of 80% and 80% would leave them none. Since 2026-12-23 such
settings are refused.

The repair that puts fresh rows where they belong counts as build rows too. It keeps a thread
of its own, because one step borrows the index's writer for most of a second, but before each
such hold it waits for a turn among the build rows, and a pool thread stays idle for as long as
the hold lasts. Before, a signal read ten times a second held the repair back whenever writes had
waited in the queue, which under a mixed load was most of the time: with 3 million rows written
beside 8 searching clients the writes now finish in 63 s instead of 98 and the median search
takes 2.9 ms instead of 6.9.

That brought a second problem into view. While the repair holds an index's writer, the writes
to that index used to wait for it on the pool threads that had taken them, until every thread
was waiting and the searches behind them: one search in a hundred took 275 ms. Now no write
waits on a pool thread. A change goes into a buffer of its index, and the buffer is applied
before the writer is lent to the repair and again when it comes back, so the changes land
after whatever the repair wrote (see "Writers that come and go" below). The slowest 1% of
searches in the same run take 18 to 20 ms, the longest under 90 ms instead of 0.9 s, and half
again as many searches get done. These numbers were measured before the move to upstream's
write sessions, on a queue the series had of its own, which did the same.

## Three things the first version got wrong

- **A row's changes must stay in one queue.** A build row that replaces an older value is a
  removal followed by an add. In different queues they could run in the wrong order.
- **Waiting must not block the others.** All kinds reach the pool through one channel, so a
  build row waiting in it for room would have held up the searches behind it. The pool now
  takes it at once and tells the sender when there is room.
- **Build rows must not take every thread.** They all need the same lock on their index, and a
  commit holds it for about 30 ms. In a quiet moment every thread took one and waited behind
  the commit, leaving none for the next search. Hence the cap at half. Build rows no longer
  wait there since the changes of an index wait in its buffer; the cap is kept, and what the
  node does without it has not been measured.

## A stall that was not about scheduling

After the cap, one search in a hundred still took 20 ms. A trace showed a task that ran for
almost exactly 100 ms after nearly every commit: the reader being reloaded. The reload and the
storage library's clean-up of unused files need the same lock, the reload arrives just as the
clean-up starts, and the library waits for that lock by sleeping 100 ms. One thread of four was
asleep most of the time. The clean-up sleeps the same way when it finds the lock held by a
reload, and it runs inside a commit. The indexes now keep their files in a store whose lock
wakes whoever waits for it the moment it is released: during a 10-second build the waits for
that lock fell from 8.5 to 8.9 seconds in all to under 10 ms. The store was written for this
series and is upstream's since 2026-11-30
([vector-store #720](https://github.com/scylladb/vector-store/pull/720)).

This is not special to the pattern index. A full-text index of 1 million documents built on
upstream's code slept this way after one commit in four, a thread asleep for a quarter of the
build.

## Build rows that travel together

Since the move onto upstream's current code, each pool thread passes a job to a helper thread
of its own and waits for the answer. For a search of 0.7 ms the passing costs nothing. A build
job writes about five rows in 36 microseconds, and the passing doubled that: four builds
beside searches took 26-29 s where they had taken 19-21 s.

Example: twenty build jobs wait in the queue and no search does. The helper thread that
finishes the first one takes the next from the queue itself, and the next, for up to 1 ms.
That is one passing for about fifteen jobs. A search that arrives in the meantime ends the
run at the next job, so it waits no longer than before.

The table is from before the move to write sessions. There a build's rows are written a whole
buffer at a time, on a thread of the flush's own, so few jobs are this small any more; the
rule is still in place for the ones that are.

| Four builds of 1 million rows beside searches | Builds ready in | Searches a second | 99th percentile |
|---|---|---|---|
| One passing per build job | 25-28 s | 1193-1200 | 4.6-5.1 ms |
| Jobs that travel together | 21-22 s | 1161-1168 | 4.9-5.0 ms |

## Writers that come and go

Upstream changed how an index is written twice while this series was made, and the series was
moved onto each. First the changes of an index were taken a batch at a time
([vector-store #698](https://github.com/scylladb/vector-store/pull/698)). Then an index got a
writer only while it has something to write
([vector-store #719](https://github.com/scylladb/vector-store/pull/719)): its changes wait in
a buffer, and a *write session* takes an indexing thread from a budget all the indexes share,
makes a writer, writes the buffer out, commits, and lets the writer go when nothing is left
to merge.

Example: a node with four threads has ten indexes, and two of them are being written. Before,
each of the ten kept a writer with its own indexing threads, busy or not. Now the two that
are written hold a thread or more each, the other eight hold none, and when a third index
gets a write its session waits for a thread and the busy ones take turns with it.

What the series does on top of that:

- **The writer is lent to the repair.** A repair step reads rows and writes them back with
  nothing written in between. It asks the session for the writer; the session applies the
  buffer, lends the writer, and applies what came meanwhile when it gets the writer back. At
  most 65,536 changes wait in a buffer; past that the reader that sends them is slowed.
- **A flush has a class and a thread of its own.** Writing a buffer out takes a pool thread's
  place in its class, build rows or live writes, and runs on a separate thread while the pool
  thread waits. The reason is memory, not scheduling: a flush allocates a document for every
  row and the storage library frees them later, many at once, and the thread that allocated
  them pays for that in its next allocations. On a pool thread those were the next search's.
  One search every 200 ms beside a load of 2 million rows into another index took 1.05 to
  1.11 ms at the median and 3.0 to 3.5 ms at the 99th percentile; with the flushes on their
  own threads, 0.53 to 0.56 ms and 1.3 ms.
- **A repair takes the writer before its place among the build rows.** Two ways the node
  could freeze were found on 2026-12-22, both waits in a circle:
  1. The repair took a place among the build rows and then asked for the writer. But a
     session lends the writer only after applying its buffer, and a build's changes in that
     buffer need a place among the build rows too. Example: two places (half of four threads),
     two indexes repairing at once, each holding a place while it waits for its writer; both
     sessions wait for a place to apply their builds' changes, and nothing moves. Now the
     repair waits for the writer first and takes its place only once the writer is lent.
  2. The tick held the list of merges it had asked for while it waited for the writer. The
     index's statistics wait for that list on a pool thread, and the session may need that
     thread before it can lend the writer. Now the list is let go during the wait.

  The cost of the first: while a repair waits for a place, holding the writer, that index's
  own writes wait too. Beside 3 million rows written and 8 searching clients, three runs each
  way, nothing changed: rows searchable after 0.55 to 0.59 s on average either way, the
  slowest 1% of searches 400 to 450 ms either way. Only four or five repair steps ran in each
  run, so a node whose build places are all busy at that moment was not measured.
- **A pattern index runs four merges at a time.** After a load the tick asks for many small
  merges at once and the repair waits for the ones running. With the one or two merges a
  writer runs by default, the repair of a late load of 6 million rows took 32 s for 21 s;
  with four it takes 21 s again.

One index of 10 million rows on 4 CPUs, before the move and after, two runs each: built from
the table in 50.4 and 49.6 s before, 49.4 and 62.0 s after (the 62 s was not explained and
did not come again); loaded through the change log in 262.9 s before, 261.8 s after. A local
benchmark, not a cluster run.

On AWS (2026-12-10), the same plan before the move and after it, one run each (runs
`a00c2c7b` and `f7dffbe6`): three indexes built at once over 10 million loaded rows, then 15
query phases.

| | Before the move | On write sessions |
|---|---|---|
| The three builds searchable, after the indexes were created | 182, 197, 212 s | 142, 157, 172 s |
| Each settled after that | 31 s | 31 s |
| Pieces in an index | 84 to 85 | 85 to 86 |
| Two-character keywords, 64 clients | 17,001 queries/s, 99th percentile 9.1 ms | 17,836 queries/s, 8.6 ms |
| A common eight-character keyword, where the index node is the limit | 10,184 queries/s | 10,111 queries/s |
| A keyword that matches nothing | 67,196 queries/s | 67,031 queries/s |
| All 15 phases, queries a second | | between 3% fewer and 9% more |

Two runs of one build differ by up to 20%, so this says the move cost nothing, not that the
builds got faster.

The load through the change log, the same day (runs `1152d6a9` before and `bf96353b` after):
the three indexes caught up 606 to 621 s after the load before the move and 546 to 576 s
after it, and the index in the table's order settled 94 s and 63 s later. That index ended
at 118 pieces where it had 80, each as narrow, and a keyword that matches nothing, which
looks into every piece, was answered 59,600 times a second for 68,500. The pieces are not the
move's doing: the load's last cut fell elsewhere, which left 128 stretches of 78,000 rows
where the other run had 160 of 62,000, and only the smaller ones fit a merge in pairs (see
[Keep each piece narrow](04-narrow-pieces.md), rule 6 and the limits).

## A build's threads at a lower priority

The queues decide which job a pool thread takes next. They do not cover the threads the
storage library starts itself to index a writer's rows. Example: four indexes being built on a
node with 4 CPUs is the pool's four threads, the writers' indexing threads and the merge
threads, all wanting the same four CPUs at one priority. The searches that still took 20 ms or more there
spent 0.3 to 2 ms working and the rest waiting for a CPU.

Since upstream's [vector-store #727](https://github.com/scylladb/vector-store/pull/727)
(2026-12-19, in the series since) the writers share the indexing threads evenly: a single
index being built gets all of them, several built at once get a few each. Before it, a writer
on write sessions had one indexing thread.

The indexing threads of an index being built now run at a lower priority (ten levels of
`nice`), so a search thread gets a CPU ahead of them. One commit after the build's last row
the index has threads of the usual priority again. The threads of an index taking live writes
are left alone: under searches that fill the CPUs they would get too little and the index
would fall behind its table.

Four builds beside the searches of a fifth index, 4 CPUs, six runs each way: the slowest 1%
of searches take 4.7 to 5.3 ms instead of 7.0 to 8.6 ms, and the builds take as long as
before. A local benchmark, not a cluster run, from before the move to write sessions.

## The evidence

A settled index of 1 million rows searched by 8 clients with 5 ms between their queries, and a
second index of 1 million rows being built, on 4 threads:

| Build rows served as | Searches, against no build | Wait for a thread | 99th percentile |
|---|---|---|---|
| live writes (before) | 25% fewer | not measured | 27 ms |
| build rows, no cap | 20% fewer | 1.5 ms | 25 to 27 ms |
| build rows, capped | 8% fewer | 0.5 ms | 18 to 21 ms |
| and the reload fix | 6 to 7% fewer | 0.18 ms | 5.3 ms |

Without a build the 99th percentile is 1.6 ms. Rows 2 to 4 are two runs each. This is a local
benchmark on a laptop, not a cluster run, from before the move to write sessions.

## Why this part is marked "working"

- **A search runs longer beside a build, by as much as the machine shares:** 33% longer where
  a search and a build thread ran on two hyperthreads of one core, 8% where each had a core of
  its own, which is what heavy memory traffic alone costs. The 8% is what to expect on a node
  whose vCPUs are whole cores.
- **On a saturated node the build pays:** it took 50 s where it took 34 s, for 11% more search
  throughput.
- **The vector index is not covered:** its writes still count as searches.
- **Upstream is discussing the same question** for the vector index, with a different answer
  ([vector-store #684](https://github.com/scylladb/vector-store/pull/684)).

## Code

| What | Where |
|---|---|
| Live writes ahead of searches, with a floor for searches | [worker.rs](../../vector-store/crates/vector-store/src/worker.rs); vector-store `8b46641` |
| The class for build rows, and its cap | vector-store `8b1789c` |
| Settings that follow a configuration reload | vector-store `ab6f434` |
| The repair taking its turn among the build rows | vector-store `40c4d3c` |
| Changes that wait in a buffer for a write session | upstream [vector-store #719](https://github.com/scylladb/vector-store/pull/719) |
| The writer lent to the repair (`Index::lock_writer`) | [tantivy/mod.rs](../../vector-store/crates/vector-store/src/tantivy/mod.rs); vector-store `0002a0c` |
| The bound on the changes that wait | vector-store `633a015` |
| A flush on a thread of its own, in a pool thread's place | vector-store `61064dd` |
| Four merges at a time for a pattern index | vector-store `4b996e8` |
| The repair's writer before its place, and the merges let go while it waits | vector-store `6562bbc`, `77eb646` |
| The two floors kept under 100% | vector-store `83e3985` |
| The lock that slept 100 ms | [tantivy/memory_directory.rs](../../vector-store/crates/vector-store/src/tantivy/memory_directory.rs); upstream [vector-store #720](https://github.com/scylladb/vector-store/pull/720) |
| A build's commits and reloads counted with its rows | vector-store `2db60ed` (commits), `48fdb96` (reloads) |
| Writes taken a batch at a time (upstream's, replaced by write sessions since) | upstream [vector-store #698](https://github.com/scylladb/vector-store/pull/698) |
| Build jobs that share one passing to the helper thread | vector-store `451794f` |
| A build's indexing threads at a lower priority | vector-store `342c13b` |
| The benchmark | vector-store `d2dd627` |
