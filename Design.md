# Design
![System Backgroud](https://github.com/user-attachments/assets/7692455b-d8ce-449c-a7ac-1e592d7324ef)

# System Overview
User/Display icon (dealer): Where a user dealer creates a report (similar to AKL ECU Fitment capture and only tab for dealer)

When the dealer submits the report it should then be stored in the Field reports collection as a query through cloud function/direct

User/Display icon (TCOTE): Can create a report/run investigation/analysis

Investigation Tab: Take down all necessary info (alarm test, audio test, etc) and attachments 

Analysis Tab: Process data from the field report, investigation and sales collections (table) to track the sudden demand on part by model (SMC), set 
              triggers where anomalies are detected (EDER) and potentially forecast.
