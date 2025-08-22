# Nifty 50 Price Forecasting Using ARIMA Model

### Project Overview
This project utilizes the ARIMA (AutoRegressive Integrated Moving Average) model to forecast the Nifty 50 stock index prices. The primary objective is to showcase the application of ARIMA, a sophisticated statistical method, in predicting future stock prices based on historical data. This serves as a crucial tool for financial analysis and strategic decision-making in financial markets.

### Key Features
- **Data Collection**: Fetches historical Nifty 50 price data from Yahoo Finance using the `yfinance` library.
- **Data Preprocessing**: Ensures data quality by checking for missing values, handling outliers, and ensuring the data is stationary before modeling.
- **ARIMA Modeling**: Utilizes the `auto_arima` function from the `pmdarima` library to automatically determine the optimal ARIMA model parameters (p, d, q).
- **Forecasting & Strategy**: Implements a simple trading strategy based on the model's predictions: buy if the next day's predicted price is higher, and sell otherwise.
- **Performance Evaluation**: Benchmarks the strategy's performance against a traditional buy-and-hold approach using metrics like cumulative returns, maximum drawdown, and the Sharpe ratio.

### Files in the Repository
- `nifty50_price_forecasting_arima.ipynb`: The main Jupyter Notebook containing all the code, analysis, and visualizations for this project.
- `requirements.txt`: A list of the Python dependencies required to run the notebook.

### Setup Instructions
To set up the project on your local machine, please follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Create a virtual environment (optional but recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### How to Use
Once the setup is complete, you can run the analysis by opening and executing the Jupyter Notebook:
1.  Launch Jupyter Notebook or JupyterLab.
2.  Open `nifty50_price_forecasting_arima.ipynb`.
3.  Run the cells sequentially to see the data loading, modeling, and performance analysis steps.

### Results
The traditional market approach (buy-and-hold) yielded a return of **19.5%** with a drawdown of **7%**. In contrast, our ARIMA-based strategy achieved a **22%** return with a lower drawdown of only **5%** and a Sharpe ratio exceeding **2.0**. This demonstrates the efficacy of the ARIMA model in enhancing return profiles under the specified market conditions.

### Conclusion
The ARIMA model proved to be a potent tool in forecasting financial markets, offering improved predictive accuracy over several traditional statistical models. This project underscores the potential of ARIMA models in developing advanced trading strategies that can outperform standard market approaches.

### Contact Information
- **Name**: Yashraj Singh
- **Email**: [yashrajm320@gmail.com](mailto:yashrajm320@gmail.com)
- **LinkedIn**: [Yashraj Singh](https://www.linkedin.com/in/yashraj-singh-7030a796)
