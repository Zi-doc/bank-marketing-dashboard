# Bank Target Marketing Dashboard (Power BI)

## Overview

This project presents an executive-focused Power BI dashboard built using the Bank Target Marketing dataset. The goal of the analysis is to evaluate the effectiveness of a bank’s marketing campaign aimed at encouraging customers to subscribe to term deposits.

The dashboard translates campaign data into actionable insights for decision makers. Instead of focusing only on visualizations, the design emphasizes clear KPIs, meaningful segmentation, and business recommendations that executives can quickly understand.

The report is structured into two pages:

- Overview – high-level campaign performance and key indicators
- Details – deeper analysis of customer segments and campaign drivers

The report layout follows a 1400 x 900 canvas optimized for readability and executive consumption.


## Business Objective

Banks frequently run marketing campaigns to promote financial products such as term deposits. However, large outreach campaigns can be costly and inefficient if the right customer segments are not targeted.

The objective of this dashboard is to help leadership answer three critical questions:

- What metrics best reflect the success of the marketing campaign?
- Which customer segments are most likely to subscribe to term deposits?
- What strategic actions should the bank take to improve future campaigns?

By combining demographic information with campaign interaction data, the dashboard provides insights that support more efficient marketing strategies and improved conversion rates.


## Dataset

Source: Bank Target Marketing Dataset (Kaggle)

The dataset contains information from a Portuguese bank's direct marketing campaigns conducted through phone calls. Each record represents a customer interaction during a campaign.

### Data Categories

Customer Demographics
- Age
- Job type
- Marital status
- Education level

Financial Indicators
- Account balance
- Housing loan status
- Personal loan status

Campaign Interaction Data
- Contact communication type
- Month and day of contact
- Number of campaign contacts
- Call duration

Historical Campaign Information
- Previous contact attempts
- Outcome of previous marketing campaigns

Target Variable
- Whether the client subscribed to a term deposit


## Dashboard Structure

### 1. Overview Page

The overview page provides a concise summary of campaign performance. It is designed for executives who need a quick understanding of results without exploring detailed analytics.

Key Performance Indicators shown at the top include:

- Total Customers Contacted  
- Total Term Deposit Subscriptions  
- Conversion Rate  
- Average Call Duration  
- Total Campaign Contacts  

These metrics provide a quick view of both campaign reach and effectiveness.

Supporting visuals analyze:

- Subscription rates across customer segments
- Campaign performance across months
- Distribution of customers by occupation
- Marketing contact methods and outcomes

This page answers the core question:

How well did the campaign perform overall?


### 2. Details Page

The details page provides deeper analysis to understand which customer groups respond best to the campaign.

Customer segment analysis includes:

- Occupation
- Education level
- Marital status
- Account balance
- Previous campaign outcomes

Interactive filters allow users to explore patterns and identify segments with higher conversion rates.

This page helps answer questions such as:

- Which customer profiles are most responsive to marketing campaigns?
- Does previous campaign success influence future subscriptions?
- How do financial characteristics impact conversion likelihood?


## Key Insights

Analysis of the campaign data highlights several important patterns.

High Value Segments  
Customers with higher account balances and positive previous campaign outcomes tend to have stronger subscription rates. These groups represent valuable targets for future campaigns.

Campaign Interaction Quality  
Campaign success appears to correlate more strongly with quality of interaction, such as call duration and engagement, rather than simply increasing the number of contact attempts.

Demographic Patterns  
Certain occupational groups and demographic segments demonstrate higher conversion rates, suggesting opportunities for more targeted outreach.


## Strategic Recommendations

Based on insights from the dashboard, the bank could improve future campaigns through three key actions.

Prioritize high probability customer segments  
Focus on customers who previously responded positively to campaigns or who have stronger financial indicators.

Optimize campaign engagement  
Improve customer interaction quality rather than increasing the number of outreach attempts.

Leverage historical campaign outcomes  
Use prior campaign data to guide segmentation and improve targeting accuracy.


## Power BI Features Used

This project demonstrates several practical Power BI capabilities.

Data Preparation
- Data cleaning and transformation
- Structuring fields for analysis and reporting

KPI Development
- Aggregated performance indicators
- Measures designed for executive-level reporting

Interactive Reporting
- Slicers and filters for customer segmentation
- Cross-filtering across visual elements

Dashboard Design
- Two-page executive reporting structure
- Visual hierarchy optimized for readability
- Consistent layout and metric presentation


## Repository Contents

Bank Target Marketing.pbix  
Power BI report file containing the full interactive dashboard.

Dashboard Export (PDF)  
Static export of the dashboard pages.

README.md  
Project documentation explaining the analysis and design approach.


## Project Value

This project demonstrates the ability to:

- Translate business questions into data-driven insights
- Design dashboards tailored for executive decision-making
- Communicate analytical findings through clear data storytelling
- Apply Power BI for practical marketing and customer analytics

The focus of this dashboard is not only visualization, but also linking data analysis to real business decisions.
