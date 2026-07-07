# Customer Segmentation Analysis

## Project Overview

This project performs Customer Segmentation Analysis using Machine Learning techniques to identify distinct groups of customers based on their income and spending behavior.

The objective is to help businesses understand customer purchasing patterns and develop targeted marketing strategies.

---

## Dataset Information

Dataset: iFood Marketing Analytics Dataset

The dataset contains customer demographic information, purchasing behavior, campaign responses, and spending patterns.

Key features used in this analysis:

* Income
* Age
* Total Spending (MntTotal)
* Customer Days
* Campaign Responses
* Purchase Behavior

Dataset Size:

* Rows: 2205
* Columns: 39

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook
* VS Code

---

## Project Structure

```text
CustomerSeg
│
├── data/
├── images/
├── notebooks/
├── README.md
├── requirements.txt
```

---

## Data Cleaning

The following preprocessing steps were performed:

* Checked for missing values
* Checked for duplicate records
* Removed duplicate entries
* Verified data types
* Prepared data for clustering

---

## Descriptive Statistics

Statistical analysis was performed on:

* Income
* Age
* Total Spending

This helped understand customer demographics and spending behavior.

---

## Data Visualizations

### Income Distribution

![Income Distribution](images/Income_Distribution.png)

### Total Spending Distribution

![Total Spending Distribution](images/Total_Spending_Distribution.png)

### Income vs Spending

![Income vs Spending](images/Income_vs_Spending.png)

### Elbow Method

![Elbow Method](images/Elbow_Method.png)

### Customer Segments

![Customer Segments](images/Customer_Segments.png)

---

## Customer Segmentation Using K-Means

The K-Means clustering algorithm was applied to segment customers using:

* Income
* Total Spending

The Elbow Method was used to determine the optimal number of clusters.

Optimal Clusters: 4

---

## Cluster Analysis

| Cluster | Average Income | Average Spending |
| ------- | -------------: | ---------------: |
| 0       |         49,355 |              258 |
| 1       |         67,247 |              890 |
| 2       |         27,497 |               65 |
| 3       |         79,204 |            1,587 |

---

## Customer Distribution

| Cluster | Customers |
| ------- | --------: |
| 0       |       582 |
| 1       |       491 |
| 2       |       626 |
| 3       |       322 |

---

## Key Insights

### Cluster 0 - Average Customers

* Moderate income
* Moderate spending

### Cluster 1 - High Value Customers

* High income
* High spending

### Cluster 2 - Low Value Customers

* Lowest income
* Lowest spending
* Largest customer segment

### Cluster 3 - Premium Customers

* Highest income
* Highest spending
* Most valuable customer segment

---

## Recommendations

1. Prioritize Premium Customers through loyalty programs and personalized offers.

2. Retain High Value Customers with exclusive promotions and premium services.

3. Encourage Average Customers to increase spending through targeted campaigns.

4. Re-engage Low Value Customers using discounts and promotional offers.

5. Utilize customer segmentation for personalized marketing strategies.

---

## Conclusion

This project successfully applied K-Means Clustering to identify four distinct customer segments based on income and spending behavior.

The analysis revealed valuable customer groups ranging from low-value customers to premium customers. These insights can help businesses improve customer engagement, optimize marketing campaigns, and increase overall revenue through data-driven decision-making.
