# Time Series Prediction & Image Compression

Deep Learning assignment work combining **LSTM with attention** for financial time-series forecasting and **convolutional autoencoders** for image compression/reconstruction.

## Repository contents

| File | Description |
|------|-------------|
| `22F_3377_7B_DLP_A_05_Q1,2.ipynb` | Jupyter notebook: Question 1 (stock prediction) and Question 2 (image compression). |
| `22F-3377_7B_DLP_A-05_Q1,2.docx` | Written report / submission for Q1–Q2. |
| `22F-3377_7B_A-05_Q3,4.pdf` | Assignment material or submission for Q3–Q4. |

## Question 1 — Stock price prediction

- **Task:** Predict stock prices using an **LSTM with an attention mechanism**.
- **Data:** Apple (AAPL) daily prices via [yfinance](https://github.com/ranaroussi/yfinance) (example range: 2020–2023 in the notebook).
- **Stack:** PyTorch, NumPy, pandas, scikit-learn; metrics include MSE, MAE, and R².

## Question 2 — Image compression

- **Task:** **Convolutional autoencoder** on image data (encoder bottleneck → latent representation → decoder reconstruction).
- **Ideas covered:** Compression ratio, reconstruction loss, and quality vs. compression trade-offs; optional plots saved from the notebook (e.g. sample images, training curves, reconstruction comparison).

## How to run the notebook

1. Python 3.10+ recommended.
2. Install dependencies (example):

   ```bash
   pip install torch yfinance pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open `22F_3377_7B_DLP_A_05_Q1,2.ipynb` in Jupyter, VS Code, or Google Colab (notebook metadata references Colab + GPU).

## Author

Course submission — DLP Assignment A-05.

## License

Educational / personal academic use unless otherwise specified by your institution.
