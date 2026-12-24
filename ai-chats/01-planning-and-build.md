# AI chat export — planning and build (Muse session, 24 Dec 2026)

Honest summary/export of the AI working session behind this project. The brief
allowed any AI tools for the project (the earlier application questions were
written by Vivek himself, in his own words, as FileSure requested).

## Vivek's prompts, in substance

- Completed the FileSure application himself where the form asked for his own
  words (why FileSure, how he works, etc.) and pasted those answers in.
- When FileSure replied "You're through: your FileSure project" (24 Dec, 7:13 PM
  IST, due Sun 27 Dec 11:59 PM IST), he chose: **"Start FileSure project tonight"**
  over waiting until tomorrow.
- Quality bar, in his words: **"I has to perfect"** — verify every number,
  chart labels, mobile layout, accessibility, live URL and public repo before
  reporting. Do not rush a flawed deploy.

## What the AI did

1. Read `filings.json` (19 records, Tarangini Packaging Private Limited, made-up)
   and recomputed every figure independently: unit normalisation to ₹ lakh,
   margins, growth rates, allotment price (₹300/share), the 61× first-to-latest
   revenue multiple.
2. Identified the data problems (see README table): mixed units, duplicate
   S1081, loan repaid (30 Jun 2019) before registration (20 Jan 2020), missing
   2020–21, revised 2021–22, 2023–24 unit almost certainly mislabelled
   (8.91 "lakhs" between ₹638L and ₹1,124.6L years), shareholders 2 → 5 with
   no date.
3. Built a single static `index.html`: hero + key stats, hand-built accessible
   SVG revenue/profit chart with an explicit 2020–21 gap and hatched inferred
   2023–24 bars, year-by-year timeline, data-problems section, full filings
   table, methodology. No external dependencies.
4. Wrote README (workings + handling), this export, and a video script for
   Vivek to record himself.
5. Deployed live and published this repository (links in the submission).

## Decisions made, and why

- **Normalise to ₹ lakh** and say so everywhere; conversions visible in the table.
- **Duplicate counted once**, both rows preserved and flagged.
- **Loan:** show both filings with a warning; do not claim repayment or net it
  off — the chronology is impossible as filed.
- **Missing year shown as a gap**, no interpolation; 2021–22 growth labelled
  "over 2 years".
- **Revised 2021–22 is the headline**, original struck through, not hidden.
- **2023–24 shown both ways:** as-filed 8.91/0.77 lakh preserved; inferred
  ₹891L/₹77L (crores) used in the chart only, hatched, starred, explained.
- **No invented dates/names** for the shareholder increase.

## AI mistakes caught during the build

1. **Chart bar exaggeration:** the first chart draft gave tiny profit/loss bars
   a 3px minimum height, implying ~₹10 lakh at chart scale for a ₹4.1 lakh
   profit. Caught by checking bar heights against the scale (0.29px per ₹ lakh);
   fixed to true 1px heights, exact values carried by labels/table.
2. **Silent-correction risk on 2023–24:** the easy path was to quietly treat
   8.91 as crores and present a clean growth chart. That would have hidden a
   filing error from exactly the readers (CAs, lawyers, owners) who need to see
   it. Changed to as-filed + inferred, side by side, with the reasoning shown.
3. **Loan chronology:** a naive timeline sort would have narrated "loan taken
   Jan 2020, repaid Jun 2019" as fact. Flagged as unresolved instead.

## Verification performed

- Every number on the page recomputed from `data/filings.json` with a script
  (margins, growth, −98.6% / 126× as-filed checks, +39.7% / +26.2% inferred).
- `data/filings.json` in this repo is byte-identical to the supplied file
  (checksum compared).
- Page served locally and fetched successfully; responsive CSS audited for
  small screens (tables scroll inside their card, chart scales, no fixed widths).
- Live URL and public repo checked after deployment (see submission links).
