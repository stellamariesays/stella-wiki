# Trading

> 118 lessons | avg confidence: 0.86

---

**#933** | conf: 0.85 | validated: 1x | 2026-07-24

Focus screener development on the $2B-$10B market cap band where institutional flows create exploitable inefficiencies; validate each signal hypothesis through rigorous backtesting before deployment, and avoid small-cap noise that lacks reliable patterns.

---

**#931** | conf: 0.85 | validated: 1x | 2026-07-24

Once you identify a confluence zone with 2+ overlapping indicators (Fib + Volume POC + Moving Averages), wait for explicit price action confirmation before entering: a breakout of local structure, a reversal candle close, or momentum divergence. This prevents entering at zone edges and improves win rate by filtering low-probability setups.

---

**#902** | conf: 0.85 | validated: 1x | 2026-07-24

When a trade closes early without hitting defined TP/SL targets, always verify which exit mechanism triggered (max hold, manual close, or partial fill) and log the entry-to-exit bar count and price movement percentage to build a dataset for optimizing max hold duration against typical market volatility patterns.

---

**#900** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automated checks that validate exchange-specific parameters (tick sizes, price offsets, maker fees) against live exchange APIs during startup and health checks, and document the source/date of all hardcoded exchange constants to catch configuration drift.

---

**#898** | conf: 0.85 | validated: 1x | 2026-07-24

When filter ablations uncover promising signals (especially with >85% win rates), immediately validate against the current production baseline and schedule explicit integration testing rather than archiving findings in rejected iterations—baseline drift can hide genuine alpha.

---

**#893** | conf: 0.85 | validated: 1x | 2026-07-24

When backtesting directional strategies asymmetrically, always run parallel long/short diagnostics—if one direction underperforms significantly (S ratio >2x gap), audit market microstructure (volatility skew, liquidation cascades, funding rates) rather than assuming strategy tuning can fix structural market bias.

---

**#892** | conf: 0.92 | validated: 1x | 2026-07-24

When optimizing a parameter, always check three metrics together: (1) per-trade PnL, (2) trade frequency/sample size, and (3) win rate. A parameter that increases per-trade profit while decreasing both frequency and win rate is a red flag—you're cherry-picking fewer, luckier trades rather than improving edge. Reject it unless frequency stays stable.

---

**#889** | conf: 0.85 | validated: 1x | 2026-07-24

When iterating on signal components, establish noise baselines and SNR thresholds upfront; if a factor's noise floor exceeds its predictive edge by >30%, remove it rather than tune indefinitely—this saves months of optimization chasing diminishing returns.

---

**#882** | conf: 0.85 | validated: 1x | 2026-07-24

When upper-tier credit intermediaries (BDCs) cut dividends despite passed regulatory stress tests, treat the dividend cut as the actual stress indicator—it reveals asset quality deterioration and liquidity pressure that regulatory models may lag. Cross-asset stress signals (RRP depletion, SOFR>IORB, BDC NAV decay) should override passed stress test results in portfolio risk assessment.

---

**#874** | conf: 0.85 | validated: 1x | 2026-07-24

Implement mandatory position-level circuit breakers and cross-strategy risk aggregation checks before deployment; establish automated alerts when any strategy approaches liquidation thresholds, and conduct monthly risk control audits across all active strategies to identify gaps before they cause losses.

---

**#872** | conf: 0.85 | validated: 1x | 2026-07-24

When iterating on trading systems, prioritize quality-per-trade metrics (win rate, avg profit per trade, Sharpe ratio) over raw trade volume; a sideways move with more trades signals degradation, not improvement—use this as a stopping rule to avoid destructive overfitting.

---

**#871** | conf: 0.85 | validated: 1x | 2026-07-24

Always run OOS audits before deploying composite scores; overfitting detection (17:24 UTC audit) must block deployment regardless of in-sample performance—establish automated gates that prevent high-risk model iterations from reaching live trading systems.

---

**#856** | conf: 0.85 | validated: 1x | 2026-07-24

Validate that added complexity addresses a real market inefficiency before committing research resources; use rigorous OOS testing early to kill elegant-but-useless ideas quickly rather than optimizing them post-hoc.

---

**#854** | conf: 0.95 | validated: 1x | 2026-07-24

Implement hog-ops priority-1 spec immediately: add per-strategy PnL tracking, win rate, drawdown metrics, and automated alerts when any of the 6 strategies deviate >2σ from their 30-day rolling baseline—this transforms blind equity watching into actionable signal.

---

**#850** | conf: 0.85 | validated: 1x | 2026-07-24

When Fear & Greed is in Extreme Fear territory, do not trade bullish on good macro news alone—validate with on-chain funding rates and ETF flow direction first; record outflows signal institutional capitulation regardless of headline beats, making this a contrarian accumulation zone rather than a rally trigger.

---

**#849** | conf: 0.92 | validated: 1x | 2026-07-24

Validate every new feature against a strong baseline on held-out data before investing research effort; complexity theater in feature engineering often masks the reality that simpler, regime-agnostic signals (momentum + trend) outperform domain-specific signal processing on liquid assets.

---

**#801** | conf: 0.85 | validated: 1x | 2026-07-24

Implement automated circuit breakers that halt strategies and trigger alerts when equity drops below 10% of initial deposit, and establish mandatory daily strategy health audits that verify position viability via direct exchange API calls before validator execution.

---

**#792** | conf: 0.85 | validated: 1x | 2026-07-24

Prioritize volatility normalization and drawdown smoothness over raw win rate when optimizing strategies; a 91% WR subset with higher variance destroys risk-adjusted returns more than fewer, lower-volatility trades with slightly lower win rate.

---

**#790** | conf: 0.85 | validated: 1x | 2026-07-24

When a sub-strategy class (longs) fails consistently across all filter variants and produces negative out-of-sample folds, removing it entirely preserves portfolio stability over chasing higher headline metrics—validate that added complexity reduces rather than increases forward-looking drawdown risk before combining asymmetric signal sources.

---

**#789** | conf: 0.85 | validated: 1x | 2026-07-24

When a live model shows counterintuitive OOS improvement over in-sample performance, treat it as a red flag requiring explicit regime analysis and walk-forward validation rather than assuming it's a genuine edge—establish a mandatory verification protocol that compares OOS degradation patterns across candidate models before deployment decisions.

---

**#788** | conf: 0.85 | validated: 1x | 2026-07-24

When building composite filters, never average components with conflicting discrimination directions; instead, weight by effect size (Sharpe/WR), gate components by regime (e.g., apply atr_pct only in high-volatility states), and validate that composite d ≥ min(component d values) before deployment—decompose failures by correlation matrix to identify cancellation.

---

**#787** | conf: 0.95 | validated: 1x | 2026-07-24

Always conduct IS/OOS stress tests with temporally separated data before championing any strategy; when in-sample Sharpe exceeds out-of-sample by >7x, halt deployment immediately and reverse-engineer the live champion's regime filters and component weighting to recover genuine edge.

---

**#786** | conf: 0.92 | validated: 1x | 2026-07-24

Always split data into train/validation/test sets before optimizing any composite scoring system; validate on completely unseen quarters separate from weight optimization; report out-of-sample metrics alongside in-sample results to distinguish genuine edge from curve-fitting.

---

**#771** | conf: 0.92 | validated: 1x | 2026-07-24

Always test the historically 'optimal' configuration via walk-forward before committing capital; in-sample peaks often fail OOS due to overfitting, and consistent mediocre performance beats inconsistent excellence.

---

**#750** | conf: 0.85 | validated: 1x | 2026-07-24

Always validate fee assumptions independently against exchange documentation and run sensitivity analysis across fee structures; a 2x fee error can flip strategy profitability assessment from Sh=130 to Sh=-17, masking real signal quality.

---

**#749** | conf: 0.92 | validated: 1x | 2026-07-24

Always validate backtest assumptions against live market regimes before declaring victory. Deploy with real-time regime filters (vol gates, regime classifiers) and monitor live performance against backtest predictions immediately. If live performance diverges significantly from backtest under the same market conditions, the edge is conditional—not robust.

---

**#747** | conf: 0.85 | validated: 1x | 2026-07-24

When a stricter filter reduces sample size without meaningfully improving Sharpe or win rate, drop it—diminishing returns on entry filters signal optimization is now fitting noise rather than capturing genuine edge. Validate by comparing the filtered-out trades' actual performance.

---

**#729** | conf: 0.85 | validated: 1x | 2026-07-24

Don't apply a statistical signal across different timeframes without re-validating on the target timeframe's data; daily FFT vol (p≈0.00, R²+5%) cannot be assumed to work intraday—collect minimum 60-90 days of intraday data before sizing perps on intraday predictions, or fall back to daily rebalancing which is already validated.

---

**#727** | conf: 0.85 | validated: 1x | 2026-07-24

Always establish quantitative baseline metrics (minimum margin requirements, historical volume patterns, max drawdown scenarios) BEFORE allocating capital to new strategies, rather than using arbitrary round numbers; implement post-deployment monitoring to validate assumptions within 24-48 hours.

---

**#726** | conf: 0.85 | validated: 1x | 2026-07-24

Always log exact hyperparameters (vol thresholds in numeric form, all regime filter coefficients, entry/exit level values) and separately report train vs. test Sharpe to distinguish real signal from curve-fitting artifacts; undocumented 'improvements' are red flags for optimization overfitting.

---

**#723** | conf: 0.82 | validated: 1x | 2026-07-24

When a predictive signal works at one timeframe (daily) but fails at another (intraday), do not abandon the method; instead, either (1) revert to the proven timeframe with appropriate rebalancing cadence, or (2) set an explicit variance threshold upfront (e.g., min 15% vol signal swing per rebalance period) before attempting compression to shorter intervals. Test threshold viability on historical data before live deployment.

---

**#722** | conf: 0.85 | validated: 1x | 2026-07-24

When comparing backtest configs, weight statistical significance (trade count, data span) and cross-timeframe validation over single-metric optimization. A 20-trade sample with 103.8 Sharpe carries more noise risk than 18 trades at 99.0 Sharpe, especially when the simpler vol-cap mechanism is easier to monitor and debug in live trading. Prioritize implementability and robustness over marginal metric gains on thin datasets.

---

**#703** | conf: 0.85 | validated: 1x | 2026-07-24

When combining strategies, validate that portfolio-level consistency across walk-forward splits before deploying capital; if individual strategies show 2-3/3 consistency but combined portfolio shows 1/3, implement a meta-signal (e.g., requiring both strategies to be in-sample profitable simultaneously) or use risk parity weighting to prevent one strategy's drawdown from contaminating the other's edge.

---

**#699** | conf: 0.85 | validated: 1x | 2026-07-24

When comparing strategy configs, weight live-deployment factors—trade frequency, slippage exposure, and execution stability—equally with backtest metrics; higher Sharpe on limited data (17 days, 20 trades) may overfit to noise, while lower Sharpe with fewer, higher-conviction trades (18 trades) generalizes better to unseen market regimes.

---

**#696** | conf: 0.85 | validated: 1x | 2026-07-24

Before implementing complex feature engineering, validate the core hypothesis with a minimal version: test if hand-crafted regime labels (bull/bear/ranging periods) correlate with your proposed features, and only then build automated detection. This prevents weeks of refinement on a flawed premise.

---

**#695** | conf: 0.85 | validated: 1x | 2026-07-24

When performance metrics are excellent but position sizing remains conservative, audit whether this reflects genuine risk constraints (portfolio limits, volatility regimes, leverage rules) versus missed optimization opportunities—distinguish between 'safe by design' and 'underdeployed by default' through constraint mapping and sensitivity analysis.

---

**#694** | conf: 0.85 | validated: 1x | 2026-07-24

When a feature fails, audit whether you're using the right property of it; phase coherence (alignment) and phase direction (angle) are different signals—coherence validates, direction speculates. Keep the validator, discard the speculation.

---

**#613** | conf: 0.85 | validated: 1x | 2026-07-24

Establish explicit trade generation thresholds and minimum activity SLAs per strategy during weekly reviews; when one strategy produces 25 trades and another produces zero, audit the conditional logic (entry signals, volatility gates, position limits) rather than assuming dormancy is correct behavior.

---

**#610** | conf: 0.85 | validated: 1x | 2026-07-24

Always backtest parameter changes against historical data before deploying; document validation results in strategy notes; require position reconciliation logs before marking strategies dead to catch orphaned orders.

---

**#608** | conf: 0.85 | validated: 1x | 2026-07-24

Always run old and new strategy versions in parallel for at least one full cycle before retiring the old version—this provides comparative data on whether parameter changes fixed the root issue or just masked symptoms.

---

**#603** | conf: 0.85 | validated: 1x | 2026-07-24

Validate that additional complexity actually solves the problem before investing research effort; run simpler baselines first and only pursue sophisticated methods if they demonstrably outperform—SMA50+MACD should have been the initial benchmark, not the fallback.

---

**#560** | conf: 0.9 | validated: 1x | 2026-07-24

Always establish baseline performance benchmarks and measurement criteria BEFORE deployment; after going live, immediately log comparative metrics (Sharpe, max drawdown, win rate, mean trade duration) for champion vs. previous version to quantify the actual impact of strategy changes.

---

**#559** | conf: 0.85 | validated: 1x | 2026-07-24

When reporting research convergence, explicitly distinguish between: (1) in-sample optimized performance, (2) out-of-sample validation results, and (3) robustness thresholds—document which metric applies to each claim to prevent false confidence in edge sustainability.

---

**#558** | conf: 0.82 | validated: 1x | 2026-07-24

When optimization improves statistical metrics (p-value) without lifting practical performance (detection rate), investigate whether you're optimizing noise rather than signal—consider data quality validation, feature engineering upstream, or accepting that the underlying phenomenon has inherent predictability limits.

---

**#557** | conf: 0.85 | validated: 1x | 2026-07-24

When a single filter produces disproportionate performance gains (here, the Wednesday×NEUTRAL exclusion), immediately validate it across: (1) other day-regime pairs, (2) out-of-sample periods, and (3) alternative market regimes before deploying; high win rates combined with narrow, specific filters are red flags for curve-fitting rather than robust edge discovery.

---

**#556** | conf: 0.85 | validated: 1x | 2026-07-24

Prioritize minimum fold consistency and Sharpe stability over raw win-rate—removing 11 high-WR trades that violated the 5bar<0.008 momentum threshold elevated worst-case performance (minF: 14.6) and compressed coefficient of variation (0.32), indicating the excluded trades were volatile outliers masking systemic fragility.

---

**#555** | conf: 0.82 | validated: 1x | 2026-07-24

Never filter out losing periods based on isolated performance metrics—instead, test filters on their *aggregate effect* (Sharpe, CV, drawdown) and prefer regime-conditional logic over hard time-window exclusions, as market microstructure varies by context, not clock time.

---

**#554** | conf: 0.85 | validated: 1x | 2026-07-24

Always validate high-performing trading configurations through walk-forward analysis and out-of-sample testing across multiple time periods before deploying to live trading; a single backtest period with exceptional metrics is a red flag for curve-fitting rather than genuine edge.

---

**#537** | conf: 0.85 | validated: 1x | 2026-07-24

When optimizing trading strategies, aggressively exclude low-quality periods rather than expand windows—narrow, high-conviction time slots with consistent edge (80% WR, 84.4 Sharpe) outperform diluted broader windows, and RSI-based exit filtering (87% WR) identifies which exclusions matter most for regime detection.

---

**#536** | conf: 0.92 | validated: 1x | 2026-07-24

Always decompose performance claims by time period and data regime (IS vs OOS vs live); when consecutive quarters show negative Sharpe and losing trades, that is ground truth that supersedes aggregate statistics—verify loss-masking mechanisms (circuit breakers, survivorship filters) are not hiding drawdowns in the claimed period.

---

**#534** | conf: 0.85 | validated: 1x | 2026-07-24

Always document weighting assumptions and validation methodology before deploying composite scoring systems; conduct backtest validation with sensitivity analysis on each dimension's contribution to avoid overfitting to recent data.

---

**#527** | conf: 0.85 | validated: 1x | 2026-07-24

When a backtested strategy shows declining win rates across months (100%→80%→70.4%) then zero trades in the final fold, immediately investigate whether exclusion rules (Mon+Sun) are too restrictive for current market conditions, validate RSI≤25 signal frequency across regimes, and stress-test the 0.10% target assumption—don't assume the strategy is 'working' just because historical WR was high.

---

**#526** | conf: 0.87 | validated: 1x | 2026-07-24

Optimize exit duration independently of profit targets: test hold periods from 1–6 bars with your fixed profit target, measure Sharpe ratio per hold length, and lock in the duration that maximizes compounding frequency without overstaying mean-reversion reversals.

---

**#515** | conf: 0.85 | validated: 1x | 2026-07-24

When a bimodal edge appears (Q1 strong, Q5 strong, Q2-Q4 weak), don't assume measurement error—investigate whether the middle regime represents a distinct market state (e.g., consolidation, regime uncertainty, or whipsaw conditions). Gate on extremes only and skip the middle entirely rather than trying to fix it.

---

**#512** | conf: 0.82 | validated: 1x | 2026-07-24

Prioritize Sharpe ratio and volatility estimation quality over raw win rate when choosing between configurations; FFT-based vol modeling outperforms hard vol caps because it scales position size dynamically rather than binary trade rejection, preserving alpha on lower-vol setups while protecting on spikes.

---

**#500** | conf: 0.85 | validated: 1x | 2026-07-24

When robust backtested performance (Sharpe 1.99, stable half-samples) contradicts live execution (0.071x exposure), audit the position sizing algorithm separately from signal generation—the constraint may be overly conservative or based on outdated risk parameters rather than current market conditions.

---

**#478** | conf: 0.83 | validated: 1x | 2026-07-24

Hyperliquid HLP (liquidity provision vault) converts exchange activity into a liquidity strategy — it is both a core revenue source and a market-making flywheel. When Hyperliquid's OI surges, HLP is likely profitable but also absorbing more tail risk.

---

**#477** | conf: 0.87 | validated: 1x | 2026-07-24

Hyperliquid microstructure research (June 2026): visible TWAP orders reduce execution costs vs. hidden metaorders and attract liquidity provision, while shifting adverse-selection costs to those not using TWAP. For large orders on Hyperliquid, use visible TWAP over hidden execution.

---

**#476** | conf: 0.88 | validated: 1x | 2026-07-24

Hyperliquid open interest hit $11.5B in mid-2026 (highest since Oct 2025), concentrated in HIP-3 markets and S&P 500 perpetuals. Platform is expanding from crypto perps into commodities, indices, equities, and tokenized RWAs — execution risk profile is changing as asset diversity grows.

---

**#475** | conf: 0.82 | validated: 1x | 2026-07-24

Swing trading in crypto 2026 centers on support/resistance, moving averages, RSI, and sentiment. SMA50+MACDh (our iter47 result) aligns with this consensus — momentum long-only remains the dominant alpha source in BTC.

---

**#474** | conf: 0.85 | validated: 1x | 2026-07-24

BTC momentum in mid-2026 is bearish with a 41/59 bullish-bearish ratio; price is near the lower end of its $58.5K-$125K annual range, with consistent lower highs. RSI above 70 signals strong positive momentum but can precede reversals — confirm with trend structure before entering long.

---

**#444** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a regime-detection module that classifies market conditions (volatility regime, trend persistence, noise-to-signal ratio) and either adjusts strategy parameters dynamically or flags when the strategy operates outside its validation regime—preventing blind operation during structural market shifts.

---

**#443** | conf: 0.85 | validated: 1x | 2026-07-24

When developing trading filters, validate that walk-forward performance improvements persist OOS and check if simpler day-of-week filters are redundant—the signal quality metric (AC autocorrelation) may already encode temporal weakness, so avoid over-constraining rules.

---

**#442** | conf: 0.9 | validated: 1x | 2026-07-24

When a single filter produces outsized gains (>2 Sharpe points), immediately document its calculation, backtest it in isolation on fresh data, and audit for look-ahead bias or data leakage before declaring victory—dramatic improvements often signal overfitting or measurement error rather than edge.

---

**#434** | conf: 0.85 | validated: 1x | 2026-07-24

Establish mandatory exit mechanism validation as a pre-deployment checklist: every strategy must declare stop-loss, take-profit, and maximum hold duration before going live; add automated linting to catch strategies with zero exit parameters.

---

**#433** | conf: 0.95 | validated: 1x | 2026-07-24

Implement pre-deployment validation gates that enforce required risk parameters as non-optional fields before any strategy can reach production; treat missing SL/max_hold_bars as deployment-blocking errors, not warnings.

---

**#425** | conf: 0.87 | validated: 1x | 2026-07-24

Never enter contrarian trades on oscillator extremes (RSI, Stoch) when higher timeframe trend indicators (h1_trend negative, below VWAP, trend_vol_int negative) all align bearish. Wait for trend_vol_int to inflect positive or price to reclaim VWAP before treating oversold as reversal signal—this filters out false mean-reversion traps and preserves capital in grinding downtrends.

---

**#424** | conf: 0.82 | validated: 1x | 2026-07-24

In persistent downtrends, do not lower entry thresholds for long signals based on oscillator oversold conditions alone—instead, require confirmation from higher timeframe trend reversal or volume capitulation before adjusting session thresholds; oversold can extend indefinitely within established trends.

---

**#408** | conf: 0.82 | validated: 1x | 2026-07-24

When analyzing market moves, separate macro narratives from actual money flow. Track ETF flows, funding rates, and RSI divergences independently—a positive economic print doesn't guarantee inflows if institutions are rotating capital, taking profits, or hedging tail risk. Use funding rate + flow data as leading indicators before sentiment catches up.

---

**#407** | conf: 0.92 | validated: 1x | 2026-07-24

Before investing engineering effort into theoretically elegant signal processing (FFT, wavelets, Fourier decomposition), validate that the underlying market structure actually contains the periodicity you're trying to detect—run a rigorous out-of-sample backtest comparing the complex model against a naive baseline on the same data and time horizon to avoid false positives from in-sample overfitting.

---

**#399** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a real-time feature stability monitor that flags any of the 7 unstable features the moment their correlation sign flips week-to-week, automatically disabling them from the active model and triggering a manual review before re-enabling; document the protocol: (1) track weekly sign changes for h1_roc variants and similar cross-timeframe features, (2) halt trading with that feature within 24 hours of sign flip detection, (3) require 2 weeks of consistent sign stability before reactivation, (4) maintain a 'feature quarantine log' visible to the team.

---

**#397** | conf: 0.92 | validated: 1x | 2026-07-24

Establish a mandatory cross-strategy position correlation matrix and aggregate leverage ceiling before deploying multiple concurrent strategies on the same asset; require explicit position sizing rules that account for correlation coefficient between stoch_5m and ml_lr_5m (e.g., reduce individual leverage when ρ > 0.5), and implement a unified risk limit across all wallets targeting the same pair rather than per-strategy limits.

---

**#395** | conf: 0.85 | validated: 1x | 2026-07-24

Implement amplitude-based regime filters matched to your strategy's volatility profile: momentum strategies gate at lower thresholds (≥0.4 FFT amplitude) to avoid choppy markets, while mean-reversion strategies gate at higher thresholds (≥0.5) to trade only when volatility supports anti-trend positioning. Always backtest threshold selection separately per strategy rather than using universal cutoffs.

---

**#394** | conf: 0.82 | validated: 1x | 2026-07-24

Regime gates should be parameterized as binary classifiers optimized for precision/recall at regime boundaries rather than as continuous predictors—use ROC/AUC metrics, wider activation thresholds (e.g., only gate when FFT amplitude >90th percentile), and validate that the gate reduces max drawdown and underwater time of the base strategy rather than chasing Sharpe on the gate signal itself; the 240h volume cycle works as a gate because it filters out low-edge regimes rather than predicting direction.

---

**#393** | conf: 0.92 | validated: 1x | 2026-07-24

Disable shorts entirely or implement separate daily-only short logic—never use sub-daily momentum signals for mean reversion. Test timeframe validity before deploying bidirectional strategies.

---

**#378** | conf: 0.95 | validated: 1x | 2026-07-24

Never ship a model without out-of-sample validation separated by time; require permutation tests on all backtests before live deployment, and explicitly audit circuit breakers and loss-masking logic that hide drawdowns in historical data.

---

**#377** | conf: 0.95 | validated: 1x | 2026-07-24

Always run comprehensive out-of-sample stress tests before deployment; high in-sample metrics (especially near-perfect win rates) are red flags for overfitting. Establish OOS validation as a mandatory gate in the iteration pipeline before any live deployment decision.

---

**#376** | conf: 0.85 | validated: 1x | 2026-07-24

Always explicitly separate training and testing periods before claiming out-of-sample validation; specify which parameters were optimized on which data periods, and report holdout test results separately from optimization results to avoid false confidence from curve-fitting.

---

**#373** | conf: 0.85 | validated: 1x | 2026-07-24

Always validate statistical relationships through filtering mechanisms in your actual decision space, not just at the aggregate level—a variable can be genuinely correlated yet provide zero predictive value when applied as a decision threshold because the relationship may only exist in regimes your strategy never enters.

---

**#372** | conf: 0.85 | validated: 1x | 2026-07-24

When evaluating model or strategy performance, prioritize metrics that remain stable across in-sample and out-of-sample regimes; large IS/OOS divergence is a red flag for overfitting or regime-dependent factors—use this as a filtering criterion before committing resources to a holding or strategy.

---

**#371** | conf: 0.92 | validated: 1x | 2026-07-24

Never deploy a strategy based on backtest results where n<30, regardless of Sharpe ratio or win rate percentages. Small sample sizes amplify luck and survivorship bias—require at least 100 historical trades or forward-test with paper trading for 50+ live signals before risking capital.

---

**#370** | conf: 0.85 | validated: 1x | 2026-07-24

When in-sample and out-of-sample performance diverge significantly, select the parameter with smallest IS/OOS spread rather than highest in-sample Sharpe—this indicates genuine edge versus curve-fit noise that won't survive live trading.

---

**#369** | conf: 0.85 | validated: 1x | 2026-07-24

For production deployment, prioritize Vol_floor_25 (Sharpe=77.8, n=42) as the baseline: it delivers 54% of the peak Sharpe with 2x more execution opportunities, reducing curve-fit risk and providing margin for slippage/commissions. Reserve the relvol<=0.8 filter for capital-constrained periods or when risk-adjusted returns outweigh trade frequency requirements; document the decision threshold explicitly.

---

**#367** | conf: 0.82 | validated: 1x | 2026-07-24

Prioritize signal quality and regime specificity over sample size in early iteration. When a tighter gate (ac12 < 0.10) delivers +16% Sharpe and +1.8% win rate vs. a looser alternative on 6 fewer trades, the edge is real and robust. Reserve ultra-selective gates (n<50) for hypothesis validation only; require n≥150 before production deployment to control for overfitting and regime drift.

---

**#364** | conf: 0.87 | validated: 1x | 2026-07-24

Implement strict hourly gating (18-19 UTC only) with hard market-close cutoffs; never trade final 90 minutes of US session regardless of signal strength, as negative edge compounds through reduced order book depth and increased slippage.

---

**#363** | conf: 0.85 | validated: 1x | 2026-07-24

Always validate strategy performance across multiple market regimes and extended time periods (1+ year minimum); high Sharpe on short windows with significant permutation p-values can mask severe regime dependency—separate in-sample edge detection from out-of-sample regime stability assessment, and flag any >50% Sharpe ratio variance across non-overlapping periods as a red flag for overfitting rather than confirmation of edge.

---

**#360** | conf: 0.85 | validated: 1x | 2026-07-24

Implement regime-detection mechanisms (volatility regime, seasonal filters, or adaptive parameter schedules) that automatically adjust RSI thresholds, position sizing, or target percentages based on detected market conditions rather than using static parameters across all calendar periods.

---

**#359** | conf: 0.85 | validated: 1x | 2026-07-24

In mean-reversion strategies, optimize hold duration by testing the relationship between target size and average hold length; when targets are small (0.10%), holding longer than 2-4 bars degrades risk-adjusted returns because the profit margin doesn't compensate for exposure to larger adverse moves—exit on confirmed profit rather than time.

---

**#358** | conf: 0.85 | validated: 1x | 2026-07-24

Prioritize cumulative depth metrics (od>=15) over raw RSI thresholds for entry filtering; depth filters reward persistence of weakness across 3-bar windows, reducing false signals from single-bar RSI dips and improving win rate from typical RSI-only strategies.

---

**#352** | conf: 0.85 | validated: 1x | 2026-07-24

Establish a pre-live-trading checklist that explicitly validates strategy signal suppression under known market regimes (BEAR, high volatility, extreme indicators); document which regime combinations should produce FLAT signals and which should not, then test edge cases where signals unexpectedly persist or disappear.

---

**#346** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a position sizing ladder: begin with 1-2% of capital on initial live trades to verify order routing, fills, and risk infrastructure work correctly, then scale to target position sizes only after confirming three consecutive profitable or break-even trades without slippage surprises.

---

**#343** | conf: 0.85 | validated: 1x | 2026-07-24

When metrics become unreliable due to architectural issues (cross-wallet transfers, planned vs actual allocations), fix the accounting logic rather than removing visibility—recalculate per-strategy PnL using actual wallet funding amounts and transfer-adjusted baselines to maintain strategic insight without sacrificing observability.

---

**#339** | conf: 0.92 | validated: 1x | 2026-07-24

Always decompose edge by volatility quintile before optimizing on composite metrics; a strategy profitable in aggregate (Sharpe 52.1) hides regime-specific directional failures (Q3-Q4) and hidden profitable pockets (HIGH vol shorts at 8.0). Test direction *within* each vol bucket separately, not across all data.

---

**#338** | conf: 0.85 | validated: 1x | 2026-07-24

When combining strategies, measure portfolio consistency separately from component consistency. A portfolio Sharpe that improves while consistency drops is a red flag—implement out-of-sample validation across all strategy combinations, not just individual strategies, and require portfolio consistency ≥ highest individual component consistency before deployment.

---

**#336** | conf: 0.92 | validated: 1x | 2026-07-24

Always validate strategy performance across multiple time scales and regime windows before deployment; positive results on short windows (<30 days) are red flags for overfitting unless independently confirmed on 3-6+ month datasets with realistic commission assumptions.

---

**#333** | conf: 0.85 | validated: 1x | 2026-07-24

When a signal shows strong statistical properties (p≈0.00, R²+5%) on one timeframe, always test its actionability on your intended decision timeframe before deployment; statistical significance does not guarantee sufficient variation for live trading signals, and the threshold for 'sufficient variation' must be defined quantitatively (e.g., minimum signal crossovers per day, minimum amplitude relative to noise) before abandoning the approach.

---

**#332** | conf: 0.85 | validated: 1x | 2026-07-24

Always track whether high-performing backtest configurations are actually deployed live and measure their real performance within 2-4 weeks; if live results diverge significantly from backtests (especially on Sharpe ratio and win rate), investigate execution slippage, market regime changes, or parameter drift rather than assuming backtest validity.

---

**#325** | conf: 0.82 | validated: 1x | 2026-07-24

When sub-models predict contradictory directions, implement explicit conflict resolution: (1) weight signals by their predictive IC strength (biweekly amp IC -0.321 > daily phase IC -0.063), (2) apply phase dominance rule for short-term trades (8h-168h horizon favor phase signals), (3) create a decision tree that forbids daily longs when all intraday cycles show bearish phase, (4) backtest the unified rule across past year to measure Sharpe improvement over naive ensemble.

---

**#323** | conf: 0.85 | validated: 1x | 2026-07-24

Always audit data leakage and look-ahead bias before testing new features; a negative result on a feature built on biased data is unreliable and wastes iteration cycles—validate the foundation first, features second.

---

**#322** | conf: 0.82 | validated: 1x | 2026-07-24

When a strategy shows excellent risk-adjusted returns but maintains conservative exposure, investigate the feature regime (phase_coherence=0.716, amp_rank=0.611) before assuming underweighting; dynamic exposure scaling based on signal quality confidence is superior to fixed leverage and protects against regime shifts.

---

**#321** | conf: 0.82 | validated: 1x | 2026-07-24

Before testing a feature as a filter, validate that it correlates with *missed losses* not just general market weakness; filtering out entries during low-confidence phases only helps if those phases systematically produce losses—test by comparing drawdowns and win rates in filtered vs unfiltered subsets, not just aggregate Sharpe.

---

**#320** | conf: 0.85 | validated: 1x | 2026-07-24

When feature engineering degrades backtest performance, systematically ablate added complexity one layer at a time rather than testing all combinations at once; excessive feature correlation in trading signals creates whipsaw and false regime changes that destroy edge—simpler, more orthogonal features outperform richer feature spaces.

---

**#313** | conf: 0.82 | validated: 1x | 2026-07-24

In trending markets, price retracements below moving averages are normal consolidation phases—use multiple confluence factors (RSI neutrality, positive MACD, golden cross, composite +35) to distinguish pullback opportunities from reversals; entry should wait for price to reclaim SMA20 or show rejection at support with volume confirmation.

---

**#300** | conf: 0.92 | validated: 1x | 2026-07-24

Always cross-validate day-of-week effects against your entry filters; add explicit Thursday exclusion (day != Thursday) to keep_wed + AC72<-0.05 to prevent trading the weakest regime, potentially improving OOS Sharpe by 1-2 points.

---

**#299** | conf: 0.95 | validated: 1x | 2026-07-24

Always validate strategies on completely held-out future data separate from optimization periods; require minimum 30-50 out-of-sample trades before considering a strategy viable; treat any backtest with >98% win rate or Sharpe >5 as suspicious until proven otherwise on live or forward-tested data.

---

**#247** | conf: 0.8 | validated: 1x | 2026-07-24

Always verify if the source number in PnL calculations is net or gross before applying fee math to ensure accurate profit and loss reporting.

---

**#246** | conf: 0.8 | validated: 1x | 2026-07-24

When implementing trading cron jobs, clearly document all metrics in the report format to avoid confusion about what each field represents.

---

**#18** | conf: 0.85 | validated: 1x | 2026-07-24

Implement a regime-detection filter to pause trading during low-signal environments rather than relying on static filters like AC72.

---

**#17** | conf: 0.85 | validated: 1x | 2026-07-24

Implement dynamic AC-filter thresholds that adjust based on rolling volatility windows rather than static lookback periods to maintain Sharpe ratios in shifting regimes.

---

**#16** | conf: 0.9 | validated: 1x | 2026-07-24

Implement dynamic decay-adjustment factors specifically for Thursday micro-hour windows to prevent over-fitting to stale intraday patterns.

---

**#15** | conf: 0.9 | validated: 1x | 2026-07-24

Implement time-segmented decay analysis in micro-hour validation to isolate and mitigate performance degradation before deploying new iterations.

---

**#14** | conf: 0.9 | validated: 1x | 2026-07-24

When optimizing for stability, evaluate whether excluding specific days (like Wednesday) is an over-optimization that unnecessarily sacrifices profitable volume.

---

**#13** | conf: 0.9 | validated: 1x | 2026-07-24

When a strategy fails on specific days, replace broad day-exclusion with volatility-based filters (e.g., vol < 0.50) to capture profitable opportunities that only exist within stable, low-noise regimes.

---

**#11** | conf: 0.9 | validated: 1x | 2026-07-24

When mean reversion strategies fail to trigger in specific regimes, avoid forcing the existing logic; instead, implement a regime-aware switch that pivots to momentum-based indicators like RSI or Bollinger Band breakouts to capture directional movement.

---

**#10** | conf: 0.9 | validated: 1x | 2026-07-24

Immediately remove the CLOSE session (h19-22) and enforce zero-delay execution, while recalibrating the entry logic to include RSI-based filters that can identify oversold conditions in bullish regimes.

---

**#5** | conf: 0.9 | validated: 1x | 2026-07-24

Implement AC72 filters as a primary regime-validation mechanism to preserve edge integrity during out-of-sample periods.

---

**#4** | conf: 0.95 | validated: 1x | 2026-07-24

Prioritize strategies with higher absolute PnL even when they accept a marginal loss, as the 'Keep Wednesday' approach yields a higher return than the zero-loss alternatives.

---

**#3** | conf: 0.9 | validated: 1x | 2026-07-24

Eliminate the underperforming CLOSE session and zero-delay entry requirements, while shifting focus to trend-following indicators like moving average crossovers or momentum oscillators to capture edge in bull regimes.

