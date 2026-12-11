```text
.........KK...
........KRRK..
.......KRDRK..
......KPBRK...
.....KWPBK....
....KWGWK.....
...KLGWK......
...KMLK.......
...KGK........
..KK..........
```

Roost is a small, distributed database that stores your data in many tiny databases called spaces. Each space lives in memory while it is in use, is kept on disk on several servers when it is not, and can move freely between servers. The goal is a database that is easy to run, easy to reason about, and fast.

## Why this project exists

Caches like Redis are fast because everything lives in memory, but your data must fit in RAM. Databases like Postgres and MySQL keep data safely on disk, but every request becomes a network trip and scaling them is hard work. Roost aims for the space in between: as fast as a cache, as safe as a real database, and as simple as starting the same binary on one server or a few. It needs no other services: storage, replication and agreement between servers are all built into Roost itself.

## The core idea

A space holds everything that belongs to one thing, such as one user, one team or one document, and is a complete little database with its own tables and indexes. Each space is owned by exactly one server at a time. While active, its data lives in the owner's memory, and every change is copied to the other servers holding the space and confirmed once a majority have it on disk. An unused space is put to sleep and costs almost nothing until it is needed again.

```js
const team = db.space("team-maintainers")   // the space for one team

await team.put("members", "dbuser", {       // stored in team-maintainers
  name: "dbuser",
  role: "owner",
})

const all = await team.scan("members")       // only this team's data
```
There is no shared table that every request fights over. A busy team never slows down another team.

## How Roost is built

Roost is written in Go and ships as a single binary with no outside dependencies. It runs on a single server, or as a fleet where you add servers by pointing a new process at any running one.

In a fleet, a small group of servers uses Raft, built into Roost, to agree on which server owns each space. Every ownership change gets a new epoch number, so two servers can never change the same space at the same time. If a server dies, its spaces move to servers that already hold a copy.

Roost has its own storage engine: each active space is kept in memory as plain maps and indexes, backed by an append-only log and periodic snapshots. Time, network and disk are hidden behind small interfaces, so the whole fleet can run in a simulator that injects failures, and every failure can be replayed from a single seed.

## Building and running

You need Go 1.27 or newer. The build tool produces a static binary in `dist/`.

```sh
go run ./tools/build        # build dist/roost for this machine
go run ./tools/build -all   # build for darwin and linux, amd64 and arm64
```

Then run it:

```sh
./dist/roost serve     # start Roost
./dist/roost version   # print the version
./dist/roost stop      # stop running Roost instances
```

Settings will live in `~/roost.json`, with defaults in [etc/default.json](etc/default.json). Right now `serve` only prints a welcome message.

## Using Roost from web apps

The official client is planned on npm and should work in Node.js, Bun, Deno and edge runtimes, with TypeScript types included.

```sh
npm install roost
```

```js
import { connect } from "roost"

const db = connect("https://roost.internal")
```

## **Inspiration**

Roost is inspired by [celld](https://github.com/denoland/celld) from Deno and by Cloudflare Durable Objects. Unlike them, Roost owns the whole implementation: its own API, storage engine, replication and consensus, with no dependency on SQLite, object storage or an external coordinator.

## **Project status**

Roost is in the design phase. Nothing is stable yet.

## **Contributing**

Ideas, questions and criticism of the ownership and durability rules are especially welcome, since getting those rules right is the most important part of the project.

## **License**

Roost is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
