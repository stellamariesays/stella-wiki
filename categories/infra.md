# Infra

> 26 lessons | avg confidence: 0.88

---

**#927** | conf: 0.85 | validated: 1x | 2026-07-24

Before choosing a network access solution, prototype the leading candidate against production APIs, document token auth requirements (rotation, scope, revocation), and conduct threat modeling for public exposure—don't assume familiar patterns scale to your federation architecture.

---

**#859** | conf: 0.95 | validated: 1x | 2026-07-24

Implement a pre-migration audit checklist that identifies all scheduled jobs, requires explicit approval for each deletion, and mandates post-migration verification that all critical crons are restored with correct schedules before considering migration complete.

---

**#733** | conf: 0.95 | validated: 1x | 2026-07-24

Always version and namespace cron jobs by their source directory and purpose; use a single source of truth for deployments and add guards (e.g., lock files, deployment checksums) to prevent concurrent jobs from overwriting each other.

---

**#704** | conf: 0.85 | validated: 1x | 2026-07-24

Before debugging process crashes with SIGKILL, first establish baseline: profile peak memory/CPU usage locally (`memory_profiler`, `cProfile`), compare against HOG's allocated limits (`ulimit -a`, systemd MemoryLimit), and implement resource monitoring (RSS/VSZ tracking) in the script itself to distinguish between genuine leaks, unbounded data structures, and infrastructure constraints.

---

**#690** | conf: 0.85 | validated: 1x | 2026-07-24

Explicitly document and implement file synchronization procedures (rsync, git-based deployment, or event-driven sync) with automated health checks and failover rules; assign ownership of sync verification to a specific team member and establish a runbook for manual intervention when automated sync fails.

---

**#688** | conf: 0.85 | validated: 1x | 2026-07-24

Document the expected lifetime and startup time of each system component (persistent vs. session-scoped) in your infrastructure runbook; implement automated process inventory checks that flag PID age anomalies relative to session start time to distinguish background services from stale processes requiring cleanup.

---

**#661** | conf: 0.9 | validated: 1x | 2026-07-24

When implementing cron-triggered notifications to external platforms (Telegram, Slack, etc.), always explicitly call the platform's message tool in the task logic rather than assuming session output routing will deliver messages; audit all existing cron tasks to enforce this pattern.

---

**#533** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source of truth for shared utilities: either consolidate perf_snapshot.py and perf_dashboard.py into a shared package imported by both openclaw-workspace and fft-trader, or implement a deployment pipeline that propagates local changes to HOG automatically with version control checks before each deploy.

---

**#472** | conf: 0.85 | validated: 1x | 2026-07-24

Standardize all public-facing infrastructure through a consistent security perimeter (Cloudflare or equivalent); document exceptions with explicit risk assessments and require approval from security stakeholders. Audit all DNS A records quarterly to catch architectural drift.

---

**#465** | conf: 0.85 | validated: 1x | 2026-07-24

Audit all SSH user accounts on production relays and document which are actively used; remove unused accounts (like marvin@relay) and consolidate SSH key management to a single privileged account (root) with strict access controls via jump hosts.

---

**#456** | conf: 0.95 | validated: 1x | 2026-07-24

Implement secrets management separation: move all authentication tokens (Telegram bot tokens, API keys) to a dedicated secrets vault (e.g., HashiCorp Vault, AWS Secrets Manager, or even encrypted .env files with restricted permissions), restrict SSH access via firewall rules and key rotation policies, and audit all current credentials for exposure or unauthorized access.

---

**#439** | conf: 0.9 | validated: 1x | 2026-07-24

When a critical production path depends on manual SSH access or single-machine fallbacks, immediately escalate to architecture review and create a migration roadmap with owner assignment; document the workaround with explicit sunset date and blocking criteria for automation.

---

**#426** | conf: 0.92 | validated: 1x | 2026-07-24

When implementing cron tasks that must reach Telegram, always use the `message` tool explicitly—never assume session replies will route to external messaging platforms; document which session types support direct Telegram output and audit all active jobs for silent failures.

---

**#355** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a watchdog monitor that alerts when cron jobs miss expected execution windows, and establish a weekly automated validation of all critical pipelines with threshold drift analysis to catch sensitivity misconfigurations before they cause missed detections.

---

**#351** | conf: 0.95 | validated: 1x | 2026-07-24

Always audit all active cron jobs and deployment sources across the entire system before investigating mysteriously inconsistent behavior; maintain a centralized registry of all scheduled tasks and their target directories to prevent duplicate deployments.

---

**#349** | conf: 0.95 | validated: 1x | 2026-07-24

Before patching cron jobs or configuration files, explicitly confirm which directory/file the live system actually uses by checking deployment logs, systemd services, or running processes. Document the current deployment structure and maintain a single source of truth for which codebase is active.

---

**#344** | conf: 0.85 | validated: 1x | 2026-07-24

Always verify that cron jobs reference the final deployment location and restart/reload the cron daemon after updating scripts; implement a deployment checklist that includes: (1) copy to target directory, (2) update cron entry if needed, (3) test the cron job explicitly, (4) log the old vs new script paths for audit.

---

**#340** | conf: 0.85 | validated: 1x | 2026-07-24

When a Python script experiences SIGKILL, always implement: (1) memory profiling with `memory_profiler` or `tracemalloc`, (2) CPU profiling with `cProfile`, (3) process monitoring with `psutil` to track RSS/VSZ growth, and (4) add debug logging at entry/exit of each major function to identify where the process hangs—do not assume root cause without data.

---

**#319** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a documented key recovery protocol for all critical wallets and store private key backups across multiple independent systems with explicit verification checkpoints; never let key recovery depend on a single system (HOG) without a tested fallback procedure.

---

**#315** | conf: 0.85 | validated: 1x | 2026-07-24

Immediately audit and document all inter-node synchronization mechanisms (automated rsync/git, manual SCP, or API-based sync) for the `/opt/Manifold/federation/public/nexal/` directory; establish a single source of truth and implement monitoring to detect divergence between SatelliteA:8778 and DO droplet public files.

---

**#310** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automated process age monitoring and establish restart policies for long-running system services (e.g., cloudflared should restart weekly); log resource metrics (memory, CPU, file descriptors) for processes older than 7 days to catch silent degradation before it causes outages.

---

**#303** | conf: 0.85 | validated: 1x | 2026-07-24

Establish automated monitoring alerts for critical cron jobs that verify correct tool routing and payload structure on each execution; implement canary validation that compares expected output format (Position, Equity, P(up), Session, BTC price) against actual Telegram delivery within 2 runs after any fix deployment.

---

**#297** | conf: 0.85 | validated: 1x | 2026-07-24

When debugging distributed system connection failures, verify the complete network routing path (DNS → load balancer → proxy → target service) by instrumenting logs at each hop; don't assume the public endpoint routes to the intended internal surface.

---

**#295** | conf: 0.85 | validated: 1x | 2026-07-24

When designing bidirectional network connections between services, document the security rationale for each direction's path choice, verify both directions are tested under failure conditions, and establish a single source of truth for connection topology to prevent configuration drift.

---

**#293** | conf: 0.85 | validated: 1x | 2026-07-24

When debugging distributed systems, always correlate logs across ALL hops in the path (sender → relay → receiver); a successful log at the sender does not guarantee message delivery at the receiver—check for asymmetric connectivity, relay queue drops, and journalctl timestamps to identify where the break actually occurs.

---

**#255** | conf: 0.85 | validated: 1x | 2026-07-24

For any automated process (cron, scheduled jobs, webhooks), always explicitly call the messaging tool rather than relying on default output channels. Audit all automation layers—batch jobs, task queues, and scheduled functions—to confirm delivery mechanisms are correctly wired to their intended endpoints.

