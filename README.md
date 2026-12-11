# Priyanshu Raj

Backend engineer — TypeScript / Node, Redis, PostgreSQL, C++.
Codeforces **Expert (1825)** · CodeChef **5-star** · ICPC 2025 regionalist.

I care about the failure path: what happens when a provider rate-limits you, when two
workers race for the same lock, or when a client aborts mid-stream.

## Three things worth opening

### [LLM Gateway](https://github.com/NeverSpot/ultimate_free_AI_API) — TypeScript, Fastify, PostgreSQL, Redis
An OpenAI-compatible endpoint that pools 21 providers' free-tier keys behind one base URL.
Quotas are discovered at runtime and held in a Redis Lua ledger; a 429 parks that key until
`Retry-After`; a circuit breaker opens on 5xx/timeout; streams fail over only before the first
token. 88 test files, 2 CI workflows. → [live](https://ultimate-free-ai-web.vercel.app)

### [Carrot on Cloud](https://github.com/NeverSpot/carrot-on-cloud) — Node, Express, MySQL, Redis, Nginx
A server-side upgrade of the 160★ [Carrot](https://github.com/meooow25/carrot) extension. Carrot
recomputes the whole contest inside every browser; this recomputes it once per 5-minute window and
returns only the handles each client can see — **13.2 MB of standings becomes 12 KB (99.91%)**.
Deltas come from one FFT pass (40,000 contestants in 160 ms), ratings are pre-fetched by an
18:00 IST cron, and a Redis `NX` lock keeps exactly one worker recomputing. 26 tests, CI.
→ [live](https://carrot-on-cloud.vercel.app)

### [URL Shortener](https://github.com/NeverSpot/URL-shortener-) — TypeScript, Express, MongoDB, Redis
Cache-aside reads with write-through on mutation, collision-free Base62 over Redis `INCR`
(3.5 trillion-URL namespace), and Strategy + tsyringe so encoding or storage swaps out without
touching business logic. → [live](https://url-shortener-mhp8.onrender.com)

## Numbers I can defend

| Claim | How it was measured |
| --- | --- |
| 13.2 MB → 12 KB per client | `contest.standings` for contest 1999 (15,960 rows, 13,245,298 bytes) vs the 100-handle slice the server returns |
| 40,000-contestant recomputation in 160ms | `node bench/rating.bench.js` in `carrot-on-cloud`, median of 3 runs, single core |
| 26 tests, zero dependencies | `npm test` → `node --test`, Node 20/22 in CI |

## Elsewhere

Codeforces [NeverSpot](https://codeforces.com/profile/NeverSpot) · CodeChef [NeverSpot](https://www.codechef.com/users/NeverSpot)
