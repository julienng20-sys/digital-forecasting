# Digital Forecasting: Predicting Instagram Reel Virality

## Overview

This project analyzes Instagram Reel performance data to identify the factors most associated with viral content. Using Python, statistical analysis, and data visualization, the study evaluates whether variables such as hashtags, caption length, and content category influence engagement and overall performance.

The objective was to determine which content strategies are most effective for achieving viral growth on Instagram.

---

## Key Findings

### Topic Matters More Than Length

Analysis revealed that content topic has a significantly greater impact on engagement than either caption length or hashtag count.

Top-performing categories by average likes:

| Topic | Average Likes |
|---------|---------:|
| Animals | 1,308,708 |
| Healthcare | 834,293 |
| Fashion | 624,900 |
| Fitness | 557,084 |
| Travel | 533,283 |

---

### Best Performing Hashtags

After filtering for hashtags used at least 10 times, the highest-performing hashtags included:

- `#dogsofinstagram`
- `#catsofinstagram`
- `#cat`
- `#cats`
- `#success`

These hashtags consistently achieved the highest average like counts across the dataset.

---

### Caption Length & Hashtag Count Have Minimal Impact

Correlation analysis showed almost no relationship between engagement and:

- Caption length
- Number of hashtags used

| Variable | Correlation with Engagement |
|-----------|-----------:|
| Description Length | -0.09 |
| Hashtag Count | 0.00 |

This suggests that content quality and topic selection are far more important than writing longer captions or using additional hashtags.

---

### Statistical Validation

A two-sample t-test was performed comparing the performance of:

- Animals content
- Technology content

Results:

- **P-value = 0.00148**

This provides strong statistical evidence that the difference in performance between these categories is not due to random chance.

---

### Virality vs Risk Analysis

The project also evaluates content volatility using the **Coefficient of Variation (CV)**:

```
CV = Standard Deviation / Mean
```

Key insight:

- Animal content offers the strongest viral potential while maintaining relatively manageable volatility.
- Some categories may occasionally produce viral results but come with significantly higher risk and inconsistency.

---

## Project Structure

```text
digital-forecasting/
│
├── AnalysisCode.ipynb
├── instagram_reels_data.zip
└── instagram_reels_data.csv
```

### Files

#### AnalysisCode.ipynb
Jupyter Notebook containing:

- Data cleaning
- Exploratory data analysis
- Statistical hypothesis testing
- Correlation analysis
- Risk/volatility analysis
- Data visualizations

#### instagram_reels_data.csv
Raw Instagram Reel dataset used for the analysis.

#### instagram_reels_data.zip
Compressed version of the dataset.

---

## Methodology

### Data Cleaning

- Removed missing values
- Converted engagement metrics from text formats (K, M) into numeric values
- Filtered invalid records

### Feature Engineering

Created additional features including:

- Hashtag count
- Caption length
- Total engagement score

```python
engagement = likes + comments
```

### Viral Classification

Posts in the **top 10% of engagement scores** were classified as viral.

```python
viral = engagement >= 90th percentile
```

### Analysis Techniques

- Exploratory Data Analysis (EDA)
- Correlation Analysis
- Hashtag Performance Analysis
- Topic Performance Analysis
- T-Test Hypothesis Testing
- Volatility Analysis using Coefficient of Variation

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

## Visualizations

The notebook includes visualizations such as:

- Top-performing hashtags
- Topic performance rankings
- Correlation heatmaps
- Engagement scatterplots
- Content volatility comparisons

---

## Business Application

This analysis demonstrates how social media data can be leveraged to:

- Identify high-performing content categories
- Optimize content strategy
- Measure virality potential
- Reduce content performance risk
- Support data-driven marketing decisions

---

## Future Improvements

- Build predictive machine learning models for engagement forecasting
- Include additional metrics such as shares and saves
- Analyze caption sentiment
- Develop an interactive dashboard for creators and marketers
- Compare performance across multiple social media platforms

---

## Author

**Julien Nguyen**

Data Analytics | Operations | Forecasting

This project was completed as an exploratory analytics study on Instagram Reel virality using publicly available performance data.
