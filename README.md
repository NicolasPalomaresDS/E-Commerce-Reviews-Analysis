# E-Commerce Review Analytics Dashboard

One of the most important challenges in e-commerce is the correct calculation of product ratings. Accurately scoring reviews leads to greater customer satisfaction, increased visibility for sellers, and a smoother shopping experience for buyers. A second key problem is the ordering of product reviews: misleading or poorly ranked comments can directly impact sales and erode trust in the platform.

This project serves as an analytical solution to these challenges, providing a comprehensive dashboard that explores rating patterns, review helpfulness, and voting behavior — turning raw review data into actionable insights for smarter e-commerce decision-making.

🔗 [View Dashboard](https://datastudio.google.com/reporting/131da845-5c64-4bf7-95fd-1a745fa06295)

---

## 📁 Repository Structure

```
├── notebook.ipynb       # ETL process: data cleaning, transformation and feature engineering
├── data/e-commerce-csv  # Raw data
└── data/output.csv      # Processed dataset
```

---

## 🗂️ Dataset

| Column | Description |
|---|---|
| `reviewerID` | User ID |
| `asin` | Product ID |
| `reviewerName` | Username |
| `helpful` | Useful rating |
| `reviewText` | Review content |
| `overall` | Product rating |
| `summary` | Evaluation summary |
| `unixReviewTime` | Evaluation time (Unix timestamp) |
| `reviewTime` | Review time (raw) |
| `day_diff` | Number of days since evaluation |
| `helpful_yes` | Number of times the evaluation was found helpful |
| `total_vote` | Total number of votes given to the rating |