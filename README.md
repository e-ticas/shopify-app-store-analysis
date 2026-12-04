# shopify-app-store-analysis
Practice PowrBI repository

Analyst Memo - Shopify App Store Insights
Dashboard: Shopify App Store Analysis
Reporting Period: July 2018 to December 2024

Key Insight
  1.  Market size: 500 apps across 14 categories have 8,000 reviews and an average rating of 4.19 out of 5. Twenty apps (4%) have no reviews.
  2.  Long-term trend: Reviews grew every year, from 77 in 2019 to 3,813 in 2024. Q4 was the busiest quarter in six of seven years.
  3.  Year over year: 2024-Q4 logged 1,112 reviews versus 688 in 2023-Q4, a +61.6% change.
  4.  Slowing growth: Annual growth eased from +111.8% in 2021 to +101.3%, +92.4% and +76.8% in the years that followed. Within 2024, quarterly YoY growth fell from +109.2% in Q1 to +61.6% in Q4.
  5.  Year-to-date pace: At mid-year, 2024 was running +97.2% ahead of 2023 (1,666 vs. 845 reviews). By December the gap narrowed to +76.8% (3,813 vs. 2,157).
  6.  Category mix: SEO leads with 1,145 reviews (14.3%), followed by Reviews and Ratings (1,072) and Sales and Conversion (918). Together they hold 39.2% of reviews. Every category grew in 2024; Reporting and Analytics grew slowest at +21.6%.
  7.  Developer engagement: Developers replied to 24.8% of reviews, a rate that has stayed between 23.6% and 26.8% since 2020. Reviews with a reply average 4.19 stars, the same as reviews without one. Apps with a free plan average 4.20 stars, versus 4.19 without.

Business Impact

• Demand signal: Review volume rose 76.8% in 2024, so merchant demand is still expanding quickly. The drop from +109.2% to +61.6% YoY within 2024 suggests the market is starting to mature.

• Category mix: The top three categories hold 39.2% of reviews. Activity is spread fairly evenly across 8 categories under the top 5. 

• Merchant trust: At a 24.8% reply rate, 6,013 reviews received no developer response. Replies are not yet linked to higher ratings, so reply quality matters more than reply volume.

Recommendations
1.  Make YoY and YTD review volume a quarterly KPI. Growth slowed by nearly half within 2024. Flag any quarter that falls below a set threshold, for example +50% YoY, and investigate the cause.
2.  Back the fastest-growing categories. Prioritize partner investment in Loyalty and Rewards (+170.4%) and Orders and Shipping (+135.0%). Investigate why Reporting and Analytics (+21.6%) and Subscriptions (+29.2%) lag.
3.  Improve reply quality, not just reply volume. Replies currently show no rating lift (4.19 with or without). Pilot problem-solving replies on low-rated reviews and measure whether ratings change.
4.  Judge free plans on adoption, not ratings. Free-plan apps rate the same as paid apps (4.20 vs. 4.19). Measure free plans by installs and conversion to paid instead.
5.  Plan around the Q4 peak. Q4 is the busiest quarter almost every year, so time app launches and developer support capacity for it.

Analyst handoff

The analysis lives in shopify-app-store-analysis.pbix, a two-page Power BI report. dim_date covers full calendar years, Jan 1 of the first review year to Dec 31 of the last. Month is sorted by Month Number. Relationships: dim_date[Date] to reviews[posted_at], and apps to reviews on app_id. All review counts are formatted as whole numbers with a thousands separator. YoY % is formatted as a percentage. The source CSVs (reviews.csv, 8,240 rows; apps.csv, 500 rows) were re-checked in Python. After duplicate review IDs are removed, the totals match the report's 8,000 reviews, and every figure in this memo comes from that check.

Design Decisions

• Trend chart ignores the slicer. The Year-Quarter line chart has its slicer interaction turned off, so it always shows the full history.

• Slicer shows only comparable quarters. A visual-level filter keeps quarters where both Total Reviews and Reviews LY are not blank, so the first year is hidden.

• Matrix grand total is off. At the grand-total level, TOTALYTD returns only the latest year, which would mislead readers.

• Full calendar years in dim_date. This keeps time-intelligence functions reliable at the edges of the data.

• Overview trend uses reviews[Review Year]. This works for a simple trend. Switch it to dim_date[Year] before adding any time-intelligence measure to that chart.
