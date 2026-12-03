# Robinhood Advertising Campaign Performance Analysis

**Data Analytics Project | January – June 2025**

## 1. Project Overview

This project evaluates the performance of Robinhood's advertising campaigns across multiple marketing channels during the first six months of 2025.

The primary objective is to determine how effectively advertising expenditure generates new customers, identify which campaigns attract valuable paying subscribers, compare paid acquisition with organic and referral acquisition, and recommend an appropriate advertising budget allocation for the following six months.

The analysis connects advertising performance metrics with actual business outcomes, ensuring that campaign performance is evaluated based on revenue generation rather than clicks and signups alone.

## 2. Business Problem

Robinhood invested in multiple paid advertising campaigns across different marketing channels during the first half of 2025.

Although advertising campaigns generate impressions, clicks, and signups, these metrics do not necessarily indicate whether the acquired customers generate sufficient revenue.

The business needs to understand:

- Which advertising campaigns generate the highest returns?
- Which campaigns acquire the most valuable paying customers?
- How does paid acquisition compare with organic and referral acquisition?
- How has advertising performance changed over the six-month period?
- Which campaigns should receive more or less investment?
- How should the advertising budget be distributed for the next six months?

The overall goal is to maximize the value generated from advertising expenditure while minimizing inefficient spending.

---

## 3. Data Analysis

### Executive Overview

![Executive Overview Power BI Dashboard](Screenshots/ss8(overview).png)

> **Note on Executive Overview KPIs:** The top KPI cards combine **all acquisition sources** (Paid + Organic + Referral): **18,840** total signups, **2,255** total paying customers, and **$93,392.27** in first-90-day revenue. The `$55.38` Cost / Paying Customer card divides total paid ad spend (`$124,886.22`) across all `2,255` paying customers (the paid-only Cost per Paying Customer is `$73.55`). The donut chart breaks down total paid spend across the six campaigns.

### Phase 1 – Understanding the Business Problem and Data Validation

Before conducting the analysis, two primary datasets covering **January 1 – June 30, 2025** were loaded, validated, and cleaned.

**Dataset 1: Advertising Spend Dataset (`ad_spend.csv` → `ad_spend_cleaned.csv`)**

Contains daily campaign-level advertising metrics (1,046 raw rows → **1,039 cleaned rows**):

- Date (`2025-01-01` to `2025-06-30`)
- Marketing channel (`paid_search`, `paid_social`, `affiliate`, `display`)
- Campaign name (`brand_search`, `generic_search`, `prospecting_video`, `retargeting`, `finance_blogs`, `display_network`)
- Impressions, Clicks, and Advertising Spend (USD)

**Dataset 2: Customer Acquisition Dataset (`signups.csv` → `signups_cleaned.csv`)**

Contains user-level customer acquisition records (**18,840 unique users**):

- User ID and Signup Date (`2025-01-01` to `2025-06-30`)
- Marketing channel (`paid_search`, `paid_social`, `affiliate`, `display`, `organic`, `referral`)
- Campaign name (populated for paid signups; blank for organic and referral)
- Subscription start date (`2025-01-01` to `2025-07-13`) and subscription plan (`1,602` monthly, `653` annual, `16,585` non-paying)
- First-90-day revenue

#### Data Cleaning & Validation Performed

1. **Removed 7 exact duplicate rows** in the raw advertising spend dataset (`ad_spend.csv`: 1,046 rows → `ad_spend_cleaned.csv`: 1,039 rows across April, May, and June), preventing double-counting of spend, clicks, and impressions.
2. **Standardized channel naming conventions** in the ad spend dataset (`Paid Search` → `paid_search`, `Paid Social` → `paid_social`, `Affiliate` → `affiliate`, `Display` → `display`) so both datasets join cleanly on lowercase snake_case identifiers.
3. **Verified campaign-to-channel mapping** across the four paid channels and six campaigns:

| Channel | Campaigns Included | Total Spend | Signups | Paying Customers | First-90-Day Revenue | Channel ROAS |
|---|---|---:|---:|---:|---:|---:|
| `paid_search` | `brand_search`, `generic_search` | $46,136.17 | 4,185 | 897 | $36,410.79 | 0.79 |
| `paid_social` | `prospecting_video`, `retargeting` | $46,902.95 | 8,949 | 631 | $26,176.83 | 0.56 |
| `affiliate` | `finance_blogs` | $15,392.44 | 864 | 162 | $6,316.41 | 0.41 |
| `display` | `display_network` | $16,454.66 | 268 | 8 | $539.88 | 0.03 |

### Phase 2 – Advertising Performance: Spend, Impressions, Clicks, CTR and CPC

The first stage of the analysis evaluates how effectively individual advertising campaigns attract potential customers.

The following metrics were calculated for each campaign.

| Campaign | Clicks | Impressions | Spend |
|---|---:|---:|---:|
| Brand Search | 12,089 | 267,763 | $10,196.99 |
| Display Network | 7,844 | 6,605,031 | $16,454.66 |
| Finance Blogs | 7,752 | 706,611 | $15,392.44 |
| Generic Search | 22,153 | 898,188 | $35,939.18 |
| Prospecting Video | 68,085 | 5,662,300 | $33,915.73 |
| Retargeting | 17,245 | 1,084,880 | $12,987.22 |

#### Calculated advertising efficiency metrics

| Campaign | CPC | CTR |
|---|---:|---:|
| Brand Search | $0.84 | 4.51% |
| Display Network | $2.10 | 0.12% |
| Finance Blogs | $1.99 | 1.10% |
| Generic Search | $1.62 | 2.47% |
| Prospecting Video | $0.50 | 1.20% |
| Retargeting | $0.75 | 1.59% |

**Formulas used:**

- CTR = (Total Clicks / Total Impressions) × 100
- CPC = Total Spend / Total Clicks

#### Observations

1. **Brand Search has the highest CTR at 4.51%.** This indicates that it attracts a relatively high proportion of clicks compared with its impressions.

2. **Prospecting Video has the lowest CPC at $0.50.** It generates a large number of clicks at a relatively low cost.

3. **Retargeting also demonstrates good advertising efficiency**, with a CPC of $0.75 and a CTR of 1.59%.

4. **Display Network performs poorly in terms of click-through rate**, with only 0.12% of impressions resulting in clicks. It also has the highest CPC at $2.10.

5. Generic Search generates the highest advertising expenditure at $35,939.18, followed by Prospecting Video at $33,915.73.

#### Interpretation

CTR and CPC are useful indicators of advertising efficiency. They help determine how effectively campaigns attract attention and generate traffic.

However, a cheap click does not necessarily represent a valuable customer.

A campaign may generate thousands of inexpensive clicks but fail to convert those users into paying subscribers. Therefore, further analysis is necessary to connect advertising expenditure with actual business outcomes.

#### Screenshot 1 – Advertising Performance Summary

![Excel Pivot Table Showing Advertising Performance Summary by Campaign](Screenshots/Ss1.png)


---

### Phase 3 – Connecting Advertising Spend to Business Outcomes

The next stage connects advertising expenditure with customer acquisition and revenue generation.

Instead of evaluating campaigns only by their ability to generate clicks, this analysis examines whether those clicks eventually result in paying subscribers.

#### Campaign acquisition performance

| Campaign | Signups | Paying Subscribers | First-90-Day Revenue |
|---|---:|---:|---:|
| Brand Search | 2,177 | 465 | $19,470.18 |
| Display Network | 268 | 8 | $539.88 |
| Finance Blogs | 864 | 162 | $6,316.41 |
| Generic Search | 2,008 | 432 | $16,940.61 |
| Prospecting Video | 6,484 | 213 | $8,765.43 |
| Retargeting | 2,465 | 418 | $17,411.40 |
| **Total** | **14,266** | **1,698** | **$69,443.91** |

#### Customer acquisition metrics

| Campaign | Cost per Paying Customer | Cost per Signup | Conversion Rate | ROAS |
|---|---:|---:|---:|---:|
| Brand Search | $21.93 | $4.68 | 21.36% | 1.91 |
| Display Network | $2,056.83 | $61.40 | 2.99% | 0.03 |
| Finance Blogs | $95.02 | $17.82 | 18.75% | 0.41 |
| Generic Search | $83.19 | $17.90 | 21.51% | 0.47 |
| Prospecting Video | $159.23 | $5.23 | 3.29% | 0.26 |
| Retargeting | $31.07 | $5.27 | 16.96% | 1.34 |

#### Formulas used

- Cost per Signup = Total Spend / Total Signups
- Cost per Paying Customer = Total Spend / Paying Subscribers
- Conversion Rate = (Paying Subscribers / Signups) × 100
- ROAS = First-90-Day Revenue / Total Advertising Spend

#### Observations and interpretation

**1. Brand Search is the strongest overall campaign.**

Brand Search generates the highest ROAS at 1.91, meaning that every $1 spent generates approximately $1.91 in first-90-day revenue.

It also has the lowest cost per paying customer at $21.93 and a conversion rate of 21.36%.

This indicates that Brand Search attracts customers who are relatively likely to become paying subscribers while generating the highest revenue return.

**2. Retargeting is another strong performer.**

Retargeting generates a ROAS of 1.34, meaning every $1 spent generates approximately $1.34 in first-90-day revenue.

It also has a relatively low cost per paying customer of $31.07 and generates 418 paying subscribers.

This suggests that targeting users who have previously interacted with the business can be an effective acquisition strategy.

**3. Prospecting Video demonstrates why cheap clicks can be misleading.**

Prospecting Video has the lowest CPC at $0.50 and a relatively low cost per signup of $5.23.

However, its conversion rate is only 3.29%, and its cost per paying customer is $159.23.

Despite generating 6,484 signups, only 213 users become paying subscribers.

This demonstrates that inexpensive clicks and signups do not necessarily translate into valuable customers.

**4. Display Network is the weakest campaign.**

Display Network has only eight paying subscribers despite generating 268 signups.

Its cost per paying customer is $2,056.83, and its ROAS is only 0.03.

This indicates extremely poor performance across the majority of customer acquisition metrics.

**5. Generic Search has the highest conversion rate but a relatively low ROAS.**

Generic Search has a conversion rate of 21.51%, slightly higher than Brand Search.

However, its ROAS is only 0.47.

This demonstrates that a high conversion rate does not automatically translate into strong financial returns. The cost of acquiring customers and the revenue generated by those customers must also be considered.

#### Overall advertising performance

Total advertising expenditure across all campaigns is **$124,886.22**.

Total paid first-90-day revenue is **$69,443.91** (paid-only Cost per Paying Customer: **$73.55** across 1,698 paying subscribers).

Therefore:

Overall Paid ROAS = $69,443.91 / $124,886.22

**Overall Paid ROAS = 0.56**

This means that paid advertising collectively generates approximately $0.56 in first-90-day revenue for every $1 spent.

This is an important business observation.

Although Brand Search and Retargeting individually have ROAS above 1, paid advertising collectively generates less first-90-day revenue than its total advertising expenditure.

Therefore, the recommendation should not simply be to increase the overall advertising budget. Instead, spending should be shifted away from inefficient campaigns and toward campaigns demonstrating stronger returns.

It is also important to note that ROAS above 1 does not necessarily mean a campaign is profitable. Operating expenses, subscription servicing costs, and profit margins have not been considered.

#### Screenshot 2 – Campaign Acquisition and Revenue Analysis


![Excel Pivot Table Showing Campaign Acquisition, Conversion, and ROAS](Screenshots/ss2.png)



---

### Phase 4 – Comparing Paid Campaigns with Organic and Referral Acquisition

The next stage compares paid advertising with organic and referral acquisition.

The objective is to understand not only which source generates the most signups but also which source generates customers who are more likely to become paying subscribers.

#### Acquisition source comparison

| Acquisition Source | Total Signups | Paying Customers | First-90-Day Revenue | Revenue per Signup | Conversion |
|---|---:|---:|---:|---:|---:|
| Organic | 3,511 | 345 | $14,472.80 | $4.12 | 9.83% |
| Referral | 1,063 | 212 | $9,475.56 | $8.91 | 19.94% |
| Paid | 14,266 | 1,698 | $69,443.91 | $4.87 | 11.90% |

#### Observations

**1. Referral has the highest conversion rate and revenue per signup.**

Referral acquisition has a conversion rate of 19.94%, significantly higher than both paid and organic acquisition.

It also generates the highest first-90-day revenue per signup at $8.91.

This suggests that customers acquired through referrals are more valuable during the first 90 days and are more likely to become paying subscribers.

**2. Paid acquisition generates the largest number of signups.**

Paid marketing generates 14,266 signups, considerably more than organic and referral acquisition.

However, its conversion rate of 11.90% and revenue per signup of $4.87 are lower than those of referral acquisition.

This indicates that paid marketing is effective at generating volume but does not necessarily acquire the highest-quality customers.

**3. Organic acquisition has the lowest conversion rate.**

Organic acquisition has a conversion rate of 9.83% and generates $4.12 in first-90-day revenue per signup.

However, it does not have direct paid advertising expenditure recorded in this dataset.

Therefore, its acquisition performance cannot be directly compared with paid advertising using ROAS without additional cost information.

#### Business interpretation

Although paid marketing generates the largest number of signups, referral acquisition produces higher-quality customers based on conversion rate and first-90-day revenue per signup.

This suggests that Robinhood should investigate opportunities to strengthen its referral program alongside optimizing paid advertising campaigns.

Referral acquisition may offer an opportunity to generate valuable customers without relying entirely on paid advertising expenditure.

However, referral program incentives and operating costs should also be considered before determining its actual profitability.

#### Screenshot 3 – Acquisition Source Comparison


![Excel Pivot Table Comparing Organic, Referral, and Paid Acquisition](Screenshots/ss9(organic).png)



---

### Phase 5 – Analyzing Performance Trends Over Six Months

This phase examines how campaign expenditure and revenue changed between January and June 2025.

The purpose is to identify consistent performers, changes in advertising investment, and campaigns that may have stopped running.

#### Monthly advertising expenditure

| Month | Brand Search | Display Network | Finance Blogs | Generic Search | Prospecting Video | Retargeting |
|---|---:|---:|---:|---:|---:|---:|
| Jan | 1,752.64 | 3,861.95 | 2,656.81 | 6,160.31 | 5,889.14 | 2,268.04 |
| Feb | 1,580.65 | 3,463.53 | 2,426.75 | 5,609.13 | 5,185.82 | 2,011.84 |
| Mar | 1,731.14 | 3,859.24 | 2,550.33 | 6,010.04 | 5,794.90 | 2,130.09 |
| Apr | 1,669.26 | 3,610.15 | 2,584.92 | 6,028.72 | 5,613.06 | 2,217.68 |
| May | 1,769.10 | 1,659.79 | 2,667.10 | 6,147.49 | 5,655.46 | 2,243.71 |
| Jun | 1,694.20 | — | 2,506.53 | 5,983.49 | 5,777.35 | 2,115.86 |

*All figures are in USD. A dash indicates no recorded expenditure.*

#### Monthly first-90-day revenue

| Month | Brand Search | Display Network | Finance Blogs | Generic Search | Prospecting Video | Retargeting |
|---|---:|---:|---:|---:|---:|---:|
| Jan | 3,348.47 | 239.97 | 1,329.23 | 3,078.32 | 969.38 | 3,198.55 |
| Feb | 3,098.30 | 79.99 | 899.52 | 2,888.37 | 1,559.35 | 2,628.84 |
| Mar | 3,498.46 | 0.00 | 979.30 | 2,878.45 | 1,569.13 | 2,818.44 |
| Apr | 3,088.45 | 219.92 | 1,269.29 | 3,128.34 | 1,499.27 | 2,978.56 |
| May | 3,488.12 | 0.00 | 929.49 | 2,228.68 | 1,509.12 | 3,238.51 |
| Jun | 2,948.38 | — | 909.58 | 2,738.45 | 1,659.18 | 2,548.50 |

*All figures are in USD.*

#### Monthly ROAS

| Month | Brand Search | Display Network | Finance Blogs | Generic Search | Prospecting Video | Retargeting |
|---|---:|---:|---:|---:|---:|---:|
| Jan | 1.91 | 0.06 | 0.50 | 0.50 | 0.16 | 1.41 |
| Feb | 1.96 | 0.02 | 0.37 | 0.51 | 0.30 | 1.31 |
| Mar | 2.02 | 0.00 | 0.38 | 0.48 | 0.27 | 1.32 |
| Apr | 1.85 | 0.06 | 0.49 | 0.52 | 0.27 | 1.34 |
| May | 1.97 | 0.00 | 0.35 | 0.36 | 0.27 | 1.44 |
| Jun | 1.74 | N/A | 0.36 | 0.46 | 0.29 | 1.20 |

#### Observations and interpretation

**1. Display Network stopped mid-May after consistently weak returns.**

Display Network expenditure remained relatively high from January to April, ranging between approximately $3,400 and $3,900 per month.

However, daily ad spend records for Display Network end on **May 14, 2025** (134 active days vs. 181 days through June 30 for every other campaign), causing May spend to drop to $1,659.79 with no recorded expenditure in June.

Additionally, its ROAS remained extremely low throughout the observed period, reaching zero in March and May according to the monthly ROAS table.

This suggests that the campaign was consistently underperforming and was paused or discontinued after May 14.

Given its poor historical performance and only eight paying subscribers across the entire period, further investment should be reconsidered.

**2. Brand Search demonstrates consistent performance.**

Brand Search maintains a relatively strong monthly ROAS throughout the six months, ranging from 1.74 to 2.02.

Although its ROAS fluctuates slightly, it remains the strongest campaign overall.

This indicates that Brand Search consistently generates more first-90-day revenue than its advertising expenditure.

**3. Retargeting also demonstrates consistent returns.**

Retargeting maintains a monthly ROAS between 1.20 and 1.44.

Although its performance decreases slightly in June, it remains one of the strongest campaigns throughout the observed period.

**4. Generic Search and Finance Blogs remain below a ROAS of 1.**

Both campaigns generate some revenue, but their monthly ROAS remains below 1 throughout the period.

Generic Search experiences a noticeable decline in May, when its ROAS falls to 0.36.

Finance Blogs also fluctuates, with its ROAS ranging between 0.35 and 0.50.

**5. Prospecting Video generates relatively consistent but low returns.**

Prospecting Video has a monthly ROAS between 0.16 and 0.30.

Although it generates a substantial number of clicks and signups at relatively low costs, its revenue performance remains weak.

#### Overall observation

Brand Search and Retargeting are the most consistent campaigns in terms of revenue generation.

Display Network shows a substantial reduction in expenditure and stopped recording spend after May 14.

The remaining campaigns demonstrate relatively stable spending patterns but fail to generate sufficient first-90-day revenue to cover their advertising expenditure.

These trends reinforce the importance of allocating future advertising expenditure based on business outcomes rather than traffic generation alone.

#### Screenshot 4 – Monthly Campaign Trends

##### Monthly Spend Pivot Table
![Monthly Advertising Spend Pivot Table by Campaign](Screenshots/ss3(spend).png)

##### Monthly Revenue Pivot Table
![Monthly First-90-Day Revenue Pivot Table by Campaign](Screenshots/ss4(revenue).png)

*(Note: The unlabeled first numeric column in the revenue pivot screenshot represents combined Organic and Referral monthly revenue where `campaign` is blank.)*

##### Monthly ROAS (Revenue per Ad Spend) Pivot Table
![Monthly ROAS Pivot Table by Campaign](Screenshots/ss5(roas).png)

*(Note: In the Excel screenshot above, ROAS values are formatted with a `$` sign and June Display Network displays `NaN` due to zero spend; ROAS is a dimensionless ratio.)*


---

### Phase 6 – Selecting the Primary Metric for Evaluating Advertising Channels

For evaluating advertising channels and recommending future budget allocation, I selected **ROAS (Return on Ad Spend)** as the primary performance metric.

ROAS measures the amount of revenue generated for every dollar spent on advertising.

Formula:

ROAS = First-90-Day Revenue / Advertising Spend

#### Why ROAS?

The primary business objective is to maximize the revenue generated from advertising expenditure.

Other metrics provide useful information, but they measure different aspects of campaign performance.

For example:

- **CTR** measures how effectively advertisements attract clicks.
- **CPC** measures the cost of generating a click.
- **Cost per Signup** measures the cost of acquiring a registered user.
- **Conversion Rate** measures how frequently signups become paying customers.
- **Cost per Paying Customer** measures the cost of acquiring an actual paying subscriber.
- **ROAS** measures how much revenue is generated relative to advertising expenditure.

A campaign may have a low CPC or high conversion rate but still generate insufficient revenue to justify its expenditure.

#### How the choice of metric changes campaign rankings

The rankings change depending on the metric selected.

| Metric | Strongest Campaign |
|---|---|
| Highest CTR | Brand Search |
| Lowest CPC | Prospecting Video |
| Lowest Cost per Signup | Brand Search |
| Lowest Cost per Paying Customer | Brand Search |
| Highest Conversion Rate | Generic Search |
| Highest ROAS | Brand Search |

For example, Prospecting Video appears attractive when evaluating CPC because it generates clicks at only $0.50.

However, when evaluated using ROAS, it performs poorly at 0.26.

Similarly, Generic Search has the highest conversion rate at 21.51%, slightly higher than Brand Search at 21.36%, but its ROAS is only 0.47 compared with Brand Search's 1.91.

This demonstrates that selecting different performance metrics can significantly change the perceived effectiveness of advertising campaigns.

#### Final metric selection

ROAS was selected as the primary metric for budget allocation because the business objective is to maximize the revenue generated from advertising expenditure.

Although combining multiple metrics into a weighted score was considered, arbitrary weighting could introduce additional assumptions and potentially distort the allocation.

Therefore, the budget recommendation relies on ROAS, while other metrics provide supporting information to interpret campaign performance and identify potential inefficiencies.

**Important limitation:** ROAS is a revenue-based metric, not a profit-based metric. A ROAS above 1 does not necessarily indicate profitability because operating costs, customer servicing expenses, and profit margins are not included.

#### Screenshot 5 – Campaign ROAS Comparison

![Power BI Campaign Performance and ROAS Comparison Dashboard](Screenshots/ss6(campaign_performance).png)


---

### Phase 7 – Recommended Advertising Budget Allocation for the Next Six Months

Based on the historical campaign performance, I recommend distributing the advertising budget according to each campaign's historical ROAS while maintaining a small experimental allocation for every campaign.

The objective is to prioritize campaigns that generate stronger revenue returns without completely eliminating opportunities to test and improve underperforming campaigns.

#### Proposed allocation methodology

There are six advertising campaigns.

I propose reserving 5% of the total advertising budget for each campaign as an experimental allocation.

This means:

6 campaigns × 5% = 30%

The remaining 70% of the advertising budget is distributed proportionally according to historical ROAS.

#### Allocation formula

For each campaign:

Allocation = 5% + 70% × (Campaign ROAS / Sum of All Campaign ROAS)

The historical campaign ROAS values are used to determine the proportional allocation of the remaining budget.

#### Recommended budget distribution

| Campaign | Recommended Allocation |
|---|---:|
| Brand Search | 35.22% |
| Retargeting | 26.22% |
| Generic Search | 12.46% |
| Finance Blogs | 11.49% |
| Prospecting Video | 9.09% |
| Display Network | 5.52% |
| **Total** | **100.00%** |

*Note: Allocations are calculated from unrounded campaign ROAS values (`1.9094`, `1.3407`, `0.4714`, `0.4104`, `0.2584`, `0.0328`).*

#### Interpretation

**1. Brand Search receives the largest allocation.**

Brand Search receives 35.22% of the advertising budget because it has the highest historical ROAS at 1.91.

Its relatively low cost per paying customer and consistent monthly performance also support prioritizing this campaign.

**2. Retargeting receives the second-largest allocation.**

Retargeting receives 26.22% of the budget because it generates a historical ROAS of 1.34.

Its consistent performance suggests that it deserves continued investment.

**3. Generic Search and Finance Blogs receive moderate allocations.**

Although both campaigns have ROAS below 1, they receive allocations above the experimental minimum because their historical ROAS is higher than Prospecting Video and Display Network.

Their performance should be monitored closely to determine whether further optimization can improve returns.

**4. Prospecting Video receives a relatively small allocation.**

Despite generating a large number of clicks and signups, Prospecting Video has a ROAS of only 0.26.

Its allocation is therefore limited to 9.09%.

**5. Display Network receives only the experimental allocation.**

Display Network has the weakest historical performance, with a ROAS of approximately 0.03.

Therefore, it receives the minimum experimental allocation of 5.52%, rather than a significant performance-based investment.

This allocation should be reconsidered if the campaign continues to underperform.

#### Why maintain an experimental allocation?

Completely eliminating an underperforming campaign may prevent the business from identifying opportunities for improvement.

The experimental allocation provides a limited opportunity to test new advertising strategies, targeting methods, and campaign improvements.

However, the 5% allocation is not fixed and should be reviewed regularly.

If a campaign continues to demonstrate poor performance, its experimental budget should be reduced or reallocated.

#### Risks and limitations of the proposed method

Although ROAS provides a useful basis for allocating advertising expenditure, it is not a perfect metric.

**1. Small sample size**

Display Network has only eight paying subscribers.

Its historical ROAS may therefore be less reliable because a small number of customer conversions can significantly influence the results.

**2. Historical dependency**

The allocation relies on historical campaign performance.

However, past performance does not guarantee that campaigns will generate similar returns in the future.

Changes in competition, audience behavior, advertising costs, and market conditions may affect campaign effectiveness.

**3. Attribution limitations**

The analysis uses first-90-day revenue to evaluate campaign performance.

However, customers may interact with multiple marketing channels before becoming paying subscribers.

The available attribution data may not capture the complete customer acquisition journey.

**4. Diminishing returns**

Increasing the budget for successful campaigns such as Brand Search and Retargeting may not maintain their historical ROAS.

As advertising expenditure increases, campaigns may reach less interested audiences, resulting in higher acquisition costs and lower returns.

**5. Short-term revenue measurement**

First-90-day revenue does not represent the full lifetime value of subscribers.

Some campaigns may acquire customers who generate more revenue over a longer period.

Therefore, relying exclusively on first-90-day revenue could undervalue campaigns that generate long-term customers.

**6. Experimental budget allocation**

Reserving 5% for every campaign means that some money continues to be allocated to historically poor-performing campaigns.

Although experimentation is useful, this allocation should not continue automatically.

It should be reviewed based on campaign improvements and actual results.

**7. Revenue does not equal profit**

ROAS considers revenue generated relative to advertising expenditure, but it does not account for operating expenses, subscription servicing costs, or profit margins.

Therefore, a campaign with ROAS above 1 may still fail to generate a positive profit.

#### Final recommendation

The recommended approach is to prioritize Brand Search and Retargeting while maintaining controlled investment in the remaining campaigns.

The advertising budget should be reviewed monthly rather than treated as a fixed six-month allocation.

Campaigns should be evaluated using ROAS alongside customer acquisition costs, conversion rates, and the quality of acquired customers.

Referral acquisition should also receive further business attention because it demonstrates a higher conversion rate and first-90-day revenue per signup than paid acquisition.

#### Screenshot 6 – Recommended Budget Allocation

![Power BI Trends and Budget Recommendation Dashboard](Screenshots/ss7(budget_recommendation).png)



## 4. Overall Conclusion

The analysis demonstrates that evaluating advertising campaigns based only on clicks, impressions, or signup volume can lead to misleading business decisions.

Although Prospecting Video generates the highest number of clicks and signups, its conversion rate and ROAS indicate that it does not acquire paying customers as efficiently as Brand Search or Retargeting.

Brand Search is the strongest campaign based on historical ROAS, while Retargeting also generates positive returns consistently throughout the six-month period.

Display Network performs poorly across most of the evaluated metrics and stopped recording spend after May 14.

The comparison between acquisition sources also reveals that referral acquisition generates higher-quality customers based on conversion rate and first-90-day revenue per signup.

Overall, paid advertising generates substantial signup volume, but its collective first-90-day ROAS is only approximately 0.56.

Therefore, the recommended strategy is not to increase advertising expenditure indiscriminately. Instead, Robinhood should shift spending toward campaigns with stronger historical returns, investigate opportunities to strengthen referral acquisition, and maintain controlled experimentation to improve future campaign performance.

The ultimate objective should be to maximize the value and long-term profitability of acquired customers rather than simply maximizing clicks or registrations.

---

## 5. Tools and Technologies

| Tool / Technique | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, pivot table aggregation, and metric formulas |
| Power BI | Interactive 3-page executive dashboard (`executive_overview.pbix`) and PDF report |
| Data Cleaning | Removing 7 duplicate rows and standardizing channel naming conventions |
| Trend Analysis | Evaluating monthly spend, revenue, and ROAS across Q1–Q2 2025 |
| ROAS & Budget Modeling | Measuring revenue efficiency and recommending next-half budget splits |

## 6. Data Sources & Deliverables

The project uses two primary datasets and includes the complete analysis and reporting files:

- **Raw Data:** [ad_spend.csv](marketing-channel-performance-datasets/Raw%20Data/marketing-channel-performance-datasets/ad_spend.csv) (1,046 rows) and [signups.csv](marketing-channel-performance-datasets/Raw%20Data/marketing-channel-performance-datasets/signups.csv) (18,840 rows)
- **Cleaned Data:** [ad_spend_cleaned.csv](marketing-channel-performance-datasets/Cleaned%20Data/ad_spend_cleaned.csv) (1,039 rows) and [signups_cleaned.csv](marketing-channel-performance-datasets/Cleaned%20Data/signups_cleaned.csv) (18,840 rows)
- **Excel Analysis Workbook:** [ad_spend_analyzing.xlsx](marketing-channel-performance-datasets/Analysis%20Excel/ad_spend_analyzing.xlsx)
- **Power BI Dashboard:** [executive_overview.pbix](marketing-channel-performance-datasets/Powerbi/executive_overview.pbix)
- **Executive PDF Report:** [executive_overview.pdf](Pdf/executive_overview.pdf)

## 7. Project Summary

- **Analysis period:** January 1 – June 30, 2025
- **Recommended budget period:** July – December 2025
- **Total advertising expenditure:** $124,886.22
- **Total signups (all sources):** 18,840 *(14,266 Paid | 3,511 Organic | 1,063 Referral)*
- **Total paying customers (all sources):** 2,255 *(1,698 Paid | 345 Organic | 212 Referral)*
- **First-90-day revenue (all sources):** $93,392.27 *($69,443.91 Paid | $14,472.80 Organic | $9,475.56 Referral)*
- **Cost per paying customer:** $73.55 *(Paid-only)* / $55.38 *(Paid spend divided across all paying customers)*
- **Overall paid ROAS:** 0.56
- **Strongest campaign:** Brand Search (ROAS 1.91)
- **Second strongest campaign:** Retargeting (ROAS 1.34)
- **Highest-quality acquisition source (conversion & revenue per signup):** Referral (19.94% conversion, $8.91 revenue/signup)
- **Primary performance metric:** Return on Ad Spend (ROAS)
- **Final strategy:** Prioritize revenue-generating campaigns, optimize or pause inefficient spending (Display Network), strengthen referral acquisition, and maintain controlled 5% per-campaign experimentation.