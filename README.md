# 🚗 AI Sales Intelligence Dashboard

## Overview
AI Sales Intelligence Dashboard is an end-to-end Generative AI project built using **Python, Pandas, Streamlit, and Google Gemini API**. It analyzes a real-world vehicle sales dataset, calculates key business KPIs, visualizes insights, and generates AI-powered executive summaries and recommendations.

---

## Features

- 📊 KPI Dashboard
  - Total Revenue
  - Total Vehicles Sold
  - Average Selling Price
  - Total Brands
  - Total Sellers
- 📈 Top 10 Brands by Revenue chart
- 🤖 AI-generated:
  - Executive Summary
  - Business Insights
  - Business Recommendations
- 🌐 Interactive Streamlit web application

---

## Tech Stack

- Python
- Pandas
- Streamlit
- Google Gemini API (`google-genai`)
- Matplotlib

---

## Project Workflow

1. Load the dataset
2. Explore and clean data
3. Calculate business KPIs
4. Create visualizations
5. Send KPI summary to Gemini
6. Display AI-generated insights
7. Present everything in a Streamlit dashboard

---

## Folder Structure

```text
AI Sales Intelligence Dashboard/
│
├── app.py
├── car_prices.csv
├── requirements.txt
├── README.md
└── screenshots/
```

## Installation

```bash
pip install -r requirements.txt
streamlit run app.py
```

## API Key

Create your own Google Gemini API key and configure it before running the application.
Do **not** commit your personal API key to GitHub.

## Future Enhancements

- Upload custom CSV files
- Additional dashboards
- Download AI reports
- Cloud deployment
- RAG integration

## Author

Developed as a portfolio project demonstrating Business Intelligence + Generative AI integration.
