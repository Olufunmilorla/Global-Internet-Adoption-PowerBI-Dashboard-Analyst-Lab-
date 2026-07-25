# Global-Internet-Adoption-PowerBI-Dashboard-Analyst-Lab-
Interactive Power BI dashboard analyzing global internet adoption trends (2005–2024) using the World Bank World Development Indicators (WDI). The project explores regional disparities, gender-based internet usage, mobile and broadband connectivity, and provides actionable insights to support digital inclusion and data-driven decision-making.
# Bridging the Digital Divide: A Global Analysis of Internet Adoption Using the World Bank World Development Indicators

## Project Overview

This project presents an interactive Power BI dashboard that analyzes global internet adoption trends using the World Bank World Development Indicators (WDI) dataset. The dashboard explores internet accessibility across countries, regions, income groups, and gender while comparing the growth of mobile cellular and fixed broadband subscriptions between 2005 and 2024.

The objective of this project is to transform raw development data into actionable insights that support evidence-based decision-making and highlight opportunities to reduce the global digital divide.

---

## Business Problem

Despite rapid advancements in digital technology, internet access remains uneven across different regions of the world. Limited connectivity continues to affect education, economic growth, healthcare, innovation, and access to digital services.

This dashboard was developed to answer key analytical questions such as:

- How has global internet adoption changed over time?
- Which regions have the highest and lowest internet adoption rates?
- Which countries lead in internet accessibility?
- How does internet usage differ between male and female users?
- Is mobile connectivity growing faster than fixed broadband infrastructure?

---

## Project Objectives

- Analyze global internet adoption trends from 2005–2024.
- Compare internet adoption across world regions.
- Identify countries with the highest internet adoption rates.
- Examine gender differences in internet usage.
- Compare mobile cellular subscriptions with fixed broadband subscriptions.
- Visualize global internet adoption using interactive geographic mapping.
- Generate actionable insights and recommendations to support digital inclusion initiatives.

---

## Dataset

**Source:** World Bank – World Development Indicators (WDI)

The analysis focuses on the following indicators:

- Individuals using the Internet (% of population)
- Mobile cellular subscriptions (per 100 people)
- Fixed broadband subscriptions (per 100 people)
- Secure Internet servers (per 1 million people)
- Individuals using the Internet, male (% of male population)
- Individuals using the Internet, female (% of female population)

Supporting country attributes include:

- Country
- Region
- Income Group

**Reporting Period:** 2005–2024

---

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Visualization

---

## Data Preparation

The dataset was cleaned and transformed using Power Query before analysis.

Key preparation steps included:

- Importing indicator and country datasets
- Unpivoting yearly columns into a tabular format
- Renaming columns for consistency
- Filtering records to include data from 2005–2024
- Removing incomplete and blank records
- Creating relationships using Country Code
- Building DAX measures for dynamic KPIs
- Designing a relational data model

---

## Dashboard Features

The dashboard includes:

- KPI Cards
- Global Internet Adoption Trend
- Top 10 Countries by Internet Adoption
- Internet Adoption by Region
- Internet Adoption by Gender
- Mobile vs. Fixed Broadband Trend Analysis
- Global Internet Adoption Map
- Interactive Slicers
  - Year
  - Region
  - Country
  - Income Group

---

## Key Insights

- Global internet adoption increased steadily between 2005 and 2024, reaching its highest level in 2024.
- The average global internet adoption rate is **46.66%**.
- North America recorded the highest regional internet adoption rate at **84%**.
- Sub-Saharan Africa recorded the lowest regional average at **18%**.
- Iceland ranked first globally with an average internet adoption rate of **96%**.
- Mobile cellular subscriptions (95.36 per 100 people) significantly exceeded fixed broadband subscriptions (12.76 per 100 people), highlighting mobile connectivity as the primary driver of internet access.
- Internet adoption is relatively balanced by gender, with male users accounting for **51.13%** and female users **48.87%**.

---

## Business Recommendations

- Increase investment in digital infrastructure in underserved regions.
- Expand broadband infrastructure alongside mobile network development.
- Promote affordable internet access through public-private partnerships.
- Strengthen digital literacy and inclusion programs.
- Encourage policies that support equitable internet access across all populations.
- Monitor internet adoption trends using data-driven decision-making tools.

---

## Repository Structure

```
📁 Bridging-the-Digital-Divide

│── 📄 README.md
│── 📊 Bridging the Digital Divide.pbix
│── 📑 Final Project Report.pdf
│── 📸 Dashboard Screenshot.png
│── 📁 Supporting Files
```


## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Modeling
- DAX
- Power Query
- Data Visualization
- Dashboard Design
- Business Intelligence
- Data Storytelling
- Analytical Thinking

---

## Author

**Olufunmilola Ogunmefun**

Data Analyst | Business Intelligence Enthusiast

---

## License

This project is intended for educational and portfolio purposes only.

The dataset is provided by the **World Bank World Development Indicators (WDI)** and remains the property of the World Bank.
