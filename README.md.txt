Telco Customer Churn Analysis

🔍 Project Overview

This project analyzes customer churn behavior in a telecommunications company to identify key drivers of churn and provide actionable business recommendations. The analysis combines data cleaning and transformation in Excel, exploratory and logical analysis using SQL concepts, and interactive visualization in Power BI.

The goal is to help stakeholders understand who is churning, why they are churning, and what actions can reduce churn.

⸻

🧩 Business Problem

Customer churn directly impacts revenue and growth in subscription-based businesses. The company wants to:
	•	Identify customer segments with the highest churn rates
	•	Understand which services, contract types, and pricing levels influence churn
	•	Detect behavioral patterns linked to customer retention or cancellation
	•	Provide data-driven recommendations to reduce churn and improve customer lifetime value

⸻

📁 Dataset
	•	Dataset: Telco Customer Churn Dataset
	•	Records: Customer-level subscription data
	•	Key Fields:
	•	Customer ID
	•	Tenure (months)
	•	Monthly Charges
	•	Total Charges
	•	Contract Type
	•	Internet Service
	•	Streaming Services
	•	Payment Method
	•	Churn Status

⸻

🛠 Tools Used
	•	Microsoft Excel – Data cleaning, data validation, feature engineering (band creation, tenure grouping, charge categorization)
	•	SQL (DB Browser) – Logical querying, segmentation logic, aggregation reasoning (documented conceptually in this project)
	•	Power BI – Interactive dashboards, KPIs, filters, and visual storytelling
	•	GitHub – Version control and portfolio presentation

⸻

📈 Key Insights
	•	Customers on month-to-month contracts show significantly higher churn compared to long-term contracts.
	•	Medium and high monthly charge bands experience higher churn pressure compared to lower bands.
	•	Customers with short tenure (new customers) are more likely to churn than long-tenure customers.
	•	Certain service combinations (e.g., streaming services and internet service types) show different churn behavior patterns.
	•	Payment method and contract stability influence retention likelihood.

⸻

🎯 Recommendations
	•	Encourage customers to migrate from month-to-month contracts to longer-term plans using incentives.
	•	Improve onboarding and early engagement strategies for new customers within the first few months.
	•	Review pricing structures and perceived value for medium and high charge customers.
	•	Bundle services strategically to improve stickiness and reduce churn risk.
	•	Introduce targeted retention campaigns for high-risk customer segments.

⸻

📊 Statistical Methods Used
	•	Descriptive Statistics: Mean, minimum, maximum, and distribution analysis of tenure and charges.
	•	Segmentation Analysis: Grouping customers by tenure bands, charge bands, contract types, and services.
	•	Comparative Analysis: Comparing churn rates across customer segments and categories.
	•	Interpretation Approach: Insights focus on associations and business signals rather than assuming causation.
	•	Tools Applied: Excel for calculations, SQL logic for aggregation reasoning, and Power BI for visualization.
🖼 Dashboard Preview (Screenshots Below)
                How To View The Dashboard
        1.	Download the .pbix file from the powerbi folder.
	2.	Open using Power BI Desktop.
	3.	Interact with filters and visuals to explore churn patterns.