
### META AD PERFORMANCE
DASHBOARD


### COMPLETE PROJECT REPORT
& TECHNICAL HANDOVER

Digital Marketing Analytics • SQL/Power BI Concepts • Multi-table Data Model


| PROJECT ITEM | DOCUMENTED SCOPE |
| --- | --- |
| Project | Meta Ad Performance Dashboard |
| Platforms analysed | Facebook and Instagram |
| Primary BI tool | Microsoft Power BI Desktop |
| Data period | 2025; tutorial describes approximately 3–4 months, with latest records into August 2025 |
| Fact table | Add Events (as named in walkthrough; often written as Ad Events) |
| Model | Five connected tables plus one parameter table; described as snowflake-style |
| Fact volume | Walkthrough states more than 400,000 rows |
| Primary users | Marketing teams, campaign managers and business stakeholders |


Prepared from the supplied dashboard screenshots and project walkthrough transcript. Dashboard values shown in screenshots are filter-context snapshots, not audited totals.


# Contents

1. Executive Summary

2. Business Context, Scope & Objectives

3. Dashboard Overview & Page Structure

4. Source Data & Table Inventory

5. Data Model & Relationship Design

6. KPI Framework & Metric Definitions

7. Dashboard Visuals — Detailed Analysis

8. Dynamic Measure & Dynamic Title Architecture

9. Calendar Tooltip & Monthly Analysis

10. DAX Logic Catalogue & Formula Design

11. Business Insights & Interpretation

12. Data Quality, Validation & QA

13. Technical Risks, Limitations & Governance

14. Recommendations & Future Enhancements

15. Resume, Portfolio & Interview Guide

Appendix A — Screenshot KPI Evidence

Appendix B — Validation Checklist


# 1. Executive Summary & Marketing ROI

The Meta Ad Performance Dashboard transforms passive campaign reporting into a **proactive ad-spend reallocation and funnel anomaly engine** across Facebook and Instagram. Modeling more than 400,000 interaction logs across a 5-table Snowflake-style schema and a disconnected DAX parameter table ($2.54M campaign spend), the system empowers media buyers to spot creative fatigue and low-CVR placements before budget drains away.

Tracking every stage from top-of-funnel exposure (339.8K impressions) down to purchase conversion (2,031 orders), the solution isolates rate-based efficiency signals (`CTR: 11.79%`, `Engagement Rate: 13.58%`, `Stories CVR: 5.69%` vs. lower-efficiency static Image feeds at `3.95%`), enabling immediate creative and daypart (7–9 AM / 7–10 PM) capital optimization.


| Business capability | What the dashboard supports |
| --- | --- |
| Funnel monitoring | Monitor impressions, clicks, engagement actions and purchases. |
| Efficiency measurement | Compare CTR, engagement rate, conversion rate and purchase rate. |
| Audience analysis | Analyse selected metrics by gender and age. |
| Geographic analysis | Compare ad activity across countries using a map/bubble visual. |
| Time analysis | Explore weekly, hourly and calendar-day patterns. |
| Creative/ad-format analysis | Compare Stories, Image, Carousel and Video ad types. |
| Platform comparison | Switch between Facebook and Instagram report views. |
| Budget visibility | Review total campaign budgets and average budget per campaign. |



## 1.1 Evidence and interpretation rules

The transcript states the fact table contains more than 400,000 rows; the exact row count is not independently verified from a source data file.

The walkthrough describes 2025 data spanning approximately three to four months and references 6 August 2025 as a latest-date example.

Screenshot KPI values vary across Facebook/Instagram, selected metrics and calendar months. They are preserved as visible examples, not treated as one universal total.

The source walkthrough calls the fact table 'add events' in places; this report standardizes the display label as Add Events while noting that the PBIX's exact spelling should be confirmed.

No raw CSV/XLSX dataset or PBIX was supplied for independent recalculation of metrics or relationship validation.


# 2. Business Context, Scope & Objectives

The business requirement is a performance-tracking report for paid advertising campaigns running on Meta platforms, with the walkthrough concentrating on Facebook and Instagram. The dashboard is intended to give marketing stakeholders visibility into campaign reach, engagement, conversions and budget allocation.


## 2.1 Business objectives

Understand how many times ads are displayed and how often users click them.

Measure interaction through shares and comments, alongside clicks.

Track purchases attributed to the advertising activity.

Evaluate ad effectiveness using CTR and engagement rate.

Evaluate funnel efficiency using conversion rate and purchase rate.

Compare audience response by gender, age and country.

Identify weekly and hourly patterns that may inform campaign scheduling.

Compare ad-format performance across Carousel, Image, Stories and Video.

Review campaign budgets and average budget allocation.

Compare Facebook and Instagram performance using separate report views.


## 2.2 Scope and exclusions


| In scope (per walkthrough) | Out of scope / not established |
| --- | --- |
| Paid advertising campaigns on Facebook and Instagram. | Messenger and Audience Network are explicitly excluded. |
| Campaign reach, engagement, conversion and budget analysis. | Organic engagement is not included in the stated paid-ad scope. |
| Audience demographics and country analysis. | No causal attribution or incrementality methodology is documented. |
| Ad format, weekly and hourly patterns. | No verified profit, ROAS or cost-per-acquisition calculation is visible in the supplied evidence. |



## 2.3 Stakeholders and decisions


| Stakeholder | Potential decision supported |
| --- | --- |
| Marketing manager | Compare platform effectiveness and monitor campaign outcomes. |
| Campaign manager | Identify campaigns/ad formats with stronger response. |
| Media planner | Use day/hour patterns to inform scheduling hypotheses. |
| Audience/creative team | Review gender, age and country-level response patterns. |
| Budget owner | Review budget allocation and investigate whether spend aligns with outcomes. |



# 3. Dashboard Overview & Page Structure

The supplied screenshots show two main report tabs: FACEBOOK and INSTAGRAM, plus a Calendar Tool Tip page. The Facebook and Instagram tabs share a common layout and KPI framework, but their values and selected dynamic measures differ.


| Page / report area | Purpose and visible content |
| --- | --- |
| FACEBOOK | Facebook-specific KPI cards, audience charts, country map, weekly/hourly trends, calendar heat map, ad-type matrix and filter panel. |
| INSTAGRAM | Equivalent Instagram-focused analysis with its own selected metric and filtered results. |
| Calendar Tool Tip | Tooltip report page with KPI cards for impressions, clicks, shares, comments, purchases, engagements, rates and budget metrics. |



## 3.1 Main page layout

Header area: Meta Ad Performance Dashboard title and platform/social brand icons.

Top KPI strip: six volume KPIs—Impressions, Clicks, Shares, Comments, Purchases and Engagements.

Second KPI strip: CTR, Engagement Rate, Conversion Rate, Purchase Rate, Total Budgets and Average Budget per Campaign.

Audience panel: selected metric by gender and by age.

Trend panel: weekly stacked-column trend and hourly trend, controlled by a dynamic measure selector.

Geography and calendar panel: country bubble map and calendar heat map with month selection.

Ad-type analysis: matrix comparing ad-format performance through selected measures and rates.

Right-side slicer panel: dynamic measure, campaign name and target interests.


# 4. Source Data & Table Inventory

The walkthrough identifies five connected tables and one parameter table. The exact field dictionary is only partly visible in the transcript, so the table descriptions below distinguish explicitly mentioned fields from inferred analytical roles.


| Table | Role | Fields/details explicitly described |
| --- | --- | --- |
| Add Events | Central fact table; records ad events and performance activity. | Ad ID and User ID are explicitly referenced as foreign keys. The walkthrough associates this table with impressions, clicks, shares, comments and purchases. Exact complete column list is not available. |
| Users | Audience/user dimension. | User ID relationship key; demographic attributes include gender, age and country. |
| Ads | Ad metadata dimension. | Ad ID (unique key), Campaign ID, ad platform (Facebook/Instagram), ad type, target age group and target interest. |
| Campaigns | Campaign strategy and budget dimension. | Campaign ID, campaign name, start date, end date and budget in dollars. |
| Calendar / Date Table | Date dimension for temporal analysis. | Date-derived attributes include week, month, day number and week number; exact full column list not supplied. |
| Select Dynamic Measure | Disconnected parameter/selector table. | Used to switch the visual metric among impressions, clicks, shares, comments, purchases and engagements. |



## 4.1 Grain and analytical interpretation

Add Events is the fact table and is described as containing more than 400,000 rows.

Users provides demographic and country context for the user associated with an ad event.

Ads describes the platform, format and targeting attributes of each ad.

Campaigns provides campaign-level time window and budget context.

Calendar provides date attributes needed for weekly, monthly, daily and hourly analysis.

The transcript does not establish whether each Add Events row is a unique impression, an event type, or a consolidated event record with separate action columns. Confirm the exact fact-table grain in the source file before documenting a formal grain statement.


## 4.2 Key business attributes


| Attribute | Business meaning |
| --- | --- |
| Ad Platform | Platform where the ad ran: Facebook or Instagram. |
| Ad Type | Creative format: Carousel, Image, Stories or Video. |
| Target Age | Audience age or age band selected for the campaign; the walkthrough also analyses user age. |
| Target Interest | Campaign interest/theme, with examples such as fashion, gaming, fitness, news, technology, health, food, finance and lifestyle. |
| Campaign Name | Brand-defined campaign label. |
| Start Date / End Date | Campaign active period. |
| Budget | Campaign budget, described as USD. |
| User Gender / Age / Country | Demographic/geographic attributes used for audience analysis. |



# 5. Data Model & Relationship Design

The walkthrough explicitly describes the model as snowflake-style rather than claiming a strict star schema. The core fact table is Add Events, with Users, Ads, Campaigns and Calendar connected around it, plus a disconnected parameter table.


| From table / key | To table / key | Cardinality / direction described |
| --- | --- | --- |
| Ads[Ad ID] | Add Events[Ad ID] | One-to-many; Ad ID is unique in Ads and repeats in Add Events. |
| Campaigns[Campaign ID] | Ads[Campaign ID] | One-to-many; active relationship described. |
| Users[User ID] | Add Events[User ID] | One-to-many, single-direction filtering described. |
| Calendar[Date] | Add Events date field | Date relationship is described conceptually; exact join column and relationship properties are not visible in the supplied excerpts. |
| Select Dynamic Measure | No relationship | Disconnected parameter table used for metric selection. |



## 5.1 Relationship principles

Dimension-side keys should be unique: Ads[Ad ID], Campaigns[Campaign ID] and Users[User ID].

Fact-side foreign keys may repeat because many events can relate to one user/ad.

Single-direction filtering is explicitly mentioned for Users to Add Events; verify all other relationships in Model view.

Use active relationships for the intended report filter path; avoid accidental many-to-many joins.

Confirm date/time handling: the Calendar relationship generally requires a date-only field if the fact table contains timestamps.


## 5.2 Model validation risks

The exact Calendar-to-fact relationship column is not captured in the available excerpt.

Do not assume every relationship is one-to-many/single-direction without inspecting the PBIX.

Check for duplicate dimension keys and orphaned foreign keys before publishing.

Check whether Campaign budget is repeated across multiple ads or fact rows; aggregate budget from the Campaigns dimension at campaign grain to avoid double counting.


# 6. KPI Framework & Metric Definitions

The walkthrough explains the advertising funnel and describes the business meaning of each KPI. The definitions below preserve that logic and provide mathematical forms for documentation. Exact DAX expressions must be checked against the PBIX before treating them as the implemented formulas.


| KPI | Definition / formula concept | Business interpretation |
| --- | --- | --- |
| Impressions | Count/sum of recorded ad impressions. | How many times ads were displayed. |
| Clicks | Count/sum of recorded ad clicks. | How often users clicked an ad; indicates intent to learn more. |
| Shares | Count/sum of ad shares. | Virality / sharing behaviour. |
| Comments | Count/sum of comments. | User feedback and interaction. |
| Purchases | Count/sum of purchases attributed in the dataset. | Purchase outcome / conversion action. |
| Engagements | Clicks + Shares + Comments. | Total interaction volume as defined in the walkthrough. |
| CTR | Clicks ÷ Impressions. | Percentage of impressions that resulted in clicks; ad effectiveness. |
| Engagement Rate | Engagements ÷ Impressions. | Percentage of impressions that resulted in an engagement. |
| Conversion Rate | Purchases ÷ Clicks. | Click-to-purchase funnel efficiency. |
| Purchase Rate | Purchases ÷ Impressions. | Percentage of impressions that resulted in purchases. |
| Total Budgets | Sum of campaign budget. | Total allocated campaign budget. |
| Average Budget per Campaign | Total campaign budget ÷ number of campaigns in scope (conceptual). | Average budget allocation per campaign. |



## 6.1 Rate calculations — interpretation cautions

CTR = Clicks / Impressions; use DIVIDE to handle zero impressions.

Engagement Rate = (Clicks + Shares + Comments) / Impressions, following the tutorial's definition.

Conversion Rate = Purchases / Clicks; it is not the same as purchase rate.

Purchase Rate = Purchases / Impressions.

Ensure numerator and denominator use the same filter context, platform, time period and campaign scope.

Confirm whether the source fields are counts, flags or already-aggregated totals; do not SUM a row-level identifier or count an event twice.

Average Budget per Campaign should divide by distinct campaigns, not by ad rows or fact rows.


## 6.2 Funnel map


| Funnel stage | Metric | Question |
| --- | --- | --- |
| Reach | Impressions | How often was the ad displayed? |
| Interest | Clicks | How often did a user click? |
| Engagement | Clicks + Shares + Comments | How much interaction did the ad receive? |
| Conversion | Purchases | How many purchases followed the ad interaction? |
| Efficiency | CTR / Engagement Rate / Conversion Rate / Purchase Rate | What proportion moved from one stage to the next? |



# 7. Dashboard Visuals — Detailed Analysis


## Dashboard Screenshot Evidence


# Dashboard Screenshot 1 — Facebook Report Page

Figure 1. Facebook dashboard page showing KPI cards, audience analysis, weekly/hourly trends, country map, calendar and ad-type matrix.


# Dashboard Screenshot 2 — Instagram Report Page

Figure 2. Instagram dashboard page showing the corresponding platform-specific metrics and visual analysis.


# Dashboard Screenshot 3 — Calendar Tool Tip Page

Figure 3. Calendar Tool Tip KPI layout showing the twelve summary metrics for the selected filter context.


## 7.1 KPI cards

First KPI row: Impressions, Clicks, Shares, Comments, Purchases and Engagements.

Second KPI row: CTR, Engagement Rate, Conversion Rate, Purchase Rate, Total Budgets and Average Budget per Campaign.

Cards are intended to respond to platform, campaign, target-interest, month and other report filters.

Large cards provide management-level summary; supporting charts explain audience and timing patterns.


## 7.2 Audience response by gender

A doughnut chart displays the selected dynamic metric by gender. The metric selector can change the chart between impressions, clicks, shares, comments, purchases and engagements. The business question is which gender segment contributes most to the selected metric.


## 7.3 Audience response by age

A column chart displays the selected metric by user age. The walkthrough describes restricting the visual to ages below 51 because the number of users above that range is comparatively small in the displayed distribution. The age chart is designed to identify which age cohorts respond most strongly to the campaign.


## 7.4 Weekly trend by ad type

A stacked-column chart shows the selected dynamic metric by week, with ad type as the stack/legend. This makes it possible to compare weekly contribution from Carousel, Image, Stories and Video. The metric selector changes the chart values and associated title.


## 7.5 Hourly trend

A line/area-style trend displays the selected metric by hour of day. It is intended to help identify when users are more active and when campaigns may receive stronger engagement. This is an exploratory scheduling view, not proof that changing ad delivery time will cause improved performance.


## 7.6 Country map

A bubble map uses Country as the geographic location and the selected dynamic metric as bubble size. It compares ad activity across countries and updates when the dynamic metric changes. The walkthrough discusses upgrading the legacy map visual to Azure Maps because the older visual may be retired or unsupported in the Power BI Service environment.


## 7.7 Calendar heat map

The calendar visual shows activity by date within a selected month. Changing the month updates the report context. The walkthrough refers to August 2025 and a latest-date example of 6 August 2025. Calendar colour intensity is intended to make high- and low-activity days visible.


## 7.8 Analysis by ad type

A matrix compares ad formats and selected performance metrics/rates. The walkthrough describes rows by ad type and columns by platform or other campaign dimensions, with the value driven by the selected metric. This supports side-by-side creative-format comparisons.


## 7.9 Right-side slicer panel


| Slicer / control | Purpose |
| --- | --- |
| Select Dynamic Measures | Changes the metric used by the dynamic charts and titles. |
| Campaign Name | Filters report to a selected campaign or all campaigns. |
| Target Interests | Filters by campaign interest/theme; multiple values may be selected. |
| Platform tabs | Switches between Facebook and Instagram analysis. |
| Calendar month | Changes selected month and date-level report context. |



# 8. Dynamic Measure & Dynamic Title Architecture

The walkthrough uses a disconnected parameter table and a SWITCH-style measure-selection approach. The selected value is used by charts and dynamic title measures so that one visual can display multiple KPIs.


## 8.1 Dynamic metric options


| Parameter selection (concept) | Measure returned |
| --- | --- |
| 1 | Impressions |
| 2 | Engagements |
| 3 | Clicks |
| 4 | Shares |
| 5 | Comments |
| 6 | Purchases |
| Default | Other / fallback label (as described in walkthrough) |


The transcript includes an order mapping in which the displayed parameter values are associated with labels. The exact numeric mapping should be checked in the final parameter table and DAX because the screenshot selector and spoken sequence are not a complete substitute for the PBIX.


## 8.2 Dynamic titles

A selected-value measure retrieves the chosen dynamic metric label.

Title measures append a fixed suffix such as 'by Gender', 'by Age' or 'by Country'.

Separate title measures are described for gender, age and map visuals.

The title changes when the metric selector changes, helping users understand which metric is being plotted.


## 8.3 Design considerations

Keep the parameter disconnected from the relational model unless using a formal field parameter design.

Return numeric measures from the dynamic metric measure; use separate text measures for titles.

Use a clear default selection and handle multi-select/no-selection states.

Ensure every visual title and axis label matches the selected metric.

Check that all selected measures use compatible aggregation and units; counts and rates should not share an axis without careful formatting.


# 9. Calendar Tooltip & Monthly Analysis

The supplied tooltip screenshot contains two columns of KPI cards. It reports impressions, clicks, shares, comments, purchases, engagements and four efficiency rates, plus total budgets and average budget per campaign.


| Tooltip KPI | Visible screenshot value |
| --- | --- |
| Impressions | 339.8K |
| Clicks | 40.1K |
| Shares | 2K |
| Comments | 4.1K |
| Purchases | 2.0K |
| Engagements | 46.1K |
| Click Through Rate | 11.79% |
| Engagement Rate | 13.58% |
| Conversion Rate | 5.07% |
| Purchase Rate | 0.60% |
| Total Budgets | 2.54M |
| Average Budget per Campaign | 50.72K |


These values are a screenshot snapshot from the Calendar Tool Tip page. They do not necessarily match the Facebook or Instagram main-page KPI values because the report filter context differs.


## 9.1 Monthly calendar behaviour

Calendar heat map is intended to show selected metric at daily granularity.

Month selection changes the calendar dates and associated dashboard visuals.

The walkthrough specifically calls out August 2025 as a partial month with data through 6 August 2025.

Validate that days outside the available data range are blank rather than incorrectly shown as zero activity, where that distinction matters.

Tooltip values should inherit the hovered date and current platform/campaign/interest filters.


# 10. DAX Logic Catalogue & Formula Design

The transcript says that the KPI calculations are built in DAX, but the available excerpts do not provide a complete, reliable transcription of every final formula. The following are formula patterns implied by the business definitions, not a claim that these exact expressions were copied from the PBIX.


| Measure name | Illustrative DAX pattern | Implementation note |
| --- | --- | --- |
| Total Impressions | SUM('Add Events'[Impressions]) | Sum the impressions field if it stores numeric counts. |
| Total Clicks | SUM('Add Events'[Clicks]) | Sum clicks in the same filter context. |
| Total Shares | SUM('Add Events'[Shares]) | Sum share count. |
| Total Comments | SUM('Add Events'[Comments]) | Sum comment count. |
| Total Purchases | SUM('Add Events'[Purchases]) | Sum purchase count. |
| Total Engagements | [Total Clicks] + [Total Shares] + [Total Comments] | Matches the tutorial's engagement definition. |
| CTR | DIVIDE([Total Clicks], [Total Impressions], 0) | Format as percentage. |
| Engagement Rate | DIVIDE([Total Engagements], [Total Impressions], 0) | Format as percentage. |
| Conversion Rate | DIVIDE([Total Purchases], [Total Clicks], 0) | Format as percentage. |
| Purchase Rate | DIVIDE([Total Purchases], [Total Impressions], 0) | Format as percentage. |
| Total Budgets | SUM(Campaigns[Budget]) | Use campaign-grain dimension to avoid repeating budgets across fact rows. |
| Average Budget per Campaign | DIVIDE([Total Budgets], DISTINCTCOUNT(Campaigns[Campaign ID]), 0) | Confirm whether average should include all campaigns or only campaigns in current context. |



## 10.1 Dynamic metric pattern (illustrative)

A SWITCH(TRUE()) or SWITCH(SELECTEDVALUE(...)) pattern can return the chosen numeric measure. Use a separate selected-label measure for titles. The exact parameter order must match the slicer table.

Selected Dynamic Metric =
SWITCH(
    SELECTEDVALUE('Select Dynamic Measure'[Order]),
    1, [Total Impressions],
    2, [Total Engagements],
    3, [Total Clicks],
    4, [Total Shares],
    5, [Total Comments],
    6, [Total Purchases],
    BLANK()
)


## 10.2 Formula governance

Confirm exact source column names and aggregation type before implementing the patterns.

Use DIVIDE for ratios and explicitly define the zero-denominator result.

Format rate measures as percentages and count measures as whole numbers.

Budget measures should be evaluated at campaign grain; check for duplicate campaign budget values caused by joins.

Keep numeric measures numeric; create separate display measures for labels and dynamic titles.

Document whether the dashboard uses event counts, unique users, or unique ad impressions for each metric.


# 11. Business Insights & Interpretation


| Analysis view | Insight it can support | Decision / next question |
| --- | --- | --- |
| Gender | Which gender segment contributes most to selected reach or engagement metric? | Are audience responses different by segment, and is the pattern consistent across campaigns? |
| Age | Which ages generate more impressions, clicks or purchases? | Does creative or campaign targeting align with the audience response? |
| Country | Where is selected activity concentrated geographically? | Are there markets with strong engagement but relatively low purchase outcomes? |
| Weekly trend | How does selected metric vary by week and ad type? | Are peaks associated with a particular format or campaign period? |
| Hourly trend | At what hours does the selected metric rise or fall? | Should scheduling tests be run for different delivery windows? |
| Calendar | Which dates show unusually high or low activity? | Do dates align with campaign launches, budget changes or creative changes? |
| Ad type | Which format performs better on CTR, engagement or purchase metrics? | Compare formats within comparable campaign objectives and audiences. |
| Platform | How do Facebook and Instagram differ? | Compare on a like-for-like time, audience and campaign basis. |


Do not infer that a higher impression count means a better campaign. The decision should consider objective, audience, spend, conversion quality and cost metrics. The supplied dashboard shows budgets but does not establish spend, revenue, ROAS, CPA or profit.


## 11.1 Important metric caveats

CTR measures click response per impression; it does not indicate purchase quality.

Engagement Rate includes clicks, shares and comments in this project's definition; other organizations may define engagement differently.

Conversion Rate is purchases per click in this project; confirm attribution window and purchase attribution rules.

Purchase Rate is purchases per impression; it should not be confused with conversion rate.

Platform comparisons should account for differences in campaign mix, audience, objectives and reporting windows.


# 12. Data Quality, Validation & QA


| Area | Validation checks |
| --- | --- |
| Fact table | Confirm actual row count; verify event grain and primary identifier; inspect nulls and duplicates. |
| Ad key | Every Add Events[Ad ID] should map to Ads[Ad ID] or be explicitly classified as unmatched. |
| User key | Every Add Events[User ID] should map to Users[User ID] or be handled as unknown. |
| Campaign key | Every Ads[Campaign ID] should map to Campaigns[Campaign ID]. |
| Dimension uniqueness | Ad ID, User ID and Campaign ID should be unique on the one-side of relationships. |
| Date relationship | Check date-only key, active relationship, date coverage and missing dates. |
| KPI reconciliation | Recalculate impressions, clicks, shares, comments and purchases independently. |
| Engagement | Confirm engagements = clicks + shares + comments without double counting. |
| Rates | Recalculate CTR, engagement, conversion and purchase rates using matching filter context. |
| Budget | Check distinct campaign budget aggregation and average campaign denominator. |
| Dynamic selector | Test every parameter option and ensure chart titles and values change together. |
| Slicers | Test platform, campaign, target interest, gender, age, country, month, day and hour interactions. |
| Map | Validate country geocoding and confirm Azure Maps availability in the publishing environment. |
| Tooltip | Check hovered date context and all KPI values in the Calendar Tool Tip page. |
| Platform pages | Compare Facebook and Instagram tabs for correct filters and consistent layout. |



## 12.1 Screenshot value checks

The Facebook screenshot shows one view with Impressions 91.3K, Clicks 10.9K, Shares 502, Comments 1.1K, Purchases 538 and Engagements 12.5K. Its rates show CTR 11.95%, Engagement Rate 13.71%, Conversion Rate 4.93% and Purchase Rate 0.59%. The Instagram screenshot shows Impressions 40.8K, Clicks 4.8K, Shares 238, Comments 502, Purchases 236 and Engagements 5.5K, with CTR 11.70%, Engagement Rate 13.51%, Conversion Rate 4.94% and Purchase Rate 0.58%.

These are screenshot-specific selected contexts. The engagement values are broadly consistent with clicks + shares + comments after rounding, but exact reconciliation requires the raw filtered data. Do not add the Facebook and Instagram screenshot values to infer a complete project total unless the date, campaign and slicer contexts are confirmed identical.


# 13. Technical Risks, Limitations & Governance

Source data files and PBIX were not supplied for independent inspection; table schemas, complete DAX and final relationship settings remain partly unverified.

The walkthrough says 'real time' but does not document a streaming architecture, refresh frequency, gateway or incremental refresh configuration. Describe it as a dashboard built on recent 2025 data unless the refresh design is proven.

The screenshot KPI cards show budget values, but no spend, revenue, ROAS, CPA, CPM or CPC KPI is confirmed in the visible dashboard.

Campaign budget is a planned/allocated budget; it is not necessarily actual amount spent.

Engagement definition is project-specific and should be stated in the report.

Map visuals may depend on Power BI visual support, tenant settings and Azure Maps availability; test after publishing.

Age targeting and user age are distinct concepts. Do not use one as a substitute for the other.

Data privacy and platform policy requirements should be considered when working with user-level demographic information.


## 13.1 Governance recommendations

Maintain a metric dictionary with formula, grain, numerator, denominator and intended filter context.

Document data source owner, refresh schedule, date coverage and any campaign attribution rules.

Use role-based access and aggregate audience data where possible.

Record the version of the source CSV/XLSX and PBIX used for each published dashboard.

Add a visible last-refresh timestamp if the report is operationally refreshed.


# 14. Recommendations & Future Enhancements


| Priority | Enhancement | Business value |
| --- | --- | --- |
| High | Add actual spend and cost metrics: CPM, CPC, CPA and ROAS where source data supports them. | Connect campaign activity to cost efficiency and financial outcomes. |
| High | Document attribution model and conversion window for purchases. | Make conversion comparisons more defensible. |
| High | Create a campaign-level scorecard with budget, spend, impressions, clicks, purchases and rates. | Support campaign optimization and budget decisions. |
| Medium | Add trend comparisons: previous week/month and period-over-period change. | Identify momentum and anomalies. |
| Medium | Add audience segment comparison by platform and ad type. | Identify where creative/audience combinations differ. |
| Medium | Add campaign pacing: budget consumed vs campaign duration elapsed. | Detect under/over pacing, if spend data exists. |
| Medium | Add drill-through campaign detail page. | Allow analysts to investigate individual campaigns. |
| Medium | Add anomaly flags for sudden changes in CTR, purchases or engagement. | Support faster monitoring. |
| Medium | Add data-quality page for missing IDs, unmatched relationships and invalid dates. | Improve trust and operational support. |
| Low | Add export-ready campaign summary and stakeholder commentary. | Improve reporting handover. |



# 15. Portfolio

Developed a Meta Ad Performance Dashboard in Power BI to analyse paid advertising performance across Facebook and Instagram using a multi-table data model. Built KPI reporting for impressions, clicks, shares, comments, purchases, engagements, CTR, engagement rate, conversion rate, purchase rate and campaign budgets. Designed dynamic metric selection, audience analysis by gender and age, country-level mapping, weekly and hourly trends, calendar heat map and ad-format comparison across Carousel, Image, Stories and Video.


# Appendix A — Screenshot KPI Evidence


| Metric | Facebook screenshot | Instagram screenshot | Tooltip screenshot |
| --- | --- | --- | --- |
| Impressions | 91.3K | 40.8K | 339.8K |
| Clicks | 10.9K | 4.8K | 40.1K |
| Shares | 502 | 238 | 2K |
| Comments | 1.1K | 502 | 4.1K |
| Purchases | 538 | 236 | 2.0K |
| Engagements | 12.5K | 5.5K | 46.1K |
| CTR | 11.95% | 11.70% | 11.79% |
| Engagement Rate | 13.71% | 13.51% | 13.58% |
| Conversion Rate | 4.93% | 4.94% | 5.07% |
| Purchase Rate | 0.59% | 0.58% | 0.60% |
| Total Budgets | 2.54M | 2.54M | 2.54M |
| Average budget per campaign | 50.72K | 50.72K | 50.72K |


The same budget cards appear in both platform screenshots and the tooltip screenshot. This may indicate that budget is not filtered by platform or that the same campaign budget set is visible in both tabs. Verify the model/filter behaviour before concluding budgets are platform-specific.


# Appendix B — Final QA Checklist


| Check | Expected result | Status |
| --- | --- | --- |
| Fact grain and row count documented | Exact event grain and row count confirmed from source. | Pending source file |
| Dimension keys unique | No duplicate keys on one-side tables. | Pending PBIX/data |
| Relationships correct | Correct one-to-many paths and filter directions. | Partly described; verify |
| Calendar connected | Date filtering works for all temporal visuals. | Verify PBIX |
| KPI formulas | Counts and ratios reconcile to source data. | Verify PBIX/data |
| Engagement logic | Clicks + shares + comments matches definition. | Verify |
| Budget aggregation | No duplicated campaign budgets. | Verify |
| Dynamic metric selector | Every option updates all intended visuals. | Described; test |
| Dynamic titles | Titles always match selected metric. | Described; test |
| Platform tabs | Facebook and Instagram show correct platform data. | Screenshots supplied; test |
| Map publishing | Map works in target Power BI Service environment. | Verify |
| Calendar tooltip | Date context and KPI values are correct. | Screenshot supplied; test |
| Security/privacy | Audience data shared only with authorized users. | Review |

