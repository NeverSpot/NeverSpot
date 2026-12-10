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
Contest analytics for 40K+ Codeforces participants. One shared computation per contest instead
of one per client, elected by a Redis `NX` lock, so a 5-minute window costs a single
recalculation. Rating deltas use FFT-based seeding: **10,000 contestants 37s → 13ms**.
→ [live](https://carrot-on-cloud.vercel.app)

### [URL Shortener](https://github.com/NeverSpot/URL-shortener-) — TypeScript, Express, MongoDB, Redis
Cache-aside reads with write-through on mutation, collision-free Base62 over Redis `INCR`
(3.5 trillion-URL namespace), and Strategy + tsyringe so encoding or storage swaps out without
touching business logic. → [live](https://url-shortener-mhp8.onrender.com)

## Numbers I can defend

| Claim | How it was measured |
| --- | --- |
| 10k-contestant deltas in 13ms (from 37s) | `node bench/rating.bench.js` in `carrot-on-cloud` — pairwise seed vs FFT seed, median of 3 runs, single core |
| 40,000-contestant contest in 160ms | same harness, deltas + performance |
| 26 tests, zero dependencies | `npm test` → `node --test`, Node 20/22 in CI |

## Elsewhere

Codeforces [NeverSpot](https://codeforces.com/profile/NeverSpot) · CodeChef [NeverSpot](https://www.codechef.com/users/NeverSpot)
