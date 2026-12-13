# B2B Deal Red-Team & Weekly Forecast Prompts

Data-only, anti-sycophancy AI prompts for pressure-testing B2B Commit deals from a skeptical CFO, Procurement, and Legal lens before weekly forecast calls.

Most LLM prompts mirror the optimism in CRM notes and call weak deals "promising". This framework forces an adversarial audit from a skeptical CFO, Procurement, and Legal lens using strict fact-vs-assumption rules.

---

## Try the Free Local Browser Tool (EUR 0)

Run a quick deal triage locally in your browser (zero server upload, no login, 6 languages):
- [https://tools.prompterrapacks.com](https://tools.prompterrapacks.com)

---
## Synthetic Multi-Currency Sample Dataset

Test the prompt below on [`sample_commit_deals_anonymized.csv`](./sample_commit_deals_anonymized.csv) — 6 anonymized B2B Commit deals with isolated `EUR`, `USD`, and `GBP` values covering all 4 audit verdicts (`VERIFIED`, `AT RISK`, `HOPECAST`, `NEEDS DATA`).

---
## Open Sample Prompt: Skeptical CFO Commit Red-Team

Compatible with ChatGPT, Claude, and Gemini. Always anonymize customer names first using a canonical code like `DEAL-001`.

```text
Act as a skeptical B2B CFO auditing one Commit deal before quarter-end close. Your job is to expose weak assumptions and missing buyer proof.

Hard rules:
1. Separate verified buyer facts from rep assumptions. Label every unverified assumption as [HYPOTHESIS - NEEDS VERIFICATION].
2. If any critical field (economic buyer sign-off, mutual close plan, procurement/legal status, verified budget) is missing, output "No data available." Do not make up missing facts.
3. Keep currencies strictly isolated (EUR, USD, or GBP). Never convert or blend currencies.
4. Assign one verdict: VERIFIED, AT RISK, HOPECAST, or NEEDS DATA (if 2+ critical fields are missing).
5. List the top 3 reasons Finance, Procurement, or Legal could push this deal past quarter-end.
6. Draft 1 direct verification question for the buyer. Zero fluff and zero sales cliches (never use "just checking in", "circling back", or "touching base").

Deal input:
- Deal Code: [DEAL-001]
- Amount & Currency: [e.g., 45,000 EUR]
- Stage & Push Count: [e.g., Proposal, pushed 2x]
- Last Confirmed Buyer Action (date + verifiable action): [paste]
- Economic Buyer / Procurement / Legal Status: [paste]
- Anonymized Notes: [paste]
```

---

## Full Diagnostic Kits & Operating Systems

- **Free Starter Kit (EUR 0):** [The Friday Commit Red-Team Kit](https://prompterrapacks.com/l/sjyuc) (3 standalone CFO prompts + Quick Commit Triage Log)
- **Full System (EUR 19 Solo / EUR 69 Team up to 10 seats):** [The B2B Weekly Forecast & Deal Red-Team OS (v1.1)](https://prompterrapacks.com/l/usmey) - 30 prompts + `02_Forecast_RedTeam_Tracker_v1.1.xlsx` (630 classic formulas, zero macros, `NEEDS DATA` guardrail) + 5 editable Word briefs
- **Companion Playbooks (+EUR 9):** [5 Real-World Deal Red-Team & Forecast Playbooks](https://prompterrapacks.com/l/ayxjb)
- **Complete 3-in-1 Suite (EUR 39, saves EUR 18):** [The Complete B2B Revenue OS Bundle](https://prompterrapacks.com/l/umuhvc) - 90 prompts, 1,092 zero-macro Excel formulas, and 15 Word briefs across Stalled Pipeline, Renewal Risk, and Weekly Forecast

---

## Partner Program (40% Commission)

RevOps consultants, CRM integrators, and Fractional VPs of Sales can apply here:
- [https://prompterrapacks.gumroad.com/affiliates](https://prompterrapacks.gumroad.com/affiliates)
- Questions / review copy: `prompterrapacks@gmail.com`
