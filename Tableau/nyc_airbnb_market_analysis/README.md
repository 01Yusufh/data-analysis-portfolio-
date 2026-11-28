# NYC Airbnb Market Analysis

🔗 **[View the interactive dashboards on Tableau Public](https://public.tableau.com/app/profile/hudu.yusuf.ibrahim/viz/NYC_Airbnb_Market_Analysis_17958146397060/Overview)**

![Tableau](https://img.shields.io/badge/Tool-Tableau-blue)
![Data Analysis](https://img.shields.io/badge/Project-Data%20Analysis-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project explores the New York City Airbnb listings dataset to understand the city's short-term rental market. The analysis focuses on listing distribution, pricing patterns, neighbourhood performance, host activity, minimum-night requirements, and licensing information.

The project was developed using Tableau Desktop and published on Tableau Public through four interactive dashboards.

![NYC Airbnb Market Overview](screenshots/dashboard-1-market-overview.png)

## Project Objectives

- Analyse Airbnb listing distribution across NYC boroughs.
- Identify the most expensive neighbourhoods.
- Understand pricing patterns across different room types.
- Examine host portfolio sizes and listing concentration.
- Analyse minimum-night requirements and long-stay patterns.
- Explore listing licence information across boroughs.

## Tools & Technologies

- Tableau Desktop
- Tableau Public
- Microsoft Excel (data inspection and preparation)

## Dataset Overview

The dataset contains **29,918 Airbnb listings** across the five boroughs of New York City:

- Manhattan
- Brooklyn
- Queens
- Bronx
- Staten Island

Key fields include:
- Listing ID
- Host ID
- Neighbourhood
- Neighbourhood Group
- Room Type
- Price
- Minimum Nights
- Number of Reviews
- Availability (365 days)
- Licence Information

### Data Notes

- **Missing prices:** 10,512 listings (35%) have no price. Price-based analysis uses the 19,406 listings with a price.
- **Listing ID and Host ID:** Some values have 18–19 digits, and Tableau read them as blank when they were treated as numbers. This made the first listing count 13,371 instead of 29,918. Both fields were converted to text, and the dashboards now count all 29,918 listings and 16,148 unique hosts.
- **Minimum nights:** 8 listings have no minimum-nights value.
- **Small samples:** Some groups have few priced listings (for example, 286 in Staten Island and 429 hotel rooms), so their averages are less reliable.
- **Price tiers:** The budget, mid-range, upper-mid and luxury cutoffs ($100, $200 and $400) are my own definitions, not an official classification.

## Interactive Dashboards

The project consists of four dashboards. Dashboards 1 to 3 have filters, and Dashboard 4 has none.

### 1. NYC Airbnb Market Overview

Explores the overall Airbnb market across the five boroughs.

Key analysis:
- Total listings, average price and average availability
- Listing distribution by borough
- Average price by borough and by room type
- Room types by borough
- Geographic distribution of listings

Filters: borough, room type and price.

### 2. NYC Airbnb Pricing & Neighbourhoods

Examines pricing patterns and neighbourhood performance.

Key analysis:
- Average price, median price and number of priced listings
- Top 10 neighbourhoods by average price (neighbourhoods with 30 or more priced listings)
- Market split by price tier
- Average versus median price by borough
- Average and median price by number of reviews

Filters: borough and room type.

### 3. NYC Airbnb Supply & Hosts

Explores Airbnb supply distribution and host portfolio sizes.

Key analysis:
- Total listings, unique hosts and share of listings from multi-listing hosts
- Top 10 neighbourhoods by number of listings
- Listings by host portfolio size
- Average days available per year by borough and room type

Filters: borough and room type. The availability table is not filtered.

### 4. NYC Airbnb Stay Rules & Licensing

Examines minimum-night requirements and licence information.

Key analysis:
- Share of listings requiring 30 or more nights, with licence-number and exempt shares
- Short-, medium- and long-stay split
- Long-stay share by room type
- Licence status overall and by borough

## Key Findings

1. **Listings are concentrated in two boroughs.** Manhattan (13,681) and Brooklyn (10,290) hold about 80% of the 29,918 listings.

2. **Manhattan has the highest average price.** Its average listing price is $444, compared with $219 in Brooklyn and $140 in Staten Island.

3. **Averages are pulled up by expensive listings.** The overall average price is $310, but the median is $182.

4. **Tribeca has the highest neighbourhood average** among neighbourhoods with at least 30 priced listings, at approximately $1,335. One listing priced at $31,538 raises this figure (without it, the average is about $915, still the highest), and Tribeca's median is $617.

5. **Bedford-Stuyvesant has the most listings**, with 2,012.

6. **56.7% of listings belong to hosts who have more than one listing.** Hosts with 21 or more listings own 19.9% of all listings.

7. **Price tiers:** 23.6% of priced listings cost under $100, and 20.3% cost $400 or more.

8. **80.7% of listings require 30 or more minimum nights**, and almost all of them require exactly 30. Hotel rooms are the exception, at 4.8%.

9. **82.9% of listings have no licence number listed.** This does not necessarily mean those listings were operating illegally or were non-compliant. Manhattan stands out, with 17.3% marked Exempt and only 1.8% showing a licence number.

## What the Data Suggests

- **Use the median alongside the average.** The typical listing costs $182 (median), compared with the $310 average, so a few very expensive listings pull the average up.
- **Supply is concentrated.** Manhattan and Brooklyn hold about 80% of listings, and more than half of all listings belong to hosts with more than one listing.
- **Most listings require long stays.** The data does not show why.
- **Missing licence information is not evidence of non-compliance.** Hosts should check the licensing rules that apply to them.

## Dashboard Previews

### Pricing & Neighbourhoods
![Pricing & Neighbourhoods](screenshots/dashboard-2-pricing-neighbourhoods.png)

### Supply & Hosts
![Supply & Hosts](screenshots/dashboard-3-supply-hosts.png)

### Stay Rules & Licensing
![Stay Rules & Licensing](screenshots/dashboard-4-stay-rules-licensing.png)

## Project Structure

```text
nyc_airbnb_market_analysis/
│
├── dataset/
│   └── listings.csv
│
├── screenshots/
│   ├── dashboard-1-market-overview.png
│   ├── dashboard-2-pricing-neighbourhoods.png
│   ├── dashboard-3-supply-hosts.png
│   └── dashboard-4-stay-rules-licensing.png
│
├── nyc_airbnb_market_analysis.twbx
│
└── README.md
```

## Skills Demonstrated

- Data Analysis
- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Data Visualization
- Dashboard Development
- Business Intelligence
- Analytical Thinking

## About Me

**Hudu Yusuf Ibrahim**

Aspiring Data Analyst | Computer Engineering Graduate

I am passionate about transforming raw data into meaningful insights that support better business decisions. I work with Excel, SQL, Python, Power BI, and Tableau to analyse data and communicate findings effectively.

**Connect with me:**

- LinkedIn: https://www.linkedin.com/in/hudu-yusuf-ibrahim-ba06b5365
- GitHub: https://github.com/01Yusufh

---

*Thank you for exploring my NYC Airbnb Market Analysis project!*
