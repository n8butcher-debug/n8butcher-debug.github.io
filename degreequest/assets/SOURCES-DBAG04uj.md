# Occupation data

The project’s `src/evidence.json` contains AI exposure estimates for 756 U.S. occupations, keyed by six-digit Standard Occupational Classification (SOC) code. The job examples for each degree are editorial selections. A degree can lead to other occupations as well. None of these sources estimates the probability or date of a layoff.

| SOC | Occupation | Observed exposure | Potential exposure |
| --- | --- | ---: | ---: |
| 15-1252 | Software developers | 68.94% | 84.21% |
| 27-1024 | Graphic designers | 36.72% | 82.14% |
| 29-1141 | Registered nurses | 5.95% | 57.14% |

## Observed exposure

The `observed` value comes from Anthropic’s [December 2026 revision of job_exposure.csv](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/labor_market_impacts/2026_12/job_exposure.csv), column `observed_exposure`, multiplied by 100.

Maxim Massenkoff and Peter McCrory explain the measure in [Labor market impacts of AI](https://www.anthropic.com/research/labor-market-impacts). Tasks that AI could speed up count toward coverage if enough professional use appears in Claude data. Automated use receives full weight and assisted use receives half weight. The score weights tasks by the estimated share of work time each takes.

These data cover one AI provider. A zero can mean that usage was too rare to count. The score cannot establish how many workers use AI, how much time was actually saved, or how much work can be performed without review.

The [dataset notes](https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/labor_market_impacts/README.md) explain that the March and December 2026 files both use samples from August and November 2025. The revision improves how tasks match across O*NET database versions. Changes between these files do not measure growth. Any future pace and saturation threshold in the app are scenario assumptions.

## Potential exposure

The `potential` value uses `human_rating_gamma` from [OpenAI’s occupation scores](https://github.com/openai/GPTs-are-GPTs/blob/0471612fef3cc22b74fb884d27bff9dbd3770582/data/occ_level.csv), multiplied by 100. In [GPTs are GPTs](https://arxiv.org/abs/2303.10130), Tyna Eloundou, Sam Manning, Pamela Mishkin and Daniel Rock asked human raters which tasks a language model, either on its own or with additional software, could speed up by at least 50% while preserving quality. This measure includes hypothetical tools. Core tasks have twice the weight of supplemental tasks.

These assessments date to 2023. The two studies use different rubrics and weights. The potential score can be lower than observed exposure for some jobs. The difference between them cannot establish a rate of improvement or a ceiling on future capabilities.

## Career outlook and typical preparation

The U.S. Bureau of Labor Statistics (BLS) publishes [Table 1.2, Occupational projections, 2025–35, and worker characteristics, 2025](https://www.bls.gov/emp/tables/occupational-projections-and-characteristics.htm). We use the August 27, 2026 edition. All 179 occupations in the catalog match a BLS line item by SOC code and title. Where the site uses a shorter job title, the numbers describe the full BLS occupation.

- **Growth** is the projected percentage change in total U.S. employment in the occupation over the full decade from 2025 to 2035.
- **Openings** are the projected annual average across all career levels over that decade. They include replacements for people who leave the labor force or change occupations. A shrinking occupation can still have openings. The table reports thousands to one decimal place, so the counts are rounded to the nearest 100. They do not measure current vacancies or openings reserved for graduates.
- **Pay** is the 2025 median annual wage in U.S. dollars across experience levels. It covers nonfarm wage and salary workers and excludes self-employed people, owners and partners in unincorporated firms, and household workers. BLS supplies no annual median for actors (27-2011) or musicians and singers (27-2042). We store those values as `null`. No reported median in the selected rows carries a wage cap. We retain each published amount.

DegreeQuest groups BLS’s typical entry education and related work experience into four stages.

| Stage | Typical education | Related experience |
| --- | --- | --- |
| `entry` | Bachelor’s degree or below | None |
| `experience` | Bachelor’s degree or below | Less than 5 years or 5 years or more |
| `graduate` | Master’s, doctoral or professional degree | None |
| `both` | Master’s, doctoral or professional degree | Less than 5 years or 5 years or more |

These categories describe typical pathways. Individual jobs may require specific coursework, credentials, licensing or on-the-job training. Where a specific credential has different requirements from the broader occupation, the site provides a separate preparation note with its source. BLS projections are independent of the site’s AI scenarios and do not identify the effect of AI on hiring.

### Career profiles

For 174 occupations, the profile link comes directly from the final column of BLS Table 1.2. Some [Occupational Outlook Handbook](https://www.bls.gov/ooh/) profiles cover several related jobs. The table gives no profile link for five occupations. For these, we verified the matching occupation code and title on O*NET OnLine and linked to the following summaries.

- [Tax preparers](https://www.onetonline.org/link/summary/13-2082.00)
- [Social science research assistants](https://www.onetonline.org/link/summary/19-4061.00)
- [Judicial law clerks](https://www.onetonline.org/link/summary/23-1012.00)
- [Merchandise displayers and window trimmers](https://www.onetonline.org/link/summary/27-1026.00)
- [First-line supervisors of firefighting and prevention workers](https://www.onetonline.org/link/summary/33-1021.00)

## Reproduction

Run `python3 scripts/evidence.py` with Python 3.9 or later and an internet connection. The script downloads two pinned CSV files, verifies their SHA-256 digests, joins the occupation codes and writes percentages to two decimal places. The site reads the generated file locally.

Anthropic supplies the occupation codes and titles. For the OpenAI scores, the script uses the matching general O*NET occupation ending in `.00` for 733 codes. The remaining 23 codes have only specialty entries, so the script takes the unweighted mean across the available specialties. No scores are imputed for missing occupations.

From the source project, run `node --use-env-proxy --use-system-ca --experimental-strip-types scripts/outlook.mjs` with Node 24.5+ to rebuild `src/outlook.json`. To use a saved copy of the BLS table offline, append the path to its HTML file. The script verifies a SHA-256 digest of eight source columns for the 831 detailed occupations, including the profile links. It checks the occupation titles against the exposure source and saves only the catalog’s occupations. A different data release requires review of the years, columns, links, labels and tests before updating the digest. Run `npm test` to check the local snapshots offline.

## Attribution

The [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex) and [OpenAI dataset](https://github.com/openai/GPTs-are-GPTs) are released under the MIT license. This project converts the scores to percentages, combines occupation codes as described above and presents selected examples.

Includes information from the [O*NET 20.1 and 27.2 Databases](https://www.onetcenter.org/db_releases.html) by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA), used under the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). O*NET® is a trademark of USDOL/ETA. Anthropic and this project have modified some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.

### MIT License

Copyright (c) 2024 OpenAI

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
