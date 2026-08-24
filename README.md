# Cyber-Attack-Analysis
Cyber Attack Analysis &amp; Trend Report: An Excel and Power BI project evaluating cybersecurity threats. Features 8 visuals tracking key metrics—Total Financial Loss ($M), Affected Users, Max Resolution Time, and Attack Vectors—to highlight industry vulnerabilities, temporal trends, and operational impacts for proactive defense.

## 📝 Project Overview
To clean, analyze, and visualize historical cybersecurity data using Excel and Power BI to identify high-risk attack trends, system vulnerabilities, and operational impacts—including total financial loss ($M) and affected users—delivering actionable insights for proactive organizational risk management.

## 🎯 Problem Statement
Organizations face an escalating volume of cybersecurity threats but struggle to derive actionable intelligence from fragmented incident logs, resulting in slow incident response, unquantified financial damage, and weak defense strategies against recurring attack vectors.

## 📐 Key Measures (DAX & Metrics)
* **Total Financial Loss:** Sum of Financial Loss in Million Dollars (`SUM(Security_Threats[Financial Loss])`)
* **Total Affected Users:** Sum of Affected Users (`SUM(Security_Threats[Affected Users])`)
* **Max Resolution Time:** Maximum Time to Resolve Incident (`MAX(Security_Threats[Time to Resolve])`)
* **Total Attacks:** Count of Total Rows of Security Threats (`COUNTROWS(Security_Threats)`)

  ## 📊 Visualizations & Charts
* **Country-wise Financial Loss:** Clustered Bar Chart
* **Financial Loss by Attack Type:** Doughnut Chart
* **Total Attacks by Security Vulnerabilities:** Treemap
* **Year-wise Financial Losses & Affected Users:** Line Chart
* **Total Financial Loss by Attack Source:** Stacked Column Chart
* **Yearly Financial Loss by Targeted Company:** Line / Bar Chart
* **Impact on Users by Attack Vector:** Pie Chart
* **Financial Loss by Industry Sector:** Bar Graph

<img width="897" height="548" alt="Cyber Attack Analysis Dashboard" src="https://github.com/user-attachments/assets/9319754c-7367-4695-884d-8c0c2961c183" />

## 💡 Conclusion
This dashboard successfully transforms complex cybersecurity logs into actionable strategic insights, highlighting $151.48K in total losses across 3,000 recorded attacks. By revealing critical vulnerabilities like Zero-Day exploits and high-risk vectors such as DDoS and Phishing, it empowers organizations to optimize defense mechanisms and deploy targeted risk-management strategies.
