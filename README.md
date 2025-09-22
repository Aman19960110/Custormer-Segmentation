# Customer Segmentation in US - Survey of Consumer Finances (SCF) 2019

## Project Overview

This project analyzes customer segmentation using data from the **Survey of Consumer Finances (SCF)**, a comprehensive survey sponsored by the US Federal Reserve. The SCF tracks financial, demographic, and opinion information about families in the United States and is conducted every three years. This analysis focuses on the 2019 dataset to understand financial behaviors and segment households based on their characteristics.

The project specifically examines households that have been **turned down or feared being turned down for credit** (credit fearful households) to identify distinct financial segments and provide insights for targeted financial products and services.

## Dataset

- **Source**: Survey of Consumer Finances (SCF) 2019
- **Size**: 28,885 households with 351 features
- **Focus Group**: 4,623 credit fearful households (TURNFEAR = 1)
- **Data Format**: CSV compressed file

## Project Structure

### 1. Data Exploration & Analysis

The analysis begins with exploring key demographic and financial characteristics of credit fearful households:

#### Age Distribution
- **Findings**: Credit fearful individuals are predominantly younger
- **Visualization**: Bar chart showing age group distribution and histogram of continuous age data

#### Racial Demographics
- **Findings**: White/Non-Hispanic households show higher representation in credit fearful category
- **Note**: This reflects the general population distribution in the US

#### Income Analysis
- **Key Insight**: Credit fearful households are significantly more common in lower income categories
- **Visualization**: Comparative bar chart between credit fearful vs. non-fearful across income percentiles (0-20%, 21-39.9%, 40-59.9%, 60-79.9%, 80-89.9%, 90-100%)

#### Educational Attainment
- **Finding**: Higher proportion of credit fearful respondents have only high school education
- **Pattern**: University degrees are more common among non-credit fearful households

### 2. Financial Correlation Analysis

#### Asset-House Correlation
- **Credit Fearful**: 0.583 (moderate positive correlation)
- **General Population**: Lower correlation
- **Implication**: Stronger relationship between total assets and home value for credit fearful households

#### Key Financial Features Correlation Matrix
Analyzed correlations between:
- ASSET
- HOUSES  
- INCOME
- DEBT
- EDUC

**Notable Finding**: DEBT-HOUSES correlation is 0.96 for credit fearful vs. 0.26 for general population, indicating an almost perfect linear relationship for the credit fearful group.

### 3. Feature Selection & Variance Analysis

#### High Variance Features Identification
Two approaches used:
1. **Standard Variance**: Identified features with highest variance
2. **Trimmed Variance**: Removed extreme outliers (top/bottom 10%) for better analysis

**Top 5 High Variance Features (Trimmed)**:
- ASSET (Total Assets)
- NFIN (Non-financial Assets)  
- HOUSES (Home Value)
- NETWORTH (Net Worth)
- DEBT (Total Debt)

### 4. K-Means Clustering Analysis

#### Model Selection
- **Algorithm**: K-Means clustering with StandardScaler preprocessing
- **Features**: Top 5 high variance features
- **Optimal Clusters**: 4 (determined using elbow method and silhouette analysis)
- **Evaluation Metrics**:
  - Inertia analysis for different k values (2-12)
  - Silhouette scores for cluster quality assessment

#### Cluster Characteristics

**Cluster 0 - Low Equity Households**:
- Small to moderate home values (~$262K)
- High debt-to-home ratio (~0.8)
- Debt primarily from mortgages
- **Target Product**: Mortgage refinancing

**Cluster 1 - Low-Income Households**:
- Lowest net worth (~$12K)
- Minimal home values (~$15K)
- Lowest debt levels
- **Target Product**: Basic banking services, credit building

**Cluster 2 - High Equity Households**:
- High home values (~$788K)
- Lowest debt-to-home ratio (~0.4)
- Significant untapped equity
- **Target Product**: Home equity lines of credit

**Cluster 3 - Wealthy Households**:
- Highest net worth (~$1.43M)
- Moderate debt-to-home ratio (~0.5)
- High overall asset values
- **Target Product**: Investment services, wealth management

### 5. Interactive Dashboard

Built a comprehensive Dash web application featuring:

#### Interactive Components:
- **Variance Toggle**: Switch between trimmed and non-trimmed variance calculations
- **Cluster Slider**: Adjust number of clusters (1-13) dynamically
- **Real-time Metrics**: Display inertia and silhouette scores
- **PCA Visualization**: 2D scatter plot with cluster labels using Principal Component Analysis

#### Dashboard Features:
- High variance features bar chart
- K-means clustering metrics
- Interactive PCA scatter plot for cluster visualization
- Real-time model performance updates

## Key Insights & Business Applications

### Financial Institution Strategies:

1. **Cluster 0 (Low Equity)**: Target with mortgage refinancing products to reduce interest rates
2. **Cluster 1 (Low Income)**: Focus on basic banking services and credit building programs  
3. **Cluster 2 (High Equity)**: Offer home equity loans and lines of credit
4. **Cluster 3 (Wealthy)**: Provide investment services and wealth management solutions

### Technical Insights:

- Credit fearful households show stronger correlations between financial variables
- Debt patterns vary significantly across clusters despite similar home values
- Geographic and demographic factors play crucial roles in financial behavior
- Machine learning clustering effectively identifies actionable customer segments

## Technologies Used

- **Python Libraries**:
  - pandas, numpy (Data manipulation)
  - scikit-learn (Machine learning)
  - matplotlib, seaborn, plotly (Visualization)
  - dash (Interactive dashboard)
  - scipy (Statistical analysis)

- **Machine Learning**:
  - K-Means Clustering
  - Principal Component Analysis (PCA)
  - StandardScaler for preprocessing
  - Silhouette analysis for cluster validation

## Project Files

- `Customer-Segmentation-in-US.ipynb`: Complete analysis notebook
- `SCFP2019.csv.gz`: Dataset (Survey of Consumer Finances 2019)
- Interactive dashboard code for real-time analysis

## Results Summary

This analysis successfully identified four distinct segments within credit fearful households, each with unique financial characteristics and product needs. The clustering approach reveals actionable insights for financial institutions to develop targeted marketing strategies and product offerings, ultimately helping both institutions better serve their customers and customers access appropriate financial products.

The interactive dashboard enables stakeholders to explore different clustering scenarios and understand how various parameters affect customer segmentation, making this analysis both comprehensive and practical for business applications.