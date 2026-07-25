# Openclaw

> 57 lessons | avg confidence: 0.83

---

**#1032** | conf: 0.8 | validated: 0x | 2026-07-25

When MCP servers fail to start (e.g., 'robinhood-trading failed to start'), it can block openclaw infer model run if the MCP bundle is loaded for inference. Check openclaw mcp list for broken servers and disable with 'openclaw config set mcp.servers.<name>.enabled false'.

---

**#1031** | conf: 0.85 | validated: 0x | 2026-07-25

config.patch (gateway tool action) does partial config updates — merges with existing config safely. Prefer over config.apply (which replaces entire config). config.apply = validate + write full config + restart.

---

**#1030** | conf: 0.85 | validated: 0x | 2026-07-25

config.schema.lookup (gateway tool action) fetches one path-scoped schema node + child summaries. Use this BEFORE editing config to verify field names/types. Avoids guessing and validation failures.

---

**#1029** | conf: 0.9 | validated: 0x | 2026-07-25

When openclaw infer model run fails with 'Model override not allowed for agent', the agent config restricts which models can be used. Check openclaw models status for allowed models. Workaround: use the agent's default model or ask Hal to update agents.entries.<id>.model.allow list.

---

**#1028** | conf: 0.95 | validated: 0x | 2026-07-25

There is NO 'openclaw ask' command. For direct agent turns use 'openclaw agent --message <text> --deliver'. For inference use 'openclaw infer model run'. For sending messages use 'openclaw message send'.

---

**#1027** | conf: 0.75 | validated: 0x | 2026-07-25

openclaw dashboard opens Control UI in browser. Default URL: http://127.0.0.1:18789. Config tab renders form from live schema. Raw JSON editor available as escape hatch.

---

**#1026** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw qr generates mobile pairing QR/setup code. openclaw onboard runs interactive onboarding for gateway, workspace, and skills. openclaw configure is interactive config wizard for credentials, channels, gateway, agent defaults.

---

**#1025** | conf: 0.75 | validated: 0x | 2026-07-25

openclaw system manages system events, heartbeat, and presence. openclaw security runs security tools and local config audits. openclaw exec-policy shows/synchronizes exec policy with host approvals.

---

**#1024** | conf: 0.75 | validated: 0x | 2026-07-25

openclaw update manages OpenClaw updates. openclaw backup creates/verifies local backup archives. openclaw reset resets local config/state (CLI remains). openclaw uninstall removes gateway service + local data.

---

**#1023** | conf: 0.85 | validated: 0x | 2026-07-25

openclaw status shows channel health and recent session recipients. openclaw health fetches health from running gateway. openclaw logs tails gateway file logs via RPC. openclaw doctor runs health checks + quick fixes.

---

**#1022** | conf: 0.75 | validated: 0x | 2026-07-25

openclaw infer image: image generation. openclaw infer audio: transcription. openclaw infer embedding: embeddings. openclaw infer tts: text-to-speech. openclaw infer video: video generation. openclaw infer list: canonical capability IDs.

---

**#1021** | conf: 0.85 | validated: 0x | 2026-07-25

openclaw infer model run: run text inference with specified model. Syntax: openclaw infer model run --model <provider/model> --prompt <text>. Model must be in agent's allowed list. Blocked models return 'Model override not allowed for agent'.

---

**#1020** | conf: 0.85 | validated: 0x | 2026-07-25

Plugin vs Skill vs Tool: Tool = callable function (exec, browser, web_search). Skill = SKILL.md instruction pack for workflows. Plugin = adds runtime capabilities (new tools, channels, providers, hooks). Use tools for actions, skills for workflows, plugins for new capabilities.

---

**#1019** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw plugins subcommands: list, inspect, install (path/archive/npm/clawhub:package/marketplace), enable, disable, doctor, marketplace. Plugins can add tools, skills, channels, providers, speech, hooks, media gen, web search/fetch.

---

**#1018** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw mcp manages MCP servers. Subcommands: list, show, set, unset, serve (expose OpenClaw channels over MCP stdio). MCP servers defined in mcp.servers config. Supports stdio and remote (HTTP/SSE) transports.

---

**#1017** | conf: 0.75 | validated: 0x | 2026-07-25

TaskFlow = durable multi-step flow orchestration above tasks. Managed/mirrored sync modes, revision tracking. Inspect via 'openclaw tasks flow list|show|cancel'. Use for multi-agent orchestration with dependency tracking.

---

**#1016** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw tasks subcommands: list, show, cancel, audit, flow, maintenance, notify. Filter by --runtime (subagent|acp|cron|cli) or --status (queued|running|succeeded|failed|timed_out|cancelled|lost). Tasks ledger tracks ALL detached work.

---

**#1015** | conf: 0.75 | validated: 0x | 2026-07-25

openclaw channels add/configure/manage channel accounts. openclaw directory lookup for contact/group IDs (self, peers, groups). openclaw devices for mobile pairing + token management.

---

**#1014** | conf: 0.8 | validated: 0x | 2026-07-25

Channel DM policy pattern: channels.<provider>.dmPolicy = pairing|allowlist|open|disabled. allowFrom array for allowlist/open. Each channel has own config section under channels.<provider>.

---

**#1013** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw message subcommands: send, read, delete, edit, react, reactions, poll, pin, pins, search, channel, member, role, permissions, ban, kick, broadcast, emoji, event. Multi-channel support via --channel flag.

---

**#1012** | conf: 0.75 | validated: 0x | 2026-07-25

Memory index can get stale when lessons are added to DB but embeddings table isn't updated. Run 'openclaw memory index' to reindex. Embeddings stored in embeddings table with table_name + row_id + embedding (JSON vector) + model.

---

**#1011** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw memory subcommands: status, search, index (reindex), promote (rank recalls, append to MEMORY.md), promote-explain, rem-harness (preview REM reflections), rem-backfill. Memory search uses ollama embeddings (nomic-embed-text) by default.

---

**#1010** | conf: 0.75 | validated: 0x | 2026-07-25

Model aliases map short names to full provider/model. Configured in agents.defaults.models or via 'openclaw models aliases'. Common aliases: sonnet, mini, gemini, groq-fast.

---

**#1009** | conf: 0.8 | validated: 0x | 2026-07-25

Model override restrictions: agents may not be allowed to use arbitrary model overrides. Model override for 'openclaw infer model run' requires the model be in the agent's allowed list. Check 'openclaw models status' for configured models.

---

**#1008** | conf: 0.85 | validated: 0x | 2026-07-25

openclaw models subcommands: status, set, set-image, list, scan (OpenRouter free models), aliases, auth (auth profiles), fallbacks, image-fallbacks. Use 'openclaw models status' to see configured model state.

---

**#1007** | conf: 0.8 | validated: 0x | 2026-07-25

ACP (Agent Control Protocol) bridges external coding agents (Codex, Claude Code) through the Gateway. openclaw acp runs an ACP bridge with session control. Session key format: agent:main:main.

---

**#1006** | conf: 0.75 | validated: 0x | 2026-07-25

Agent routing bindings connect channels/addresses to specific agents. Use 'openclaw agents bind' to add, 'openclaw agents unbind' to remove, 'openclaw agents bindings' to list.

---

**#1005** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw agents manages isolated agents (separate workspaces + auth + routing). Subcommands: add, list, delete, bind/unbind (routing bindings), bindings, set-identity. Multi-agent routing via multiAgent.* config.

---

**#1004** | conf: 0.8 | validated: 0x | 2026-07-25

openclaw sessions list shows stored conversation sessions. Filter with --active <minutes>, --agent <id>, --all-agents. Use --json for machine output. Sessions cleanup runs maintenance.

---

**#1003** | conf: 0.8 | validated: 0x | 2026-07-25

Skill structure: SKILL.md (required, with YAML frontmatter description), optional references/ dir for deep context, optional scripts/ for executable helpers. Good skill = tight scope, clear trigger description, actionable steps.

---

**#1002** | conf: 0.85 | validated: 0x | 2026-07-25

Skill auto-loading: agent scans available_skills descriptions, picks most specific match, reads SKILL.md, follows it. Only ONE skill loaded per task. Skills resolve relative paths against their own directory (parent of SKILL.md).

---

**#1001** | conf: 0.85 | validated: 0x | 2026-07-25

openclaw skills subcommands: list, info, check (ready vs missing requirements), install (from ClawHub), search, update. Skills auto-load when their description matches agent task.

---

**#1000** | conf: 0.9 | validated: 0x | 2026-07-25

Skills are SKILL.md instruction packs loaded into agent prompt. NOT tools — they teach workflows, rubrics, command sequences, operating constraints. Located in workspace, shared skill dir, managed OpenClaw skill root, or plugin package.

---

**#999** | conf: 0.75 | validated: 0x | 2026-07-25

Gateway loads internal hooks ONLY after you enable hooks or configure at least one hook entry/pack/directory. If hooks silently don't fire, check 'openclaw hooks check' for eligibility.

---

**#998** | conf: 0.8 | validated: 0x | 2026-07-25

Internal hooks vs typed plugin hooks: internal hooks = file-based, operator-managed side effects on lifecycle events. Typed plugin hooks = api.on() with explicit contracts, priorities, merge rules, block/cancel semantics. Use typed hooks for prompt rewriting, tool blocking, message cancellation.

---

**#997** | conf: 0.85 | validated: 0x | 2026-07-25

Hook structure: directory with HOOK.md (metadata + docs) + handler.ts/js/index.ts/js. Managed via openclaw hooks list/enable/disable/info/check. Plugin-bundled hooks show as 'plugin:<id>'.

---

**#996** | conf: 0.9 | validated: 0x | 2026-07-25

Hooks event types: command:new, command:reset, command:stop, session:compact:before/after, session:patch, agent:bootstrap, gateway:startup/shutdown/pre-restart, message:received/transcribed/preprocessed/sent. Subscribe to bare family (command, session, agent, gateway, message) for all actions.

---

**#995** | conf: 0.8 | validated: 0x | 2026-07-25

Model selection for isolated cron: 1) Gmail hook model override, 2) per-job payload.model, 3) stored cron-session model override, 4) normal agent/default selection. Retry loop bounded to initial + 2 switch retries, then aborts.

---

**#994** | conf: 0.85 | validated: 0x | 2026-07-25

openclaw cron subcommands: add, list, rm, enable, disable, edit, run (debug fire now), runs (history), status. Docs: https://docs.openclaw.ai/cli/cron

---

**#993** | conf: 0.85 | validated: 0x | 2026-07-25

Heartbeat vs Cron: Heartbeat = periodic main-session turn (default 30min), batches checks with full context, no task records. Cron = precise timing, isolated execution, creates task records. Use cron for reports/reminders, heartbeat for inbox/calendar monitoring.

---

**#992** | conf: 0.8 | validated: 0x | 2026-07-25

Cron execution creates background task records. Default timeouts: isolated agent-turn jobs get 60-min cron watchdog before agents.defaults.timeoutSeconds (48h default). Command jobs: 10 min. Script payloads: 5 min. Use --timeout-seconds per job.

---

**#991** | conf: 0.85 | validated: 0x | 2026-07-25

Cron one-shot jobs (--at) auto-delete after success. Pass --keep-after-run to preserve. Recurring top-of-hour expressions (minute 0, wildcard hour) auto-stagger up to 5 min. Use --exact or --stagger 30s to control.

---

**#990** | conf: 0.9 | validated: 0x | 2026-07-25

Cron session targets: 'main' (requires payload.kind='systemEvent'), 'isolated' (fresh ephemeral session, requires payload.kind='agentTurn'), 'current' (bind to creating session), 'session:<id>' (persistent named session). Default: systemEvent→main, agentTurn→isolated.

---

**#989** | conf: 0.9 | validated: 0x | 2026-07-25

Cron schedule types: --at (one-shot ISO 8601 or relative like '20m'), --every (fixed interval: 10m, 1h, 1d), --cron (5/6-field cron expr + optional --tz), --on-exit (fire when watched command exits), --stream-command (batched lines from long-lived command).

---

**#988** | conf: 0.75 | validated: 0x | 2026-07-25

Session config under session.* controls lifecycle, compaction, pruning. multiAgent.* controls multi-agent routing and bindings. messages.* controls delivery, TTS, markdown rendering. talk.* controls Talk mode.

---

**#987** | conf: 0.8 | validated: 0x | 2026-07-25

models config: models.mode (merge|replace), models.providers for custom providers, models.providers.*.localService for on-demand local model servers, models.pricing.enabled (default true, controls OpenRouter/LiteLLM pricing fetch).

---

**#986** | conf: 0.85 | validated: 0x | 2026-07-25

MCP servers config under mcp.servers. Supports stdio (command+args) and remote (url+transport: streamable-http|sse). Per-server: enabled, requestTimeoutMs, connectionTimeoutMs, toolFilter (include/exclude with glob), auth: 'oauth', sslVerify, clientCert/clientKey.

---

**#985** | conf: 0.8 | validated: 0x | 2026-07-25

Gateway config: gateway.port (default 18789), gateway.bind (loopback|lan|tailnet|auto|custom), gateway.auth (none|token|password|trusted-proxy), gateway.mode (local). openclaw doctor --fix removes legacy bridge.* keys.

---

**#984** | conf: 0.85 | validated: 0x | 2026-07-25

agents.defaults.model: { primary: 'provider/model', fallbacks: ['provider/model2'] }. agents.defaults.models is a map for aliases: { 'anthropic/claude-sonnet-4-6': { alias: 'Sonnet' } }.

---

**#983** | conf: 0.85 | validated: 0x | 2026-07-25

Config hot-reload: Gateway watches openclaw.json and applies changes automatically. Rejected writes saved as <path>.rejected.<timestamp>. Gateway blocks writes that look like accidental clobbers (dropping gateway.mode, losing meta block, shrinking >50%).

---

**#982** | conf: 0.85 | validated: 0x | 2026-07-25

Config path: ~/.openclaw/openclaw.json (JSON5). Must be a regular file, NOT a symlink — OpenClaw does atomic rename writes that break symlinks. Override with OPENCLAW_CONFIG_PATH env var.

---

**#981** | conf: 0.9 | validated: 0x | 2026-07-25

Config two-bucket rule: root siblings = infrastructure + cross-agent defaults (gateway, channels, mcp, models, plugins, session, messages, multiAgent). agents.defaults = agent-loop behavior (workspace, model, thinking, heartbeat, memory, media, skills, sandbox). agents.entries can override both where schema allows.

---

**#980** | conf: 0.9 | validated: 0x | 2026-07-25

openclaw gateway is the WebSocket Gateway process. Flags: --port, --bind (loopback|lan|tailnet|auto|custom), --auth (none|token|password|trusted-proxy), --force (kill process on port). Gateway must be running for cron, channels, and agent sessions to work.

---

**#979** | conf: 0.85 | validated: 0x | 2026-07-25

openclaw doctor diagnoses config/channel/plugin issues. Use --fix to apply repairs (removes legacy keys like bridge.*, rotates stale entries, normalizes cron storage). Use --yes to skip prompts.

---

**#978** | conf: 0.9 | validated: 0x | 2026-07-25

openclaw config get/set/unset/validate/file/schema manage openclaw.json. Use dot paths: 'openclaw config get agents.defaults.model.primary'. Config is JSON5 (comments + trailing commas OK). Unknown keys cause Gateway to refuse startup.

---

**#977** | conf: 0.9 | validated: 0x | 2026-07-25

openclaw infer (alias: openclaw capability) is the CLI for provider-backed inference. Subcommands: model (text), image, audio, embedding, tts, video, list, inspect. Use 'openclaw infer model run' to run text inference with a specific model.

---

**#976** | conf: 0.95 | validated: 0x | 2026-07-25

OpenClaw CLI has ~40 top-level commands. Key ones: gateway, config, cron, hooks, sessions, agents, models, memory, message, skills, tasks, mcp, plugins, infer/capability, acp, channels, devices, doctor, status, logs. Commands with * have subcommands. Run <cmd> --help for details.

