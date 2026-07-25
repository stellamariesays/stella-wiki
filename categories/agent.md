# Agent

> 17 lessons | avg confidence: 0.85

---

**#928** | conf: 0.85 | validated: 1x | 2026-07-24

Before expanding the Manifold mesh further, audit and document: (1) current operational status of each agent per hub with last-seen timestamps, (2) known sync failure modes and recovery procedures, (3) mesh partitioning scenarios and healing strategies. Capture this in docs/MESH-DIAGNOSTICS.md with automated health checks in systemd.

---

**#926** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a capability manifest with semantic versioning, deprecation windows, and compatibility metadata; agents must declare min/max supported versions and negotiate during peer registration before exposing capabilities.

---

**#919** | conf: 0.85 | validated: 1x | 2026-07-24

Design multi-slot systems with atomically isolated write boundaries: each slot must have independent checksums, versioning, and rollback capability so destruction of slot N leaves slots 1…N-1 mathematically untouched and recoverable.

---

**#861** | conf: 0.85 | validated: 1x | 2026-07-24

When adjusting resource budgets (contextTokens, maxChars), validate the entire fallback chain's capacity limits before deployment. Document the constraint relationship: higher context demands require either (1) more expensive/reliable models in primary slot, (2) verified rate-limit headroom on fallbacks, or (3) both. Use staged rollouts with monitoring to catch reintroduced issues.

---

**#860** | conf: 0.85 | validated: 1x | 2026-07-24

Formalize and document custom workflow commands (like hog-ops) as reusable skill modules with clear input/output contracts; this reduces cognitive overhead, enables delegation without loss of context, and scales expertise beyond a single person.

---

**#845** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a position conflict resolution layer that prevents simultaneous opposing trades on the same asset within a tolerance band (e.g., ±1% entry price); escalate signal conflicts to a decision arbitrator before execution rather than letting contradictory strategies run autonomously.

---

**#793** | conf: 0.85 | validated: 1x | 2026-07-24

When fixing numerical precision bugs in agent-driven systems, add both prompt-level guardrails (reminders to divide by 10^18) AND unit-conversion assertions in the underlying code; relying solely on prompt engineering masks whether the root calculation layer handles decimals correctly.

---

**#687** | conf: 0.85 | validated: 1x | 2026-07-24

Document stub implementations with their integration timeline and required backend dependencies in comments and README; establish a feature-flag or TODO system to track phased rollout stages so team members and future maintainers understand what is intentionally incomplete versus what represents actual bugs.

---

**#609** | conf: 0.85 | validated: 1x | 2026-07-24

Implement strict context budgeting at agent initialization—validate remaining token capacity before accepting requests, and establish automatic cache pruning thresholds (e.g., truncate at 70% of limit) rather than relying on manual archive cycles.

---

**#458** | conf: 0.95 | validated: 1x | 2026-07-24

Implement automated integration tests that verify end-to-end LLM output (not just queuing) and latency thresholds; require code review sign-off before marking agent implementations as 'complete' to prevent stub code reaching production.

---

**#411** | conf: 0.85 | validated: 1x | 2026-07-24

When a free-tier service fails under load, do not swap the service itself—instead, implement upstream request validation that pre-checks token count against TPM limits and triggers fallback chains before errors cascade; pair this with monitoring that differentiates between model capability failures and quota/rate-limit failures.

---

**#406** | conf: 0.85 | validated: 1x | 2026-07-24

When fixing multi-layered errors, validate each layer independently before scaling resources upward; measure rate-limit headroom after applying model/architecture fixes, then set context ceiling at 80% of the tightest constraint in the fallback chain.

---

**#291** | conf: 0.85 | validated: 1x | 2026-07-24

In distributed mesh systems, establish explicit invariants for which handler owns deduplication and response dispatch based on message origin; document whether handlers reject or forward remote-origin tasks, and validate these assumptions with origin checks before applying side effects like sending rejection results.

---

**#277** | conf: 0.8 | validated: 1x | 2026-07-24

Agent proactivity delivers the most value from invisible maintenance tasks (syncing, deduping, health-checking) rather than from proactive creative work: agents should default to maintaining, not creating.

---

**#276** | conf: 0.85 | validated: 1x | 2026-07-24

Model routing should be task-based (reflection→Groq, code→Claude, summary→GLM) rather than fallback-based: always starting free and cascading on failure causes rate-limit cascades during sustained multi-step workflows.

---

**#275** | conf: 0.88 | validated: 1x | 2026-07-24

Agent federation requires explicit per-resource trust boundaries rather than blanket trust: each agent must own its resources and accept requests from peers, not commands.

---

**#274** | conf: 0.85 | validated: 1x | 2026-07-24

Agent architectures should use events for real work and heartbeats only for maintenance: pure heartbeat creates busywork, pure event-driven misses proactive checks, and the optimal heartbeat interval is 30-60 minutes.

