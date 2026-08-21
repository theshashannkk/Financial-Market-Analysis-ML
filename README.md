<div align="center">

# 📈 Financial Market Analysis & Machine Learning Signal Bot

### Intelligent Financial Market Forecasting using Machine Learning, Technical Analysis & Telegram Automation

<p align="center">

![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red?style=for-the-badge&logo=streamlit)
![XGBoost](https://img.shields.io/badge/XGBoost-Ensemble-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

</p>

An end-to-end Machine Learning application that automatically collects financial market data, performs technical analysis, predicts future price movements using ensemble regression models, and delivers intelligent trading insights through **StockScope_MLBot**, an automated Telegram Bot.

</div>

---

# 📚 Table of Contents

- [📌 Project Overview](#-project-overview)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture](#️-system-architecture)
- [🛠️ Technology Stack](#️-technology-stack)
- [📁 Project Structure](#-project-structure)
- [⚙️ How It Works](#️-how-it-works)
- [🚀 Installation & Usage](#-installation--usage)
- [📸 Dashboard Preview](#-dashboard-preview)
- [🤖 Telegram Bot Integration](#-telegram-bot-integration)
- [🔮 Future Enhancements](#-future-enhancements)
- [👨‍💻 Author](#-author)
- [📄 License](#-license)

---

# 📌 Project Overview

Financial Market Analysis & Machine Learning Signal Bot is a production-style machine learning application that automates financial market analysis using historical stock market data and technical indicators.

The application retrieves live market data from **Yahoo Finance (yFinance)**, performs data preprocessing and feature engineering, trains ensemble machine learning models, predicts future market movements, and automatically sends trading insights through **StockScope_MLBot**, the project's Telegram Bot.

This project demonstrates practical implementation of:

- Financial Data Engineering
- Feature Engineering
- Machine Learning
- Technical Analysis
- Ensemble Regression
- Real-Time Automation
- Telegram Bot Integration

---

# ✨ Key Features

- 📊 Live Market Dashboard
- 🤖 Machine Learning Price Prediction
- 📈 Support & Resistance Detection
- 📉 RSI-Based Technical Analysis
- 🔔 Telegram Bot Alerts (StockScope_MLBot)
- 📅 Historical Market Analysis
- 📊 Confidence Score Prediction
- 🔄 Live Market Data Refresh
- ☁️ Cloud Deployment Ready
- 🚀 Modular Production-Style Architecture

---

# 🏗️ System Architecture

```text
Yahoo Finance API
        │
        ▼
Data Collection
        │
        ▼
Data Cleaning & Preprocessing
        │
        ▼
Feature Engineering
        │
        ▼
Technical Indicators
(RSI • EMA • SMA • Support • Resistance)
        │
        ▼
Machine Learning Models
(Random Forest • XGBoost • SVR • Gradient Boosting)
        │
        ▼
Prediction Engine
        │
        ▼
Confidence Score
        │
   ┌────┴────┐
   ▼         ▼
Dashboard   StockScope_MLBot
```

---

# 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming | Python 3.12.10 |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Financial Data | yFinance |
| Dashboard | Streamlit |
| Visualization | Matplotlib |
| Notifications | Telegram Bot API |
| Version Control | Git & GitHub |

---
# 📁 Project Structure

```text
Financial-Market-Analysis-ML
│
├── demo_predictions.png
├── demo_telegram.png
├── demo_history.png
├── mainpipeline.py
├── requirements.txt
└── README.md
```

### 📄 File Description

| File | Description |
|------|-------------|
| `mainpipeline.py` | Main application responsible for data collection, preprocessing, feature engineering, model training, prediction generation, and Telegram Bot integration. |
| `requirements.txt` | Contains all required Python libraries and dependencies. |
| `README.md` | Complete project documentation and setup guide. |
| `demo_predictions.png` | Screenshot of the prediction dashboard. |
| `demo_telegram.png` | Screenshot of the Telegram Bot configuration page. |
| `demo_history.png` | Screenshot of the historical market dashboard. |

---

# ⚙️ How It Works

The application follows a complete end-to-end Machine Learning workflow.

### Step 1 — Data Collection

Historical stock market data is collected dynamically using the **Yahoo Finance (yFinance)** API.

The retrieved dataset contains:

- Open Price
- High Price
- Low Price
- Close Price
- Trading Volume

---

### Step 2 — Data Preprocessing

The collected dataset is cleaned before model training.

Operations performed include:

- Missing value handling
- Date formatting
- Duplicate removal
- Data validation
- Feature normalization

---

### Step 3 — Feature Engineering

Technical indicators are generated from historical market data.

Generated features include:

- Relative Strength Index (RSI)
- Moving Average (MA)
- Exponential Moving Average (EMA)
- Support Levels
- Resistance Levels
- Market Trend
- Volatility

---

### Step 4 — Machine Learning Prediction

Multiple ensemble regression models are trained to improve prediction accuracy.

The prediction engine generates:

- Predicted Closing Price
- Market Trend
- Confidence Score
- Support Level
- Resistance Level

---

### Step 5 — Telegram Notification

After prediction generation, **StockScope_MLBot** automatically delivers the market insights directly to Telegram.

Users receive:

- 📈 Market Prediction
- 📊 Confidence Score
- 📉 Buy/Sell Trend
- 🎯 Support & Resistance
- 🚨 Breakout Alerts

---

# 🚀 Installation & Usage

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/theshashannkk/Financial-Market-Analysis-ML.git

cd Financial-Market-Analysis-ML
```

---

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3️⃣ Configure Telegram Bot

Create a Telegram Bot using **@BotFather** and configure the credentials for **StockScope_MLBot**.

```bash
TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN
```

---

## 4️⃣ Run the Project

```bash
python mainpipeline.py
```

The application automatically:

- Fetches live financial market data
- Performs feature engineering
- Trains Machine Learning models
- Predicts future market movements
- Launches the dashboard
- Sends Telegram Bot notifications

---

# 📸 Dashboard Preview

## 📊 Prediction Dashboard

The prediction dashboard displays today's market prediction, confidence score, support & resistance levels, and recent prediction history.

<p align="center">
<img src="demo_predictions.png" alt="Prediction Dashboard" width="100%">
</p>

---

## 🤖 Telegram Bot (StockScope_MLBot)

Configure **StockScope_MLBot** to receive automated market predictions, confidence scores, support & resistance levels, and technical analysis directly on Telegram.

<p align="center">
<img src="demo_telegram.png" alt="Telegram Bot" width="100%">
</p>

---

## 📈 Historical Market Dashboard

Analyse previous market performance using historical Open, High, Low, Close, and Volume data.

<p align="center">
<img src="demo_history.png" alt="Historical Dashboard" width="100%">
</p>

---
# 🤖 Machine Learning Models

The prediction engine leverages multiple supervised Machine Learning regression algorithms to improve forecasting accuracy and model robustness.

| Model | Purpose |
|--------|---------|
| 🌲 Random Forest Regressor | Captures complex non-linear relationships and improves prediction stability. |
| 🚀 XGBoost Regressor | High-performance gradient boosting model for accurate market forecasting. |
| 📈 Gradient Boosting Regressor | Sequentially minimizes prediction errors by combining weak learners. |
| 📉 Support Vector Regressor (SVR) | Learns non-linear market patterns using kernel-based regression. |

The final prediction is generated after evaluating model outputs and calculating a confidence score.

---

# 📊 Technical Indicators

The project generates multiple technical indicators that help the Machine Learning models understand market behaviour.

| Indicator | Description |
|-----------|-------------|
| 📈 RSI (Relative Strength Index) | Detects overbought and oversold market conditions. |
| 📉 Moving Average (MA) | Identifies overall market direction. |
| 📊 Exponential Moving Average (EMA) | Gives greater importance to recent price movements. |
| 🎯 Support Level | Identifies potential buying zones. |
| 🚧 Resistance Level | Identifies potential selling zones. |
| 📦 Volume Analysis | Measures market participation and strength. |
| 📈 Trend Analysis | Determines Bullish, Bearish, or Sideways market conditions. |
| 🤖 Confidence Score | Indicates the reliability of the generated prediction. |

---

# 🤖 Telegram Bot Integration

The project integrates with the **Telegram Bot API** through **StockScope_MLBot** to provide automated market insights directly to users.

### Features

- 📈 Daily Market Predictions
- 📊 Confidence Score
- 📉 Buy / Sell Trend Signals
- 🎯 Support & Resistance Alerts
- 🚨 Breakout Notifications
- 📬 Interactive Telegram Commands

---

# 🔮 Future Enhancements

Future improvements planned for this project include:

- 🧠 LSTM-based Deep Learning forecasting
- 📈 ARIMA time-series prediction
- ☁️ AWS Cloud Deployment (EC2, S3 & Lambda)
- 🐳 Docker containerisation
- 🗄️ PostgreSQL database integration
- 📡 Real-time WebSocket market streaming
- 🌐 REST API development
- 📊 Portfolio performance tracking
- 🔄 Automated model retraining pipeline
- 📱 Mobile-friendly dashboard

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.

---

# 💡 Conclusion

Financial Market Analysis & Machine Learning Signal Bot demonstrates an end-to-end workflow for financial data engineering and predictive analytics.

The project combines:

- Financial Data Engineering
- Feature Engineering
- Technical Analysis
- Ensemble Machine Learning
- Streamlit Dashboard
- Telegram Bot Automation

to build a production-style solution for intelligent market forecasting.

---

# 👨‍💻 Author

## Shashank Shekhar

**Aspiring Data Analyst | Machine Learning Enthusiast | Python Developer**

### 📫 Connect with Me

- 🐙 **GitHub:** https://github.com/theshashannkk
- 💼 **LinkedIn:** https://www.linkedin.com/in/theshashannkk 
- 📧 **Email:** [theshashannkk@gmail.com](mailto:theshashannkk@gmail.com)

---

<div align="center">

### ⭐ If you found this project useful, please consider giving it a Star!

Thank you for visiting this repository.

**Happy Coding! 🚀**

</div>
