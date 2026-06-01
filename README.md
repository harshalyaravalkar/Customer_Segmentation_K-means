# PRODIGY_ML_02

# Customer Segmentation using K-Means Clustering

## Internship Details

- Company: Prodigy InfoTech
- Track Code: ML
- Task Number: 02
- Intern Name: Harshal Laxman Yaravalkar
- Domain: Machine Learning
- Duration: 1 Month
- Mentor: Prodigy InfoTech Team

---

## Task Objective

The objective of this task was to create a K-Means Clustering model to segment customers of a retail store based on their purchasing behavior. Customer segmentation helps businesses understand different groups of customers and enables them to design targeted marketing strategies, improve customer engagement, and increase sales.

Unlike supervised learning, clustering is an unsupervised machine learning technique where the model identifies patterns and groups within data without predefined labels. This project focused on discovering meaningful customer segments using Annual Income and Spending Score.

---

## Dataset

Dataset Source:

[https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

The dataset contains customer information including:

- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

For clustering, Annual Income and Spending Score were selected as the primary features since they provide meaningful insights into customer purchasing behavior.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Jupyter Notebook

---

## Project Workflow

### 1. Data Collection

The customer dataset was loaded into a Pandas DataFrame and inspected to understand its structure and features.

### 2. Data Exploration

Basic exploratory data analysis was performed to examine customer characteristics and identify useful features for clustering.

### 3. Feature Selection

The following features were selected:

- Annual Income (k$)
- Spending Score (1–100)

These features are commonly used in customer segmentation because they provide valuable information about customer purchasing power and spending habits.

### 4. Data Scaling

Feature scaling was applied using StandardScaler to ensure that both features contributed equally to the clustering process.

### 5. Finding the Optimal Number of Clusters

The Elbow Method was used to determine the optimal number of customer groups. The Within-Cluster Sum of Squares (WCSS) was calculated for different values of K, and the elbow point was identified.

### 6. K-Means Clustering

The K-Means algorithm was implemented using Scikit-Learn to group customers into distinct clusters based on their purchasing behavior.

### 7. Visualization

Customer segments were visualized using scatter plots, with different colors representing different clusters and centroids displayed for interpretation.

### 8. Cluster Analysis

The average Annual Income and Spending Score of each cluster were analyzed to understand customer behavior and identify different customer categories.

---

## Results

The K-Means clustering model successfully divided customers into five distinct groups based on their income and spending patterns.

The clustering process revealed valuable insights such as:

- High-income customers with high spending behavior
- High-income customers with low spending behavior
- Low-income customers with high spending behavior
- Low-income customers with low spending behavior
- Average customers with moderate spending habits

These insights can help businesses create personalized marketing campaigns and improve customer retention strategies.

---

## Key Learnings

During this task, I gained practical experience in:

- Unsupervised Machine Learning
- K-Means Clustering
- Customer Segmentation
- Feature Scaling
- Elbow Method
- Data Visualization
- Cluster Analysis
- Business Intelligence Applications

---

## Screenshots

### Dataset Preview

<img width="815" height="579" alt="Screenshot 2026-06-01 194155" src="https://github.com/user-attachments/assets/404a6c77-6f01-47a5-bd8d-726ebce39ccc" />


### Elbow Method

<img width="838" height="536" alt="Screenshot 2026-06-01 194211" src="https://github.com/user-attachments/assets/414c6eb3-25ab-48c9-a3c3-6ea106bc372a" />


### Customer Segmentation Visualization

<img width="728" height="521" alt="Screenshot 2026-06-01 194321" src="https://github.com/user-attachments/assets/62e61b68-0aa0-4b6e-92d4-99a1dcb14dee" />


### Cluster Summary

<img width="942" height="578" alt="Screenshot 2026-06-01 194307" src="https://github.com/user-attachments/assets/ed6b4c5d-3a5a-425c-852b-727c4e0ba83f" />![Uploading Screenshot 2026-06-01 194321.png…]()

<img width="555" height="414" alt="Screenshot 2026-06-01 194333" src="https://github.com/user-attachments/assets/15539a80-2ad2-4f8c-b98b-cd52af090301" />

---

## Conclusion

This project provided hands-on experience with unsupervised machine learning techniques and demonstrated how clustering algorithms can be used to discover hidden patterns in customer data. By applying K-Means Clustering and visualizing the resulting customer groups, I learned how machine learning can support business decision-making and customer relationship management.

The project successfully segmented customers into meaningful groups, making it easier to understand customer behavior and design targeted business strategies.

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/harshalyaravalkar/PRODIGY_ML_02.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook

```bash
jupyter notebook
```

4. Run all cells to perform customer segmentation and generate visualizations.

---

## LinkedIn Post

As part of the internship requirements, I documented this task and the knowledge gained throughout the implementation process on LinkedIn.

🔗 View the LinkedIn post here:

[[Task 02 - Customer Segmentation using K-Means Clustering](https://www.linkedin.com/posts/your-post-link-here)](https://www.linkedin.com/posts/harshal4902_machinelearning-datascience-python-ugcPost-7467217528977625088-5RaX/)

#MachineLearning #Python #KMeans #Clustering #CustomerSegmentation #DataScience #ScikitLearn #ProdigyInfoTech #Internship
