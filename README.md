**Wallet to Lifestyle: Mapping Consumer Spending Behaviour to Lifestyle Segments**
A quantitative UX research project exploring how digital wallet transaction patterns
correlate with consumer lifestyle segments — and what this means for **product experience design.**


Project Overview
Digital wallet adoption in India has grown significantly, with platforms like PhonePe,
Paytm, and Google Pay becoming primary spending channels for urban consumers. Despite
high adoption, wallet products often offer a one-size-fits-all experience that does not
account for the very different needs, motivations, and spending behaviours of their users.
This project applies consumer segmentation and behavioural analysis to explore whether
spending patterns can reveal distinct lifestyle segments — and what those segments mean
for how wallet products should be designed and personalised.


Research Questions
Do distinct consumer lifestyle segments emerge from digital wallet spending behaviour?
Which spending categories are the strongest predictors of segment membership?
How do the attitudinal and behavioural differences across segments translate into
different product experience needs?



Data & Methodology
Data source:
Synthetic consumer transaction dataset (n = 500 simulated profiles) built to represent
urban Indian digital wallet users across income brackets and age groups. Spending categories
included: food & dining, transport, entertainment, utilities, shopping, and health.

Note: Synthetic data was used to practise and demonstrate analytical methodology.
No real consumer data was used in this project.

Methods applied:
Cluster analysis (k-means): Identify distinct consumer segments from spending distributions
Factor analysis: Reduce spending variables into meaningful lifestyle dimensions
Regression analysis: Identify which spending categories best predict segment membership
Cross-tabulation + chi-square: Validate attitudinal differences across segments
Tools used: SPSS, Microsoft Excel

Key Findings
Three distinct segments emerged from the cluster analysis, each with significantly
different spending distributions and attitudinal profiles
Segment 1 — Convenience Spenders: High frequency, low-value transactions. Dominated
by transport and food delivery. Prioritise speed and minimal friction in the payment flow.
Segment 2 — Experience Seekers: Higher spend on entertainment, dining out, and travel.
Responsive to personalisation and discovery features. Most likely to engage with offers
and curated content.
Segment 3 — Value-Conscious Users: Primarily utilities, groceries, and essentials.
Strong preference for cashback visibility, fee transparency, and trust signals.
Food & transport spending categories were the strongest predictors of segment
membership, accounting for the largest share of cluster variance.


UX Implications
The segmentation reveals that a single wallet UX likely underserves at least two of the
three key segments. Based on the findings:

For Convenience Spenders
Minimise steps to complete a payment
Surface frequent payees and recent transactions prominently
Reduce cognitive load — fewer notifications, cleaner home screen

For Experience Seekers
Personalised offer tiles and category-based spending insights
Discovery features that surface new merchants or experiences
Gamification or milestone-based rewards to drive engagement


For Value-Conscious Users
Prominent display of cashback earned and fees avoided
Comparison or transparency features around charges
Trust signals throughout the payment flow (security indicators, confirmations)


These insights suggest that even lightweight personalisation — surfacing different
home screen elements by segment — could meaningfully improve satisfaction and retention
across all three user groups.


Repository Structure
Wallet-to-Lifestyle/
├── data/
│   └── synthetic_wallet_transactions.csv
├── analysis/
│   ├── 01_segmentation_clustering.sav
│   ├── 02_factor_analysis.sav
│   └── 03_regression_predictors.sav
├── outputs/
│   ├── segment_profiles.png
│   └── spending_heatmap.png
└── README.md


Note: Analysis notebooks and output charts will be added progressively.

About This Project
This is a personal portfolio project built to demonstrate applied quantitative UX
research skills — specifically consumer segmentation, statistical analysis, and the
translation of data findings into product experience recommendations.

Author: Avanti Thakre
Background: 5+ years in quantitative UX and consumer insights research
LinkedIn: https://www.linkedin.com/in/avanti-thakre-b61247a6/


Skills Demonstrated
Consumer Segmentation Cluster Analysis Factor Analysis Regression
Survey Design (Qualtrics) SPSS Data Analysis and Visualisation
UX Research Product Insights Behavioural Analysis
