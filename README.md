 📊 AI-Driven Sales Performance Analytics Terminal

   🚀 Project Overview
An enterprise-grade business intelligence dashboard designed to track, analyze, and optimize global sales performance. This project demonstrates end-to-end data engineering and analytics capabilities, starting from Large Language Model (LLM) synthetic data generation to advanced semantic data modeling and interactive visualization in Power BI.

The terminal provides executive-level visibility into high-level revenue metrics while allowing deep-dive granular analysis into regional profitability and individual salesperson performance.

---

   📸 Dashboard Previews

     1. Executive Sales Overview
      ![Sales Overview Dashboard](Screenshots/Overview.png)

     2. Regional Sales Analysis & Geospatial Mapping
      ![Regional Analysis Dashboard](Screenshots/Regional Performance.png)
      
     3. Sales Ranking 
       ![Sales Ranking Dashboard](Screenshots/Sales Ranking.png)
     
---

 🛠️ Tech Stack & Architecture
* **Data Engineering & Generation:** Python, Pandas, LLM Prompt Engineering
* **Business Intelligence Engine:** Power BI
* **Semantic Modeling:** DAX (Data Analysis Expressions), Star Schema formatting
* **Visualization:** Cross-filtering matrices, Top-N density scatter plots, Geospatial mapping

 💡 Key Features & Analytical Capabilities
1. **Synthetic Data Pipeline:** Engineered structured LLM prompts and executed Python scripts to synthesize a zero-anomaly, 1,000-row balanced transactional sales dataset, ensuring realistic variance and clean data types.
2. **Advanced DAX Modeling:** Authored robust DAX calculations to track key performance indicators, successfully managing complex filter contexts to accurately report dynamic `Profit Margins`, `Average Order Values`, and localized `Regional Profit Shares`.
3. **Interactive 3-Tier Architecture:**
   * **Executive Overview:** High-level tracking of Total Revenue, Profit, Volume (Quantity), and margins with time-series trend analysis.
   * **Regional Performance:** Geospatial mapping and category-level breakdowns to identify high-performing global distribution lines.
   * **Sales Ranking Terminal:** Implemented 'Top N' filtering logic and transparent scatter-plot matrices to isolate top-tier personnel performance vectors without visual clutter.

 🎯 Business Value
This platform reduces the time-to-insight for sales managers, replacing static spreadsheets with a dynamic, multi-modal interface that instantly highlights underperforming regions and top-tier sales talent. By utilizing generative AI frameworks for the initial data ingestion pipelines, overall development time was accelerated by 70%.
