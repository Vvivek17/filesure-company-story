# Video script — Vivek to record (screen + face + voice, aim 5–7 minutes, max 10)

Record yourself: face in a corner, screen shared. Speak in your own words —
this is a guide, not a teleprompter. Show the live page, not the code, except
where noted.

## 0:00–0:40 — Intro (face + hero on screen)
"Hi, I'm Vivek Gowda. This is my FileSure project, 'A company's story'.
The company is Tarangini Packaging, it's made up, and I turned nine years of
its filings into a page a business owner can understand in one minute.
[Point at hero] Started 2016 with ₹1 lakh capital, latest year ₹11.25 crore
revenue, ₹1.02 crore profit. But the interesting part is the problems hidden
in the data — I'll show those too."

## 0:40–1:40 — The chart (scroll to chart)
"First problem: every year uses a different unit — rupees, lakhs, crores.
I normalised everything to lakh rupees so years compare fairly.
[Point] Revenue grows, dips in 2019–20 with a loss, then grows strongly.
Two things I want you to notice: 2020–21 is a gap — there is no filing at
all, so I showed a gap instead of inventing a year. And 2023–24 is hatched —
I'll explain that in a minute. Exact numbers are in the table below the chart,
so the chart is never the only source."

## 1:40–2:50 — Year by year (scroll timeline slowly)
"Quick story: small loss-making first year, then revenue quintuples.
Feb 2019 they raise ₹45 lakh by allotting 15,000 shares — ₹300 a share —
and 2018–19 crosses ₹2 crore. 2019–20 is the bad year: revenue down,
₹22.6 lakh loss, filed late. Dec 2020, founding director Arvind Rao leaves,
Farah Khan joins same day. 2020–21 missing. Then revised 2021–22,
2022–23 filed in crores, shareholders now five, and 2024–25 is the biggest
year with 9.1% margin."

## 2:50–4:40 — Data problems (problems section, point at each card)
"This is the part I cared most about. Seven problems:
One, mixed units — normalised.
Two, 2018–19 filing duplicated, same ID, two date formats — counted once,
both rows kept in the table.
Three, a ₹1.2 crore loan 'repaid' in June 2019 but registered in January
2020 — impossible order, so I did not claim it was repaid. I flagged it.
Four, missing 2020–21 — gap shown, growth labelled 'over two years'.
Five, 2021–22 was revised — revenue up, profit down. Revised is headline,
original shown struck through.
Six, 2023–24: filed as 8.91 lakhs between 638 lakh and 1,124 lakh years.
Literally that's a 98.6% collapse then 126 times jump. Almost certainly the
unit should be crores — 891 lakh. I show both: as-filed in the table,
inferred hatched in the chart, explained. Never silently corrected.
Seven, shareholders go 2 to 5 with no date in the data, so I didn't invent one."

## 4:40–5:30 — Filings table + phone (show table, then phone/resize)
"Every filing is here as received — 19 records, normalised, flagged.
Nothing deleted. [Resize to phone width or show phone] On mobile it stays
readable: chart scales, table scrolls inside its card, no broken layout.
Design is FileSure-like — clean, one purple accent — because I imagined it
going live on filesure.in for CAs, lawyers and owners."

## 5:30–6:30 — AI use + one mistake caught (show repo / ai-chats briefly)
"I used AI tools, as the brief allowed, and the chat export is in the repo
under ai-chats. One mistake the AI made: tiny profit bars had a minimum
height that exaggerated a ₹4.1 lakh profit to look like about ₹10 lakh.
I caught it by checking bar heights against the chart scale and fixed it to
true heights. The bigger risk was silently correcting the 2023–24 unit —
instead both versions are shown. Every number was recomputed from the
original filings.json, which is in the repo unchanged."

## 6:30–7:00 — Close (face)
"So: one-minute story on top, full evidence below, problems flagged not
hidden, works on phone and laptop. Thank you — happy to explain any choice
in the interview."

---
Checklist before recording: live page open, repo tab open, phone view ready,
quiet room, face lit, test 10 seconds of audio first. One take is fine —
clear and honest beats polished.
