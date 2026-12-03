# Marketing-Channel-Performance-Project

# Robinhood Marketing Campaign Performance Analysis

## Project Overview

Robinhood invested in multiple paid advertising campaigns across
different marketing channels during the first six months of 2025. This
project evaluates campaign performance, identifies which campaigns
attract valuable paying subscribers, compares paid acquisition with
organic and referral acquisition, and recommends an allocation of the
advertising budget for the following six months.

The analysis focuses on connecting advertising spend to business
outcomes rather than evaluating campaigns only by clicks or signups.

## Business Questions

-   How much did Robinhood spend on each advertising campaign?
-   Which campaigns generated the most clicks and signups?
-   Which campaigns converted signups into paying subscribers most
    effectively?
-   What was the cost of acquiring a signup and a paying subscriber?
-   How much first-90-day revenue did each campaign generate relative to
    its advertising spend?
-   How did campaign performance change from January to June 2025?
-   How did paid acquisition compare with organic and referral
    acquisition?
-   How should the advertising budget be allocated for the next six
    months?

## Dataset and Scope

The analysis covers January--June 2025 and uses the following measures:

-   Advertising spend, impressions and clicks
-   Signups and paying subscribers
-   First-90-day revenue
-   Acquisition source (paid, organic and referral)

The six paid campaigns analysed are:

1.  Brand Search
2.  Display Network
3.  Finance Blogs
4.  Generic Search
5.  Prospecting Video
6.  Retargeting

> **Measurement note:** ROAS in this project is calculated using
> first-90-day revenue. It is therefore a short-term revenue-to-ad-spend
> measure, not a measure of profit or customer lifetime value.

## Methodology and Analysis

### 1. Advertising Efficiency

The first stage measures the advertising activity and cost of each
campaign using total spend, impressions, clicks, click-through rate
(CTR) and cost per click (CPC).

  Campaign              Clicks   Impressions         Spend      CPC     CTR
  ------------------- -------- ------------- ------------- -------- -------
  Brand Search          12,089       267,763   \$10,196.99   \$0.84   4.51%
  Display Network        7,844     6,605,031   \$16,454.66   \$2.10   0.12%
  Finance Blogs          7,752       706,611   \$15,392.44   \$1.99   1.10%
  Generic Search        22,153       898,188   \$35,939.18   \$1.62   2.47%
  Prospecting Video     68,085     5,662,300   \$33,915.73   \$0.50   1.20%
  Retargeting           17,245     1,084,880   \$12,987.22   \$0.75   1.59%

CTR indicates how effectively a campaign turns impressions into clicks,
while CPC measures the average cost of each click.

A low CPC does not necessarily mean a campaign attracts valuable
customers. The next stage connects advertising expenditure to signups,
paying subscribers and revenue.

### 2. Connecting Advertising Spend to Business Outcomes

Campaign performance is evaluated using signups, paying subscribers,
first-90-day revenue, cost per signup, cost per paying subscriber,
signup-to-paying conversion rate and ROAS.

  Campaign              Signups   Paying subscribers   First-90-day revenue
  ------------------- --------- -------------------- ----------------------
  Brand Search            2,177                  465            \$19,470.18
  Display Network           268                    8               \$539.88
  Finance Blogs             864                  162             \$6,316.41
  Generic Search          2,008                  432            \$16,940.61
  Prospecting Video       6,484                  213             \$8,765.43
  Retargeting             2,465                  418            \$17,411.40

  -------------------------------------------------------------------------
  Campaign            Cost per       Cost per     Conversion           ROAS
                        paying         signup           rate 
                    subscriber                               
  ------------- -------------- -------------- -------------- --------------
  Brand Search         \$21.93         \$4.68         21.36%           1.91

  Display           \$2,056.83        \$61.40          2.99%           0.03
  Network                                                    

  Finance Blogs        \$95.02        \$17.82         18.75%           0.41

  Generic              \$83.19        \$17.90         21.51%           0.47
  Search                                                     

  Prospecting         \$159.23         \$5.23          3.29%           0.26
  Video                                                      

  Retargeting          \$31.07         \$5.27         16.96%           1.34
  -------------------------------------------------------------------------

#### Key Findings

-   **Brand Search** has the strongest ROAS at 1.91 and the lowest cost
    per paying subscriber at \$21.93.
-   **Retargeting** is the second-strongest campaign by ROAS at 1.34 and
    has a cost per paying subscriber of \$31.07.
-   **Prospecting Video** generates the most signups (6,484) and has the
    lowest CPC (\$0.50), but its conversion rate is only 3.29% and its
    cost per paying subscriber is \$159.23. Cheap clicks and signups do
    not necessarily translate into valuable customers.
-   **Generic Search** has the highest conversion rate at 21.51%,
    slightly above Brand Search at 21.36%, but its ROAS is only 0.47.
-   **Display Network** has only eight paying subscribers and performs
    poorly across most acquisition measures.

Across all paid campaigns, advertising spend is approximately
**\$124,886.22**, compared with approximately **\$69,443.91** in
first-90-day revenue. This represents an overall paid ROAS of
approximately **0.56**: around \$0.56 in first-90-day revenue for every
\$1 spent on advertising.

This is an important business finding. The recommendation should not
simply be to increase the total advertising budget. Instead, spending
should be reconsidered and shifted toward campaigns with stronger
returns.

A campaign ROAS above 1 does not necessarily mean that the campaign is
profitable. This analysis does not account for operating costs,
subscription servicing costs or profit margins.

### 3. Paid vs. Organic vs. Referral Acquisition

The next comparison looks at how paid acquisition performs against
organic and referral acquisition.

  ---------------------------------------------------------------------------------
  Acquisition        Signups        Paying   First-90-day  Revenue per   Conversion
  source                       subscribers        revenue       signup         rate
  ------------- ------------ ------------- -------------- ------------ ------------
  Organic              3,511           345    \$14,472.80       \$4.12        9.83%

  Referral             1,063           212     \$9,475.56       \$8.91       19.94%

  Paid                14,266         1,698    \$69,443.91       \$4.87       11.90%
  ---------------------------------------------------------------------------------

#### Key Findings

1.  **Referral** has the highest conversion rate (19.94%) and the
    highest first-90-day revenue per signup (\$8.91).
2.  **Paid acquisition** generates the largest number of signups
    (14,266), but its conversion rate and revenue per signup are lower
    than referral.
3.  **Organic acquisition** has the lowest conversion rate (9.83%) and
    revenue per signup (\$4.12). No direct paid advertising expenditure
    for organic acquisition is recorded in this dataset.

Paid marketing generates the largest signup volume, while referral
acquisition produces stronger results per signup. Robinhood should
therefore consider opportunities to strengthen its referral program
alongside optimizing paid campaigns.

### 4. Monthly Campaign Performance

Campaign spend and first-90-day revenue were reviewed month by month to
identify changes in activity and performance.

#### Monthly Advertising Spend

  ------------------------------------------------------------------------------------------
  Month      Brand Search      Display      Finance      Generic   Prospecting   Retargeting
                               Network        Blogs       Search         Video 
  ---------- ------------ ------------ ------------ ------------ ------------- -------------
  January      \$1,752.64   \$3,861.95   \$2,656.81   \$6,160.31    \$5,889.14    \$2,268.04

  February     \$1,580.65   \$3,463.53   \$2,426.75   \$5,609.13    \$5,185.82    \$2,011.84

  March        \$1,731.14   \$3,859.24   \$2,550.33   \$6,010.04    \$5,794.90    \$2,130.09

  April        \$1,669.26   \$3,610.15   \$2,584.92   \$6,028.72    \$5,613.06    \$2,217.68

  May          \$1,769.10   \$1,659.79   \$2,667.10   \$6,147.49    \$5,655.46    \$2,243.71

  June         \$1,694.20          ---   \$2,506.53   \$5,983.49    \$5,777.35    \$2,115.86
  ------------------------------------------------------------------------------------------

#### Monthly ROAS

  ----------------------------------------------------------------------------------
  Month           Brand    Display    Finance    Generic   Prospecting   Retargeting
                 Search    Network      Blogs     Search         Video 
  ---------- ---------- ---------- ---------- ---------- ------------- -------------
  January          1.91       0.06       0.50       0.50          0.16          1.41

  February         1.96       0.02       0.37       0.51          0.30          1.31

  March            2.02       0.00       0.38       0.48          0.27          1.32

  April            1.85       0.06       0.49       0.52          0.27          1.34

  May              1.97       0.00       0.35       0.36          0.27          1.44

  June             1.74        N/A       0.36       0.46          0.29          1.20
  ----------------------------------------------------------------------------------

`N/A` for Display Network in June indicates that no advertising spend
was recorded for that month, so ROAS cannot be calculated. A value of
`0.00` indicates that spend was recorded but no first-90-day revenue was
recorded for that campaign-month.

#### Monthly Trends and Observations

-   Display Network's advertising expenditure fell significantly in May,
    followed by no recorded expenditure in June. Its ROAS was extremely
    low throughout the period, reaching zero in March and May. This
    suggests that the campaign was consistently underperforming and may
    have been paused or discontinued in June.
-   Display Network generated only eight paying subscribers across the
    six months, so further investment should be reconsidered.
-   Brand Search and Retargeting maintained relatively consistent ROAS
    throughout the six-month period.
-   The other campaigns did not demonstrate similarly strong and
    consistent returns.

### 5. Selecting a Metric for Budget Allocation

**ROAS (Return on Ad Spend)** was selected as the primary metric for
budget allocation because the business objective is to maximize the
revenue generated from advertising expenditure.

Other metrics---including conversion rate, cost per signup, cost per
paying subscriber, CTR and CPC---are used as supporting indicators to
understand campaign performance and identify inefficiencies.

A weighted score combining several metrics was considered. However,
assigning weights would introduce additional assumptions and could
distort the allocation. Therefore, the budget recommendation relies on
ROAS, while the other metrics provide context for interpreting the
results.

### 6. Recommended Budget Allocation

For the next six months, the proposed method reserves 5% of the total
budget for each campaign as an experimental allocation. The remaining
70% is distributed in proportion to each campaign's historical ROAS.

**Allocation formula:**

\[ `\text{Campaign Allocation}`{=tex}\_i = 5% + 70% `\times`{=tex}
`\frac{\text{Campaign ROAS}_i}{\sum \text{ROAS of all campaigns}}`{=tex}
\]

The 5% allocation gives every campaign a small opportunity for further
testing. The remaining 70% rewards campaigns that generated stronger
first-90-day revenue relative to advertising spend.

#### Proposed Budget Split

  Campaign              Proposed allocation
  ------------------- ---------------------
  Brand Search                       35.22%
  Retargeting                        26.22%
  Generic Search                     12.46%
  Finance Blogs                      11.49%
  Prospecting Video                   9.09%
  Display Network                     5.52%
  **Total**                     **100.00%**

The experimental 5% baseline is not intended to be permanent. Campaign
performance should be reviewed regularly, and allocations should be
adjusted as new results become available. In particular, the allocation
to Display Network should be reassessed given its weak historical
performance.

## Limitations and Risks

  -----------------------------------------------------------------------
  Risk                                Explanation
  ----------------------------------- -----------------------------------
  Small sample size                   Display Network has only eight
                                      paying subscribers, making its
                                      observed performance and ROAS less
                                      reliable.

  Historical dependency               Past campaign performance may not
                                      predict future performance.

  Attribution limitations             First-90-day revenue attribution
                                      may not capture the complete
                                      customer acquisition journey.

  Diminishing returns                 Increasing Brand Search spending
                                      may not maintain its historical
                                      ROAS.

  Short-term revenue                  First-90-day revenue does not
                                      capture the full lifetime value of
                                      subscribers.

  Experimental budget allocation      Reserving 5% for every campaign
                                      means some budget continues going
                                      to historically poor performers.
                                      This allocation should be reviewed
                                      regularly rather than maintained
                                      automatically.
  -----------------------------------------------------------------------

## Conclusion

The analysis shows that generating clicks and signups is not the same as
acquiring valuable paying subscribers. Prospecting Video generated the
most signups and the lowest CPC, but its conversion rate and cost per
paying subscriber were weak. Brand Search and Retargeting produced the
strongest ROAS among the paid campaigns, while referral acquisition
outperformed paid and organic acquisition in conversion rate and
first-90-day revenue per signup.

Paid campaigns collectively generated approximately \$0.56 in
first-90-day revenue per advertising dollar. The proposed budget
allocation therefore prioritizes campaigns with stronger historical ROAS
while retaining a small experimental allocation for each campaign.

The recommendation should be treated as a starting point for the next
six months, not a fixed long-term budget. Performance, profitability and
customer lifetime value should be monitored as additional data becomes
available.

## Repository Contents



``` text
robinhood-marketing-analysis/
├── data/
│   ├── ad_spend.csv
│   └── signups.csv
├── analysis/
│   └── [analysis files]
├── images/
│   └── [dashboard and analysis screenshots]
└── README.md
```

## Tools





## Notes

-   All revenue figures in this analysis refer to first-90-day revenue.
-   ROAS is revenue divided by advertising spend; it does not account
    for profit margins or other operating costs.
-   Organic acquisition is shown for comparison, but the dataset does
    not record direct paid advertising expenditure for it.
-   Monthly Display Network ROAS is shown as `N/A` in June because no
    spend was recorded.
