

![Logo](image.png)

# Quantum Trader

This is a piece of software that aims to predict stock prices using ML models and a popular deep learning framework called PyTorch.

## Future Development 🛣️

Here are some things we aim to continue adding to this project:

- Dynamically changing the sequence length (also known as a look back window)
- Dynamically calculating how much we need to scale the data in order to get the best results
- Using more data such as indicators and incorporating that into our model
- Creating a front end web app to make it easier to interact with the model and see the predictions
- Potentially creating a simple NLP model

## Usage 🛠️

Prerequisites (everything listed below will already be included in Google Colab):

- Jupyter Notebooks
- Python

1. Open the `model.ipynb` file to find the main ML model and click "Run All". Then you will see the predicted price (by default the close price) at the bottom.
2. You can also take a look into `prophet.ipynb` which uses a different library to predict stocks and shows the data in a different way.

⚠️ This software has been deprecated and will no longer receive new updates.

---

MIT License

Copyright (c) 2024-2025 Jinay Patel, Yuvraj Singh

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

Original repo used for the program: https://github.com/Github11200/QuantumTrader
