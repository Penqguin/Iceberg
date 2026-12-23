# ADR-0001: Request cache stays on the Workers Cache API

**Status**: accepted · October 2026 · rationale strengthened October 2026

## Context

The request cache (`src/cache.rs`) is a deep module: key derivation lives inside it
and storage is swappable at the `CacheStore` seam. An R2-backed adapter was
attempted once before (commit `9fac549`) and reverted (commit `8fab3c0`), which is
why the seam was built deliberately rather than assumed away.

## Decision

Keep a single runtime adapter: the Workers Cache API (`WorkersCache`). Do not add
an R2 adapter now.

## Rationale

- The Cache API does the job. The cron warmer (self-limiting via a warm check) plus
  a 300s edge TTL keeps whitelisted profiles continuously warm without paying for
  storage or keys.
- R2's advantage — persistence across deploys — has not shown up as a need. A
  deploy leaves a cold cache for a few minutes; the warmer refills it within one
  cron cycle.
- One adapter means the hinge is hypothetical for storage. The interface was worth
  *building* (the faster key divergence it prevents is a live bug class); the
  second adapter is not yet worth *feeding*.

## Consequences

- Deploys produce a short all-MISS window until the warmer runs.
- If edge-cache persistence ever becomes a requirement (e.g. deploy churn forcing
  repeated warm-fetching for many users), revisit and add an R2 adapter at the
  existing seam — no pipeline changes required.

## Reconsidered (2026-10-31)

The question was re-raised: "would an R2 bucket make responses faster, and can we
guarantee the R2 free tier?" Answer: no, and yes — neither margin is large enough
to reopen.

- **Latency.** R2 only touches the MISS-turned-GitHub path; the HIT path served by
  the Cache API comes from the edge colo nearest the caller, which an R2 read from
  the bucket's single home region cannot match (equal at best, worse for callers
  outside that region). R2's benefit is *durability across deploys*, not speed —
  and the warmer already amortizes the deploy cold-start to one cron cycle.
- **Free-tier guarantee.** R2 has no hard spend cap (billing notifications only),
  so the guarantee must be architectural: writes gated to real GitHub-backed
  fetches (TTL 3600s ⇒ ~730 Class A ops/month per profile), reads gated to edge
  misses (Class B), storage bounded by lifecycle rules. That arithmetic would have
  stayed comfortably inside the free tier — but the same arithmetic applies to the
  Workers free-plan request limit, which trips long before R2 ops would, so the
  free tier was buying durability we don't currently sell.

Both margins are real but small; neither changes the original premise. Do not
re-propose an R2 adapter until edge-cache persistence becomes an explicit
requirement.
