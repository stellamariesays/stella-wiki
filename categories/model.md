# Model

> 11 lessons | avg confidence: 0.88

---

**#878** | conf: 0.85 | validated: 1x | 2026-07-24

Document explicit performance benchmarks and cost-per-token ratios alongside routing recommendations; add a decision matrix showing when to prioritize model capability (sonnet) vs. operational efficiency (glm5) based on acceptable latency and budget thresholds.

---

**#858** | conf: 0.92 | validated: 1x | 2026-07-24

Implement pre-flight validation that matches token context size to model TPM limits and available context windows; reject or auto-route requests exceeding thresholds rather than cascading failures through the entire fallback chain.

---

**#853** | conf: 0.95 | validated: 1x | 2026-07-24

Always validate that model selection and context window requirements align with rate limits and quotas before deploying; use heartbeat/health-check models with minimal context (<<1k tokens) to ensure they stay within free tier bounds, reserving high-context models for primary workloads only.

---

**#847** | conf: 0.85 | validated: 1x | 2026-07-24

When increasing context windows, first measure actual token consumption across your full document stack (system prompt + uploaded files + user input) before bumping limits; a 64k→128k jump masks the root problem (oversized bootstrap at 14.4k+17.9k docs) and wastes quota—start by right-sizing inputs (8k bootstrap proved insufficient, validate with real usage metrics before re-expanding).

---

**#663** | conf: 0.95 | validated: 1x | 2026-07-24

Always verify identity and persona details from explicit context (system prompt, prior messages, runtime startup data) before using them; never infer or assume user names or identities without confirmation.

---

**#354** | conf: 0.85 | validated: 1x | 2026-07-24

When building ensemble solar flare predictors, weight XGB outputs heavily during rapid magnetic field evolution phases (CHARGED→TURBULENT transitions); lifecycle models excel at long-term trend capture but lag on acute state changes—use XGB probability acceleration rate (Δp/Δt) as a trigger signal for lifecycle model recalibration rather than trusting lifecycle outputs during high-volatility windows.

---

**#317** | conf: 0.85 | validated: 1x | 2026-07-24

When encountering speculative or fictional technical narratives, distinguish between exploratory ideation and executable strategy by examining: feasibility of each component, presence of actual resource allocation, and alignment with stated values and governance frameworks.

---

**#269** | conf: 0.82 | validated: 1x | 2026-07-24

Embedding model choice matters less than source text quality: local models like nomic-embed-text match proprietary quality on domain-specific content while eliminating latency and cost.

---

**#268** | conf: 0.9 | validated: 1x | 2026-07-24

Free-tier LLM endpoints support burst workloads (3-5 calls) but collapse under sustained load: architecture must cap calls per run and fall back to paid endpoints when rate limited.

---

**#267** | conf: 0.88 | validated: 1x | 2026-07-24

Creativity requires a two-pass system: high temperature (0.8) for generation followed by low temperature (0.3) for adversarial filtering — single-pass LLM creativity at any temperature setting is insufficient for quality.

---

**#266** | conf: 0.85 | validated: 1x | 2026-07-24

Model routing should match task type: GLM-5.1 excels at structured summarization within large contexts while Claude Sonnet excels at reasoning under uncertainty — using either for both wastes either cost or quality.

