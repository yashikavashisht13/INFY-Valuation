# Infosys valuation: DCF and comparable companies

Independent research project | Valuation date: 27 November 2026 | INR

I valued Infosys (NSE: INFY) two ways: a three-statement DCF and a comparable companies analysis against four large Indian IT peers. My DCF base case is ₹1,081 a share against a market price of ₹1,151.30. Peer multiples point higher, around ₹1,450–1,490. I keep a DCF-led HOLD and use the comps to understand why the two disagree.

## Results

| Method | Low | Central | High |
|---|---:|---:|---:|
| DCF (bear / base / bull) | 750 | 1,081 | 1,385 |
| P/E (peer 25th–75th percentile) | 1,300 | 1,486 | 1,755 |
| EV/EBITDA | 1,305 | 1,451 | 1,550 |
| EV/Revenue | 1,148 | 1,276 | 1,360 |
| 52-week trading range | 980 | – | 1,728 |

Market price: ₹1,151.30 (NSE close, 27 Nov 2026). HOLD means the DCF base case is within ±10% of the market price (it is −6.1%).

![Football field](football_field.png)

## Why the DCF and comps disagree

- Infosys trades at 15.2x P/E and 10.3x EV/EBITDA, against peer medians of 19.6x and 13.1x.
- Growth explains much of the discount. Q2 FY27 constant-currency growth was 1.5% for Infosys, against 2.8% for TCS, 2.6% for HCLTech, 7.2% for Tech Mahindra and 0.6% for Wipro (IT Services). Infosys cut FY27 guidance to 1–2%.
- A reverse DCF puts a number on the gap. The market price implies 4.94% terminal growth against the 4% I assume, or a 10.90% WACC against my 11.40%, so the market and my DCF are closer than the headline gap suggests. Matching the peer P/E median would need 7.38% growth or a 9.24% WACC.
- Tech Mahindra's 29.1x P/E partly reflects depressed earnings and lifts the upper end of the range. Four peers is a small sample.

![Growth vs EV/EBITDA](cc_growth_vs_ev_ebitda.png)

## DCF

![DCF scenarios](dcf_scenarios.png)

- Integrated income statement, balance sheet and cash flow: H2 FY27 stub plus FY28–FY32, with bear, base and bull scenarios.
- WACC 11.40%: risk-free rate 5.51% (10-year G-sec 7.261% less a 1.75% sovereign default spread), equity risk premium 6.92% (4.20% mature market + 2.72% India country risk, Damodaran July 2026), beta 0.873.
- Beta: my own five-year weekly regression of Infosys against the Nifty 50 (260 returns; raw beta 0.810, R² 17.5%), Blume-adjusted. The data is in `INFY_NIFTY_Weekly_Prices.csv`.
- Terminal growth 4%, terminal return on new investment 25%, so reinvestment is 16% of NOPAT. Terminal value is about 67% of enterprise value.
- Mid-year discounting for forecast cash flows; terminal value discounted at year-end.
- Equity bridge: estimated 27 November cash after the ₹10,531 crore interim dividend; ₹8,525 crore of leases treated as debt; ₹881 crore NCI option liability and ₹466 crore NCI both deducted (the overlap between them is not disclosed); ₹750 crore contingent consideration deducted; ₹472 crore accrued interest added; 405.47 crore diluted shares.

![DCF sensitivity](dcf_sensitivity.png)

## Comparable companies

- Peers: TCS, Wipro, HCLTech and Tech Mahindra. I left out mid-caps (LTIMindtree, Coforge, Persistent, Mphasis) because of their different size and service mix, and Accenture because of its different market and fiscal year.
- Trailing twelve months to September 2026 (FY26 + H1 FY27 − H1 FY26), consolidated Ind AS, prices as of 27 November 2026.
- EV = diluted market cap + borrowings + leases + NCI − cash, current investments and other bank balances (less dividends paid after September). Non-current investments are excluded for every company.
- Multiples use reported earnings. As a cross-check, TCS's adjusted P/E (excluding exceptional items) is 17.0x against 18.0x reported.
- Tech Mahindra uses pre-bonus shares and price (1:1 bonus, record date 30 November).
- The DCF and comps use different equity bridges, which explains a ₹19 per share difference. The Final Review sheet reconciles them.

## Files

| File | Contents |
|---|---|
| `Infosys_DCF_Model.xlsx` | Three-statement model, DCF, WACC, weekly beta, sensitivity, equity bridge |
| `Infosys_Comparable_Companies.xlsx` | Peer inputs, multiples, valuation output, reverse DCF |
| `Infosys_Valuation_Memo.pdf` | One-page summary |
| `INFY_NIFTY_Weekly_Prices.csv` | Weekly prices used for the beta regression |

Every sourced input links to its filing in the Inputs and Sources sheets; assumptions such as terminal growth and terminal ROIC are my own and are explained in the Assumptions sheet. Main sources: [Infosys FY26 annual report](https://www.infosys.com/investors/reports-filings/annual-report/annual/documents/2025-26/consolidated.pdf), [Infosys Q2 FY27 financial statements](https://www.sec.gov/Archives/edgar/data/1067491/000106749126000044/exv99w08.htm), [Infosys Q2 FY27 results and guidance](https://www.sec.gov/Archives/edgar/data/1067491/000106749126000044/exv99w01.htm), [Damodaran country risk premiums, July 2026](https://pages.stern.nyu.edu/~adamodar/pdfiles/blog/countryrisk2026.pdf).

## Limitations

- The Nifty 50 series is a price index, not total return.
- November share count and balances are estimated from September figures.
- The NCI option overlap is unresolved; I deduct both, which is conservative.
- Peer share counts are proxies, and restrictions on peer cash balances were not fully checked.
- The models' mechanical checks pass, but that does not validate the assumptions.

## What I would improve

Use a Nifty 50 total-return index, verify exact November share counts and balances, resolve the NCI option overlap, normalise one-off items across all peers, and add more peers to the comps.

Independent research project. Not investment advice.

I built the models; I used AI to review the finished workbooks and to draft this README.
