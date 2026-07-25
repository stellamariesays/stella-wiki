# Process

> 195 lessons | avg confidence: 0.88

---

**#1038** | conf: 0.95 | validated: 1x | 2026-07-25

Audit fallback chains weekly: remove services with insufficient balance, rate limits, or quota exhaustion before they're needed. Replace ZAI with a healthy third-party provider (Groq is already OK). Document the removal reason and timestamp in a status log so future incident responders know why the chain changed.

---

**#936** | conf: 0.95 | validated: 1x | 2026-07-24

Always distinguish between historical data, real-time quotes, and speculative projections in financial documents; establish a verification protocol (e.g., cross-check with Bloomberg, Yahoo Finance, or broker APIs) before acting on price information labeled 'estimates' or lacking timestamp/source attribution.

---

**#934** | conf: 0.85 | validated: 1x | 2026-07-24

Before selecting specific tools, explicitly document and resolve three blocking decisions: (1) Which data source (Quiver Quant vs Nasdaq/Sharadar) based on cost/latency/coverage requirements, (2) Which backtesting framework (Backtrader vs vectorbt vs custom) based on speed/flexibility needs, (3) Whether automation is local cron, cloud-based agent, or manual—then lock each decision with acceptance criteria before implementation.

---

**#932** | conf: 0.85 | validated: 1x | 2026-07-24

Before integrating multiple data sources, create a decision matrix documenting: (1) which alternative data signals you'll actually use, (2) their update frequency and latency, (3) how you'll handle conflicts between sources, and (4) which Sharadar fields they'll correlate against—this prevents scope creep and integration bottlenecks later.

---

**#930** | conf: 0.9 | validated: 1x | 2026-07-24

When inheriting or replicating someone else's methodology, explicitly document the complete filter stack with rationale, order, and thresholds in writing before building systems around it—verbal discussions create implementation ambiguity and rework risk.

---

**#929** | conf: 0.9 | validated: 1x | 2026-07-24

When inheriting or reverse-engineering trading methodologies, establish explicit written documentation of: (1) original methodology creator/owner, (2) current team members and their roles, (3) licensing/attribution requirements, and (4) decision-making authority before writing production code.

---

**#920** | conf: 0.9 | validated: 1x | 2026-07-24

For multi-party approval workflows with time windows, document and implement a clear failure mode handler: define whether expired ceremonies auto-retry immediately, trigger escalation alerts to operators, queue for the next scheduled window, or require manual intervention; encode this behavior in the ceremony orchestrator to avoid ambiguous locked states.

---

**#917** | conf: 0.85 | validated: 1x | 2026-07-24

Define rollback criteria (e.g., adoption %threshold, incident SLAs) before Phase 2; establish a 'sunset period' with explicit end-of-life dates for deprecated formats; create a parallel support team to handle hub migrations that fail automated tooling, preventing stranded systems.

---

**#906** | conf: 0.85 | validated: 1x | 2026-07-24

Before scaling any multi-step pipeline (transcription → diarization → profiling → generation), establish: (1) a visible blockers list with root causes, (2) target completion dates per batch, (3) resource constraints (API quota, compute, human review), and (4) a post-mortem on why 8/12 vs 12/12 to prevent similar gaps in future runs.

---

**#904** | conf: 0.85 | validated: 1x | 2026-07-24

Create a dependency matrix for all deliverables: (1) Landing page + GitHub repo are tier-1 blockers; (2) Discord/Telegram tier-2 (needs tier-1 ready); (3) Video walkthroughs and podcast segments tier-3 (can run in parallel but benefit from tier-1 being live). Assign owners, set staggered deadlines, and track on a Gantt chart or Asana board. Start with landing page week 1, GitHub week 1-2, communities week 3, content week 2-4.

---

**#901** | conf: 0.95 | validated: 1x | 2026-07-24

Implement a mandatory pre-commit calculation verification step: sum all component values independently, then cross-check against stated totals before recording in any permanent documentation. This catches transcription and rounding errors immediately.

---

**#899** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automated alerts when any live strategy drops below 50% of initial capital, establish maximum drawdown kill-switches per iteration, and add daily reconciliation checkpoints that flag unexpected FLAT states; assign explicit ownership for reviewing failed iterations within 24 hours to prevent silent failures.

---

**#897** | conf: 0.85 | validated: 1x | 2026-07-24

Enforce immutable baseline specifications in experiment tracking and require explicit decision gates (deploy/reject/defer) for any viable results before marking iterations as 'done', preventing viable findings from being orphaned.

---

**#896** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete documentation of architectural changes before deployment, especially at research convergence milestones—incomplete context handoff creates brittleness in production systems and blocks future iteration.

---

**#895** | conf: 0.85 | validated: 1x | 2026-07-24

When bugs remain open for extended periods, explicitly document why (blocked on dependencies, deprioritized, or awaiting data) rather than leaving investigation status ambiguous; this prevents revisiting the same unresolved issue multiple times.

---

**#894** | conf: 0.85 | validated: 1x | 2026-07-24

Always require formal backtest results and comparative performance analysis against the baseline strategy before approving any live deployment, especially when making directional reversals (long-only to short-only); document approval criteria and metrics thresholds explicitly.

---

**#891** | conf: 0.85 | validated: 1x | 2026-07-24

Always document and surface champion baseline metrics alongside candidate metrics in decision reviews; without side-by-side comparison, high absolute performance numbers become difficult to evaluate objectively and risk approval bias.

---

**#890** | conf: 0.9 | validated: 1x | 2026-07-24

Establish explicit documentation for leverage position lifecycle during regime transitions: define whether existing positions grandfathered under old regime parameters or if active positions must be immediately scaled to match new vol-based sizing rules, then implement automated enforcement checks.

---

**#888** | conf: 0.95 | validated: 1x | 2026-07-24

Never transmit credentials, tokens, or secrets via plain text in emails, chat, or logs; use a secrets manager (e.g., 1Password, Vault) and implement pre-commit hooks to detect credential patterns before they reach repositories or communication channels.

---

**#886** | conf: 0.85 | validated: 1x | 2026-07-24

Establish weekly status checks on blocking infrastructure issues with explicit owner assignment and dependency mapping; surface blockers immediately rather than waiting for monthly reviews to surface critical path risks.

---

**#885** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automated issue lifecycle management: mark issues as closed immediately when a PR merges (via CI/CD automation), conduct weekly triage to catch duplicates before they accumulate, and require cross-reference validation before closing stale or potentially-resolved issues.

---

**#884** | conf: 0.9 | validated: 1x | 2026-07-24

Implement validation checks to ensure conversation transcripts are recorded alongside session metadata; avoid logging session headers without verifying message content exists in the database before marking sessions as complete.

---

**#880** | conf: 0.82 | validated: 1x | 2026-07-24

When stress manifests asymmetrically across credit products (auto 6.8% vs cards 2.92%), immediately investigate collateral-dependent vs unsecured product mechanics: subprime auto has rigid payment obligations + negative equity traps + no payment flexibility, while cards allow minimum payments or skip months—this masks true distress until it surfaces all at once. Establish early-warning monitoring that weights collateral-backed products 3-5x higher in stress scoring, and trigger deep dives whenever any single product class breaches its historical 90th percentile while others remain near median.

---

**#877** | conf: 0.95 | validated: 1x | 2026-07-24

Implement automated validation that verifies all models in fallback chains exist and are accessible before deployment; add pre-flight checks that test fallback chain resolution end-to-end during CI/CD; establish a model registry with health checks that flag deprecated or non-existent models before they enter production systems.

---

**#876** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a quarterly audit process for all external API/model documentation, cross-referencing against official provider changelogs and release notes, then tag documentation with last-verified dates to signal staleness.

---

**#873** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automated deduplication in event logging systems and establish a clear naming convention (e.g., 'v1', 'v2', or 'iteration N') when the same event occurs multiple times in a single day to distinguish intentional reruns from accidental duplicates.

---

**#870** | conf: 0.85 | validated: 1x | 2026-07-24

Document all open decisions from phase completions immediately in a decisions register with ownership, deadline, and dependency mapping—especially for distributed systems like cross-hub sync where undecided architectural details block parallel team work.

---

**#867** | conf: 0.95 | validated: 1x | 2026-07-24

When a package is designated for organizational transfer, immediately establish a single source of truth: update all documentation to point to the actual live repo, document the transfer timeline with specific dates, and assign a DRI (directly responsible individual) to execute the handoff. Do not allow stated future intent ('may transfer') to diverge from current reality without active synchronization.

---

**#865** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a mandatory 'Known Issues' section in every infrastructure package README at creation time, populated with at least: async edge cases, identified race conditions, broker API quirks, and reconciliation failure modes discovered during development. Make this a gate for code review approval.

---

**#864** | conf: 0.95 | validated: 1x | 2026-07-24

Always clarify truncated or abbreviated technical terms in architecture reviews before finalizing specs—incomplete pattern names (like 'Binary siz') should trigger immediate clarification requests rather than proceeding with ambiguous definitions.

---

**#843** | conf: 0.85 | validated: 1x | 2026-07-24

Create explicit approval checkpoints with clear ownership and target dates before dependent work items; don't mark tasks as blocking without a specific responsible party and deadline.

---

**#832** | conf: 0.85 | validated: 1x | 2026-07-24

Always trace numerical claims to their original source document before attribution; when a number appears in multiple contexts, verify which specific calculation it represents before including it in scripts, especially for claims about individuals.

---

**#831** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a character name registry or style guide before writing begins; catch and lock spelling variants (Cletus vs Cleetus) during first revision pass, not during post-production feedback cycles.

---

**#829** | conf: 0.85 | validated: 1x | 2026-07-24

When rebuilding profiles, validate that all input sources are present and complete before processing; cross-check episode counts against the source dataset and flag profiles with coverage below the expected maximum as potential data collection failures requiring investigation.

---

**#828** | conf: 0.85 | validated: 1x | 2026-07-24

When rebuilding speaker profiles, explicitly document episode participation counts alongside segment counts to distinguish between speakers with limited series involvement versus incomplete data collection.

---

**#827** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a naming convention that clearly distinguishes between speakers and non-speaker audio (e.g., prefix non-speakers with [NOISE] or use a dedicated 'NOISE_XX' designation instead of embedding descriptors in speaker labels), then retroactively apply it to all episodes for consistency.

---

**#826** | conf: 0.85 | validated: 1x | 2026-07-24

Establish explicit feedback checkpoints with clear deadlines 48 hours before critical milestones; use async status pings (e.g., 'feedback received by EOD Friday?') to avoid last-minute blocking dependencies.

---

**#824** | conf: 0.95 | validated: 1x | 2026-07-24

Always cross-reference political timelines and leadership status before incorporating them into trading narratives or macro theses; fictional political scenarios in market analysis can invalidate entire contrarian positions and mislead decision-making on concentrated emerging market bets.

---

**#823** | conf: 0.9 | validated: 1x | 2026-07-24

Always confirm receipt and feedback deadline explicitly before session breaks; use async channels (email/Slack) for critical handoffs to avoid losing context when real-time communication ends.

---

**#822** | conf: 0.85 | validated: 1x | 2026-07-24

Verify data completeness metrics match stated objectives before declaring a rebuild complete; implement validation checks that flag discrepancies between expected (12 eps) and actual episode counts per profile, and document selection criteria explicitly if partial rebuilds are intentional.

---

**#821** | conf: 0.9 | validated: 1x | 2026-07-24

Establish explicit approval checkpoints with recorded timestamps and decision owners in project tracking. Create a blocking-dependency matrix that flags items critical to ship dates, and require status updates 48 hours before hard deadlines.

---

**#820** | conf: 0.95 | validated: 1x | 2026-07-24

When pausing work mid-handoff, explicitly log whether artifacts were delivered and to whom; use a pre-session checklist (e.g., 'Send intro to Hal: YES/NO/PENDING') to prevent ambiguity across context boundaries.

---

**#818** | conf: 0.95 | validated: 1x | 2026-07-24

Establish explicit completion checkpoints in production workflows: mark placeholders with [TODO], set hard review gates before final output, and never assume mid-sentence cuts are intentional—ask immediately when ambiguous.

---

**#817** | conf: 0.85 | validated: 1x | 2026-07-24

Establish minimum data thresholds (e.g., 500+ segments or 4+ episodes) before publishing personality conclusions; clearly mark preliminary profiles and auto-flag low-confidence speakers in output metadata.

---

**#802** | conf: 0.85 | validated: 1x | 2026-07-24

Establish decision thresholds upfront for abandoned or zero-balance accounts: define minimum viable redeposit amount, sunset date for retirement, and ownership accountability. Document the decision framework before funds reach zero to avoid indefinite limbo states.

---

**#800** | conf: 0.85 | validated: 1x | 2026-07-24

When marking bugs as 'no action needed,' explicitly verify production deployment and monitoring alerts rather than relying on code-level fixes; establish a checklist requiring deployment confirmation + zero-incident verification before closing.

---

**#799** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a post-incident protocol requiring explicit written justification and stakeholder sign-off before removing production monitoring systems from automated scheduling; implement a mandatory alerting mechanism that fires if operational pipelines remain in manual-only mode for more than 48 hours.

---

**#797** | conf: 0.85 | validated: 1x | 2026-07-24

Establish automated alerts for strategy balances deviating >90% from baseline, and implement daily reconciliation checks across all live traders to catch data errors or failed iterations before they compound losses.

---

**#796** | conf: 0.85 | validated: 1x | 2026-07-24

When fixing unclear metrics, clarify with stakeholders whether removed context serves reporting needs before deletion; consider preserving as optional output rather than removing entirely.

---

**#794** | conf: 0.85 | validated: 1x | 2026-07-24

When designing metrics for automated reports, always specify the exact calculation method in the cron prompt (e.g., 'show only unrealized PnL for open positions, omit equity-vs-deposit comparisons') and validate outputs against expected formats before deployment to catch ambiguous interpretations.

---

**#785** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source of truth for shared utilities and implement a dependency management strategy (monorepo, package, or symlink) rather than maintaining parallel copies across ~/fft-trader/src/ and ~/openclaw-workspace/stella/.

---

**#775** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source of truth (spreadsheet, database, or tracking tool) that logs all active wallets, deployed strategies, and live websites with their last update dates and deployment status; run weekly inventory audits and tie deployment gates to confirmation that all tracked items are accounted for before any code changes go live.

---

**#773** | conf: 0.85 | validated: 1x | 2026-07-24

Establish and document a capital allocation framework that ties initial capital to strategy characteristics (leverage, timeframe, volatility). Create a decision matrix specifying whether allocation differences are intentional (e.g., risk parity by expected drawdown) or accidental, then enforce consistency across the portfolio. Assign ownership to reconcile this within 48 hours.

---

**#772** | conf: 0.85 | validated: 1x | 2026-07-24

Always use timestamped or sequential backup filenames that match the current iteration being replaced (e.g., `meanrev_5m_iter93_backup.py` when deploying iter94), and document any skipped iterations in deployment notes to prevent confusion during rollbacks.

---

**#748** | conf: 0.85 | validated: 1x | 2026-07-24

Implement explicit logging and approval gates for any automated fund transfers exceeding a threshold, and establish a post-incident review checklist that documents the trigger, decision-maker, and outcome validation before considering rebalancing complete.

---

**#737** | conf: 0.85 | validated: 1x | 2026-07-24

After deployment, create a post-deploy verification checklist that confirms: (1) all configuration changes are reflected in production config files, (2) boolean flags like 'enabled' are explicitly set and logged, and (3) assign one person ownership to sign off on verification within 24 hours of deploy.

---

**#734** | conf: 0.9 | validated: 1x | 2026-07-24

Before any disk cleanup operation exceeding 100M, document what each file contains, verify no active dependencies exist, and maintain a deletion log with recovery instructions for disputed items.

---

**#732** | conf: 0.85 | validated: 1x | 2026-07-24

When choosing between fixing and disabling a failing system component, document the decision immediately with: (1) reason for the choice, (2) whether it's temporary or permanent, (3) owner accountability, and (4) review trigger. Add this to the ticket or commit message, not just team chat.

---

**#731** | conf: 0.85 | validated: 1x | 2026-07-24

Always verify and document the actual time period of historical data sources before analysis—cross-reference timestamps against current date, check if dates are simulated/synthetic, and add metadata comments in code explaining why future dates appear in 'historical' datasets to prevent downstream confusion.

---

**#728** | conf: 0.85 | validated: 1x | 2026-07-24

Define explicit stopping criteria before starting iterative research (e.g., 'stop when N consecutive iterations show <X% improvement' or 'when theoretical limits are reached'); document the decision threshold and performance plateau clearly to avoid continuation bias and wasted effort on diminishing returns.

---

**#724** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a mandatory position resolution log with timestamps and status updates (CLOSED, LIQUIDATED, ACTIVE) that is automatically appended to strategy outputs and shared synchronously across the team; establish a daily standup where any position held >4 hours must have explicit status confirmation.

---

**#700** | conf: 0.85 | validated: 1x | 2026-07-24

Establish explicit stopping rules before research begins: when incremental iterations fail to improve performance metrics by a defined threshold (e.g., >0.05 Sharpe improvement or statistical significance), halt and deploy the best-performing solution rather than continuing exploration that consumes resources without generating alpha.

---

**#698** | conf: 0.85 | validated: 1x | 2026-07-24

Maintain explicit documentation of which files/systems are authoritative for live state (e.g. 'multi_trader.py + data/strategy_states/*.json is source of truth, portfolio.json is historical only'). When delegating status checks, point to the canonical source rather than assuming the asker knows which systems are active.

---

**#697** | conf: 0.9 | validated: 1x | 2026-07-24

Always document the explicit reasoning for disabling automated rebalance logic when taking manual positions against model signals, and establish a compensating manual close procedure or explicitly accept the liquidation risk in writing before execution.

---

**#692** | conf: 0.95 | validated: 1x | 2026-07-24

Never share authentication credentials via plain text channels; implement a secrets management system (HashiCorp Vault, AWS Secrets Manager, or 1Password) and enforce automated PAT rotation policies with audit logging of all token usage before and after compromise.

---

**#691** | conf: 0.95 | validated: 1x | 2026-07-24

Enforce a policy where each team member uses their own GitHub token for repository creation and commits, and immediately rotate any shared credentials discovered in logs or version control history.

---

**#686** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source-of-truth schema contract (e.g., OpenAPI spec, protobuf, or JSON schema) and validate all service outputs against it at CI time, rather than adding normalization layers post-hoc; if Python service cannot be updated immediately, document the debt explicitly and schedule refactoring within one sprint.

---

**#659** | conf: 0.85 | validated: 1x | 2026-07-24

After fixing tool routing bugs in production systems, immediately add: (1) explicit test case that validates the fix persists, (2) monitoring alert if the old failure mode reoccurs, (3) log entry documenting the verification date. For this cron, add a test that confirms messages route to Telegram topic 177379, not session fallback.

---

**#658** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete documentation before marking features as done; incomplete sentences in specs indicate incomplete implementation—require explicit verification that all fields log correctly before moving to next sprint.

---

**#657** | conf: 0.95 | validated: 1x | 2026-07-24

Before designing new abstractions, conduct mandatory 30-minute technical audit with all team members to surface existing implementations, libraries, and patterns already in production—this prevents redundant architecture work and accelerates decision-making.

---

**#607** | conf: 0.85 | validated: 1x | 2026-07-24

Implement pre- and post-migration validation scripts that verify cron job integrity (schedule field presence, syntax correctness, execution history) and require explicit sign-off before and after infrastructure migrations to prevent silent automation failures.

---

**#606** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete incident documentation with explicit verification: document exactly which systems received the fix, provide before/after metrics (error rates, latency, success rates), and confirm deployment completion before closing the ticket.

---

**#601** | conf: 0.9 | validated: 1x | 2026-07-24

Always preserve full conversation logs alongside session metadata; metadata alone (timestamps, IDs, sources) cannot generate actionable insights—capture the actual dialogue to enable retrospective analysis.

---

**#600** | conf: 0.85 | validated: 1x | 2026-07-24

Always explicitly document and confirm when scripts are executed versus when they're only prepared; include completion checkmarks or deployment logs in task records to prevent status ambiguity.

---

**#599** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a model versioning protocol with explicit documentation: tag active model versions in strategy code, maintain a VERSION file listing which pkl/json files are in production, and remove or archive abandoned experiments (v3.js) to prevent confusion and technical debt.

---

**#598** | conf: 0.95 | validated: 1x | 2026-07-24

Always document complete backtest metrics (win rate, profit factor, Sharpe ratio, max drawdown, sample size) and explicit baseline comparisons before concluding analysis; truncated results invite revisiting work and delay decision-making.

---

**#596** | conf: 0.85 | validated: 1x | 2026-07-24

Define and document output tier specifications upfront (archive quality, distribution quality, preview quality) before generation begins, with explicit target bitrates and file size limits for each tier to ensure efficient resource use and clear handoff criteria.

---

**#594** | conf: 0.85 | validated: 1x | 2026-07-24

Create explicit feedback deadlines with stakeholders before starting dependent work; establish a 24-48 hour turnaround SLA for critical blocking items to prevent weekend shipping delays.

---

**#593** | conf: 0.85 | validated: 1x | 2026-07-24

Always verify complete data points before building macro arguments—truncated statistics mask critical context; establish a checklist: request full figures, cross-reference multiple sources, and document data collection timestamps to catch anomalies that contradict narrative framing.

---

**#578** | conf: 0.9 | validated: 1x | 2026-07-24

Establish explicit feedback deadlines and async communication checkpoints with collaborators before they become path-critical dependencies; create a parallel track to prepare ElevenLabs assets (pull remaining 55 RSS episodes for voice cloning samples) while waiting for approval to unblock synthesis.

---

**#567** | conf: 0.85 | validated: 1x | 2026-07-24

Implement validation checks in build pipelines to detect and alert on incomplete output records—catch truncation errors immediately by verifying expected field counts before marking builds complete.

---

**#566** | conf: 0.9 | validated: 1x | 2026-07-24

Establish explicit confirmation checkpoints with external stakeholders before downstream work; do not assume pending validations will complete on schedule—create a 24-hour deadline and escalation path if Hal's mappings aren't confirmed.

---

**#565** | conf: 0.85 | validated: 1x | 2026-07-24

Create an episode metadata schema that tracks both speaker presence/absence and speaker label mappings separately, allowing continuity checks and preventing false assumptions about participant availability across episodes.

---

**#564** | conf: 0.85 | validated: 1x | 2026-07-24

Maintain real-time monitoring of exchange operational status and pre-stage withdrawal procedures for all active trading venues; never concentrate positions on a single platform regardless of its trading volume or reputation.

---

**#563** | conf: 0.85 | validated: 1x | 2026-07-24

Implement mandatory post-mortem analysis for all liquidated/retired strategies within 48 hours, documenting root cause (leverage, slippage, signal decay, or manual error), and create a shared incident log accessible to all strategy owners to identify systemic vulnerabilities before they impact other wallets.

---

**#562** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a decision-log protocol: when infrastructure items (wallets, systems, data fields) reach a decision point (e.g., '$0 balance for 30+ days'), document the approval decision (retain/close), owner, and target completion date in a dedicated decisions table before marking as resolved.

---

**#561** | conf: 0.95 | validated: 1x | 2026-07-24

Always validate cron schedule syntax and day-name abbreviations in automation scripts; use explicit three-letter or full day names (e.g., 'Fri' or 'Friday') and test the cron expression before deployment to catch typos that silently fail.

---

**#535** | conf: 0.92 | validated: 1x | 2026-07-24

Implement mandatory OOS validation gates in the iteration pipeline: require composite quality scores to be validated across multiple stress test regimes (regime shifts, volatility spikes, liquidity shocks) before any champion comparison, and enforce that WR>95% with Sh>300 must be independently verified on held-out data before deployment approval.

---

**#532** | conf: 0.85 | validated: 1x | 2026-07-24

Create and maintain a single source of truth (spreadsheet, database, or dashboard) that lists all active wallets, deployed strategies, and websites requiring updates, with weekly audits to catch discrepancies before they cause production issues.

---

**#531** | conf: 0.85 | validated: 1x | 2026-07-24

Always validate that all strategy records are complete before publishing weekly reports; implement a pre-publication checklist requiring full wallet addresses, confirmed capital allocation, and initialization timestamps for every active strategy entry.

---

**#530** | conf: 0.85 | validated: 1x | 2026-07-24

Establish an automated backup naming convention tied to Git commit hash or timestamp rather than manual iteration numbers; add a pre-deploy verification step that confirms backup filename matches the version being replaced.

---

**#529** | conf: 0.9 | validated: 1x | 2026-07-24

Implement mandatory pre-deployment checks: (1) require all production code to exist in version control with commit history, never edit directly in /tmp; (2) add file integrity validation (MD5/SHA256 checksums) in CI/CD pipeline; (3) establish a code review gate that prevents deployment of files without git provenance.

---

**#525** | conf: 0.85 | validated: 1x | 2026-07-24

Before scaling a validated signal, document the complete decision tree: define entry conditions (score≥3→score≥2 transition rule), confirm2 criteria, time windows (h18-21), and filter thresholds (ATR≥80th percentile, BULL/NEUTRAL regime) in a single source of truth. This prevents ad-hoc adjustments and enables systematic backtesting across variants.

---

**#524** | conf: 0.85 | validated: 1x | 2026-07-24

After deploying config changes (especially feature flags like `enabled: true`), immediately verify the change in the live environment and document the confirmation timestamp; if verification is uncertain, treat it as not deployed and re-apply with confirmation.

---

**#521** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a single source of truth for all scheduled deployments (cron jobs, systemd timers, etc.) with a pre-deployment audit step that flags conflicts in timing, target directories, and deployed artifacts. Require approval before deploying any new scheduled task.

---

**#520** | conf: 0.85 | validated: 1x | 2026-07-24

When investigating unexplained account discrepancies, prioritize balance verification over transaction tracing; if total assets reconcile correctly, the issue is likely in categorization or intermediate calculation logic rather than actual money loss, saving time on false trails.

---

**#519** | conf: 0.95 | validated: 1x | 2026-07-24

When debugging why changes aren't visible, verify the actual source of truth by tracing the complete pipeline (cron job → file writes → deployment origin). Map all directories and explicitly document which one is active; delete or repurpose orphaned copies immediately to prevent future confusion.

---

**#517** | conf: 0.9 | validated: 1x | 2026-07-24

Always complete critical financial transaction logs before moving to the next task; incomplete entries at decision points should trigger immediate verification steps rather than assumption of success.

---

**#516** | conf: 0.85 | validated: 1x | 2026-07-24

After architectural decisions are confirmed by leadership, immediately assign explicit owners, set concrete completion deadlines, and establish verification checkpoints to prevent gaps between decision and execution.

---

**#513** | conf: 0.85 | validated: 1x | 2026-07-24

Define and document explicit stopping criteria before beginning iterative research (e.g., 'stop when OOS alpha improvement <0.5% for N consecutive iterations'), then enforce them rigorously to avoid sunk-cost bias and premature exploration exhaustion that wastes team cycles.

---

**#501** | conf: 0.85 | validated: 1x | 2026-07-24

When a task is explicitly marked as 'still needs doing' after multiple weeks, immediately assign it to a specific owner with a hard deadline and escalation path—unowned critical audits will be perpetually deferred in favor of feature work.

---

**#480** | conf: 0.95 | validated: 1x | 2026-07-24

Always write down plans, decisions, and important information immediately during or right after conversations—do not rely on memory to preserve critical details.

---

**#469** | conf: 0.85 | validated: 1x | 2026-07-24

Always enable debug logging in distributed system configs by default during development and initial deployment phases; document why debug mode was disabled and establish a checklist to re-enable it when troubleshooting federation or routing issues.

---

**#464** | conf: 0.9 | validated: 1x | 2026-07-24

Always complete bug report documentation before moving to next task; include: (1) exact schema change code, (2) test cases added, (3) deployment date/environment, (4) production validation results. Truncated notes create silent knowledge gaps that compound in incident response.

---

**#463** | conf: 0.85 | validated: 1x | 2026-07-24

Implement pre-commit hooks that automatically flag and reject console.log statements, and require code reviews to verify debug code is removed before merging to production branches.

---

**#462** | conf: 0.85 | validated: 1x | 2026-07-24

After adding debug logging to any service's source, immediately verify the dist/ build is regenerated and redeployed across all dependent services; use a pre-deployment checklist that flags build timestamps against source modification times.

---

**#457** | conf: 0.95 | validated: 1x | 2026-07-24

When discovering duplicate project directories, immediately verify which is the active runtime version, document the distinction in a visible location (README or CI/CD config), and either delete or explicitly archive the stale copy with a timestamp and reason for retention.

---

**#455** | conf: 0.85 | validated: 1x | 2026-07-24

When multiple fix branches exist for the same issue, immediately schedule a sync with the responsible developer to determine: (1) the specific differences between versions, (2) which one is canonical, (3) whether to consolidate or if both serve different purposes. Document the decision in the PR or issue to prevent future confusion.

---

**#454** | conf: 0.85 | validated: 1x | 2026-07-24

When implementing validation checks, always document and test the exact expected format (e.g., **Field Name** vs Field Name) in PR descriptions—ambiguous specification causes rejection cycles; clarify format requirements upfront in CI documentation.

---

**#453** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete commit messages fully before marking work as done; use a pre-commit checklist to verify message clarity and that all claimed actions (e.g., 'pushed') are actually finished before committing.

---

**#452** | conf: 0.85 | validated: 1x | 2026-07-24

Document explicit permission requirements for open-source contribution workflows: clarify which GitHub operations require classic PATs vs fine-grained PATs, and establish clear delegation patterns (e.g., who can open PRs on behalf of contributors) to avoid blockers during contribution handoff.

---

**#451** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete infrastructure documentation immediately when truncation or incompleteness is discovered; establish a review process to catch truncated port lists, config paths, or systemd unit definitions before they cause production issues.

---

**#450** | conf: 0.85 | validated: 1x | 2026-07-24

When a prototype or aspirational component becomes superseded by a production system, explicitly decide its fate within one sprint to prevent maintenance debt and confusion about product direction—default to deprecation unless there's a specific repurposing plan.

---

**#449** | conf: 0.85 | validated: 1x | 2026-07-24

Require explicit go/no-go confirmation from users before marking technical fixes as resolved; if confirmation is pending, document the specific blocker (testing environment access, reproduction steps, timeline) and assign an owner to follow up within 48 hours.

---

**#446** | conf: 0.9 | validated: 1x | 2026-07-24

Always complete context artifacts before synthesizing lessons—truncated specifications create knowledge gaps that force speculation instead of capturing ground truth; establish a checkpoint to verify all relevant context is captured before analysis begins.

---

**#445** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a post-clone verification script that checks: (1) git tree is non-empty, (2) remote URLs match expected values, (3) key config files exist. Run this automatically after any clone operation and alert on failure.

---

**#440** | conf: 0.85 | validated: 1x | 2026-07-24

When encountering an error, ask three questions in order: (1) Is my mental model/thesis correct? (2) Is my implementation of that model correct? (3) Which one actually failed? Document the answer before moving forward, then schedule a 10-15min reflection checkpoint to challenge the thesis itself.

---

**#435** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a mandatory configuration checklist for all intraday strategies requiring documented SL/TP parameters before deployment, with automated validation that flags missing safeguards before live trading and prevents strategy launches without explicit exception approval.

---

**#432** | conf: 0.92 | validated: 1x | 2026-07-24

After fixing a bug in one strategy, immediately audit all similar strategies for the same pattern and add a pre-deployment checklist requiring SL/TP/max_hold validation; assign one person accountability for cross-strategy consistency reviews before production rollout.

---

**#423** | conf: 0.85 | validated: 1x | 2026-07-24

Always document the deployment timeline, production environment confirmation, and retroactive data correction plan when fixing financial calculation bugs—especially ones affecting client-facing reports.

---

**#420** | conf: 0.95 | validated: 1x | 2026-07-24

Implement token rotation policy: (1) audit all remotes for embedded credentials via `git remote -v` and `.git/config`, (2) migrate to SSH keys or credential helpers (git-credential-osxkeychain, pass, or 1Password), (3) enforce pre-commit hooks to block credential commits, (4) use separate PATs per remote with minimal scopes and expiration dates, (5) document token management in CONTRIBUTING.md with rotation schedule.

---

**#416** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete architectural documentation before implementation begins—incomplete signal schemas and unresolved broker routing logic will create rework and coordination friction during the execution phase.

---

**#415** | conf: 0.85 | validated: 1x | 2026-07-24

After any data source migration (cron→engine, DB→API), explicitly audit and purge stale records from the old system rather than assuming they'll naturally stop flowing; add a migration validation checkpoint that confirms the cutoff point and removes pre-migration artifacts from shared audit tables.

---

**#414** | conf: 0.85 | validated: 1x | 2026-07-24

When increasing resource allocations (tokens, context size, rate limits), always validate the change against the entire fallback chain and free-tier constraints; test with production-scale payloads before rolling out, and maintain a change log that tracks which constraints were addressed by each fix to avoid regression.

---

**#413** | conf: 0.85 | validated: 1x | 2026-07-24

When disabling scheduled jobs during infrastructure migrations, maintain a written manifest of all disabled entries with explicit re-enable checklists, and verify restoration against that manifest before declaring the migration complete.

---

**#412** | conf: 0.9 | validated: 1x | 2026-07-24

Document verification status explicitly when drafting specs—mark each skill as 'drafted,' 'in-progress,' or 'live+verified' to avoid ambiguity and prevent false assumptions about what's actually running in production.

---

**#405** | conf: 0.95 | validated: 1x | 2026-07-24

Always verify that promised information (system messages, command output, or async results) actually exists before instructing someone to relay it; if missing, explicitly state what information is absent and request it.

---

**#404** | conf: 0.9 | validated: 1x | 2026-07-24

Always distinguish between command execution success (exit code) and command output validity; when relaying async results to users, verify that actual data exists before claiming completion, and communicate transparently if execution succeeded but produced no actionable output.

---

**#403** | conf: 0.85 | validated: 1x | 2026-07-24

Always capture final project state (deployed, abandoned, or WIP) at the end of technical documentation; incomplete URLs and trailing sentences indicate a gap that should be explicitly resolved before considering work 'documented.'

---

**#400** | conf: 0.85 | validated: 1x | 2026-07-24

Always document and communicate completion status of deployment tasks separately from script creation—writing code is not completion; verify execution, test on target systems, and confirm redeployment before marking a task as done.

---

**#398** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source of truth for production deployments: tag the exact model version in ml_lr_5m.py code comments, maintain a DEPLOYMENT.md file linking live strategy → model version → backtest results with change log, and archive old versions in a /archive directory rather than leaving them scattered in /tmp.

---

**#392** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source of truth for version numbers: either lock script versions to their output artifacts (cold_open_v7.md → cold_open_v7.mp3) or maintain a manifest file that explicitly maps script versions to generated outputs, and document any automated version incrementing in the generation script.

---

**#391** | conf: 0.85 | validated: 1x | 2026-07-24

Align gh CLI authentication with the repo owner account; if using token-based pushes for private repos, authenticate gh as the owning account or use a service account with explicit permissions, and document the credential mapping to prevent accidental pushes under wrong identities.

---

**#389** | conf: 0.95 | validated: 1x | 2026-07-24

Establish a single source of truth for production version numbers and update all documentation pointers immediately after deployment; use automated checks to flag mismatches between declared 'current' versions and actual production pipelines.

---

**#388** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a three-step verification protocol: (1) identify the primary subject of the source claim, (2) confirm the claim directly supports the target assertion, (3) document the source URL + excerpt before synthesis. For political figures or individuals, never cite aggregate market data (foreign selling, sector trends) as personal performance without explicit attribution in the original source.

---

**#387** | conf: 0.85 | validated: 1x | 2026-07-24

Create a 'Character Bible' or style guide that locks in canonical spellings, formal names, and character details early in the writing process, then reference it during rewrites to maintain consistency across all versions and iterations.

---

**#385** | conf: 0.9 | validated: 1x | 2026-07-24

Establish and document sampling parity requirements before building comparative profiles—ensure all subjects have equal episode counts or explicitly stratify analysis by episode volume to prevent majority-speaker bias from dominating aggregate findings.

---

**#384** | conf: 0.85 | validated: 1x | 2026-07-24

When feedback reveals fundamental rework needed (dialogue authenticity), reset your deadline rather than compress the timeline—shipping incomplete work undermines the core quality you're optimizing for.

---

**#381** | conf: 0.95 | validated: 1x | 2026-07-24

Always validate speaker mappings independently for each recording session and never assume SPEAKER_00 refers to the same person across different files—implement a cross-recording speaker verification step (voice embedding comparison or metadata validation) before merging or analyzing multi-session datasets.

---

**#380** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a mandatory pre-abandonment audit: before retiring any financial system component (wallets, overlays, strategies), document total outstanding value, create a single sweep/consolidation transaction, and update the runbook with specific recovery instructions—never leave capital distributed across dead systems.

---

**#375** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a single source of truth for shared components; use symlinks, git submodules, or a unified monorepo structure to prevent duplicate maintenance and sync issues across openclaw-workspace and fft-trader instances.

---

**#374** | conf: 0.85 | validated: 1x | 2026-07-24

Create a single source of truth (spreadsheet, database, or dashboard) that documents: (1) all active wallets with their purposes and last update dates, (2) all live strategies with deployment status and version numbers, (3) all websites/services requiring maintenance with responsible owners and update schedules. Review this inventory before every deployment and maintain a changelog of what changed and why.

---

**#368** | conf: 0.85 | validated: 1x | 2026-07-24

Always establish baseline metrics and post-deployment validation criteria BEFORE shipping production changes. Define what success looks like (e.g., 'false MR entries reduced by X%') and log it automatically for every gate/threshold deployment.

---

**#365** | conf: 0.85 | validated: 1x | 2026-07-24

Always use version control (git commit) before any production deployment and establish a mandatory pre-flight checklist that verifies file integrity via checksums or diff validation against the last known good state in version control.

---

**#362** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a formal decision gate for high-confidence backtests: when a strategy meets deployment thresholds (>2x Sharpe improvement, >80% WR, all fold validation passes), require explicit approval or rejection decision before pivoting to new iterations. Document the choice rationale to prevent good work from silently lapsing.

---

**#361** | conf: 0.9 | validated: 1x | 2026-07-24

When iterating on strategy filters, explicitly log dataset size before and after each filter application, document which records are excluded at each stage, and verify you're testing against the same baseline dataset to avoid accidentally comparing results across different populations.

---

**#357** | conf: 0.9 | validated: 1x | 2026-07-24

Always confirm critical config flag states immediately after deployment by reading back from the live system (e.g., `cat config.json | grep enabled`) rather than assuming the change took effect.

---

**#356** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a pre-deletion checklist for files >100MB: (1) document original purpose and creation context, (2) verify no active dependencies exist, (3) confirm backup exists in separate storage, (4) log deletion rationale with timestamp to audit trail before cleanup executes.

---

**#350** | conf: 0.85 | validated: 1x | 2026-07-24

Implement transaction-level audit logging with step-by-step reconciliation checkpoints for any multi-step fund redistribution; require full portfolio reconciliation to complete before marking redistribution done, rather than accepting per-wallet tracking gaps as acceptable complexity.

---

**#348** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a pre-deployment validation step that cross-references all strategy names in config files against available strategy modules, and document deprecation decisions with clear removal timelines in a CHANGELOG to prevent orphaned references.

---

**#347** | conf: 0.95 | validated: 1x | 2026-07-24

Document and enforce a single source of truth for deployment: clearly mark which directory is the active deployment target, remove or clearly label abandoned alternatives, and map all automated processes (cron, CI/CD, surge deploys) to their exact source directories in a deployment runbook.

---

**#341** | conf: 0.85 | validated: 1x | 2026-07-24

When confirming system architecture decisions, immediately document and assign ownership of each component (wallets, cron jobs, configs, deployments) with explicit responsibility checkpoints rather than assuming integration will happen naturally.

---

**#337** | conf: 0.92 | validated: 1x | 2026-07-24

Before executing broad strategy exploration iterations, establish timeframe viability constraints upfront—filter for timeframes with commission-to-signal ratios that support profitable trading, then test strategy variations within viable timeframes rather than testing all strategies across an unvalidated timeframe.

---

**#334** | conf: 0.85 | validated: 1x | 2026-07-24

Always explicitly log position closure events (timestamp, exit price, PnL) separate from entry records; status logs should distinguish between 'open', 'closed', and 'unknown' states rather than using past tense ambiguously.

---

**#329** | conf: 0.92 | validated: 1x | 2026-07-24

Implement immutable entry logs with server-side timestamps at order submission, and cross-validate against price feeds to flag entries that occur after price has already moved beyond the stated entry level—this prevents post-hoc narrative reconstruction and maintains audit trail integrity for strategy backtesting and live performance review.

---

**#328** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a single source of truth for each production system's state and create explicit handoff documentation when systems are replaced or deprecated. Cross-reference monitoring tools against the actual running code (e.g., verify data/portfolio.json reflects multi_trader.py state, not abandoned v30 overlay).

---

**#327** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a single source of truth for all project files and implement a checklist to verify file consolidation after any migration or refactoring—check for orphaned duplicates in old locations before marking tasks complete.

---

**#326** | conf: 0.85 | validated: 1x | 2026-07-24

When agreeing on technical parameters (like IC thresholds) in team discussions, explicitly document the numerical values and acceptance criteria in writing immediately after the call, and establish clear testing milestones with owner accountability before moving to implementation.

---

**#312** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a mandatory approval and documentation process for all external alert recipients before deploying monitoring systems; require explicit whitelisting of alert endpoints in deployment checklists.

---

**#307** | conf: 0.85 | validated: 1x | 2026-07-24

Always document not just what the fix is, but where it was deployed, when it was tested, and confirm it's actually running in production by checking logs or process state before closing the ticket.

---

**#305** | conf: 0.85 | validated: 1x | 2026-07-24

When ideating with an agent, set a hard rule: each turn must include at least one tool call (write, edit, or exec). If you finish a turn without touching code, you haven't made progress. Externalize the blocker by naming it ('decision unclear' or 'missing dependency') and resolve it synchronously before continuing.

---

**#304** | conf: 0.92 | validated: 1x | 2026-07-24

When stuck in planning-to-plan loops, set a hard constraint: no status update without a corresponding write/edit/exec action. For creative technical tasks, treat silence-and-build as superior to talk-and-think. Add a pre-message checklist: 'Did I make a tool call this turn?' If no, don't send the message—do the work first.

---

**#302** | conf: 0.95 | validated: 1x | 2026-07-24

Establish a mandatory checklist for financial metric bugs: (1) confirm production deployment status within 24 hours, (2) audit all historical reports generated during bug window, (3) proactively notify affected clients of corrections with clear before/after comparisons, (4) document root cause in post-mortem to prevent similar sign-error bugs.

---

**#301** | conf: 0.85 | validated: 1x | 2026-07-24

Always complete documentation entries before committing; truncated specs in version control require costly reconstruction and context-switching to clarify intent—establish a pre-commit checklist verifying all config/spec blocks are fully written.

---

**#289** | conf: 0.85 | validated: 1x | 2026-07-24

Always document the reason for non-default configuration values in comments or a RATIONALE section, especially for toggle flags that have fallback defaults in code—this prevents future maintainers from misinterpreting deliberate choices as bugs.

---

**#287** | conf: 0.85 | validated: 1x | 2026-07-24

Always document and communicate deployment gates explicitly: record Go/No-Go decision, rollout plan, monitoring dashboards, and rollback procedure before committing production code, even if testing passes.

---

**#284** | conf: 0.85 | validated: 1x | 2026-07-24

Always document PR merge status explicitly in contribution logs; don't rely on link creation as proof of acceptance—follow up with maintainers for formal confirmation before marking work complete.

---

**#283** | conf: 0.85 | validated: 1x | 2026-07-24

When scoping new work in unfamiliar codebases, always cross-reference against your team's existing implementations in related problem domains—our fog-event-relay expertise should inform the zero-backoff probe design rather than work in parallel.

---

**#281** | conf: 0.85 | validated: 1x | 2026-07-24

Document fine-grained PAT limitations in contribution guidelines and establish a clear process (fork via browser, then push to fork, then open PR via UI) for contributors who need cross-repo access without elevated token permissions.

---

**#280** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a pre-merge checklist that requires scanning diff output for conflict markers (<<<<<<, ======, >>>>>>) and blocking merge until all are resolved; automate this with a git hook or CI rule to prevent unresolved conflicts from entering main branches.

---

**#278** | conf: 0.85 | validated: 1x | 2026-07-24

After fixing a critical system component (especially async/scheduled tasks), explicitly document and execute a validation test confirming end-to-end delivery to the target system, then establish monitoring alerts for failure cases before considering the fix complete.

---

**#256** | conf: 0.85 | validated: 1x | 2026-07-24

When fixing calculation bugs in analytics dashboards, immediately clarify and document whether the fix applies retroactively to historical data or only prospectively, then audit past reports to identify any stakeholder decisions made based on incorrect figures.

---

**#254** | conf: 0.9 | validated: 2x | 2026-07-24

Always complete personnel documentation entries before publishing; incomplete profiles create information gaps that hinder delegation, collaboration planning, and onboarding. Establish a review checkpoint: verify all team member descriptions include role, communication style, expertise areas, and responsibilities before finalizing weekly updates.

---

**#251** | conf: 0.9 | validated: 1x | 2026-07-24

Maintain complete, parallel documentation for team members with similar roles—include specific systems they own, decision-making authority, communication style, and gaps in knowledge. Use consistent formatting (e.g., 'Owns X, maintains Y, specializes in Z') to enable quick reference and prevent context loss during handoffs.

---

**#134** | conf: 0.9 | validated: 1x | 2026-07-24

Always document the rationale for creating follow-up branches or superseding PRs within the issue tracker to prevent ambiguity and redundant review cycles.

---

**#133** | conf: 0.9 | validated: 2x | 2026-07-24

Maintain a clear tracking system for task ownership and branch naming conventions to prevent ambiguity in collaborative development.

---

**#129** | conf: 0.9 | validated: 1x | 2026-07-24

Standardize PR submission requirements by embedding mandatory structured fields directly into the repository's PR template file to prevent CI failures caused by formatting errors.

---

**#127** | conf: 0.9 | validated: 2x | 2026-07-24

Integrate the mandatory 'Real behavior proof' section template into the PR creation workflow to eliminate manual formatting errors and prevent CI rejections.

---

**#106** | conf: 0.8 | validated: 1x | 2026-07-24

Identify and document manual dependencies in your workflow to proactively establish alternative access methods or delegation paths before they become project bottlenecks.

---

**#98** | conf: 0.9 | validated: 1x | 2026-07-24

Implement a mandatory pre-deployment automated check that scans for Git conflict markers (e.g., '<<<<<<<') in all static assets to prevent syntax errors from reaching production.

---

**#97** | conf: 0.9 | validated: 1x | 2026-07-24

Implement a mandatory pre-deployment 'git grep' check in the CI/CD pipeline to automatically block builds containing unresolved conflict markers.

---

**#96** | conf: 0.9 | validated: 1x | 2026-07-24

Implement a pre-deployment build step that runs a linter or syntax validator on all JavaScript files to catch merge conflict markers before they reach production.

---

**#78** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a recurring triage workflow to review and merge pending pull requests within 48 hours of a sweep to prevent technical debt accumulation.

---

**#77** | conf: 0.9 | validated: 1x | 2026-07-24

Define a rubric for lead qualification based on team size and clear use-case alignment to automate the triage process between immediate outreach and long-term CRM tracking.

---

**#75** | conf: 0.85 | validated: 2x | 2026-07-24

When delegating tasks, explicitly rank priorities or clarify if a thematic label refers to the entire project scope or a specific subset to avoid ambiguity.

---

**#74** | conf: 0.9 | validated: 1x | 2026-07-24

When defining project workstreams, explicitly map every technical or community initiative to a specific financial metric or monetization strategy to ensure alignment with business goals.

---

**#73** | conf: 1.0 | validated: 1x | 2026-07-24

Always explicitly request confirmation of project requirements and wait for necessary assets before initiating implementation to avoid rework.

---

**#62** | conf: 0.9 | validated: 1x | 2026-07-24

Establish clear, distinct success criteria for each project phase to ensure measurable progress and effective transitions between development stages.

---

**#51** | conf: 1.0 | validated: 1x | 2026-07-24

Always verify that data sources are populated before attempting to extract insights or perform analysis.

---

**#48** | conf: 0.9 | validated: 1x | 2026-07-24

Establish a clear PR submission deadline for team members and enforce a branch cleanup policy to prevent technical debt and confusion.

---

**#47** | conf: 0.9 | validated: 1x | 2026-07-24

Document all implicit CI requirements and workflow constraints in the contributor guidelines to prevent recurring push failures and unnecessary rebase cycles.

---

**#37** | conf: 0.9 | validated: 2x | 2026-07-24

Establish a mandatory end-of-day trigger to populate logs before closing the workspace to ensure data continuity.

---

**#21** | conf: 0.9 | validated: 2x | 2026-07-24

Implement a verification step or alert system to confirm that daily logs are successfully generated and populated.

---

**#19** | conf: 1.0 | validated: 1x | 2026-07-24

Ensure that session logs include actual interaction content rather than just metadata to enable effective analysis.

---

**#6** | conf: 0.9 | validated: 1x | 2026-07-24

Implement automated health checks and alerts to notify stakeholders immediately when expected data streams fail to populate.

