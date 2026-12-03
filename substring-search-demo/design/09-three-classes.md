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

The three numbers are settings, and they take effect without a restart.

The repair that puts fresh rows where they belong counts as build rows too. It keeps a thread
of its own, because one step holds the index's lock for most of a second, but before each such
hold it waits for a turn among the build rows, and a pool thread stays idle for as long as the
hold lasts. Before, a signal read ten times a second held the repair back whenever writes had
waited in the queue, which under a mixed load was most of the time: with 3 million rows written
beside 8 searching clients the writes now finish in 63 s instead of 98 and the median search
takes 2.9 ms instead of 6.9.

That brought a second problem into view. While the repair holds an index's lock, the writes to
that index used to wait for it on the pool threads that had taken them, until every thread was
waiting and the searches behind them: one search in a hundred took 275 ms. A write that finds
the lock held now leaves its change in a queue of the index and frees its thread at once, and
whoever holds the lock applies the queue, in order, as it lets go. The slowest 1% of searches
in the same run take 18 to 20 ms, the longest under 90 ms instead of 0.9 s, and half again as
many searches get done.

## Three things the first version got wrong

- **A row's changes must stay in one queue.** A build row that replaces an older value is a
  removal followed by an add. In different queues they could run in the wrong order.
- **Waiting must not block the others.** All kinds reach the pool through one channel, so a
  build row waiting in it for room would have held up the searches behind it. The pool now
  takes it at once and tells the sender when there is room.
- **Build rows must not take every thread.** They all need the same lock on their index, and a
  commit holds it for about 30 ms. In a quiet moment every thread took one and waited behind
  the commit, leaving none for the next search. Hence the cap at half.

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

| Four builds of 1 million rows beside searches | Builds ready in | Searches a second | 99th percentile |
|---|---|---|---|
| One passing per build job | 25-28 s | 1193-1200 | 4.6-5.1 ms |
| Jobs that travel together | 21-22 s | 1161-1168 | 4.9-5.0 ms |

## A build's threads at a lower priority

The queues decide which job a pool thread takes next. They do not cover the threads the
storage library starts itself to index a writer's rows. Example: four indexes being built on a
node with 4 CPUs is the pool's four threads, eight indexing threads and the merge threads, all
wanting the same four CPUs at one priority. The searches that still took 20 ms or more there
spent 0.3 to 2 ms working and the rest waiting for a CPU.

The indexing threads of an index being built now run at a lower priority (ten levels of
`nice`), so a search thread gets a CPU ahead of them. One commit after the build's last row
the index has threads of the usual priority again. The threads of an index taking live writes
are left alone: under searches that fill the CPUs they would get too little and the index
would fall behind its table.

Four builds beside the searches of a fifth index, 4 CPUs, six runs each way: the slowest 1%
of searches take 4.7 to 5.3 ms instead of 7.0 to 8.6 ms, and the builds take as long as
before. A local benchmark, not a cluster run.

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
benchmark on a laptop, not a cluster run.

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
| Live writes ahead of searches, with a floor for searches | [worker.rs](../../vector-store/crates/vector-store/src/worker.rs); vector-store `d44dd54` |
| The class for build rows, and its cap | vector-store `a27b78b` |
| Settings that follow a configuration reload | vector-store `7fb0857` |
| The repair taking its turn among the build rows | vector-store `c5e36d5` |
| Writes that do not wait for a held lock on a pool thread | vector-store `6d33b5a` |
| The lock that slept 100 ms | [tantivy/memory_directory.rs](../../vector-store/crates/vector-store/src/tantivy/memory_directory.rs); upstream [vector-store #720](https://github.com/scylladb/vector-store/pull/720) |
| A build's commits and reloads counted with its rows | vector-store `3187b73` (commits), `33584be` (reloads) |
| Writes taken a batch at a time (upstream's), cut into runs of one class | upstream [vector-store #698](https://github.com/scylladb/vector-store/pull/698); vector-store `a27b78b` (the runs), `bf018b3` |
| Build jobs that share one passing to the helper thread | vector-store `3e02d58` |
| A build's indexing threads at a lower priority | vector-store `5464cd9` |
| The benchmark | vector-store `725dc3e` |
