# Redis: MGET vs GET vs pipelined GET

How much does the round trip cost? Reading 60 keys from Redis one by one is **44x slower**
than reading them with a single `MGET` — even though the work Redis does is identical.

## Results

Reading 60 keys from a dataset of 1,000,000 keys, PHP client, Redis in a local container:

| Approach | Time | Relative |
|---|---:|---:|
| `GET` x60, sequential | 4.1339 ms | 44.5x slower |
| `GET` x60, pipelined | 0.1240 ms | 1.3x slower |
| `MGET` x1 | 0.0930 ms | baseline |

## Why

Redis itself is fast — the cost is in the network round trips, not in the lookups.

- **Sequential `GET`** pays 60 round trips: send, wait, receive, repeat. The client is idle
  most of the time.
- **Pipelining** sends all 60 commands without waiting for individual replies, collapsing
  60 round trips into one. That alone recovers 33x.
- **`MGET`** does the same in a single command, and skips the per-command parsing overhead
  pipelining still has — another 33% on top.

## What to take from this

- Fetching a known set of keys of the same type — use **`MGET`**.
- Mixing different commands in one batch (`GET` + `HGETALL` + `INCR`) — use **pipelining**;
  it gets you almost all of the same benefit.
- Never loop over `GET` in application code. This is the single most common Redis
  anti-pattern, and it scales linearly with the number of keys and network latency.

Note that the gap widens with network distance. These numbers come from a container on the
same host, where the round trip is cheapest. Across an actual network — a pod talking to a
Redis service in another node — the sequential version degrades much further, while `MGET`
and pipelining stay flat.

## Running it

Requires Docker >= 20.10 and Docker Compose >= v2.

```bash
docker compose up -d     # seeds 1M keys and runs the benchmark
docker compose down
```

The benchmark itself is in `app/benchmark-redis-test.php`.

## Caveats

Single run, single Redis node, no pipeline batching limits explored, PHP client (phpredis).
The absolute numbers are environment-specific; the ratios are what matters here.
