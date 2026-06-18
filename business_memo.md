# Business Memo: Early Churn Indicators & Retention Strategy

**To:** Product, Marketing, and Customer Support Teams  
**Subject:** Preliminary EDA and Churn Risk Hypotheses  

Before launching targeted retention campaigns or deploying a full machine learning model, an audit of our data up to the September 30 snapshot reveals several distinct patterns driving our 60-day customer churn. Blindly offering discounts is not recommended; instead, campaigns should be structured around these behavioral indicators.

### Top 5 Churn-Risk Hypotheses Identified in Data

1. **The Recency Disconnect:** Customers whose last order date (recency) stretches beyond a typical replenishment cycle show a dramatically higher probability of churning. A dormant period is our strongest early indicator of defection.
2. **Support Friction:** A high volume of support tickets correlates positively with churn. Customers escalating multiple issues are likely experiencing core product or delivery failures that a simple discount will not fix.
3. **Web Engagement Drop-off:** Customers logging 0 to very few web/app sessions in the trailing 30 days are at critical risk. Lack of digital foot traffic precedes a lapse in purchasing.
4. **Acquisition Channel Mismatch:** Customers acquired via certain top-of-funnel channels (e.g., Google Search) exhibit a slightly higher churn distribution compared to organic referrals, suggesting a potential gap between marketing expectations and the actual product experience.
5. **Low Monetary Commitment:** Users with lower overall lifetime spend (monetary value) are easier to lose. They haven't established product loyalty or embedded our brand into their personal care routine.

**Recommended Next Step:** We need to translate these findings into an RFM (Recency, Frequency, Monetary) segmentation model to isolate our "At-Risk" and "Champion" cohorts for targeted budgeting.