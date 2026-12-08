# <u>Caching</u>

## 1. What is caching?

Cache is a temporary storage that keeps recently used data handy so you can get it much faster next time.

<u>ex:</u> a viral instagram post

```
                  Open post
   [User] ─────────────────────► (Cache) ─────────────► (Main database)
      ▲                             │ ▲                       │
      │          if present         │ └──── store in cache ───┘
      └─────────────────────────────┘                         │
      ▲                                                       │
      └───────────────────────────────────────────────────────┘
```

---

## 2. Why does it matter? Why not fetch from main database?

```
 Server ───────  ( Database )          Server ───────►  ( Cache )
                 ~1 millisecond                          ~100 nanoseconds
```

Time taken is roughly 10,000 × faster than disk on average.

---

## 3. Where can you cache the data?

There are few different layers where caching can live which has their own tradeoff.

1. Application level cache / External cache.
2. Database caching
3. Distributed caching
4. Web caching
5. Hardware level caching

---

## 1. External cache

```
                                         check cache
                                  ┌──────────────────────►  ( Cache )
 ┌────────┐      ┌─────────────┐  │
 │ Client │ ───► │ Application │ ◄┤
 └────────┘      │   server    │  │
                 └─────────────┘  │
                                  └──────────────────────►  ( Database )
                                    Read from DB as fallback
```

External cache is standalone cache service that your application talk over the network.

→ it scales because every application server can share same cache

---

## 2. Application Cache

```
 ┌────────┐         ┌───────────────────┐
 │ Client │ ──────► │    Application    │
 └────────┘         │      server       │
                    │   ┏━━━━━━━━━┓     │
                    │   ┃  Cache  ┃     │
                    │   ┗━━━━━━━━━┛     │
                    └───────────────────┘
```

```
                                            write to cache
 Application      Read cache      ┌───────┐ ◄────────────── ┌────────┐
   server    ───────────────────► │ Cache │                 │  Main  │
                                  │       │ ──────────────► │        │
                                  └───────┘                 └────────┘
```
