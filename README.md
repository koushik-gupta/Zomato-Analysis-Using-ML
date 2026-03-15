# 🍽️ Zomato Restaurant Analysis using Sentiment Analysis and Machine Learning Clustering

## 📌 Project Overview

This project focuses on analyzing restaurant data from Zomato to understand customer behavior, restaurant performance, and customer sentiment expressed in reviews. The main goal of the project is to extract meaningful insights from restaurant metadata and customer reviews using data analysis and machine learning techniques.

Online food platforms like Zomato collect a large amount of customer feedback in the form of ratings and reviews. By analyzing this data, we can better understand customer satisfaction, restaurant pricing patterns, popular cuisines, and overall customer engagement.

In this project, we perform **data cleaning, exploratory data analysis (EDA), sentiment analysis, feature engineering, and clustering using machine learning models**. The results help identify different types of restaurants and understand what factors influence customer satisfaction.

---

# 🎯 Problem Statement

Restaurants receive thousands of customer reviews on food platforms. However, it is difficult to manually analyze all these reviews to understand customer preferences and restaurant performance.

This project aims to:

- Analyze restaurant pricing and popularity
- Understand customer behavior using ratings and engagement
- Perform sentiment analysis on customer reviews
- Segment restaurants into meaningful groups using clustering techniques
- Extract insights that can help customers and restaurant businesses make better decisions

---

# 📂 Dataset Description

The project uses two datasets:

### 1️⃣ Restaurant Metadata Dataset
Contains information about restaurants.

Key columns include:

- **Name** – Name of the restaurant  
- **Cost** – Average cost for one person  
- **Cuisines** – Types of cuisines served  
- **Collections** – Restaurant category information  
- **Timings** – Opening and closing times  

### 2️⃣ Restaurant Reviews Dataset
Contains customer reviews for restaurants.

Key columns include:

- **Restaurant** – Name of the restaurant  
- **Review** – Customer review text  
- **Rating** – Rating given by the customer  
- **Pictures** – Number of pictures uploaded with review  
- **Time** – Time when the review was posted  

These two datasets are merged when required to perform combined analysis.

---

# ⚙️ Project Workflow

The project follows a structured data science workflow:
```
Project Workflow

Data Wrangling
      ↓
Feature Engineering
      ↓
Sentiment Analysis
      ↓
Exploratory Data Analysis (EDA)
      ↓
Hypothesis Testing
      ↓
Data Preprocessing
      ↓
Machine Learning Model Implementation
      ↓
Cluster Analysis and Insights
```


---

# 🧹 Data Wrangling

Data wrangling was performed to prepare the dataset for analysis.

Main steps included:

- Removing duplicate rows
- Handling missing values
- Dropping rows with missing reviews
- Converting rating values into numeric format
- Cleaning the cost column by removing commas
- Converting time column to datetime format

This step ensured that the dataset was clean and ready for analysis.

---

# 🛠 Feature Engineering

Feature engineering was performed to create useful variables for analysis.

Key engineered features:

- **Average Rating per Restaurant**
- **Number of Reviews per Restaurant**
- **Pictures per Review (Customer Engagement)**
- **Main Cuisine for each restaurant**

These features helped summarize restaurant performance and customer behavior.

---

# 💬 Sentiment Analysis

Customer reviews were analyzed using **VADER Sentiment Analysis** from the NLTK library.

Sentiment analysis converts text reviews into a **numerical sentiment score** ranging from **-1 to +1**.

| Score Range | Meaning |
|-------------|--------|
| Close to **+1** | Very positive sentiment |
| Around **0** | Neutral sentiment |
| Close to **-1** | Negative sentiment |

The **compound score** from VADER was used as the final sentiment value.

After calculating sentiment for each review, we calculated **average sentiment per restaurant**.

---

# 📊 Exploratory Data Analysis (EDA)

Several visualizations were created to understand the dataset.

Examples include:

### Distribution Analysis
- Distribution of restaurant cost

### Relationship Analysis
- Cost vs Ratings
- Pictures vs Ratings

### Sentiment-Based Analysis
- Rating vs Sentiment
- Cuisine vs Sentiment
- Customer Engagement vs Sentiment

These visualizations helped reveal patterns in customer behavior and restaurant performance.

---

# 🔬 Hypothesis Testing

Statistical tests were performed to validate relationships between variables.

Examples of hypotheses tested:

- Relationship between **restaurant cost and ratings**
- Relationship between **ratings and sentiment**
- Relationship between **customer engagement and sentiment**

P-values were used to determine statistical significance.

---

# 🤖 Machine Learning Models

Three clustering algorithms were implemented:

### 1️⃣ K-Means Clustering
Used to group restaurants based on similar characteristics.

Steps included:
- Determining optimal clusters using **Elbow Method**
- Evaluating clusters using **Silhouette Score**

---

### 2️⃣ Hierarchical Clustering
Hierarchical clustering builds clusters in a tree-like structure.

A **dendrogram** was used to determine the optimal number of clusters.

---

### 3️⃣ DBSCAN Clustering
DBSCAN is a density-based clustering algorithm.

Advantages:

- Detects natural clusters
- Identifies noise or outlier restaurants

DBSCAN produced meaningful clusters representing different types of restaurants.

---

# 📈 Cluster Interpretation

Clustering helped identify different restaurant segments such as:

- Budget restaurants with decent ratings
- Low-performing budget restaurants
- Premium restaurants
- Mid-range restaurants
- Highly loved restaurants with strong customer engagement

These clusters help understand different restaurant categories and customer behavior patterns.

---

# 💡 Key Insights

Some important insights from the project:

- Most restaurants fall within a **moderate price range**
- Customer sentiment generally aligns with ratings
- Some cuisines receive consistently higher positive sentiment
- Customer engagement (pictures uploaded) can indicate restaurant popularity
- Highly rated restaurants are not always the most expensive ones

---

# 📦 Technologies Used

The following tools and libraries were used:

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**
- **NLTK (VADER Sentiment Analyzer)**
- **Google Colab**

---

# 🚀 Future Improvements

Possible future improvements include:

- Applying **advanced NLP techniques** for deeper sentiment analysis
- Using **topic modeling** to identify common themes in reviews
- Building a **restaurant recommendation system**
- Adding **geographical analysis** of restaurants
- Deploying the model in a web application

---

# 📌 Conclusion

This project demonstrates how data analysis and machine learning can be used to extract meaningful insights from restaurant data and customer reviews.

By combining **sentiment analysis, exploratory data analysis, and clustering techniques**, we were able to understand customer behavior and categorize restaurants into different segments.

These insights can help customers make better dining choices and help restaurant businesses improve customer experience and engagement.

---

# 👨‍💻 Author

**Koushik Gupta**

B.Tech – Information Technology  
Techno Main Salt Lake

---
