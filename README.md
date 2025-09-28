# Time Series Analysis of Stock Closing Data

This project performs **time series analysis and forecasting** on the closing price of the **S&P 500 index** using multiple statistical and smoothing models. 
The objective is to evaluate various forecasting approaches and identify the model with the **best fit and efficiency**.

## 📌 Project Overview
The notebook explores different methods for time series forecasting:
- Naive Forecast
- Simple Moving Average (SMA)
- Weighted Moving Average (WMA)
- Simple Exponential Smoothing (SES)
- Double Exponential Smoothing (DES)
- Triple Exponential Smoothing (TES / Holt-Winters)
- ARIMA (1,1,1)

Each model was evaluated using error metrics (**MSE, RMSE, MAPE**) and diagnostic plots (**ACF, PACF, residual checks**).

---

## 📊 Dataset
- Stock: **S&P 500 Index (GSPC)**
- Source: [Yahoo Finance](https://finance.yahoo.com/)
- Frequency: **Weekly closing prices**
- Period: Multiple years of historical data

---

## ⚙️ Installation & Requirements

Clone the repository:
```bash
git clone https://github.com/yourusername/stock-time-series-analysis.git
cd stock-time-series-analysis
```

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## 🚀 Usage

Run the Jupyter Notebook to reproduce the analysis:
```bash
jupyter notebook Stock_Data.ipynb
```

---

## 📈 Results & Best Model

- **Naive Forecast / Moving Averages**: Simple baselines, weak trend capture.  
- **SES & DES**: Improved results but limited handling of seasonality.  
- **TES (Holt-Winters)**: Strong performance with trend + seasonality captured.  
- **ARIMA(1,1,1)**: Competitive fit but residual issues (non-normality, heteroskedasticity).  

✅ **Best Model**: **Triple Exponential Smoothing (TES)**  
- Provided lowest error metrics.  
- Captured weekly seasonality effectively.  
- Produced stable and interpretable forecasts.  

---

## 📌 Future Work
- Explore **SARIMA / Seasonal ARIMA** for enhanced seasonality handling.  
- Apply **GARCH / ARCH models** for volatility modeling.  
- Compare with **Machine Learning approaches** (LSTM, Random Forest, XGBoost).  

---

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

