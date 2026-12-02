# Scenario 9 — Stage 5 Independent-LLM Validation Analysis

**Analysis date:** 2026-12-01 (HST; based on the date of the student's supplied independent test)  
**Market-data as-of date:** 2026-11-20  
**Prepared for:** FIN 321, Stage 5 — Validate & Decision Memo  
**Status:** Independent comparison reconciled; all three required hand calculations personally verified with a calculator by the student on December 1, 2026. Ready for final review and repository commit.  
**Primary files:** `capabilities/fx-hedging/spec.md` (v0.6), `data/2026-11-20-scenario-9-market-data-memo.md`, `capabilities/fx-hedging/model.xlsx`  
**Raw fresh-LLM transcript:** [`2026-12-01-scenario-9-independent-llm-output.txt`](2026-12-01-scenario-9-independent-llm-output.txt)

## 1. Fresh LLM production test and provenance

The student supplied the following two GitHub documents to a new ChatGPT conversation, with no workbook or additional source files:

1. `https://github.com/s1y4n/siyan-zhu/blob/main/capabilities/fx-hedging/spec.md`
2. `https://github.com/s1y4n/siyan-zhu/blob/main/data/2026-11-20-scenario-9-market-data-memo.md`

**Prompt text (whitespace normalized for readability; original pasted wording preserved in the raw transcript):**

> Using only the two provided documents (the technical specification and the market-data memo), independently complete the FX hedging analysis. Calculate the outcomes for all strategies, including the unhedged position, forward hedge, money-market hedge, put option, and call option reference, across the relevant exchange-rate scenarios. Show your calculations, assumptions, and results. Identify any ambiguities or inconsistencies in the documents, and explain how you handled them. Based on your independent analysis, recommend a hedging strategy for the company's CFO and explain your reasoning.

The independent AI recommended the **forward hedge, conditional on confirming the bank quote and matching its tenor**, and reproduced the model's principal proceeds. The original student-pasted prompt and independent response have been copied without editing to the linked raw text artifact. The pasted transcript may flatten formatting/visuals from the original chat. The supplied pasted transcript shows one prompt and one response; no mid-run corrections are visible. It does not independently establish the history of the separate session.

## 2. Comparison — LLM results versus Stage 4 workbook

The selected `S_T` values are from the specified 11-point sensitivity grid, using `S_T(i) = S0_in * (0.95 + 0.01*i)` with `S0_in = 1.0990`. All amounts are **USD** except `S_T`. The fresh LLM's 11-scenario table reported amounts rounded to the nearest dollar; workbook values here are compared on the same basis. The EUR call is a **payable COST reference**, not an active receivable hedge.

| Scenario | S_T (USD/EUR) | Outcome | Independent LLM | Workbook (rounded) | Resolution |
|---|---:|---|---:|---:|---|
| -5% | 1.04405 | No hedge | $5,324,655 | $5,324,655 | **MATCH** (to displayed dollar) |
| -5% | 1.04405 | Forward | $5,969,550 | $5,969,550 | **MATCH** (to displayed dollar) |
| -5% | 1.04405 | Money market | $5,636,606 | $5,636,606 | **MATCH** (to displayed dollar) |
| -5% | 1.04405 | EUR put | $5,503,704 | $5,503,704 | **MATCH** (to displayed dollar) |
| -5% | 1.04405 | EUR call payable cost | $5,479,057 | $5,479,057 | **MATCH** (to displayed dollar) |
| 0% | 1.09900 | No hedge | $5,604,900 | $5,604,900 | **MATCH** (to displayed dollar) |
| 0% | 1.09900 | Forward | $5,969,550 | $5,969,550 | **MATCH** (to displayed dollar) |
| 0% | 1.09900 | Money market | $5,636,606 | $5,636,606 | **MATCH** (to displayed dollar) |
| 0% | 1.09900 | EUR put | $5,503,704 | $5,503,704 | **MATCH** (to displayed dollar) |
| 0% | 1.09900 | EUR call payable cost | $5,759,302 | $5,759,302 | **MATCH** (to displayed dollar) |
| +5% | 1.15395 | No hedge | $5,885,145 | $5,885,145 | **MATCH** (to displayed dollar) |
| +5% | 1.15395 | Forward | $5,969,550 | $5,969,550 | **MATCH** (to displayed dollar) |
| +5% | 1.15395 | Money market | $5,636,606 | $5,636,606 | **MATCH** (to displayed dollar) |
| +5% | 1.15395 | EUR put | $5,783,949 | $5,783,949 | **MATCH** (to displayed dollar) |
| +5% | 1.15395 | EUR call payable cost | $5,759,302 | $5,759,302 | **MATCH** (to displayed dollar) |

**Finding 1 (match, evidence and result):** All 15 displayed-dollar comparisons match, including the three chosen `S_T` values for all five reported outcomes. The call is correctly excluded from the receivable strategy ranking. The Stage 4 workbook separately gives unrounded base-case values of **$5,604,900.00 no hedge; $5,969,550.00 forward; $5,636,605.74 money market; $5,503,704.11 put; and $5,759,301.97 call payable cost**, matching the fresh AI's stated base-case figures.

**Finding 2 (arithmetical inconsistency in independent AI text):** The fresh AI's opening accumulation-factor section displayed `DF_USD = 1.022773889` and `DF_EUR = 1.017042`. Those are inconsistent with the specified inputs:

- `DF_USD = 1 + R_USD*T_DAYS/BASIS = 1 + 0.0451*(182/360) = 1.022800555556`.
- `DF_FC = 1 + R_FC*T_DAYS/BASIS = 1 + 0.03372*(182/360) = 1.017047333333`.

The AI later used the correct USD factor (`1.022800556`) and the correct EUR factor implicitly in the EUR borrowing calculation. As a result, its final proceeds match the workbook. **Classification:** AI intermediate-value arithmetic/transcription error, not a workbook defect. Do not conceal it or edit the raw response.

**Finding 3 (document/model limitations recognized, not silently fixed):** The independent AI flagged the model's 182-day computation versus 168 calendar days remaining between November 20 and May 7, the assigned one-year forward quote versus modeled 182-day horizon, and the use of USD government/EUR money-market proxy rates. These issues were disclosed in the supplied market-data memo. **Classification:** inherited contractual and market-input ambiguities that require a bank/instructor clarification, not evidence that the independent calculation failed. The model's `F0_in` and `T_DAYS` remain unchanged.

**Finding 4 (put convention cross-check):** The independent AI uses the Stage 2/Stage 4 **future-value-of-premium** convention and therefore matches the workbook. The separate course FX Lab uses the nominal upfront premium and differs by approximately $2,255.89. The independent test did not introduce this discrepancy; the market-data memo already discloses it. **Resolution:** preserve the Stage 3-approved formula and record the difference.

## 3. Manual verification — named-range arithmetic (calculator-confirmed)

The following calculations derive amounts directly from named inputs rather than Excel output cells. On December 1, 2026, the student reported personally checking the three required calculations—forward, three-step money-market, and EUR put—using a calculator and confirming that each matched the amounts shown below. The call calculation is supplemental.

### Check A — Forward proceeds

`USD_FWD = FC_AMT * F0_in`

`= 5,100,000 * 1.1705 = $5,969,550.00`.

**Result:** Matches the workbook and fresh LLM at each `S_T`, because a forward locks the conversion rate.

### Check B — Money-market hedge (all three steps)

1. **Borrow EUR:**  
   `DF_FC = 1 + R_FC*T_DAYS/BASIS = 1 + 0.03372*(182/360) = 1.017047333333`.  
   `FC_BORROW = FC_AMT/DF_FC = 5,100,000 / 1.017047333333 = EUR 5,014,515.876351` (about **€5,014,515.88**).
2. **Convert today:**  
   `USD_NOW = FC_BORROW*S0_in = 5,014,515.876351 * 1.0990 = $5,510,952.95` (unrounded: $5,510,952.9481).
3. **Invest USD:**  
   `DF_USD = 1 + R_USD*T_DAYS/BASIS = 1 + 0.0451*(182/360) = 1.022800555556`.  
   `USD_MM = USD_NOW*DF_USD = 5,510,952.948109 * 1.022800555556 = $5,636,605.74`.

**Result:** Matches the workbook and fresh LLM. Note: rounded intermediate amounts are shown for readability, but the final amount was calculated without intermediate rounding.

### Check C — EUR put at a 5% EUR depreciation (`S_T = 1.04405`)

`K_PUT = 1.0990`; since `S_T < K_PUT`, exercise the put at the strike.

- Gross protected proceeds: `FC_AMT * MAX(S_T,K_PUT) = 5,100,000 * 1.0990 = $5,604,900.00`.
- Upfront put premium: `PREM_PUT * FC_AMT = 0.0194 * 5,100,000 = $98,940.00`.
- Premium future value: `98,940 * 1.022800555556 = $101,195.89`.
- Net proceeds: `$5,604,900.00 - $101,195.89 = $5,503,704.11`.

**Result:** Matches workbook and fresh LLM. This is the **net put floor**. The course FX Lab would show $5,505,960.00 because it does not carry the premium to settlement, explaining the $2,255.89 difference.

### Supplemental Check D — EUR call payable cost at +5% (`S_T = 1.15395`)

`FV_CALL_PREM = 5,100,000 * 0.0296 * 1.022800555556 = $154,401.97`.  
`USD_CALL_PAYABLE = FC_AMT * MIN(S_T,K_CALL) + FV_CALL_PREM`  
`= 5,100,000 * 1.0990 + $154,401.97 = $5,759,301.97 cost`.

**Result:** Matches workbook and fresh LLM; included as a payable reference only.

## 4. Forward quote parity check and decision implications

`F_CIP = S0_in*DF_USD/DF_FC = 1.1052168112 USD/EUR`.  
`PARITY_GAP = F0_in-F_CIP = 0.0652831888 USD/EUR`.  
`USD_PARITY_GAP = FC_AMT * PARITY_GAP = $332,944.26`.  
`Relative discrepancy = 5.9068%`.

The assigned forward quote **1.1705** promises **$5,969,550.00**, versus money-market / implied-forward proceeds of **$5,636,605.74**. The positive parity gap is material and remains **unresolved**: the rate is scenario-assigned, tenor alignment is unverified, and interest rates are proxies. It is **not** an executable-arbitrage claim. Conditional forward recommendation is defensible only if a bank confirms the amount, rate and settlement date; the money-market hedge is a potential fallback using real borrowing/investment rates.

## 5. Specification retrospective — what the fresh test showed

The independent AI reproduced every strategy's reported proceeds and correctly distinguished the EUR call as a payable reference. This is evidence that the spec and data memo communicate the core model well. However, the AI wrote two wrong intermediate accumulation factors before using the right factors in later calculations. Because the main results happened to match, a reviewer who checked only final dollar totals would have missed these inconsistencies. **That is an AI arithmetic/transcription failure, not proof that the specification's explicit formulas were wrong.**

The test also exposed a real documentation friction point. The Stage 2 specification still lists old November 6 placeholder spot and rates in Section 2, while the Stage 4 memo provides newer November 20 inputs. The fresh AI correctly prioritized the memo, but a future analyst could accidentally combine vintages. A v2 spec would place a clear **input precedence rule** at the top: Stage 4 memo values supersede historical Stage 2 market placeholders, while scenario constants and assigned premiums/quote remain fixed. It would include an as-of-date label on every market-value table and one canonical updated table of the 11 named inputs.

Another gap is the timing convention. The model uses `T_DAYS=182` even though a November 20 valuation of a May 7 settlement leaves 168 calendar days. The assigned quote is described as one-year. The documents acknowledge the mismatch but do not provide a single transaction-execution rule. A v2 spec should explicitly separate **contractual settlement date, valuation date, pricing horizon, and quote tenor**, require confirmation before execution, and state whether a stale scenario horizon is acceptable only for academic modeling.

Finally, v2 should include one worked independent checksum for each interest factor and a rule to retain full precision until final display. It should preserve the call as a payable reference and explicitly restate that the put premium is carried forward to settlement. These refinements would make incorrect intermediate factors easier to catch while keeping the economic model unchanged.

## 6. Validation conclusion and next submission steps

- **Reconciled:** All 15 compared sensitivity outcomes match the Stage 4 workbook to the precision of the fresh LLM's displayed grid; primary and supplemental named-range calculations reproduce workbook values.
- **Flagged and diagnosed:** Two incorrect intermediate interest factors in the fresh LLM explanation. They did not change the downstream payoffs.
- **Known limitations, preserved:** Quote–CIP mismatch, tenor/date mismatch, imperfect proxies and Stage 4 Lab put-premium difference.
- **Student verification:** Forward, three-step money-market, and put-option hand calculations were each checked independently by calculator and confirmed by the student on December 1, 2026.
- **Submission steps remaining:** Keep the raw independent output as an unedited linked file; review and commit this validation analysis and the separately prepared CFO decision memo (Sections A–E); update `prompt-log.md`; and complete repository README/metadata checks.

**Do not rewrite the raw independent LLM transcript.** Corrective comments belong in this validation analysis, so the production test remains auditable.
