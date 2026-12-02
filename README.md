# Siyan Zhu

## About Me

I am a Finance and Marketing double major at the Shidler College of Business at the University of Hawaiʻi at Mānoa. I am currently in my senior year and expect to graduate in Spring 2027. I have a 3.96 GPA and am interested in combining creative marketing ideas with financial skills.

Throughout college, I have gained experience in market research, data analysis, and financial analysis. I am also fluent in English, Mandarin, and Cantonese, which helps me communicate with people from different backgrounds.

For extracurriculars, I am the Vice President of the Chinese Club at the University of Hawaiʻi at Mānoa, where I help organize cultural events and activities for students. I also work with professors and other executive board members to help with recruitment and communication. In addition, I am the Secretary of the Church in Honolulu Club, a student organization at the university, where I assist with communication and administrative tasks.

I am currently a Marketing Intern at Hawaii Plumbing Group, where I assist with marketing projects, branding materials, and business communications. I previously worked as a server at Hawaiʻi Pot Shabu Shabu House, where I developed customer service, communication, and teamwork skills in a fast-paced environment. Balancing school, work, and club responsibilities has also helped me improve my time management and organizational skills.

I am interested in pursuing opportunities in marketing and financial analysis where I can apply what I have learned in school, gain practical experience, and continue developing my professional skills.

*Originally written by me and reviewed and refined for grammar, clarity, and organization with assistance from ChatGPT (OpenAI, 2026).*

## Engagement Index

| Engagement | Capability | Description |
|---|---|---|
| FX Transaction Hedging | Financial Modeling & Risk Analysis | Developed and validated an Excel model to evaluate foreign exchange hedging strategies and recommend a solution. |

## Featured Project: FX Transaction Hedging

**Course:** FIN 321 — International Finance and Securities  
**Scenario:** 9 — U.S. Laboratory Instruments Manufacturer  
**Status:** Completed, Stages 1–5

### Project Overview

This project evaluates foreign exchange hedging strategies for a U.S. manufacturer expecting to receive €5,100,000 from an Austrian research institute.

I developed an Excel-based financial model comparing four strategies: remaining unhedged, a forward contract, a money-market hedge, and a EUR put option. The project involved market-data research, financial modeling, AI-assisted auditing, independent validation, and a final recommendation to the CFO.

### Project Deliverables

| Stage | Deliverable |
|---|---|
| 1 — Executive Brief | [Exposure and initial analysis](docs/briefs/2026-10-30-lab-instruments-hedge-brief.md) |
| 2 — Model Specification | [Technical specification](capabilities/fx-hedging/spec.md) |
| 3 — AI-Assisted Build + Audit | [Excel model](capabilities/fx-hedging/model.xlsx) · [Build audit analysis](analysis/2026-11-14-scenario-9-build-audit-analysis.md) |
| 4 — Market Data + Population | [Market-data memo](data/2026-11-20-scenario-9-market-data-memo.md) |
| 5 — Validate & Decision Memo | [Validation analysis](analysis/2026-12-01-scenario-9-validation-analysis.md) · [CFO decision memo](docs/decisions/2026-12-01-scenario-9-hedge-decision-memo.md) |

### Key Findings

- The assigned forward rate of 1.1705 USD/EUR produces modeled proceeds of $5,969,550.
- The money-market hedge produces approximately $5,636,606.
- The analysis identified a $332,944 difference between the assigned forward and CIP-implied forward results.
- The final recommendation favors a forward hedge, conditional on verifying the quoted rate and settlement date.

### Validation and AI Documentation

The workbook underwent formula integrity checks, sensitivity analysis, an FX Hedging Lab cross-check, and independent LLM validation. Key discrepancies and modeling limitations were documented.

- [Independent AI analysis](analysis/2026-12-01-scenario-9-independent-llm-output.txt)
- [AI prompt log](prompt-log.md)
- [FX Hedging capability documentation](capabilities/fx-hedging/README.md)
