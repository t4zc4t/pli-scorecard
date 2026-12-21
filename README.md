# PLI Scorecard

In 2020 and 2021 the Government of India set aside Rs 1.97 lakh crore for Production Linked Incentive (PLI) schemes in 14 sectors, from mobile phones and medicines to steel, solar panels and batteries. Companies get paid a share of the extra sales they make in India, so the money only goes out once the factories are built and producing. In the Budget speech of February 2022 the Finance Minister said the schemes had the potential to create 60 lakh new jobs and Rs 30 lakh crore of additional production in the next five years. I wanted to check how close they have come, using only the Government's own numbers.

The short answer is that the factories came but the jobs did not. By March 2026 the schemes were 58% of the way through their time, and investment had reached 76% of its full target and production 64%. Jobs were at 28% and the incentive money paid out at 18.5%. Most of what was paid went to one sector, mobile phones.

![Each measure as a share of its full target, against the share of time gone](charts/scorecard.png)

The targets here are NITI Aayog's, from its review of all 14 schemes published in November 2026. It adds up the targets of every scheme for its whole tenure, Rs 3.15 lakh crore of investment, Rs 35.4 lakh crore of production and sales and 30.2 lakh jobs, and counts 578 of the 996 scheme months as done by March 2026.

## What I found

Investment is the part that went to plan. Companies had put in Rs 62,500 crore by March 2023, Rs 1.76 lakh crore by March 2025 and Rs 2.59 lakh crore by June 2026. That is ahead of the clock, and a lot of it came early because a factory has to be built before it can claim anything.

![Actual investment over time against the full target](charts/investment.png)

Production and sales by the companies in the schemes reached Rs 23.79 lakh crore by June 2026, up from Rs 6.75 lakh crore in March 2023. Against the Rs 30 lakh crore in the Budget speech that is 79%. Over the nine months from September 2025 it grew by about Rs 0.57 lakh crore a month, and at that pace it would reach Rs 30 lakh crore around May 2027, a couple of months after the five years end. That is my own estimate from the official totals, not a Government figure.

![Production and sales over time against the Budget promise and the full target](charts/production.png)

Jobs are where it falls short. The June 2026 release counts 14.57 lakh jobs, but only 8.81 lakh of them are direct jobs across all the schemes. The other 5.75 lakh are indirect jobs, which only three schemes (electronics, IT hardware and solar) report. Against the 60 lakh in the Budget speech that is about a quarter. NITI Aayog's own target of 30.2 lakh is already half of what was promised, and the schemes had reached 28% of even that in March 2026.

![Jobs promised, targeted and reported](charts/jobs.png)

The money has been slow to go out. Rs 2,968 crore was paid in 2022-23, Rs 6,753 crore in 2023-24, Rs 11,813 crore in 2024-25 and Rs 13,820 crore in 2025-26. By June 2026 the total was Rs 36,754 crore, 19% of the Rs 1.91 lakh crore outlay, and only Rs 1,400 crore of that was paid in April to June 2026. NITI Aayog says the payouts did catch up with what was planned for each year, from 63% of plan up to 2023-24 to 100% in 2025-26, so part of the gap is the design, money going out years after the investment.

![Incentives paid in each financial year](charts/payouts.png)

Scheme by scheme the picture is very uneven. Mobile phones and electronics had used 55.8% of their outlay by March 2026, medicines 44.4% and drones 77.5%, but drones only ever had Rs 120 crore. IT hardware had paid out Rs 98 crore of its Rs 17,000 crore, bulk drugs 1.3%, and the battery and solar schemes nothing at all. NITI Aayog says the battery scheme had 1.4 GWh of its 50 GWh target built and no commercial production yet, and it counts solar as still in its gestation period.

![Incentives paid as a share of each scheme's outlay](charts/paid_by_scheme.png)

So where did the money go? Rs 19,091 crore of the Rs 35,354 crore paid by March 2026, 54%, went to mobile phone and electronics makers. Medicines took another 18.8%. The bottom nine schemes together got 5%.

![Each scheme's share of the incentives paid](charts/money_split.png)

The phone scheme is also the one with the clearest result. NITI Aayog finds mobile phone exports went from about Rs 22,868 crore in FY 2021 to about Rs 2 lakh crore in FY 2025, and mobile phone imports fell 77%. The Ministry of Commerce and Industry says 99.2% of the mobile phones used in India are now made here.

Investment per rupee of outlay shows which schemes pulled in money of their own. Specialty steel drew Rs 3.78 of investment for every rupee the scheme can pay, medicines Rs 3.01 and solar Rs 2.70. Eight of the fourteen drew less investment than their own outlay, and IT hardware drew only 5 paise.

![Investment for every rupee of outlay in each scheme](charts/investment_per_rupee.png)

And the investment that came did not always bring jobs with it. Electronics and white goods (air conditioners and LED lights) reported about 820 jobs for every Rs 100 crore invested. Specialty steel reported 59, batteries 27 and solar 23. Those three put in Rs 93,339 crore between them, 39% of all the investment, and reported 30,177 jobs, 3.6% of all the jobs. Food products looks highest of all, but its figure also counts indirect jobs, so it is not comparable with the rest.

![Jobs for every Rs 100 crore invested in each scheme](charts/jobs_per_investment.png)

Exports are the number I trust least. The releases put cumulative exports at Rs 2.56 lakh crore in March 2023, Rs 6.5 lakh crore in March 2025 and Rs 8.3 lakh crore in December 2025, and then Rs 15.2 lakh crore in March 2026. That is Rs 6.9 lakh crore in one quarter, more than the three years before it put together. None of the releases explains the jump, so it looks to me like a change in what is being counted rather than a real surge.

![Cumulative exports as reported in each release](charts/exports.png)

My reading is that PLI did what it was best set up to do, get factories built, and did it fastest where India already had demand and a supply chain, like phones and medicines. The jobs promise was always the weak part, partly because the sectors that took the most investment (steel, solar, batteries) are the ones that need the fewest workers. Most of the outlay is still unspent, and with the phone scheme's tenure over, how much of the rest gets paid depends on batteries, solar and IT hardware starting to produce.

## Notebooks

Run them in this order, each one saves files the next one uses.

1. [progress.ipynb](progress.ipynb) builds `data/clean/progress.csv`, the totals from every release, and `data/clean/payouts_fy.csv`, the money paid in each financial year.
2. [sectors.ipynb](sectors.ipynb) builds `data/clean/sector_scorecard.csv` with the ratios for each scheme and `data/clean/scorecard.csv` with the whole programme against its targets.
3. [charts.ipynb](charts.ipynb) makes the charts in `charts/`.

## How I did it

The totals over time come from Press Information Bureau releases of the Ministry of Commerce and Industry, mostly written replies in Parliament, and its backgrounders. Each one gives investment, production and sales, jobs, exports or incentives paid as on some date, and I kept only the figures that have a date attached. Where two releases give the same date, I used the later one.

The sector table is for March 2026, the latest date with every scheme in one table. Investment and jobs are from the Lok Sabha reply of 21 July 2026 (Annexure-I), and outlay, production and sales and the money paid are from NITI Aayog's review (Tables 1 and 3). The sector rows add up exactly to the totals printed in both documents, and the notebook checks that. The June 2026 totals are from the PIB backgrounder of 13 November 2026, which does not have every sector.

The money paid in each year is the difference between the totals at the end of each March. 2023-24 on its own is printed in the December 2024 backgrounder, and my figure matches it. The Rs 21,534 crore for March 2025 is from a review meeting release that gives data till March 2025.

Investment per rupee of outlay is actual investment divided by the scheme's outlay. Jobs per Rs 100 crore is the jobs reported divided by actual investment. Both use March 2026 figures.

## Limits

All of these numbers are reported by the companies to their ministries and passed on by the Government. None of it is independently checked here. Production and sales is the total of what the companies in the schemes made, so it includes output that some of them would have made anyway, and the wording moves between "production/sales" and "incremental production/sales" from release to release. The Budget promise was for additional production, so comparing it with these totals flatters the schemes. Jobs mix direct and indirect counts, and the total fell from 14.39 lakh in December 2025 to 14.15 lakh in March 2026, which a running total should not do. I kept it as reported. The export jump in early 2026 is not explained in any release. Specialty steel reports its production in tonnes, so it is left out of the production totals, and solar does not report production yet. The outlay was Rs 1.97 lakh crore when announced and is Rs 1.91 lakh crore in the 2026 documents, and I use the newer one for every share of outlay. The schemes run for different years, so "58% of the time gone" is NITI Aayog's average across all fourteen, and some schemes are nearly over while others have hardly started.

## Data sources

All data is official. The Government pages could not be downloaded as files here, so I typed each figure by hand into the files ending in `_typed.csv` in `data/raw`, with the source link on every row, and checked them against the printed totals.

- Ministry of Finance, [Budget Speech 2022-23](https://www.indiabudget.gov.in/doc/bspeech/bs202223.pdf), paragraph 10
- NITI Aayog, [Impact Assessment of PLI Schemes](https://www.niti.gov.in/sites/default/files/2026-11/Impact-Assessment-of-PLI-Schemes.pdf), November 2026, Tables 1 and 3
- PIB, Ministry of Commerce and Industry, [PLI schemes contribute to increase in production, employment generation, and economic growth](https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=1932051), 13 June 2023
- PIB, Ministry of Commerce and Industry, [PLI schemes witness over Rs 1.03 lakh crore of investment till Nov 2023](https://www.pib.gov.in/PressReleaseIframePage.aspx?PRID=1996964), 17 January 2024
- PIB, Ministry of Commerce and Industry, [755 applications approved, investment of Rs 1.23 lakh crore till March 2024](https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=2039119), 30 July 2024
- PIB, [Scaling New Heights: How the PLI Scheme is Reshaping Industries](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2024/dec/doc20241221475501.pdf), 21 December 2024
- PIB, Ministry of Commerce and Industry, [Review meeting on PLI Scheme](https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=2139489), 25 June 2025
- PIB, Ministry of Commerce and Industry, [PLI Scheme strengthens India's manufacturing capacity and export performance](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2202979), 12 December 2025
- PIB, Ministry of Commerce and Industry, [PLI progress as on 31 December 2025](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2230621), 20 February 2026
- PIB, Ministry of Commerce and Industry, [Lok Sabha reply on PLI schemes, Annexures I and II](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2287008), 21 July 2026
- PIB, [The Manufacturing Transformation Powered by PLI](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2026/nov/doc_10475_20261113_17460301.pdf), 13 November 2026

## Running it

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
