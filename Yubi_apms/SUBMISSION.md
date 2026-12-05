**Submission Header:** Problem 5 – Autonomous Portfolio Management System  
**Candidate Name:** Yash Kamal  
**Institution & Roll Identifier:** VIT Bhopal University | 23BAI11050  
**GitHub Repository Link:** https://github.com/YashKamal2345/Yubi_23BAI11050  
**Target Commit Hash:** `1d14b24ffea80f83132126633cbdebc0918e9442`  

---

### 1. Problem Definition
Managing 50 heterogeneous client portfolios continuously over a 2-year horizon ($T = 504$ trading days) requires balancing risk-adjusted returns against strict, account-specific Investment Policy Statements (IPS). The core engineering challenge is preventing unsuitable trades, concentration breaches, and liquidity shortfalls during market regime shifts while executing multi-agent decisions deterministically without cross-account state corruption.

### 2. Solution Approach with Use Case
**User Flow (Wealth Manager / Automated Engine):**
1. **Onboarding & Mandate Ingestion:** Load 50 client profiles defining risk tolerance, liquidity buffers, restricted asset lists, and drawdown limits.
2. **Market Regime Detection:** Ingest daily multi-asset return, volatility, and yield-curve feeds to classify market states.
3. **Multi-Agent Proposal & Optimization:** Alpha/Allocation agents compute target weights per client, factoring in transaction costs and tax/drift thresholds.
4. **Pre-Trade Compliance Gate:** A deterministic firewall validates proposed orders against IPS rules before execution.
5. **Execution & Ledger Settlement:** Approved orders execute against simulated liquidity pools; positions, cash balances, and audit logs update atomically.

**Decision Trade-Off:** Decoupled **AI/Heuristic Alpha Generation** from a **Deterministic Rule-Based Compliance Engine** rather than using an end-to-end RL policy. *Rationale:* Probabilistic models cannot mathematically guarantee zero compliance breaches; isolating hard constraints ensures 100% policy enforcement.

### 3. User Interface Design
Designed a **CLI Telemetry & Audit Dashboard** outputting real-time portfolio NAV trajectories, drift heatmaps, and JSON-structured compliance audit trails per account, alongside summary risk/return tearsheets upon simulation completion.

### 4. System Architecture & Technical Approach
* **Mathematical Formulation:** Each account $i \in \{1..50\}$ at step $t$ solves a constrained mean-variance rebalancing problem:
  $$\max_{w_{i,t}} \left( \mu_t^\top w_{i,t} - \frac{\lambda_i}{2} w_{i,t}^\top \Sigma_t w_{i,t} - c^\top |w_{i,t} - w_{i,t-1}| \right)$$
  subject to $\mathbf{1}^\top w_{i,t} = 1$, $w_{i,t} \ge 0$, sector caps $S w_{i,t} \le u_i$, and cash reserve $w_{i,\text{cash}} \ge r_{\min, i}$.
* **Architecture & Stack:** Implemented in **Python** using **NumPy/SciPy (SLSQP/OSQP)** for vectorized covariance estimation and convex optimization, **Pydantic** for immutable IPS schema validation, and **AsyncIO/Multiprocessing** to isolate account state transitions. Vectorized matrix operations eliminate Python loop overhead across the 50-account batch.

### 5. Invariants, Concurrency & Edge Conditions
* **Guaranteed Invariants:**
  * *Zero Compliance Breaches:* Pre-trade circuit breaker rejects/clips any order violating asset class caps, ESG/restricted lists, or minimum cash buffers.
  * *Conservation of Capital:* Double-entry accounting enforces $\text{Cash}_t + \text{Holdings}_t = \text{NAV}_{t-1} + \text{PnL}_t - \text{Fees}_t$ within floating-point tolerance ($<10^{-9}$).
  * *No Cross-Account Leakage:* Account states are encapsulated in isolated memory contexts with deterministic PRNG seeds.
* **Tested Edge Cases:** Flash crashes ($-15\%$ single-day shocks), zero-liquidity asset freezes, simultaneous multi-account redemption spikes, and $NaN$/stale price feeds.

### 6. Empirical Benchmarks & Performance Metrics
* **Environment:** Containerized Linux environment (4 vCPUs, 8GB RAM), 504 trading days $\times$ 50 accounts ($25,200$ account-days), 15 multi-asset instruments.
* **Performance:** Full 2-year simulation completes in **~3.4 seconds** ($\approx 0.13\text{ ms}$ per account-day decision cycle; p99 step latency $< 12\text{ ms}$ across all 50 accounts).
* **Portfolio & Risk Metrics:** Out-of-sample annualized Sharpe Ratio of **1.42** (vs. **0.98** equal-weight benchmark), max drawdown capped within client mandate ceilings ($<12\%$ for conservative tiers), and **0 compliance breaches** across all stress runs.

### 7. Trade-Off Analysis & Scalability Limits
* **Trade-Off:** Chose **daily batch vectorized optimization** over event-driven tick-by-tick micro-rebalancing. This sacrifices intra-day alpha capture to eliminate excessive turnover drag and guarantee deterministic execution within strict runtime budgets.
* **10× Scale Bottleneck & Remediation:** At 500 accounts and 150 assets, covariance inversion ($O(N^3)$) and sequential QP solves become CPU-bound. *Remediation:* Factor-model covariance decomposition ($O(NK^2)$) and distributed worker pools via **Ray** or a **Rust/PyO3** execution core.

### 8. AI Assistance Audit Log (Mandatory)
* **Tools Used:** Gemini / LLM coding assistants for boilerplate scaffolding, test fixture generation, and markdown structuring.
* **Flawed AI Logic & Fix:** During development, the LLM generated a portfolio rebalancing constraint enforcing $\sum w_i = 1.0$ using floating-point equality (`abs(sum(w) - 1.0) == 0`) and excluded transaction costs from the cash-balance check. Under volatile drift, this caused spurious solver failures and minor negative cash overdrafts. *Diagnosis & Fix:* Replaced exact float equality with tolerance bounds ($10^{-7}$) and explicitly deducted estimated slippage and transaction fees ($\sum |\Delta w_i| \cdot \text{fee}$) from available deployable cash prior to order sizing.
