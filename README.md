# financial-mid-lvl-great-for-int-business
# Financial Translator for Operations

**Supply chain disruptions arrive in days and units. Boards make decisions in dollars. This tool converts one into the other.**

Live scenario simulator: model a lead-time shock or demand surge across your supplier base and watch it resolve — deterministically — into landed cost, working capital stress, and quarterly P&L exposure. An optional AI briefing engine then drafts a four-section board memo from the numbers.

## Executive Pitch

Operations teams report in operational units: "Supplier X's lead time went from 21 to 38 days." A CFO cannot act on that sentence. This app performs the translation in real time:

- A **lead-time slider** becomes an **emergency air freight cost line** the moment simulated lead time crosses 1.5× standard — 30% of volume shifts to expedited transport at 5× freight rates, a step change the board sees as a dollar figure, not a logistics footnote.
- A **demand surge slider** becomes a **procurement and fulfillment stress test**: revenue scales only with what you can actually ship, so unfilled demand shows up as lost revenue, not phantom profit.
- The output is a single number the board understands: **P&L at Risk this quarter**, decomposed per supplier.

Everything below the briefing engine is deterministic — same inputs, same outputs, fully auditable. No model in the loop for the math.

## Mathematical Framework

All figures run on a 90-day execution horizon with an assumed 1.5× revenue markup over landed cost.

**Baseline.** Volume = daily demand × 90. Landed cost = procurement + standard freight. Revenue = landed cost × 1.5.

**Emergency Air Freight (branching rule).** If simulated lead time exceeds 1.5× standard lead time, 30% of scenario volume shifts to air freight at 5× the standard freight rate. This is intentionally a discontinuity: real expedite decisions are step functions, not curves, and the per-supplier trigger flag makes the jump auditable on screen.

**Lost Sales (revenue-side, not penalty-side).** If simulated lead time exceeds 30 days, 10% of scenario volume becomes unfulfillable. Rather than layering an arbitrary penalty multiplier, the model removes those units from *fulfilled* volume — so scenario revenue falls while procurement cost does not, capturing the true economics of buying inventory you cannot ship on time. This avoids double-counting the same lost units in both a cost penalty and a revenue reduction.

**P&L at Risk.** Baseline net profit minus scenario net profit. Positive means the scenario destroys profit; negative means the scenario (e.g., a well-absorbed demand surge) creates upside.

## Interview Guide

Three points to land in an executive interview:

1. **"I separated the math from the model."** Every dollar figure is deterministic and reproducible; the LLM only writes the narrative on top. That's the correct architecture for anything a CFO signs their name to — auditability first, generation second.

2. **"The discontinuity is a feature."** The air freight cliff mirrors how expedite decisions actually get made — a threshold is crossed and a contract is invoked. Being able to point to the exact trigger condition per supplier, on screen, turns a modeling quirk into a governance story.

3. **"I fixed the model's economics before shipping."** Original spec froze revenue at baseline under demand surge and triple-counted lost sales (procurement cost + 2× penalty + lost revenue). Walking an interviewer through why fulfilled-volume revenue is the correct treatment demonstrates financial reasoning, not just prompt execution.

## Running Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

The app runs fully out of the box on built-in demo data — no CSV, no API key required. To enable AI board briefings, add `ANTHROPIC_API_KEY` to `.streamlit/secrets.toml` or paste a key in the sidebar at runtime (session memory only, never persisted).

## CSV Schema

Download the template from the sidebar, or supply columns: `Supplier`, `Unit_Cost`, `Standard_Lead_Days`, `Min_Order_Qty`, `Daily_Demand`, `Freight_Standard`. Uploads are schema-validated, numerically coerced, capped at 1,000 rows, and fall back to demo data on failure.
