# Google Ads Campaign Performance Analysis | Excel & Google Looker Studio

## Project Overview

This project focuses on analysing Google Ads campaign performance for a fictional UK-based fitness e-commerce store. 
The main aim was to understand how advertising campaigns performed over a 30-day period, identify which keywords generated the best results, and compare performance across different devices.
I used Microsoft Excel to organise and analyse the campaign data and Google Looker Studio to build an interactive dashboard that presents the key performance indicators (KPIs) and campaign insights in a clear and easy-to-understand format. 
Rather than just looking at clicks and impressions, I wanted to understand the bigger picture: how much the business was spending on advertising, how many conversions it was generating, which keywords were performing well, and where there might be opportunities to improve campaign performance.

**Reporting Period:** 1 January 2026 – 30 January 2026

**Business Scenario:** Fictional UK Fitness E-commerce Store

**Currency:** GBP (£)

**Dataset:** Synthetic / Simulated Google Ads Data

> Note: This is a self-directed portfolio project using simulated data for learning and demonstration purposes. The dataset is not exported from an actual Google Ads account.

## Dashboard Preview

I created an interactive Google Looker Studio dashboard to make it easier to monitor campaign performance and explore the results.
The dashboard includes KPI scorecards, daily performance trends, keyword analysis, device comparisons and interactive filters.

Dashboard – Overall Performance

Dashboard – Keyword and Device Analysis

**Interactive Dashboard:** https://github.com/dhruvisoni3/Google_Ads_Campaign_Performance_Analysis_Excel-Google-Looker-Studio./blob/main/Google_Ad_Deshboard_Recording1-ezgif.com-optimize.gif

## Business Objectives

**The purpose of this analysis was to answer some important business questions:**

How effectively are the Google Ads campaigns generating clicks and conversions?
What is the overall advertising spend, and how much conversion value is being generated?
Which keywords are bringing the highest return on advertising spend?
Which keywords have a high cost per acquisition and may need further investigation?
Are mobile, desktop and tablet users responding differently to the advertisements?
Which areas could offer opportunities to improve advertising efficiency?
By answering these questions, the project aims to turn campaign data into meaningful business insights that could support better marketing decisions.

**Tools and Technologies**

|  Tool  |  How I Used It  |
|:------ |:----------------|
| Microsoft Excel | Data organisation, reviewing records and analysing campaign performance|
| Google Looker Studio | Building an interactive marketing performance dashboard |
| Google Ads Metrics | Evaluating CTR, CPC, CPA, conversion rate and ROAS |
| GitHub | Storing project files and documenting the analysis |

## Dataset Description

The dataset contains 900 records covering the period from 1 January to 30 January 2026.

Each record represents campaign performance for a particular date, keyword and device combination.

The Excel workbook is organised into six sheets:

| Sheet Name | Description |
|:----       |:----        |
| Raw_Data | Contains the original campaign-level records |
| Daily_Summary | Shows campaign performance aggregated by date |
| Keyword_Summary | Provides keyword-level performance analysis |
| Device_Summary | Compares performance across mobile, desktop and tablet |
| Data_Dictionary | Explains the dataset columns, data types and metrics |
| Project_Notes | Contains project background, assumptions and dataset information |

**Important Dataset Fields**

- Date – Date of campaign activity.
- Campaign – Name of the advertising campaign.
- Campaign_Type – Type of campaign.
- Ad_Group – Advertising group associated with the keyword.
- Keyword – Search keyword used in the campaign.
- Match_Type – Keyword matching type.
- Device – Mobile, Desktop or Tablet.
- Impressions – Number of times advertisements were displayed.
- Clicks – Number of clicks received.
- Cost_GBP – Advertising expenditure in GBP.
- Conversions – Number of simulated conversions.
- Conversion_Value_GBP – Revenue attributed to conversions.

By answering these questions, the project aims to turn campaign data into meaningful business insights that could support better marketing decisions.

## Tools and Technologies

| Tool | How I Used It |
|:---- |:----          |
| Microsoft Excel | Data organisation, reviewing records and analysing campaign performance |
| Google Looker Studio | Building an interactive marketing performance dashboard |
| Google Ads Metrics | Evaluating CTR, CPC, CPA, conversion rate and ROAS |
| GitHub | Storing project files and documenting the analysis |

## Dataset Description

The dataset contains 900 records covering the period from 1 January to 30 January 2026.
Each record represents campaign performance for a particular date, keyword and device combination.
The Excel workbook is organised into six sheets:

| Sheet Name | Description | 
|:---        |:---         |
| Raw_Data | Contains the original campaign-level records |
| Daily_Summary | Shows campaign performance aggregated by date |
| Keyword_Summary | Provides keyword-level performance analysis |
| Device_Summary | Compares performance across mobile, desktop and tablet |
| Data_Dictionary | Explains the dataset columns, data types and metrics |
| Project_Notes | Contains project background, assumptions and dataset information |

## Important Dataset Fields

- Date – Date of campaign activity.
- Campaign – Name of the advertising campaign.
- Campaign_Type – Type of campaign.
- Ad_Group – Advertising group associated with the keyword.
- Keyword – Search keyword used in the campaign.
- Match_Type – Keyword matching type.
- Device – Mobile, Desktop or Tablet.
- Impressions – Number of times advertisements were displayed.
- Clicks – Number of clicks received.
- Cost_GBP – Advertising expenditure in GBP.
- Conversions – Number of simulated conversions.
- Conversion_Value_GBP – Revenue attributed to conversions.

## Key Performance Indicators (KPIs)

I focused on the following metrics to evaluate campaign performance.

| KPI | Formula | Purpose |
|:--- |:----    |:-----   |
| Impressions | Total impressions | Measures advertising visibility |
| Clicks | Total clicks | Measures user engagement |
| CTR | Clicks / Impressions × 100 | Measures how frequently users click after seeing an ad |
| Average CPC | Total Cost / Total Clicks | Measures average cost per click |
| Conversions | Total conversions | Measures completed conversion actions |
| Conversion Rate | Conversions / Clicks × 100 | Measures the percentage of clicks resulting in conversions |
| CPA | Total Cost / Total Conversions | Measures the cost of generating a conversion |
| ROAS | Conversion Value / Total Cost | Measures conversion value generated per pound spent |

## Overall Campaign Performance

The campaign generated the following results during the reporting period:

| Performance Metric | Result |
|:----               |    ----:|
| Total Impressions | 46,900 |
| Total Clicks | 2,209 |
| Click-Through Rate (CTR) | 4.71% |
| Total Conversions | 106 |
| Conversion Rate | 4.80% |
| Total Advertising Spend | £1,669.48 |
| Average CPC | £0.76 |
| Cost Per Acquisition (CPA) | £15.75 |
| Conversion Value | £11,375.56 |
| Return on Ad Spend (ROAS) | 6.81x |

## Initial Observations

The campaigns generated 2,209 clicks from 46,900 impressions, resulting in a click-through rate of 4.71%.

A total of 106 conversions were recorded, with an overall conversion rate of 4.80%.

The advertising spend was £1,669.48, while the attributed conversion value was £11,375.56. This resulted in an overall ROAS of 6.81x.

In simple terms, the campaigns generated approximately £6.81 in conversion value for every £1 spent on advertising.

This provides a useful overview of the campaign's performance, although ROAS should not be confused with business profit because other costs have not been included.

## Keyword Performance Analysis

One of the main parts of this project was understanding which keywords were contributing most effectively to campaign performance.

I compared keywords using impressions, clicks, conversions, advertising cost, CPA and ROAS.

### Key Findings

**1. Exercise Bike**

The exercise bike keyword delivered the highest ROAS of 16.33x, with 12 conversions and a CPA of £14.63.

This keyword represents a potential opportunity for further investigation and possible budget growth.

**2. Best Home Gym Equipment**

This keyword generated 18 conversions, the highest conversion count among the individual keywords, with a ROAS of 9.29x and CPA of £12.51.

It demonstrated a good balance between conversion volume and advertising efficiency.

**3. Adjustable Dumbbells**

The adjustable dumbbells keyword generated 20 conversions, making it another important contributor to the overall conversion volume.

It achieved a ROAS of 5.17x and CPA of approximately £14.96.

**4. Rowing Machine**

The rowing machine keyword recorded a CPA of £73.85 and only two conversions.

This is an area that may require further investigation to understand why the acquisition cost is relatively high.

**5. Foldable Weight Bench**

This keyword recorded a ROAS of 2.65x and a CPA of £27.91.

It may be worth reviewing its targeting, search intent and conversion performance before making further budget decisions.

### Keyword Analysis Summary

| Keyword | Conversions | CPA | ROAS |
|:----    |        ----:| ---:|  ---:|
| Exercise Bike | 12 | £14.63 | 16.33x |
| Best Home Gym Equipment | 18 | £12.51 | 9.29x |
| Adjustable Dumbbells | 20 | £14.96 | 5.17x |
| Rowing Machine | 2 | £73.85 | 3.09x |
| Foldable Weight Bench | 5 | £27.91 | 2.65x |

**Business Insight:** Not all keywords contribute equally to campaign performance. Reviewing ROAS alongside conversion volume and CPA helps identify which keywords may deserve more attention and which ones need optimisation.

## Device Performance Analysis

I also compared campaign performance across three device categories: Mobile, Desktop and Tablet.

The purpose was to understand how users interacted with advertisements depending on the device they were using.

### Device Performance Results

| Device | Impressions | Clicks | Conversions | CPA | ROAS |
|:---    |     ------:|    ----:|      -----:|   ---:|  ---:|
| Mobile | 25,796 | 1,286 | 52 | £17.40 | 6.48x |
| Desktop | 17,862 | 811 | 51 | £13.63 | 7.58x |
| Tablet | 3,242 | 112 | 3 | £23.16 | 3.48x |

### Key Findings

**Mobile**

Mobile generated the highest number of clicks (1,286) and conversions (52). It contributed significantly to overall campaign activity.

However, its CPA was higher than desktop's at £17.40.

**Desktop**

Desktop generated 51 conversions, almost the same as mobile, but achieved the highest ROAS at 7.58x.

It also had the lowest CPA among the three devices, at £13.63.

This suggests that desktop traffic was more efficient in terms of acquisition cost and attributed conversion value.

**Tablet**

Tablet generated only three conversions and recorded the highest CPA at £23.16.

Its ROAS was also the lowest at 3.48x.

This makes tablet performance worth monitoring and investigating further.

### Device Analysis Summary

Desktop demonstrated the strongest return on advertising spend, while mobile generated the highest engagement and conversion volume.

Tablet performance was comparatively weaker.

**Business Insight:** Device-level analysis can help marketers understand differences in user behaviour and identify opportunities to improve advertising efficiency. However, decisions should also consider conversion volume, customer value and longer-term performance.

## Business Recommendations

Based on the findings from the dataset, I identified the following areas for further investigation:

**1. Investigate opportunities to scale high-performing keywords**

Exercise bike and best home gym equipment delivered strong ROAS. These keywords could be reviewed for potential budget expansion, subject to additional checks on search volume and performance consistency.

**2. Review keywords with higher acquisition costs**

Rowing machine and foldable weight bench recorded comparatively high CPAs. Reviewing their search terms, match types and landing pages may help identify possible reasons for their performance.

**3. Explore desktop performance**

Desktop achieved the highest ROAS and lowest CPA among the three devices. It may be worth investigating opportunities to attract more high-quality desktop traffic.

**4. Review mobile conversion efficiency**

Mobile generated the highest number of conversions, but its CPA was higher than desktop's. Improving the mobile landing page and checkout experience could be worth exploring.

**5. Monitor tablet performance**

Tablet had the lowest ROAS and only three conversions. Its performance should be monitored before making any significant changes to its advertising allocation.

These recommendations are based on the simulated dataset and should be validated against actual business objectives and additional campaign information before being applied to a live advertising account.

## Dashboard Features

The Google Looker Studio dashboard was designed to make campaign performance easier to monitor and understand.

It includes:

- KPI scorecards for impressions, clicks, CTR, conversions, conversion rate, cost, CPA, ROAS and conversion value.

- Daily campaign performance trends.

- Device performance comparison.

- Conversions by device visualisation.

- Keyword performance analysis table.

- Device-level performance table.

- Campaign, device and keyword filters.

- Date-range selection for exploring reporting periods.

The dashboard allows users to move beyond individual metrics and explore how different parts of the campaign contribute to overall performance.

## Challenges and Learning

During this project, I gained practical experience in working with marketing performance data and presenting analytical findings.

Some of the key areas I focused on were:

- Understanding the relationship between clicks, impressions, conversions and advertising costs.

- Calculating marketing KPIs using the correct aggregation methods.

- Comparing keyword performance using CPA and ROAS rather than clicks alone.

- Understanding differences in campaign performance across devices.

- Organising Excel data into useful summary tables.

- Designing a dashboard that communicates performance clearly.

- Turning numerical results into business observations and recommendations.

One important learning point was that calculated metrics such as average CPC and ROAS should be calculated using aggregated totals rather than simply averaging individual row-level values.

## Project Structure

The repository is organised as follows:

google-ads-performance-analysis/
│
├── data/
│   ├── google_ads_campaign_dataset.xlsx
│   ├── google_ads_campaign_data.csv
│   ├── daily-summary.csv
│   ├── keyword-analysis.csv
│   └── device-analysis.csv
│
├── screenshots/
│   ├── dashboard-overview.png
│   └── dashboard-analysis.png
│
└── README.md

## How to Explore This Project

If you would like to explore the analysis:

1. Download or clone this GitHub repository.

2. Open the Excel workbook from the data folder.

3. Start with the Raw_Data sheet to understand the original dataset.

4. Review Daily_Summary, Keyword_Summary and Device_Summary to explore the aggregated results.

5. Check the Data_Dictionary sheet for explanations of the dataset fields.

6. View the dashboard screenshots or open the interactive Looker Studio report using the link above.

## Conclusion

This project helped me understand how advertising performance data can be used to evaluate marketing activities and identify potential areas for improvement.

By combining Excel analysis with Google Looker Studio, I was able to organise the data, calculate important performance metrics and present the findings through an interactive dashboard.

The analysis highlighted differences in keyword performance, identified desktop as the strongest device in terms of ROAS, and showed how mobile contributed significantly to overall conversion volume.

For me, the most valuable part of this project was not just creating charts or calculating KPIs, but learning how to interpret the results and translate them into meaningful business insights.

I hope this project demonstrates my interest in data analytics, digital marketing performance and data visualisation.

**Project Category:** Marketing Analytics | Digital Marketing | Data Analytics

**Author:** Dhruvi Soni

**Tools:** Microsoft Excel | Google Looker Studio | GitHub

**Dataset:** Synthetic Google Ads Campaign Data | January 2026
