# Salary Map

**English** · [简体中文](README.zh-CN.md)

Compare job offers across cities and countries. Salary Map puts gross pay, take-home income, living costs, overtime, commuting and workload on the same dashboard. See how much money an offer leaves each month and how much you keep for each hour you spend working and commuting.

[Compare offers](#compare-offers) · [Understand the score](#how-the-score-works) · [Explore wage data](#wage-data-by-country) · [Refresh the data](#refresh-the-data) · [Sources](#official-sources)

## Compare offers

Open [index.html](index.html) locally or publish the repository root on GitHub Pages. The dashboard is a static site with no dependencies to install.

1. Add, edit or delete opportunities in the table. Replace the **simulated examples** with actual offers and local cost estimates you can verify.
2. Enter take-home pay, living costs, working hours and commuting time. Missing inputs leave the corresponding results blank.
3. Set an optional monthly savings goal and compare the gap for each offer. Switch scoring presets to see which rankings depend on your priorities.

Personal entries and preferences stay in the current browser's `localStorage`. **恢复演示数据** (Restore demo data) resets the local records. Demo offers are fictional and separate from the official statistical snapshots.

## What the numbers mean

| Measure | Calculation |
| --- | --- |
| Paid hours per week | Contract hours + regular overtime |
| Total weekly time | Paid hours + commuting time |
| Gross pay per paid hour | Gross monthly pay × 12 ÷ (paid hours per week × 52) |
| Effective gross hourly pay | Gross monthly pay × 12 ÷ (total weekly time × 52) |
| Monthly surplus | Monthly take-home income − estimated basic monthly living costs for one person |
| Surplus per hour | Monthly surplus × 12 ÷ (total weekly time × 52) |
| Savings gap | Monthly surplus − monthly savings goal |

Commuting counts toward personal time spent on the job. Effective hourly pay is a budgeting measure and has no bearing on the legal definition of working time. The two gross hourly figures exclude bonuses, taxes, social insurance and paid leave. The surplus measures require take-home income and basic expenses.

A positive savings gap means money remains after meeting your goal. A negative value shows the monthly shortfall. This gap does not change the score.

Rate **workload** from 1 to 5 based on physical demands, pace, stress and scheduling.

## How the score works

The 0–100 score helps rank offers using four factors.

| Factor | Default weight |
| --- | ---: |
| After-tax monthly surplus | 40% |
| Effective hourly pay | 35% |
| Workload | 15% |
| Data completeness | 10% |

Choose a balanced preset or prioritize purchasing power, hourly pay or a lighter workload. You can adjust and save several sets of weights locally. Weights are normalized to 100%. A missing essential input for a positively weighted factor leaves the score blank.

Effective hourly pay is ranked by percentile within the filtered group. With fewer than five observations, the score moves toward the midpoint. Open **计算方法** (Calculation method) for formulas, sample sizes and the fields used to measure completeness.

The table also shows how often an opportunity ranks in the top three across the four presets. Ties count. This appears only when at least four opportunities can be scored and at least two presets are comparable. The count measures consistency across preferences. It gives no estimate of confidence or hiring probability.

## Explore the data

Compare the same occupation across locations or different occupations in one location. Filter by country or region, province, state, larger region or city. Set **我的本国** (Home country) to switch between domestic and overseas options. If a source publishes no city breakdown, the dashboard leaves city figures blank.

The **国家数据覆盖** (Country coverage) matrix summarizes published wage records, job groups, geographic levels, reference periods and sources awaiting integration. It counts only traceable records in the public data files. Your private entries and simulated offers are excluded.

Each opportunity can record the statistical basis, gross or net pay, reference period, source name and URL. Country comparisons require care because definitions, years, currencies and occupational classifications vary. Compare means, medians and individual offers separately.

### Currency and purchasing power

Choose a display currency to convert nominal amounts using the European Central Bank's daily euro reference rates. The dashboard shows the exchange-rate date.

For an approximate purchasing power parity (PPP) comparison, the dashboard converts nominal US dollars into international dollars using the World Bank household consumption price level index (US = 100). The index reflects national household prices. Rent in a particular city and the contents of your own shopping basket can differ substantially. Use PPP for broad budget scenarios.

`scripts/update_macro.py` writes the indicators to `data/macro.json`. Missing regions and snapshots awaiting their first refresh show no PPP estimate. The dashboard never substitutes a zero or a simulated value.

## Wage data by country

### China

The wage explorer brings together national and regional data from the National Bureau of Statistics, local employer surveys and household income and spending statistics.

| View | Coverage |
| --- | --- |
| Regional comparisons | National and broad regional averages, provincial wages and household figures for Jiangsu, Zhejiang, Shanghai, Anhui, Fujian and Guangdong, plus four broad regions of Guangdong |
| Industries | Broad industry groups for Jiangsu, Zhejiang, Anhui, Fujian and Guangdong |
| Cities | Non-private sector wages for all 16 prefecture-level cities in Anhui, an 11-city comparison for Anhui and Jiangsu, and local employer averages for Chongqing, Guangzhou and Shenzhen |
| Occupations | Broad job groups in Chongqing and annual pay percentiles from Shenzhen's enterprise survey |
| Employer types | National registration categories, selected private and non-private averages, and 2024 Nanjing yearbook breakdowns for government agencies, public institutions, enterprises, foreign investment and investment from Hong Kong, Macao and Taiwan |

Missing breakdowns stay blank. Domestic investment and non-private ownership alone do not establish state ownership. Shanghai's broader wage measure is displayed separately. Beijing's broad average is used to determine social insurance contribution bases and is excluded from like-for-like city rankings.

Regional and industry averages cover gross annual earnings in surveyed workplaces. Dividing by 12 gives a monthly equivalent. Household income and expenditure per person provide context only. Official figures lack the personal hours, commute, take-home pay and expenses needed to calculate an individual's hourly pay or score.

The opportunities table can compare your education and institution type with requirements explicitly stated in a vacancy notice. This preliminary check makes no inference about pay, ability or likelihood of selection.

**Shenzhen pay percentiles.** The 2025 report, published in 2026, covers the 2024 survey period. The dashboard shows P10, P25, P50, P75 and P90 annual pay for 22 occupational categories. The report covers 4,794 enterprises and publishes cells with at least 20 enterprises and 100 employees. Match the occupation, industry, experience and pay components before comparing figures. Separate guaranteed cash from variable bonuses. P90 describes the upper end of the survey distribution. A new offer can fall anywhere in the range.

**Source files.** See the [guide to Chinese data and job comparisons](docs/CHINA_DATA_GUIDE.md) and the snapshots in `data/china_nbs_2025.json`, `data/china_local_wages_2025.json`, `data/shenzhen_market_wages_2024.json`, `data/china_wage_structure_2025.json`, `data/china_east_regions_2025.json` and `data/china_employer_types.json`.

### Personal budgets across 11 Chinese cities

The city comparison places 2025 average wages for urban non-private employers beside available household statistics and your personal budget.

| Province | Cities |
| --- | --- |
| Anhui | Hefei, Bengbu, Wuhu, Ma'anshan, Chuzhou and Anqing |
| Jiangsu | Nanjing, Suzhou, Wuxi, Changzhou and Zhenjiang |

The first four Jiangsu cities also have private-sector data in the wage explorer. Zhenjiang has only non-private figures and links to an attributed republication flagged for verification. The Anhui city data cover non-private employers. Missing household statistics remain blank. The difference between income and spending is a per-capita survey figure. Estimate personal savings from your own budget.

For each city, enter your monthly take-home pay and its basis, housing, essentials, commuting expenses, contract hours, regular overtime and travel time. The optional workload rating is background information in this view. It does not adjust hourly pay or the score.

Monthly surplus and surplus per hour use only your inputs. Incomplete scenarios display **无法比较** (Cannot compare). City averages cannot supply a missing take-home wage, work schedule or salary for a particular job such as a corrections officer. The table links individual sources and leaves the final city choice to you. Personal scenarios stay in the browser.

### United States

The first official wage integration uses the [BLS Occupational Employment and Wage Statistics tables](https://www.bls.gov/oes/tables.htm). It reads the May 2025 Metropolitan and Nonmetropolitan Area package, selects cross-industry detailed occupations and imports metropolitan wage medians for software developers, registered nurses, data scientists and retail salespersons.

Each record keeps its SOC code, reference period, source link and retrieval time. These are regional occupational medians. Add your own take-home income, costs, hours, commuting and workload before comparing personal outcomes. The BLS table alone cannot produce a personal score.

### Canada

Statistics Canada monthly table `14-10-0426-01` covers Canada, its provinces and territories, and aggregate NOC occupational groups. Average weekly wages are multiplied by 52/12 to estimate a monthly equivalent. The records retain the original weekly basis and group labels. Missing hours, living costs and workload stay blank. Check the GitHub Actions run and `data/status.json` to confirm the first successful refresh.

### Australia

The [ABS May 2025 Employee Earnings and Hours release](https://www.abs.gov.au/statistics/labour/earnings-and-working-conditions/employee-earnings-and-hours-australia/may-2025) supplies mean weekly total cash earnings across all employees in eight major ANZSCO groups plus an all-occupations total. The monthly equivalent multiplies weekly earnings by 52/12.

These national figures combine different work patterns and lack matched hours, city expenses, commutes, take-home income and workload. The dashboard leaves personal hourly pay and scores blank. The May 2025 reference period remains visible until the snapshot is updated.

## Personal scenarios

### Budget and workload

Use **预算/强度** (Budget and workload) to add living costs, overtime, commuting and job intensity to official records. These settings are stored separately in your browser and survive wage data refreshes. Choose **清除个人设定** to clear them. Scores stay blank until the required budget and workload fields are complete.

### Career changes

Compare pessimistic, baseline and optimistic scenarios using your own estimates. Record current and target take-home pay, income during the transition, essential costs, reserves, upfront fees, study commitments and qualification status. Add skills, importance ratings, evidence and a risk matrix covering impact and likelihood of exposure.

The tool does not predict hiring outcomes. Removing a scenario leaves your saved job opportunities intact. See [career change scenarios](docs/CAREER_SCENARIOS.md).

### Overseas work and residence

Enter nationality, age, education, languages, relocation budget and occupation. A completeness filter shows which profile fields are filled in. The profile stays in your browser.

Filter government portals by destination and stage of a move. The five stages cover exploratory visits, short stays or youth mobility, authorized work, long-term or permanent residence, and citizenship. Initial destinations include the US, Canada, Australia, the UK, Singapore, Japan, South Korea and China.

The directory cannot determine eligibility, route suitability or approval chances. Verify current rules with the relevant authorities. See [work and residence pathways](docs/MOBILITY_PATHWAYS.md).

### China's 2026 national civil service directory

Filter the historical 2026 directory of central government bodies and their affiliated institutions, screen eligibility text and export results to CSV. The dashboard links to the 2027 announcement and application guide, but the local records still cover **2026**.

Check major, institution, age and recent-graduate requirements against official notices, the application guide and the hiring authority. Vacancy listings omit pay and actual hours, so they are excluded from salary rankings. See [data sources and screening criteria](docs/CIVIL_SERVICE.md).

## Refresh the data

Run `python scripts/refresh_data.py` locally, or trigger the workflow from GitHub Actions. The scheduled run starts every Monday at 04:17 UTC. It updates US BLS wages, Statistics Canada occupational wages, approved public CSV sources and macroeconomic indicators.

- Add only authorized, redistributable CSV sources to `scripts/sources.json`. The initial CSV registry is empty. Each entry must document its field mapping and statistical definitions.
- Validated files replace the previous snapshots atomically. The dashboard reads `data/latest.json` and `data/macro.json`. It shows the latest run and last successful refresh from `data/status.json`.
- A failed source does not stop the other refreshes. Data or network errors mark the workflow as failed while the last good snapshot remains available. A source blocked by `robots.txt` is marked restricted and retains its previous snapshot.
- The collector sends an identifying User-Agent, uses conditional requests and limits request frequency. It expects structured CSV sources and skips login-only content.
- The dashboard flags wages older than two years, exchange rates older than seven days and PPP data older than three years. These are project review thresholds. Source agencies may use different validity periods.

### Workplace observations from social platforms

Use approved APIs or authorized exports and label recruiting posts as a separate sample. The project does not log in to social platforms or collect posts automatically. See [LinkedIn API permissions](https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access) and [Google's guidance on robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro). A site's crawl preferences alone do not grant permission to reuse its content.

The China view stays empty until an authorized batch is imported. Filter by batch, region, role, employer type, sample month or topic to see keyword mentions about hours, overtime, pay, benefits, stability, intensity and management. Both collection date and sample month are shown.

For groups with fewer than 30 posts, the dashboard hides exact counts and rates by region, role, employer type and month. This is a display rule. Self-selection, search terms and missing context limit interpretation. Use mentions as leads for further checks. They cannot establish prevalence, sentiment or facts, and they never affect salary scores. See the [import, privacy and interpretation guide](docs/SOCIAL_OBSERVATIONS.md).

## Official sources

The list below includes connected and planned sources. Use the dashboard's country coverage matrix to check which records are currently available.

- [Singapore Ministry of Manpower · Occupational wages](https://stats.mom.gov.sg/statistics/income/occupational-wages/)
- [US Bureau of Labor Statistics · OEWS tables](https://www.bls.gov/oes/tables.htm)
- [Statistics Canada · Monthly wages by occupation](https://www150.statcan.gc.ca/n1/en/catalogue/1410042601)
- [UK Office for National Statistics · Earnings and working hours](https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours)
- [China National Bureau of Statistics · 2025 average wages in urban units](https://www.stats.gov.cn/sj/zxfb/202605/t20260515_1963707.html)
- [Shenzhen human resources and social security authority · 2025 wages and industry labor costs, 2024 survey](https://www.sz.gov.cn/attachment/1/1703/1703629/12735140.pdf)
- [Jiangsu statistics bureau · 2025 average wages in urban units](https://tj.jiangsu.gov.cn/art/2026/6/24/art_87595_11794085.html)
- [Zhejiang statistics bureau · 2025 average employee wages](https://tjj.zj.gov.cn/col/col1229129205/art/2026/art_d56c2fc8a9d2478b9913488b8e5d1eb8.html)
- [Anhui statistics bureau · 2025 regional and industry wages](https://tjj.huainan.gov.cn/public/118319859/1261028126.html)
- [Fujian statistics bureau · 2025 average wages in urban units](https://tjj.fujian.gov.cn/xxgk/tjxx/gzqk/202606/t20260617_7164491.htm)
- [Guangdong statistics bureau · 2025 industry and regional wages](https://stats.gd.gov.cn/tjkx185/content/post_4917310.html)
- [Shanghai statistics bureau · 2025 statistical bulletin and household income and spending](https://tjj.sh.gov.cn/tjgb/20260330/e0772941e8e041eaaad2df850b44ef98.html)
- [Chongqing statistics bureau · 2025 average wages in urban units](https://tjj.cq.gov.cn/zwgk_233/fdzdgknr/tjxx/sjzl_55471/tjgb_55472/202606/t20260618_15762815.html)
- [Guangzhou statistics bureau · 2025 average wages in urban units](https://tjj.gz.gov.cn/stats_newtjyw/tjsj/tjgb/qtgb/content/post_10894378.html)
- [Shenzhen statistics bureau · 2025 average wages in urban units](https://www.sz.gov.cn/cn/xxgk/zfxxgj/tjsj/tjgb/content/mpost_12907800.html)
- [China National Bureau of Statistics · 2025 household income and consumption](https://www.stats.gov.cn/sj/zxfb/202601/t20260119_1962321.html)
- [Japan Ministry of Health, Labour and Welfare · Wage statistics](https://www.mhlw.go.jp/www2/info/toukei/english/surveys.htm)
- [South Korea Ministry of Employment and Labor · Wages and working hours](https://stathtml.moel.go.kr/statHtml/statHtml.do?conn_path=I2&language=en&orgId=118&tblId=DT_118N_LCE0001)
- [Australian Bureau of Statistics · Employee Earnings and Hours, May 2025](https://www.abs.gov.au/statistics/labour/earnings-and-working-conditions/employee-earnings-and-hours-australia/may-2025)

## Contributing

Contributions are welcome for official data adapters, source metadata, verified living-cost budgets and translations. Include a source URL, publication date or reference period, currency, mean or median, gross or net basis, working-hours definition and licensing terms. Label simulated figures clearly.

See the [product roadmap](docs/PRODUCT_ROADMAP.md), [country coverage plan](docs/COUNTRY_COVERAGE.md), [work and residence pathways](docs/MOBILITY_PATHWAYS.md) and [career scenarios](docs/CAREER_SCENARIOS.md).

## License

[MIT](LICENSE)
