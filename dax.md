# 📊 Product Analytics Dashboard – DAX Measures

This document contains all DAX measures used in the Power BI Product Analytics Dashboard.
The measures calculate transaction performance, fraud metrics, approval rates, and chargeback exposure.


## 🔹 Base Measures

DAX
Total_Transactions = 
COUNT(product_analytics_dataset[Transaction_ID])

Total_Processing_Volume = 
SUM(product_analytics_dataset[Amount])


## 🔹 Approval & Decline Measures

Approved_Transactions = 
CALCULATE(
    [Total_Transactions],
    product_analytics_dataset[Status] = "Approved"
)

Declined_Transactions = 
CALCULATE(
    [Total_Transactions],
    product_analytics_dataset[Status] = "Declined"
)

Authorization_Rate = 
DIVIDE(
    [Approved_Transactions],
    [Total_Transactions],
    0
)

Decline_Rate = 
DIVIDE(
    [Declined_Transactions],
    [Total_Transactions],
    0
)

UnApproved_Undeclined = 
[Total_Transactions] - 
([Approved_Transactions] + [Declined_Transactions])


## 🔹 Fraud Measures

Fraud_Transactions = 
CALCULATE(
    [Total_Transactions],
    product_analytics_dataset[Fraud_Flag] = "Yes"
)

Fraud_Rate = 
DIVIDE(
    [Fraud_Transactions],
    [Total_Transactions],
    0
)

Fraud_Approval_Transactions = 
CALCULATE(
    [Total_Transactions],
    product_analytics_dataset[Fraud_Flag] = "Yes",
    product_analytics_dataset[Status] = "Approved"
)

Fraud_Approval_Rate = 
DIVIDE(
    [Fraud_Approval_Transactions],
    [Fraud_Transactions],
    0
)


## 🔹 Chargeback Measures

ChargeBack_Transactions = 
CALCULATE(
    [Total_Transactions],
    product_analytics_dataset[Chargeback_Flag] = "Yes"
)

ChargeBack_Rate = 
DIVIDE(
    [ChargeBack_Transactions],
    [Total_Transactions],
    0
)

Fraud_ChargeBack_Transactions = 
CALCULATE(
    [Total_Transactions],
    product_analytics_dataset[Fraud_Flag] = "Yes",
    product_analytics_dataset[Chargeback_Flag] = "Yes"
)

FraudToChargeBack_Rate = 
DIVIDE(
    [Fraud_ChargeBack_Transactions],
    [Fraud_Transactions],
    0
)