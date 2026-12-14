# Eniac x Magist: Partnership Analysis

SQL analysis and Tableau visualizations to decide whether Eniac, a tech retailer, should partner with Magist, a Brazilian e-commerce marketplace.

## Business question
Should Eniac sell its tech products through Magist?

## Recommendation
**Eniac should partner with Magist only if delivery speed and reliability improve.**

Main findings:
- Magist is a large marketplace with strong seller participation.
- Tech products are sold there, but they make up a smaller share of total sales.
- Delivery is the main weakness: many orders arrive late.
- Customer reviews show dissatisfaction that is linked to delivery delays.

Full reasoning: (sql/Q20_final_recommendation.md)

## What I did
This was a group project. My part: I wrote the SQL queries and the final recommendation, and worked on the delivery and review analysis.
- 19 SQL queries (MySQL) on the Magist database, covering three areas: the tech product range, sellers, and delivery performance with customer reviews.
- The Tableau visualizations were created by the team and are shown in the presentation slides.
- Presentation: (presentation/Should%20Eniac%20Partner%20With%20Magist.pptx)

## Repository structure
- `sql/`: the numbered queries (Q01 to Q19) and the final recommendation (Q20)
- `data/`: CSV tables from the Magist database (orders, products, sellers, customers, geo, order items, payments, reviews)
- `presentation/`: final presentation slides

## Data
The Magist database was provided as a case study in WBS Coding School.

## Tools
SQL (MySQL), Tableau, PowerPoint

## Team
Group project by Ciba Baharesrani, Jihad Kashlan, Pavana Pentakota.
Repository maintained by Ciba Baharestani