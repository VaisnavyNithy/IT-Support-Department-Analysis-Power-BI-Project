# IT-Support-Department-Analysis-Power-BI-Project

**Project Overview**
This project was completed as part of an IT Support Department assessment. The scenario involves managing an IT support team that has experienced staff departures, leading to increased workload complaints. Using Power BI, the goal was to:

Visualize ticket trends over the fiscal year
Determine whether new staff are needed
Identify alternative workload optimization strategies

**Datasets Used**
Dataset              Description
Employees            Employee details (with email correction applied)
Tickets Received     Details of all submitted support tickets
Tickets Status       Status of each ticket (completed / delayed)
Support Agents       Information about the IT support team members
Metadata             Field definitions and data dictionary

**Data Transformations Applied**

Email Correction: Updated all employee email addresses from @email.com → @gmail.com
Ticket Status Logic: Re-classified ticket statuses using the rule:

If Created Date = Completed Date → Completed
If Created Date ≠ Completed Date → Delayed

**Key Analyses & Visualizations**
1. Trend Analysis — Incoming vs. Completed Tickets (Monthly)
A stacked column chart visualizing monthly ticket volume across the fiscal year:

July and March recorded the highest number of tickets created
June had the lowest ticket creation volume
July had the highest ticket completion rate
April had the lowest ticket completion rate

Fiscal Year: Analysis aligned to the company fiscal year (April → March)

 A visible gap between incoming and completed tickets signals potential workload stress on the team

**2. Hiring Justification**
Based on the trend analysis:

Persistent gaps between incoming and completed tickets across multiple months indicate the team is consistently under capacity
Staff departures with no replacements have amplified this issue
The data supports a case for hiring additional support agents, particularly heading into high-volume months (July, March)

**3. Workload Optimization Strategies**
Beyond hiring, the following data-backed strategies were proposed:
#Strategy                Rationale
1.Ticket Prioritization  Ensure urgent issues are triaged and resolved first
2.Automation             Automate repetitive/common ticket types to reduce manual effort
3.Self-Service Tools     Empower users to resolve basic issues independently
4.Escalation Routing     Route tickets to the right agents immediately to reduce back-and-forth
5.Volume Forecasting     Use historical data to predict peak months and pre-allocate resources
6.Bottleneck Analysis    Identify and address recurring delays in the ticket resolution pipeline

**Tools & Technologies**

Power BI Desktop — Data modeling, DAX measures, and interactive dashboards
Power Query (M Language) — Data cleaning and transformation
DAX — Custom calculated columns and measures
Excel / CSV — Source data formats

**Repository Structure**
📦 IT-Support-Analysis
 ┣ 📊 final.pbix          # Power BI report file
 ┣ 📄 final.pdf           # Written analysis and findings
 ┗ 📄 README.md           # Project documentation (this file)

**Key Takeaways**

Data storytelling with Power BI can directly inform HR and operational decisions
Trend analysis is a powerful tool for identifying staffing gaps before they become critical
Workload optimization and strategic hiring are complementary — not mutually exclusive
Proper data cleaning (status reclassification, email correction) is essential before any analysis

**Author**
Vaisnavy Nithyanantham
📧 nithyvaishu01@gmail.com
🔗 www.linkedin.com/in/vaisnavy-nityanantham-942b482bb
