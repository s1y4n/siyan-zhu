# FX Hedging

This folder contains the completed technical specification and Excel workbook for the FX Hedging project in International Finance & Securities.

## Project Overview

The project uses Scenario 9 (lab-instruments), where a U.S. company expects to receive EUR 5,100,000 from an Austrian research institute. The model compares an unhedged position, forward contract, money-market hedge, and EUR put option to determine which strategy best protects the company's future USD cash flows. A EUR call option is also included as a payable reference.

## Completed Model

The Excel workbook uses the November 20, 2026 market-data inputs and includes:

- Forward, money-market, and option calculations
- An 11-point exchange-rate sensitivity analysis
- Covered interest rate parity (CIP) verification
- Market-data sources and modeling assumptions
- Formula and consistency checks

The model has been independently validated using a fresh LLM conversation and manual calculator verification. All 15 selected sensitivity outcomes match the independent LLM results to the displayed dollar.

## Project Deliverables

- [Stage 2 – Technical Specification](spec.md)
- [Stages 3–4 – Completed Excel Model](model.xlsx)
- [Stage 4 – Market Data Memo](../../data/2026-11-20-scenario-9-market-data-memo.md)
- [Stage 5 – Independent LLM Output](../../analysis/2026-12-01-scenario-9-independent-llm-output.txt)
- [Stage 5 – Validation Analysis](../../analysis/2026-12-01-scenario-9-validation-analysis.md)
- [Stage 5 – CFO Decision Memo](../../docs/decisions/2026-12-01-scenario-9-hedge-decision-memo.md)

## Final Recommendation

The forward contract is the preferred hedge if the bank confirms the assigned rate and settlement terms. If the assigned quote cannot be confirmed, the money-market hedge is the default fallback because it provides predictable USD cash flows. The EUR put remains an alternative when management prioritizes exchange-rate upside and accepts the associated premium and lower protected floor.
