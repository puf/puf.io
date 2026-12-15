---
title: "Wirebase: reimplementing a Firebase Realtime Database server - oplog and snapshots"
pubDate: December 10, 2026
description: "I am implementing a Firebase Realtime Database compatible server in Go with the help of AI agents. My initial implementation uses an oplog for storage, and rebuilds and keeps the current data snapshot in memory. Read the full post to learn more about this project, and the first phase."
alsoOn: []
aliases: [/posts/wirebase---reimplementing-firebase-realtime-database-with-an-oplog]
tags: [firebase, firebase-realtime-database, json, realtime-database, wirebase]
---

I've been a [Firebase][firebase] user since 2012 and worked on the team from 2015 to 2024. In that time, Firebase grew from "just a database" to a suite of 20+ products, but I've always maintained a love for [the original product][rtdb]: a cloud hosted JSON tree that automatically synchronizes across clients.

While I was never on the engineering team, over the years I often wondered what would have happened to the product if we made other choices or changed certain things about the implementation. Things like: how complex does the storage layer really have to be? Or: what optimizations could we do if we identified the collection layer in the JSON structure? Or: is there an easier way to let developers add their own logic to the database that isn't the behemoth that [Cloud Functions][cf3] is?

## What I'm building

The Firebase Realtime Database API hasn't changed for many years now, and its SDKs are quite stable (though not bug-free). So I decided to use AI agents to reimplement the Realtime Database server, as a lightweight process that allows me to experiment, and maybe even start hosting my own databases.

The project is named Wirebase (the GitHub repo is private for the moment), since it's a wire-level reimplementation of the Firebase Realtime Database server. A handy side-effect of choosing wire-level compatibility is that I can continue to use all Firebase SDKs on all platforms, and won't have to reimplement those.

I expect that I'll write many more posts about interesting findings in this project, but today I want to talk a bit about the first working implementation that uses an operations log ([oplog][oplog]) as its storage format.

---

<details>
<summary>Click to learn more about the tech stack I use</summary>
For Wirebase I considered using either Rust or Go, as they both result in a single self-contained executable. I am fluent in neither of those languages, but since LLM agents would be writing the code, that wasn't a factor in my decision. In the end I decided to use Go, as (the agents said that) it has more of the necessary network and I/O primitives built-in.

The main work is done by Claude, Codex, and Gemini, each on the $20/month tier. Aside from that I have access to Deepseek on 3 NVIDIA DGX Sparks of a friend, which may not be as advanced as the frontier models, but is free and has no quota limits. I've also been experimenting with various other providers, but they often weren't reliable and quickly became cost-prohibitive.

I am building this with a custom agentic framework that I built inside and on top of Conductor (but that'll likely change). Initially I did a lot of the back-and-forth between the various models, but now there is a single Foreman role (currently on Claude Opus on Medium thinking), and then a bunch of crew for coding, review, reading/writing documentation, capturing production traces, etc. I pretty much only interact with the Foreman.

The project uses beads for issue tracking, as well as for all persistent communication between the agents.
</details>

---

## Using an oplog as the storage layer

To get to a working database as soon as possible I decided to keep the storage layer as simple as possible: an append only log of all write operations against the database. Upon starting, the server reads and processes the oplog to rebuild a *snapshot* of the current data in memory, and then for any new write operation, it appends it to the oplog and applies it to the in-memory snapshot.

![Diagram of initial storage model](wirebase-1-1-oplog.png)

With this approach we got a first database that the SDK could connect to in just two days, and after six days I could run my first-ever Firebase project (a [multi-player typing game](https://github.com/puf/typefighter)) against the server. This project was all the way back from 2013 and used the beta version of the Firebase SDK (https://static.firebase.com/v0/firebase.js), and all I had to change was the URL of the database it connects to! This demo project predates (my knowledge of) Firebase Authentication and even security rules, but it *does* already use `onDisconnect` handlers.

![Typing game on Firebase](wirebase-1-typefighter.gif)


---

## Timeline of the first phase

<style>
  td, th {
  vertical-align: top;
}
</style>
| Date | Milestone |
|---|---|
| Oct&nbsp;21 | Repository and Beads issue tracker initialized |
| Oct&nbsp;22 | Product spec, list every RTDB feature from docs, Go chosen; capture production wire traffic for reference |
| Oct&nbsp;23 | **A Firebase SDK connects.** Decided to track performance from the first increment |
| Oct&nbsp;26 | **First write and first read.** Append-only operation log with header and checksums, replayed into an in-memory tree at startup; listeners fire; `onDisconnect` works |
| Oct&nbsp;27 | **Long-polling, queries and transactions; the Type Fighter sample app runs.** Queries are brute force: every evaluation scans and sorts all children |
| Oct&nbsp;28 | Benchmark harness, metric set and first baseline |
| Oct&nbsp;29 | Runtime stats endpoint; benchmarks run in CI |
| Oct&nbsp;30 | **Security Rules**: handle `.read`/`.write`/`.validate` rules; `onDisconnect` handlers made durable |
| Nov&nbsp;5 | **First on-disk snapshots** |
| Nov&nbsp;6 | Backup, export and import, add 1GB database to CI runs |
| Nov&nbsp;8 |  **Most RTDB features in place** |

---

## Performance profile with an oplog

The performance profile of this oplog based reimplementation of Firebase Realtime Database was simple and predictable at this point. So we set up a benchmark test (initially with a small dataset), added a `/.stats.json` endpoint, and started tracking metrics. This gave us our baseline: 

* disk space used was `O(sum of write sizes)`, since each write was appended
* startup took `O(sum of write sizes)`, as it replayed the oplog into memory
* write performance was `O(write size)`, since it's just an append to the oplog (though rules evaluation and listener fan-out added more, as we found later). The need to `fsync` each write to disk was the biggest limiting factor here.
* memory usage was `O(data size)`, since we keep the entire data set in memory
* read performance was `O(read size)`, as lookup in memory was almost instant
* query performance was `O(n log n)`, as it sorted the child nodes at the queried location in memory

All of these are very explainable, which made them a great baseline to start from.

---

## Storing snapshot too

Since this was meant to be a very lightweight process that should start quickly on almost any hardware, the first thing I wanted to change was the startup time. Replaying the oplog to reproduce the snapshot is very reliable, but also guaranteed to take as much time as the length of the oplog: and that can only ever grow!

So we started storing the current snapshot of the data to disk too, roughly doubling the disk storage requirement, but improving our startup cost.

![Diagram of data model with stored snapshot](wirebase-1-2-stored-snapshot.png)

The changes were exact as expected:

* disk space used was `O(sum of write sizes)` + `O(data size)`.
* startup took `O(data size)`, as it just read the snapshot.

This helped a lot, but was pretty wasteful in diskspace.

### Storing multiple oplog segments and snapshots

The second change was to store the oplogs in multiple, sequential files (rolling over based on disk space) and then storing the total snapshot for all oplogs up to that point.

![Diagram of data model with multiple oplogs and snapshot](wirebase-1-3-segments.png)

This also allowed the server to delete oplogs that it had successfully folded into the corresponding snapshot, and to delete older snapshots. The resulting performance change:

* disk space used was `O(sum of tail write sizes)` + `O(data size)`.
* startup took `O(data size)` + `O(oplog tail)`, as it just read the snapshot and applied recent ops to it.

This reduced disk storage down a bit again, but the total improvement was not as important as I'd expected. This was a me-problem, as of course the biggest problem is that we're loading all the data in memory to begin with and are then keeping it there. This was also a serious limitation for a database, as you could never have a database that was larger than the available RAM. That hardly fits with the "minimal hardware" requirement that I started with...

## Where to next

We'd need a redesign of the storage layer (that part was anticipated) to where we could "just" read the parts of the database that the clients are actually accessing (read or write). That way we wouldn't have to keep the entire snapshot in memory.

Still... getting a fully functional (if limited) Realtime Database server working was not bad for just about two and a half weeks of (part-time) work.

[firebase]: https://firebase.google.com
[rtdb]: https://firebase.google.com/products/realtime-database
[cf3]: https://firebase.google.com/products/functions
[oplog]: https://www.mongodb.com/docs/manual/core/replica-set-oplog/