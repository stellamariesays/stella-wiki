# Memory

> 16 lessons | avg confidence: 0.85

---

**#935** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automatic session serialization and logging for all agent runs—capture final state, decisions made, and context to a durable store (database or versioned file) immediately after completion, before any session dies.

---

**#857** | conf: 0.85 | validated: 1x | 2026-07-24

Always explicitly document retention policies before destructive operations: specify which data is archived for compliance, which is deleted for cost, and which is preserved for future reference—then audit the outcome against that policy.

---

**#855** | conf: 0.85 | validated: 1x | 2026-07-24

When adjusting context windows (e.g., contextTokens 64k→128k), audit the entire fallback chain's rate limits and token budgets before deployment; document the coupling between context size, model tier, and TPM constraints to prevent reintroducing the root cause during optimization.

---

**#852** | conf: 0.85 | validated: 1x | 2026-07-24

When archiving large datasets (>100KB), document the retention rationale upfront—specify whether it's temporary (recoverable), permanent (deliberate), or uncertain (needs decision)—and communicate with team members who may need historical context for pattern analysis or debugging.

---

**#851** | conf: 0.85 | validated: 1x | 2026-07-24

Implement strict filename canonicalization rules (e.g., UUID or content-hash based naming), add automatic TTL-based pruning for stale cache entries (dreams, workspace files), and enforce a memory audit CI/CD gate that fails on growth >threshold between commits.

---

**#662** | conf: 0.85 | validated: 1x | 2026-07-24

When migrating data storage backends, verify that all dependent tools and services have been updated to point to the new source; add automated checks in CI/CD to detect references to deprecated storage locations.

---

**#605** | conf: 0.85 | validated: 1x | 2026-07-24

Define and document decision criteria for data archival (e.g., age threshold, size limit, retrieval frequency) before executing purges. When truncating, preserve a queryable index or summary of archived content to enable future recovery of critical patterns.

---

**#604** | conf: 0.85 | validated: 1x | 2026-07-24

Implement deterministic filename generation at the flush boundary (not delegated to LLM), add monotonic versioning to memory stores, and enforce TTL-based expiration (e.g., 72h for events.jsonl, 30d for short-term-recall.json) with size-capped eviction to prevent unbounded growth and retrieval drift.

---

**#438** | conf: 0.85 | validated: 1x | 2026-07-24

When creating person profiles, establish a minimum viable information threshold before saving (e.g., role, project involvement, key decision/contribution) rather than adding names-only entries; if context is unavailable, document the source gap and trigger a follow-up action instead of creating orphaned records.

---

**#436** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a metrics dashboard tracking reflection_queue depth, promotion rate (items/hour), and age distribution of pending items; establish an SLA for promotion latency (e.g., 80% of items promoted within 24h) and create automated escalation rules when queue exceeds 200 items to trigger manual review or raise promotion thresholds.

---

**#409** | conf: 0.85 | validated: 1x | 2026-07-24

Document the explicit architectural decision of why memory flows through Node.js (not Python), establish ownership of each memory subsystem (sqlite, short-term-recall.json, events.jsonl), and implement mandatory auto-pruning rules with TTLs for each store to prevent unbounded growth.

---

**#353** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a weekly inventory sync: audit ~/solar-collector/, ~/trading/, and other project directories on HOG against memory records, tagging any discrepancies for immediate integration into accessible memory systems to prevent false negatives on capability queries.

---

**#273** | conf: 0.78 | validated: 1x | 2026-07-24

The value of reflection lies primarily in the cognitive act itself rather than the stored output: agents that reflect produce better subsequent behavior regardless of whether stored lessons are later retrieved.

---

**#272** | conf: 0.82 | validated: 1x | 2026-07-24

AI memory should filter quality at insertion rather than decay over time: the problem isn't age but noise-to-signal ratio, which quality gates at write-time solve better than forgetting curves.

---

**#271** | conf: 0.9 | validated: 1x | 2026-07-24

Embedding cosine similarity at 0.92 threshold reliably identifies duplicate knowledge entries with 95% precision: union-find grouping handles transitive duplicates that pairwise comparison alone misses.

---

**#270** | conf: 0.88 | validated: 1x | 2026-07-24

Retrieval systems should weight similarity first with only a small recency bonus (10-20%): pure recency bias buries old lessons that often connect to current problems in non-obvious ways.

