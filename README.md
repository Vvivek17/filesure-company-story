# A company's story — Tarangini Packaging Private Limited

A one-page story of a made-up company's filings, built as a FileSure AI Builder
take-home. The company and every figure are made up, as stated in the source data.

**Live page:** https://filesure-company-story-nine.vercel.app
**Built by:** Vivek Gowda

## Run it

No build step, no dependencies. Either open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Files:

- `index.html` — the whole page (inline CSS, hand-built SVG chart, no external requests)
- `data/filings.json` — the supplied source data, copied unchanged
- `ai-chats/` — export/summary of the AI working session used to build this
- `VIDEO-SCRIPT.md` — script for the walkthrough video

## What the page does

1. **One-minute story first** — hero summary and four key stats, no instructions needed.
2. **Revenue/profit chart** — custom accessible SVG, all years normalised to ₹ lakh,
   an explicit gap for the missing 2020–21, and hatched/starred bars for the
   inferred 2023–24 values.
3. **Year-by-year timeline** — including incorporation, the Feb 2019 share
   allotment (15,000 shares, ₹45 lakh raised = ₹300/share), the loan warning,
   and the Dec 2020 director change (Arvind Rao out, Farah Khan in).
4. **Problems hidden in the data** — every problem, its effect, and its handling.
5. **All filings table** — all 19 records as received, normalised, flagged.
   Nothing deleted, duplicates included.

## Data problems found and how they were handled

| # | Problem | Evidence | Handling |
|---|---------|----------|----------|
| 1 | Mixed units | 2016–17 in rupees (₹18,40,000), most years lakhs, 2022–23 crores (₹6.38 cr) | Normalised everything to ₹ lakh; conversions shown |
| 2 | Duplicate filing | S1081 twice, identical figures, dates `29/10/2019` vs `2019-10-29` | Counted once; both rows kept and flagged |
| 3 | Loan repaid before it existed | Repaid 30 Jun 2019 (S1190) vs registered 20 Jan 2020 (S1102), same lender/₹1.2 cr | Both shown with warning; **no claim of repayment**, nothing netted off |
| 4 | Missing year | No 2020–21 accounts at all | Explicit chart/timeline gap; 2021–22 growth labelled "over 2 years" (+108.2%), never YoY |
| 5 | Revised accounts | 2021–22 original ₹402.9L/₹31.5L → revised ₹412.9L/₹29.8L (S1171) | Revised = headline; original shown struck through |
| 6 | 2023–24 unit likely wrong | Filed 8.91 "lakhs" between ₹638L and ₹1,124.6L years = −98.6% then 126×, margin still 8.6% | As-filed **and** inferred (₹891L/₹77L, crores) both shown; inferred hatched + starred; never silently corrected |
| 7 | Shareholders 2 → 5, no date | Returns 2016–18 show 2; 2022–23 shows 5 | Reported without inventing a date/names. Late 2019–20 filing (12 Jan 2021) also flagged |

## Workings (recomputed from `data/filings.json`)

Normalised to ₹ lakh (₹1 lakh = ₹1,00,000; ₹1 crore = ₹100 lakh).
Margin = profit ÷ revenue.

| Year | Revenue | Profit/(loss) | Margin | Revenue change |
|------|--------:|--------------:|-------:|----------------|
| 2016–17 | 18.4 | (3.1) | −16.8% | — |
| 2017–18 | 96.4 | 4.1 | 4.3% | +423.9% |
| 2018–19 | 214.7 | 18.2 | 8.5% | +122.7% |
| 2019–20 | 198.3 | (22.6) | −11.4% | −7.6% |
| 2020–21 | — missing — | | | |
| 2021–22 (revised) | 412.9 | 29.8 | 7.2% | +108.2% over 2 years |
| 2022–23 | 638.0 | 54.0 | 8.5% | +54.5% |
| 2023–24* inferred | 891.0* | 77.0* | 8.6%* | +39.7%* |
| 2024–25 | 1,124.6 | 102.3 | 9.1% | +26.2%* |

Checks: as-filed 2023–24 collapse = 8.91/638 − 1 = −98.6%; rebound =
1,124.6/8.91 = 126×. Inferred growth: 891/638 = +39.7%, 1,124.6/891 = +26.2%.
Revenue 2024–25 vs 2016–17: 1,124.6/18.4 = 61×. Allotment price:
₹45,00,000 / 15,000 = ₹300/share.

## Design choices

- **Audience first:** written for CAs, lawyers and business owners — plain words,
  exact figures always one glance away, reliability of numbers treated as part
  of the story, not a footnote.
- **FileSure-like, not FileSure-claiming:** clean off-white, deep ink, one purple
  accent (#A860B9, FileSure's brand colour from their email), clearly labelled
  as a take-home with made-up data.
- **Mobile as good as laptop:** mobile-first responsive layout, chart scales as
  SVG, tables scroll within their card instead of breaking the page, tap targets
  and type sizes hold up at 360px wide.
- **Accessible:** skip link, semantic sections, chart has title/description and
  per-bar tooltips, exact values in a real table (chart is never the only source),
  visible focus states, reduced-motion and print styles.
- **No dependencies:** single static HTML file, zero external requests — nothing
  to break, loads instantly, deploys anywhere.

## One AI mistake caught

The AI's first chart draft gave tiny profit/loss bars a minimum visible height
(3px), which at chart scale implied roughly ₹10 lakh for a ₹4.1 lakh profit —
a quiet exaggeration. Caught during verification against the scale
(0.29px per ₹ lakh) and fixed to true heights (1px), with exact values carried
by labels and the table instead. Separately, the 2023–24 unit was at risk of
being silently "corrected" to crores; it is instead shown as-filed **and**
inferred, hatched and explained. See `ai-chats/01-planning-and-build.md`.
