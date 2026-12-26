# 📊 YouTube Trending Video Analytics Dashboard

<p align="center">
  <img src="visualization/youtube-analytics-banner.png" width="100%" alt="YouTube Trending Video Analytics Dashboard">
</p>

An interactive data analytics and business intelligence project exploring the **Top 1,000 Most Popular YouTube Videos Worldwide**. This project combines SQL-based data analysis and Google Looker Studio visualization to investigate content distribution, audience engagement, video popularity, and publishing trends.

![Google Looker Studio](https://img.shields.io/badge/Google-Looker%20Studio-blue)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-orange)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-success)
![CSV Dataset](https://img.shields.io/badge/Dataset-CSV-orange)
![Portfolio Project](https://img.shields.io/badge/Portfolio-Project-purple)

---

## 📌 Project Overview

This project analyzes metadata from the **Top 1,000 Most Popular YouTube Videos Worldwide** to understand the characteristics and performance patterns of popular video content.

The analysis uses SQL to aggregate and examine video performance metrics, including views, likes, dislikes, categories, and publication dates. The analytical results are then presented through an interactive Google Looker Studio dashboard.

By combining database querying with data visualization, this project demonstrates how structured data can be transformed into meaningful information to support content performance analysis and data-driven decision-making.

---

## 🎯 Project Objectives

- **Content Distribution Analysis:** Identify the most frequently represented video categories among popular YouTube videos.
- **Engagement Analysis:** Examine relationships between video views, likes, and dislikes.
- **Video Performance Ranking:** Identify top-performing videos based on view counts.
- **Temporal Analysis:** Explore video publication dates and historical performance patterns.
- **Business Intelligence Development:** Build an interactive dashboard using Google Looker Studio.
- **Data-Driven Insights:** Translate analytical findings into understandable business insights.

---

## 🛠️ Tools & Technologies

| Category | Tools / Technologies |
|---|---|
| Database | MySQL |
| SQL Environment | XAMPP / Localhost |
| SQL Client | DBeaver |
| Data Source | CSV Dataset |
| Data Visualization | Google Looker Studio |

---

## 🔄 Analytics Workflow

```mermaid
flowchart LR
    A["Raw CSV Dataset"] --> B["Data Import"]
    B --> C["MySQL Database"]
    C --> D["SQL Query & Analysis"]
    D --> E["Analytical Results"]
    E --> F["Google Looker Studio"]
    F --> G["Business Insights"]
```

---

## 📂 Database Schema

The dataset is stored in a MySQL table named `youtube_videos`.

| Column | Data Type | Description |
|---|---|---|
| `rank` | SERIAL / Auto Increment | Primary key and record identifier |
| `video` | VARCHAR | Video title |
| `video_views` | BIGINT | Total video views |
| `likes` | BIGINT | Total likes |
| `dislikes` | BIGINT | Total dislikes |
| `category` | VARCHAR | Video category |
| `published` | DATE | Video publication date |

---

## 🧮 SQL Analysis

SQL queries were used to retrieve, aggregate, and examine video performance data.

### 1. Overall Engagement Metrics

Calculate the total views, likes, dislikes, and number of video records.

```sql
SELECT
    SUM(video_views) AS total_views,
    SUM(likes) AS total_likes,
    SUM(dislikes) AS total_dislikes,
    COUNT(`rank`) AS total_videos
FROM youtube_videos;
```

### 2. Top 10 Most Viewed Videos

Retrieve the ten videos with the highest view counts.

```sql
SELECT
    video,
    likes,
    dislikes,
    video_views,
    `rank`,
    published
FROM youtube_videos
ORDER BY video_views DESC
LIMIT 10;
```

### 3. Video Category Distribution

Calculate the number and percentage of videos in each category.

```sql
SELECT
    category,
    COUNT(category) AS total_videos,
    ROUND(
        COUNT(category) * 100.0 /
        SUM(COUNT(category)) OVER (),
        2
    ) AS percentage
FROM youtube_videos
GROUP BY category
ORDER BY total_videos DESC;
```

### 4. Video View Ranking

Retrieve video rankings based on their total view counts.

```sql
SELECT
    `rank`,
    video_views
FROM youtube_videos
ORDER BY video_views DESC;
```

---

## 📊 Dashboard Preview & Live Access

### 🌐 Interactive Dashboard

Explore the interactive Google Looker Studio report:

**[Open YouTube Trending Video Analytics Dashboard](https://lookerstudio.google.com/reporting/9cf686df-3bfb-49df-8cec-e28011b818c5)**

### 📸 Dashboard Screenshot

<div align="center">
  <img src="visualization/looker_dashboard_screenshot.png" width="850" alt="YouTube Trending Video Analytics Dashboard"/>
  <p><em>Google Looker Studio dashboard preview</em></p>
</div>

---

## 🔍 Key Business Insights

The analysis highlights several patterns in the dataset:

- 🎵 **Category Distribution:** Music represents a significant share of the most popular videos in the dataset.
- 😂 **Audience Engagement:** Entertainment and Comedy categories provide additional perspectives for comparing audience interaction patterns.
- 🌎 **Geographical Distribution:** Channel country information can be used to examine the geographical distribution of popular content.
- ⏳ **Publication Trends:** Publication dates provide a basis for exploring the relationship between video age and popularity.

These findings illustrate how SQL analysis and interactive visualization can help identify patterns in digital content performance.

---

## 🧠 Key Learnings

Through this project, I gained practical experience in:

- Importing structured CSV data into a relational database.
- Defining database columns and data types.
- Writing SQL queries using aggregation, sorting, grouping, and window functions.
- Analyzing video performance and category distribution.
- Building interactive data visualizations with Google Looker Studio.
- Communicating analytical findings through dashboard-based storytelling.

---

## 🚀 Future Improvements

Potential improvements for future development include:

- Implementing an automated data preprocessing pipeline using Python, Pandas, and NumPy.
- Integrating YouTube API data ingestion for more frequent dataset updates.
- Developing predictive models to estimate video performance and view growth.
- Connecting the analysis to a SQL data warehouse such as Google BigQuery.
- Expanding the dashboard with additional engagement and temporal analysis.

---

## 👨‍💻 Author

**Imammul Arif**

📍 Indonesia

🔗 **LinkedIn:** https://linkedin.com/in/imammularif

🔗 **GitHub:** https://github.com/imammularif

🔗 **Project Repository:** https://github.com/imammularif/Most-popular-1000-Youtube-videos

---

*This project was developed as part of my data analytics portfolio to demonstrate practical SQL querying, database management, and business intelligence visualization skills.*
