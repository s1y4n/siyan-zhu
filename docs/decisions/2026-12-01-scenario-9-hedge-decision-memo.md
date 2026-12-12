# FX Hedging Decision Memo — Scenario 9

**To:** Chief Financial Officer, U.S. Laboratory Instruments Manufacturer  
**From:** Siyan Zhu, Treasury / FP&A Analyst  
**Date:** December 1, 2026  
**Subject:** Recommendation for the €5.1 million EUR receivable  
**Market-data valuation date:** November 20, 2026

**Decision requested.** Approve a forward contract covering the full €5,100,000 receivable, subject to the bank confirming that 1.1705 USD/EUR is an executable rate for the May 7, 2027 settlement date with acceptable transaction and credit terms. If the assigned quote cannot be confirmed, approve the money-market hedge as the default fallback, subject to confirmation of actual borrowing and investment rates. This strategy supports the company's primary objective of securing predictable USD cash flows.

## A. Exposure Summary

The company expects to receive €5.1 million from an Austrian research institute on May 7, 2027. Its operating cash flows are measured in U.S. dollars, so the eventual USD value of this fixed EUR receivable depends on the exchange rate at collection. Euro depreciation would reduce the company's dollar receipts and could complicate budgeting for manufacturing and operating costs.

The November 20 model uses an ECB EUR/USD reference rate of **1.0990**, a **4.51%** one-year U.S. Treasury yield proxy, and a **3.372%** 12-month Euribor proxy. The assigned forward quote is **1.1705 USD/EUR**; the modeled option premiums remain those given in Scenario 9. Calculations retain the assignment's 182-day ACT/360 assumption. These figures support a scenario comparison, not an executable transaction valuation.

## B. Hedge Outcomes and Decision Implications

| Strategy | Modeled USD proceeds at reference spot | Implication for the decision |
|---|---:|---|
| **No hedge** | **$5,604,900.00** | Preserves all potential gains from EUR appreciation, but exposes the entire receivable to a weaker euro. This figure is illustrative, not guaranteed. |
| **Forward** | **$5,969,550.00** | Highest fixed modeled amount; no upfront option premium. Attractive only if the assigned rate and maturity are confirmed. |
| **Money market** | **$5,636,605.74** | Fixes a theoretical USD amount through EUR borrowing and USD investment; depends on actual borrowing capacity and company-specific rates. |
| **EUR put** | **$5,503,704.11** | Establishes a modeled net floor while retaining EUR upside above the strike; costs an upfront premium and its financing opportunity cost. |

At the reference spot, the forward exceeds remaining unhedged by **$364,650.00**, the money-market hedge by **$332,944.26**, and the put by **$465,845.89**. These comparisons favor securing the receivable rather than leaving a large foreign-currency exposure unprotected, assuming the firm's priority is predictable USD cash flow.

The model also calculates a EUR call option for a *payable*, with a reference cost of **$5,759,301.97** at the base-case spot. It is not an appropriate hedge for this EUR receivable and is excluded from the strategy ranking.

## C. Sensitivity Interpretation

The model tests 11 settlement exchange rates, from **1.04405 USD/EUR (−5%)** to **1.15395 USD/EUR (+5%)** relative to the reference spot. The assigned forward yields **$5,969,550** in every case, while the money-market proceeds remain fixed at approximately **$5,636,606**. Unhedged receipts rise or fall with the future EUR/USD rate, and the put creates a floor before participating in appreciation.

At **−5%**, unhedged receipts fall to **$5,324,655**, while the put protects **$5,503,704.11** and the forward retains **$5,969,550**. At **+5%**, the company receives **$5,885,145** without a hedge or **$5,783,949.11** with the put, but the assigned forward still delivers **$84,405 more than remaining unhedged**. The forward ranks first throughout this specific ±5% grid because its assigned exchange rate is above even the highest tested settlement rate. That does not imply a forward will always outperform in a larger EUR appreciation scenario.

The central tradeoff is **certainty versus flexibility**. A forward fixes receipts without paying an option premium but forfeits gains beyond its locked-in rate. A put provides protection and retains appreciation potential, at a quantifiable upfront cost. The money-market approach fixes a modeled USD amount but introduces funding and operational requirements.

## D. Recommendation and Forward-Parity Assessment

**Recommend a full-notional forward, subject to confirmation—not unconditional execution.** At the assigned rate, its $5.97 million proceeds deliver the highest amount under all 11 modeled scenarios and support budget certainty without the put's premium. For a manufacturer expecting a substantial known foreign-currency receipt, this is a persuasive outcome *if the quote can actually be obtained for the right date*.

The crucial qualification is the interest-rate-parity check. Using the November 20 spot and proxy rates, the **CIP-implied forward is 1.10521681 USD/EUR**, versus the assigned **1.1705** quote. The quote is **0.06528319 USD/EUR (5.9068%) higher**, equivalent to **$332,944.26** on €5.1 million. The parity warning remains flagged in the model, as it should.

This gap does **not** establish a realizable arbitrage profit. The assigned forward has not been independently confirmed; it is described as a one-year quote despite the 182-day modeling horizon. The modeled rates are also dissimilar one-year proxies rather than matched, executable borrowing and lending rates. In addition, November 20 to the stated May 7 settlement is **168 calendar days**, whereas the scenario explicitly retains 182 days for comparison. Consequently, the forward's modeled advantage may disappear when a firm, maturity-matched quote and real funding terms are obtained.

Before proceeding, Treasury should (1) request a firm EUR/USD forward quote for €5.1 million settling May 7, 2027; (2) confirm bank spreads, fees, collateral and credit terms; and (3) obtain actual EUR borrowing and USD investment rates for an equivalent money-market hedge.

If the bank cannot confirm the assigned forward rate of 1.1705, I recommend approving the money-market hedge as the default fallback. Under the current model, it locks in $5,636,605.74, which is $132,901.63 higher than the EUR put's protected net floor of $5,503,704.11. This provides greater cash-flow certainty and better supports the company's operating budget.

The EUR put would outperform the money-market hedge if the settlement exchange rate exceeds approximately 1.12506 USD/EUR, calculated as ($5,636,605.74 + $101,195.89) / €5,100,000. This represents approximately 2.37% EUR appreciation from the reference spot of 1.0990. At the +5% sensitivity scenario, the put would generate $147,343.37 more than the money-market hedge.

I would switch to the EUR put if management prioritizes participation in EUR appreciation, accepts the $98,940 upfront premium and lower protected floor, and has a reasonable basis for expecting the settlement rate to exceed the break-even rate. The put would also become an alternative if the required EUR borrowing facility is unavailable. Any updated transaction prices must be entered into the model to recalculate the break-even rate before execution.

## E. Executive Justification and Next Actions

The primary rationale for hedging is to stabilize USD receipts available for the operating budget, cash forecasting, and planned spending. The forward offers the cleanest modeled certainty and requires no upfront option premium, though bank credit or collateral requirements could affect liquidity. The money-market hedge may provide comparable certainty but requires borrowing approximately **€5,014,516**, converting the euros, and investing approximately **$5,510,953** under proxy rates; actual facilities and pricing must be confirmed.

The EUR put requires **$98,940** immediately, with a modeled settlement-date cost of **$101,195.89** after accounting for foregone USD interest. That cost buys a protected floor plus upside participation. It would be more compelling if management deliberately prioritized retaining EUR upside and accepted the cash premium as the cost of that flexibility. Leaving the full receivable unhedged avoids explicit hedging costs but leaves the company exposed to adverse exchange-rate movements.

**Final decision:** Approve the full-notional forward if the bank confirms the assigned rate of 1.1705 USD/EUR with acceptable settlement and transaction terms. If the assigned quote cannot be confirmed, approve the money-market hedge as the default fallback, subject to executable funding and investment rates. A revised forward quote may still be accepted if its net proceeds equal or exceed those of the transaction-priced money-market hedge on comparable terms. Switch to the EUR put only under the conditions identified in Section D. This recommendation prioritizes predictable USD receipts while establishing a clear decision for either outcome of the bank's quote verification.

---

**Supporting project records:** [Stage 2 technical specification](https://github.com/s1y4n/siyan-zhu/blob/main/capabilities/fx-hedging/spec.md); [Stage 4 market-data memo](https://github.com/s1y4n/siyan-zhu/blob/main/data/2026-11-20-scenario-9-market-data-memo.md); Stage 4 model at `capabilities/fx-hedging/model.xlsx`; Stage 5 independent verification and validation analysis at `analysis/2026-12-01-scenario-9-validation-analysis.md`.

**Scope:** Scenario-based decision support. Inputs exclude transaction fees, taxes, actual dealer prices, company-specific funding rates, and hedge-accounting analysis. Values represent the November 20 model snapshot, not a new December 1 market quotation.
