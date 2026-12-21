# Did M&A Create Value in Indian Metals & Construction Materials?

**Pre- vs post-merger analysis of 10 deals (2017–2024) · Live project with Vistra · Sep–Dec 2026**

[![Excel model](https://img.shields.io/badge/Model-Excel-217346?logo=microsoftexcel&logoColor=white)](model/Metals_MA_Final.xlsx)
![Sector](https://img.shields.io/badge/Sector-Steel%20%7C%20Cement%20%7C%20Aluminium-555)
![Method](https://img.shields.io/badge/Method-Pre%2Fpost%20financials%20%7C%20Synergy%20tracking%20%7C%20Event%20study-555)

---

## TL;DR

> **Yes, but only when the buyer pays a price the plant's profits can earn back and runs it well through the metal cycle.**
>
> Of 10 deals, **4 succeeded, 5 were partial and 1 failed**. 9 of 10 created at least some value. Restarting a distressed plant turned out to be the easy part; earning a lasting return on the price paid was the hard part.

| Result | Deals | Share |
|---|---:|---:|
| ✅ Success | 4 | 40% |
| 🟡 Partial | 5 | 50% |
| ❌ Fail | 1 | 10% |

---

## Research question and hypothesis

**Question:** Did M&A transactions in the metals and construction materials sector create value for the acquirers?

- **H₀:** M&A transactions do not create significant value for acquiring companies.
- **H₁:** M&A transactions create value for acquiring companies.

**Verdict:** the evidence leans towards **H₁**, conditionally.

## The deals

| # | Deal | Type | Year | Verdict | Why (one line) |
|---|---|---|---|---|---|
| 1 | Tata Steel – Bhushan Steel | IBC | 2018 | ✅ Success | Utilisation 61% → 80%, ₹6,930 Cr of debt prepaid, ROCE 14.8% by FY21 |
| 2 | JSW Steel – Bhushan Power & Steel | IBC | 2021 | 🟡 Partial | Grew to 4.5 MTPA, but EBITDA back near pre-deal levels after the FY22 steel boom |
| 3 | UltraTech – India Cements | Change of control | 2024 | ✅ Success *(early read)* | Profitable within a year, but own ROCE only 1.7% |
| 4 | **Adani – Ambuja & ACC** *(deep dive)* | Change of control | 2022 | 🟡 Partial | Capacity 67.5 → 109 MTPA, but EBITDA/t fell ₹1,146 → ₹887 vs ₹1,450–1,500 promised |
| 5 | Vedanta – Electrosteel Steels | IBC | 2018 | ❌ Fail | Iron-ore integration plan collapsed, expansion never happened, back in losses |
| 6 | **ArcelorMittal/Nippon – Essar Steel** *(deep dive)* | IBC | 2019 | 🟡 Partial | Large platform at a distressed price, but output never hit the promised 8.5 MT |
| 7 | Novelis (Hindalco) – Aleris | Cross-border | 2020 | ✅ Success | Fair price (7.2x EBITDA), entered aerospace, de-levered faster than promised |
| 8 | UltraTech – Jaypee Cements | Asset purchase | 2017 | ✅ Success | 21.2 MTPA at ₹7,636/t with no cash upfront, 82% utilisation within two years |
| 9 | Tata Steel – Neelachal Ispat | PSU disinvestment | 2022 | 🟡 Partial | Excellent restart, but ~₹1.1 lakh/t paid and expansion three years late |
| 10 | JSW/AION – Monnet Ispat | IBC | 2018 | 🟡 Partial | Very cheap buy, but ran at ~42% of capacity; first profit two years late |

## Framework

For every deal the model answers five questions:

1. **Why did it happen?** Stated objectives and management promises
2. **What was paid?** Deal value, structure, funding, EV/EBITDA and implied value per tonne
3. **What happened?** Pre vs post revenue, EBITDA, margin, PAT, ROCE, leverage, capacity, production, utilisation and EBITDA per tonne
4. **Were the objectives met?** A synergy table with evidence and status for each promise
5. **Verdict:** Success, Partial or Fail, scored 1 / 0.5 / 0 and rolled up in a live scorecard

**Verdict rules.** *Success:* main objectives met and returns at or above pre-deal levels. *Partial:* operations improved but margins or ROCE fell, the turnaround ran late, or gains reversed with the cycle. *Fail:* objectives missed, or the assets ended in insolvency, write-off or a distressed sale. Deals under two years old are flagged as early reads.

## Key charts

### Price paid matters: value per tonne of steel capacity
![Steel value per tonne](charts/steel_value_per_tonne.png)

IBC steel deals cleared at roughly ₹50,000–70,000 per tonne. Monnet was cheap because the plant was idle; NINL cost nearly double because Tata also bought mines and land for a 4.8 MTPA expansion.

### Share prices agree only weakly
![Share price since completion](charts/share_price_since_completion.png)

Average reaction around announcement was only **+1.3%**. 8 of 9 listed buyers are above their completion price today, but most long-run gains came from the steel and aluminium cycle rather than the deals. Ambuja is the only loss in the sample, which matches the Partial verdict.

## Deep dives

Two deals get a full eight-chapter treatment (*The deal → The price → The promise → The reality → … → Verdict*):

- **Adani – Ambuja & ACC:** ~14x CY21 EBITDA and ₹12,800/t paid. Capacity grew 65%, but EBITDA rose only 5%, EBITDA per tonne fell 23% and ROCE dropped from 16.4% to 5.2%. FY26's "record" PAT includes ₹2,338 Cr of tax credits; PBT actually fell 46%.
- **AM/NS – Essar Steel:** India's largest IBC case. ₹42,785 Cr to creditors plus a ~₹7,500 Cr Section 29A eligibility payment, so ~₹50,300 Cr real cost (~₹50,300/t). Under 5x normalised post-deal EBITDA, but funded mostly with debt the company must repay, and margins swung from 26% (FY22) to 8% (FY25).

## Regulatory coverage

- **SEBI Takeover Code (SAST 2011):** open-offer triggers (Reg 3 and 4), indirect acquisitions (Reg 5) and the IBC exemption (Reg 10(1)(da))
- **Insolvency and Bankruptcy Code:** CIRP timelines, Section 29A eligibility, creditor recoveries and NCLT/NCLAT/Supreme Court rulings

## What's in the workbook

| Sheet | Contents |
|---|---|
| `Overview` | Research question, hypothesis, sample, method and headline result |
| `Deal Screening` | Deal value, stake, structure, funding, objectives and context for all 10 deals |
| `Analysis` | Deal-by-deal financial and operating tables, synergy tracking and verdicts |
| `Adani`, `AMNS` | Eight-chapter deep dives |
| `Scorecard` | Live roll-up: change a verdict in Analysis and the conclusion updates |
| `Market Performance` | Share price around announcement, completion, +1Y, +3Y and today vs Nifty |
| `2030 Outlook` | Remaining synergies, growth drivers, key risks and base case for each deal |
| `Sources` | Filings, company releases, broker notes and news links |

## Data and sources

Company financials from annual reports via the CMIE Prowess database; deal terms from SEBI filings, NCLT orders, company releases and news coverage (full list in the `Sources` sheet). Share prices are NSE closing prices up to 15 Dec 2026. Blue cells are inputs; black cells are formulas.

**Limitations:** sample of 10 completed deals (abandoned or blocked deals are excluded, which tilts results towards success); metal price cycles make it hard to isolate the deal effect; several figures for FY22–FY25 production are approximations from parent-company disclosures.

---

**Kanishka Thakur** · PGP Finance, Jio Institute · CFA Level 1 Candidate
