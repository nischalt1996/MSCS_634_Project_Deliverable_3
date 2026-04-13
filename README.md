# MSCS_634_Project_Deliverable_3
# Author: Nischal Tiwari

## Overview

In this project, I applied multiple data mining techniques including 
classification, clustering, and association rule mining on a retail 
dataset. The objective was to explore how different machine learning 
approaches work on real-world data and to evaluate their effectiveness.

---

## Dataset

The dataset used in this project is a retail transactional dataset 
containing customer purchase information. It includes:

- Invoice numbers (transactions)
- Product descriptions
- Quantities
- Other transactional details

For different tasks, the dataset was preprocessed and transformed into 
appropriate formats such as structured feature data for classification and 
clustering, and basket format for association rule mining.

---

## Techniques Used

### 1. Classification

For the classification task, supervised learning models were implemented 
to predict outcomes based on labeled data.

- Models were trained and evaluated using accuracy and other performance 
metrics
- Parameter tuning was applied to improve performance
- Results showed strong model performance with high accuracy

---

### 2. Clustering

For clustering, unsupervised learning techniques were used to group 
similar data points.

- Applied K-Means and K-Medoids algorithms
- Data was standardized before clustering
- Evaluation metrics used:
  - Silhouette Score
  - Adjusted Rand Index (ARI)

Clustering helped in understanding natural groupings within the dataset.

---

### 3. Association Rule Mining

Association rule mining was performed using the Apriori algorithm.

#### Steps performed:

- Converted transactional data into basket format (Invoice vs Products)
- Transformed values into binary (0/1)
- Applied Apriori algorithm with different support thresholds
- Attempted rule generation using confidence and lift

#### Result:

- Frequent itemsets were generated (up to 608)
- However, only single-item itemsets were found
- No multi-item combinations were generated
- As a result, no association rules were produced

#### Reason:

The dataset is highly sparse with a large number of unique products and 
very low co-occurrence between items. Since association rule mining 
depends on frequent combinations of items, the algorithm could not 
generate meaningful rules.

---

## Challenges Faced

- Handling a large and high-dimensional dataset
- Converting transactional data into basket format
- Choosing appropriate parameter values (support, confidence, clusters)
- Sparse data leading to failure in association rule generation
- Debugging cases where no output was produced

---

## Key Learnings

- Different machine learning techniques require different data preparation 
approaches
- Data preprocessing is critical for successful modeling
- Parameter tuning significantly affects performance
- Not all algorithms work well on all datasets
- Understanding why a method fails is as important as getting results

---

## How to Run

### 1. Clone the Repository

```bash
git clone 
https://github.com/nischalt1996/MSCS_634_ProjectDeliverable_3.git

### 2. Navigate to the Project Folder
cd MSCS_634_ProjectDeliverable_3

### 3. Open Jupyter Notebook
jupyter notebook

# then open
Project_Deliverable_3.ipynb

## Sample Outputs
- Classification accuracy results
- Clustering evaluation metrics (Silhouette Score, ARI)
- Frequent itemsets count for association mining

## Conclusion
This project provided hands-on experience with classification, clustering, 
and association rule mining techniques. While classification and 
clustering produced meaningful results, association rule mining 
highlighted the limitations of applying certain algorithms to sparse 
datasets.
Overall, the project helped in understanding both the strengths and 
limitations of different data mining approaches when applied to real-world 
data.
