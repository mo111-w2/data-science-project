# Executive Summary

We ask whether fine particulate pollution (PM2.5) and health spending are associated with life expectancy across countries from 2000 to 2015, and how developed and developing countries differ. We cleaned the WHO Life Expectancy file, collected PM2.5 from the World Bank API, and joined the two on country name and year.

| Result | Value | Main limitation |
|---|---|---|
| Developed vs developing mean life expectancy | 79.2 vs 67.1 years; Welch t = 47.9, p < 0.001 | Yearly rows from one country are not independent |
| PM2.5 vs life expectancy (n = 2,512) | r = -0.295; ρ = -0.420; both p < 0.001 | Not adjusted for income or other confounders |
| Total health expenditure vs life expectancy | r = 0.21 | Weak; computed after median imputation |
| Highest average PM2.5 | Qatar, 103.8 µg/m³ | Modelled national average; not local exposure |
| Merge coverage | 2,518 of 2,938 WHO rows | Name mismatches remove countries, including Egypt and the USA |

Countries with more PM2.5 tend to have shorter lives in our matched data, but the pattern is loose and we cannot call it causal. The gap between development groups is large. Both results depend on which countries survived the merge and how missing values were filled, which we discuss in Sections 6 and 7.

# 1. Introduction and Data

Research question. Are PM2.5 pollution and health expenditure associated with life expectancy (2000–2015), and do developed and developing countries differ?

Life expectancy summarises many health conditions in one number, so it is a convenient outcome. That also makes it hard to explain with any single cause. Our study is descriptive: it measures associations between national yearly figures.

| Source | Content | Size used | Access |
|---|---|---|---|
| WHO Life Expectancy (Kaggle) | Life expectancy, mortality, immunisation, BMI, schooling, GDP, health expenditure, status | 2,938 × 22 | CSV upload |
| World Bank API | Mean annual PM2.5 exposure (µg/m³) | 3,904 × 4; 244 countries and aggregates | REST, JSON |

The workflow was: inspect and clean the WHO data, explore it, test group differences, retrieve PM2.5, check for outliers, then merge and measure correlation. The 244 World Bank entities include regional and income groups as well as countries. Our aggregate filter did not remove them, so whole-file PM2.5 statistics mix both. The inner join with WHO country names keeps aggregates out of the merged results.

# 2. Data Audit and Cleaning

| Stage | Rows | Columns | Data types | Missing values |
|---|---|---|---|---|
| Raw WHO | 2,938 | 22 | 16 float, 4 integer, 2 text | 2,563 |
| World Bank, as retrieved (null PM2.5 already dropped) | 3,904 | 4 | 1 float, 1 integer, 2 text | 0 |
| Cleaned WHO | 2,938 | 22 | 16 float, 4 integer, 2 text | 0 |
| Merged (inner join) | 2,518 | 4 | 2 float, 1 integer, 1 text | 6 (life_expectancy) |
| Final analysis set | 2,512 | 4 | 2 float, 1 integer, 1 text | 0 |

Table 1: data audit before and after cleaning. The World Bank row describes the table after null records were skipped during parsing; the number of null records was not saved.

The WHO file had no duplicate rows or country-year pairs. We stripped stray spaces from column names and replaced slashes and hyphens with underscores. Fourteen columns had gaps.

| Column | Missing (share) | Treatment |
|---|---|---|
| population | 652 (22.2%) | Median |
| hepatitis_b | 553 (18.8%) | Median |
| gdp | 448 (15.2%) | Median |
| total_expenditure | 226 (7.7%) | Median |
| alcohol | 194 (6.6%) | KNN |
| income_composition_of_resources | 167 (5.7%) | KNN |
| schooling | 163 (5.5%) | KNN |
| bmi; both thinness columns | 34 each (1.2%) | KNN (bmi); median |
| polio; diphtheria | 19 each (0.6%) | KNN |
| life_expectancy; adult_mortality | 10 each (0.3%) | Median; KNN |

## 2.1 Comparing imputation methods

We hid 20% of the known total_expenditure values (random_state = 42) and predicted them two ways. SimpleImputer with the median gave a mean absolute error (MAE) of 2.00. KNNImputer with five neighbours on standardised features gave 1.32.

[INSERT Figure 1: total_expenditure distributions under median and KNN imputation.] — imp.png, new

The median puts every filled value at one point, which shows as a tall spike. KNN spreads its estimates across a range closer to the actual values, although it still misses some of the extremes. This test covers one column and one random split, and it hid values at random; real gaps may not be random.

Our final file does not fully follow the test. total_expenditure was filled with the median, and KNN was applied to seven other numeric columns without standardisation, so columns with large ranges had more influence on neighbour distances. The 1.32 error therefore does not measure the quality of the exported data. Panel (b) shows the KNN alternative for comparison only.

# 3. Exploratory Data Analysis

Life expectancy is left-skewed, with a peak in the mid-70s and a tail reaching 36.3 years. Developing countries vary much more than developed ones (standard deviation 9.0 against 3.9 years). The group label is broad and combines countries with very different incomes and health systems.

| Status | Records | Mean | Median | Std. dev. | Min | Max |
|---|---|---|---|---|---|---|
| Developed | 512 | 79.20 | 79.25 | 3.93 | 69.9 | 89.0 |
| Developing | 2,426 | 67.13 | 69.05 | 8.99 | 36.3 | 89.0 |

[INSERT Figure 2: Distribution of life expectancy.] — notebook chart

[INSERT Figure 3: Mean life expectancy by year and development status.] — notebook chart

The yearly mean rose from about 67 years in 2000 to about 71.5 in 2015, and the developed group stayed ahead throughout. These are unweighted country averages, so a small state counts as much as India. Ten countries have only a single year of data, which also slightly changes the mix of countries in that year.

# 4. Correlations and Statistical Tests

| Positive correlate | r | Negative correlate | r |
|---|---|---|---|
| schooling | 0.753 | adult_mortality | -0.695 |
| income_composition_of_resources | 0.730 | hiv_aids | -0.557 |
| bmi | 0.564 | thinness_1_19_years | -0.468 |
| diphtheria | 0.482 | thinness_5_9_years | -0.462 |
| polio | 0.467 | under_five_deaths | -0.223 |
| gdp | 0.430 | infant_deaths | -0.197 |

Schooling, income composition and adult mortality have the strongest associations. Adult mortality is closely tied to how life expectancy is calculated, so its strength is not surprising. The BMI column contains implausible national values and should be read with caution.

Total health expenditure has only a weak positive correlation (r = 0.21). percentage_expenditure is higher (r = 0.38), but it measures something different. A weak correlation does not show that health spending has no effect, since this variable is a share of government spending rather than money spent per person.

[INSERT Figure 4: Ten features most correlated with life expectancy (cleaned WHO data).] — notebook chart

| Test | Question | Result |
|---|---|---|
| Welch’s t-test | Do the two status groups differ in mean life expectancy? | t = 47.9, p < 0.001 |
| One-way ANOVA | Do yearly means differ? | F = 5.91, p = 2.8 × 10⁻¹² |

Both tests reject equal means. Each treats country-years as independent observations, but consecutive years from one country are very similar. The p-values are therefore smaller than they should be, and the 12-year gap is more informative than the size of t.

# 5. PM2.5 Analysis

The retrieved PM2.5 values range from 1.4 to 124.7 µg/m³, with mean 25.5 and median 22.0. The average falls slightly over most of the period and then rises 8.4% in 2015. These figures include aggregate groups, so they are not pure country statistics, and we have not investigated the cause of the 2015 rise.

[INSERT Figure 5: Average PM2.5 by year (countries and aggregates).] — notebook chart

[INSERT Figure 6: Ten highest average PM2.5 values, 2000–2015.] — notebook chart

Qatar has the highest average (103.8 µg/m³), followed by Saudi Arabia (68.7), Bangladesh (66.2), Niger (65.4) and Kuwait (62.2). Among World Bank regions, South Asia (52.7) and Western and Central Africa (49.0) are highest and Europe and Central Asia is lowest (19.3). Regions overlap, and national or regional means hide city-level exposure.

The IQR rule (upper bound 66.8 µg/m³) flagged 54 records, including all 16 years for Qatar, 12 for Saudi Arabia and 8 for Niger. We kept them because they recur in the same places. Recurrence suggests they are not random entry errors, but it does not prove the estimates are accurate; desert dust may also contribute in several of these countries.

# 6. Integration: PM2.5 and Life Expectancy

We inner-joined the raw WHO life expectancy column with PM2.5 on country and year. This gave 2,518 records, or 2,512 after removing six with no life expectancy. No imputed values enter this analysis.

| Measure | Coefficient | p-value |
|---|---|---|
| Pearson (linear) | r = -0.295 | 1.5 × 10⁻⁵¹ |
| Spearman (rank) | ρ = -0.420 | 5.0 × 10⁻¹⁰⁸ |

[INSERT Figure 7: PM2.5 against life expectancy with a fitted line (n = 2,512).] — notebook chart

Spearman is stronger than Pearson, which points to a relationship that is not well described by a straight line; extreme values such as Qatar’s also affect Pearson. Qatar combines very high PM2.5 with life expectancy in the high 70s, a clear exception to the overall pattern. A squared r of about 0.09 means a linear fit on PM2.5 accounts for under a tenth of the variation. Income, healthcare and education are not controlled for.

# 7. Ethics, Bias and Privacy

## 7.1 Imputation of gdp, population and hepatitis_b

Filling gaps with one median flattens real differences. After filling, the standard deviation falls by about 7% for gdp, 11% for population and 8% for hepatitis_b. A country with missing GDP is given about US$1,767, whether it is rich or poor, and a missing population becomes about 1.39 million.

| Column (median-filled) | Missing, developing | Missing, developed |
|---|---|---|
| gdp | 15.8% | 12.5% |
| population | 22.9% | 18.8% |
| hepatitis_b | 15.7% | 33.8% |

Developing countries have somewhat higher gap rates for gdp and population and supply most of the filled rows, so weaker statistical reporting is a plausible concern there. We did not test the reason for the gaps. hepatitis_b is the reverse: developed countries are missing it more than twice as often, possibly because national vaccination schedules differ. Because the median is pooled across all rows, it can misrepresent either group. Claims about these three columns should be checked against the unfilled data.

## 7.2 Who the merge leaves out

The join dropped 420 WHO rows. We did not harmonise names, although a note in our notebook says we did. Comparing the two naming styles, 26 countries with 16 years each are the likely losses (416 rows), plus four single-year rows. Examples are Egypt, Iran, Turkey, Yemen, Venezuela, Somalia, the Democratic Republic of the Congo, the United Republic of Tanzania, the Republic of Korea, the United Kingdom and the United States of America.

Countries whose official names carry qualifiers or differ between agencies are most exposed. By WHO status, 23 of the 26 are developing and 3 developed. They include conflict-affected, low-income and very populous states, so the PM2.5 results should not be presented as covering all countries. Merging on ISO-3 codes would fix most of this.

## 7.3 Privacy, aggregation and responsible use

The data hold no individual records, so direct privacy risk is low. The limit is aggregation. A national average can hide people living beside industrial sites, in crowded cities or in rural homes with poor air, and life expectancy can differ widely between these groups. Inferring one person’s risk from a country-level correlation would be an ecological fallacy. Our results should not be used to rank how well governments perform or to direct funding without local data and adjustment for confounders.

# 8. Conclusions and Next Steps

- Higher PM2.5 is moderately associated with lower life expectancy (ρ = -0.420), limited by missing countries and unadjusted confounders.

- Developed countries average about 12 years more than developing ones, although the two labels hide wide variation.

- Health expenditure as measured here is weakly related (r = 0.21); a per-person measure might behave differently.

- Next, we would merge on ISO-3 codes, remove aggregates before PM2.5 summaries, apply scaled KNN consistently, and fit a panel regression with income, schooling and health spending.

# Appendix A: AI-Use Log

| Tool | Task | What we changed | How verified in our notebook |
|---|---|---|---|
| Claude (Anthropic) | Restructured and redrafted the report from our PDF and notebook | [TEAM: list your edits] | [TEAM: compare every number with cell outputs] |
| Claude (Anthropic) | Made Figure 1 by re-running the imputation test from the raw CSV | [TEAM: add the plot cell] | Assistant reproduced MAE 2.00 and 1.32 outside the notebook. [TEAM: re-run] |
| Claude (Anthropic) | Checked missingness by status, likely dropped names and the aggregate filter | [TEAM: decide and record] | [TEAM: run an anti-join on country names and list World Bank entities] |
| [Any other tool used earlier, or delete] | [Task] | [Changes] | [Check done] |

# Appendix B: Team Contributions

| Member | Contribution (edit to match who did the work) |
|---|---|
| [Name 1] | Data collection: WHO file and World Bank API |
| [Name 2] | Cleaning and data audit |
| [Name 3] | Imputation comparison |
| [Name 4] | EDA and visualisations |
| [Name 5] | Statistical tests and merge |
| [Name 6] | Report, ethics section and repository |
