Neural Network Trading Bot (NNTB)
Overview

This is an early experiment from July 2023, made together with ChatGPT. The goal was a trading bot, but only the prediction part was built: a notebook that trains a neural network (LSTM) on daily Bitcoin prices to predict the next day's price. It does not place any trades.
Prerequisites

The project uses the following libraries:

    Tensorflow (Keras)
    Numpy
    Pandas
    Pandas_ta
    yfinance
    scikit-learn
    Matplotlib

To install these libraries, you can use the following commands:

bash

pip install tensorflow numpy pandas pandas_ta yfinance scikit-learn matplotlib

How to Run the Notebook

Please ensure all the prerequisites are installed before proceeding.

    Clone the repository:

bash

git clone https://github.com/Dayush82/NNTB.git

    Navigate to the project directory:

bash

cd NNTB

    Open and run the NNTB V1.ipynb notebook using Jupyter notebook.

Description

The NNTB uses Keras to create a neural network model trained on financial data. Numpy and Pandas are used for data manipulation and Pandas_ta is used for technical analysis computations.

The notebook downloads daily BTC-USD prices from 2014 to 2023, adds RSI and moving averages, and uses the last 30 days to predict the next day's price. The last 20% of the data is kept for testing.
Disclaimer

NNTB is a simple implementation and is not guaranteed to make profitable trades. Financial trading involves risk, and decisions should not be made based solely on the output of a simple algorithm. Always seek advice from a licensed financial planner before making any trading decisions.
Contributions

Contributions, issues, and feature requests are welcome. Feel free to check the issues page if you want to contribute.
License

This project is MIT licensed.
