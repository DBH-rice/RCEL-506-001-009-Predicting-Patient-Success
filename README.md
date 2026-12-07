## Predicting Patient Success
by Deaveyan Beltran-Hodge


This Project explores historical patient data and test if Out-Of-Specification (OOS) for release assays can be predicted using two different initial assays. One assay looks into cellular composition while the other looks into biomarkers.
Current processes can only identify an OOS during release testing. When an OOS occurs, it leads to investigations, retesting, and delays in patient treatment.

The objective was to develop a predictive model capable of identifying batches that are at risk of an OOS event. By utilizing trends in initial patient samples, the goal was to identify OOS risk earlier in the process rather than at the end. This would allow proactive assessments and retesting to be planned and accounted for, saving the company time and money while reducing patient exposure to treatment delays. Early identification would allow Manufacturing, Quality Control, and Quality Assurance teams to proactively plan investigations, allocate resources, and reduce release delays before they impact patient treatment timelines.

The project focused on cell composition metrics and biomarker measurements collected from initial patient products. Historical data were consolidated into a single analytical dataset, transformed into a binary OOS outcome, and evaluated using a Multiple Linear Regression model. Key variables included cellular composition metrics (SM) and biomarker measurements (AM).

Dataset exploration included correlation analysis, establishing normal ranges for cellular composition and biomarker metrics, and evaluating model performance using R², RMSE, MAE, and confusion matrices. The dataset contained 89 observations, including only 6 OOS events, creating a highly imbalanced classification problem that limited predictive performance. Despite these limitations, the project demonstrated a framework for using statistical modeling to support proactive quality decisions and improve patient release readiness.

Key Takeaways
-Identified relationships between cellular composition metrics, biomarker measurements, and OOS outcomes.
-Demonstrated how predictive analytics could support earlier intervention and batch release planning.
-Highlighted the challenges of modeling rare OOS events with highly imbalanced datasets.
-Established a foundation for future work using larger Gen 2 patient datasets and additional quality attributes.
