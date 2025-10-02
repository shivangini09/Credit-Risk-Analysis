# Credit Risk Analysis using Quantum Amplitude Estimation (QAE) 💹

## Overview
This project explores how **quantum computing** can be applied to **credit risk analysis**.  
Traditional Monte Carlo methods are commonly used to simulate defaults and estimate portfolio losses, but they require extensive computational resources.  
**Quantum Amplitude Estimation (QAE)** offers a potential **quadratic speed-up**, making it a promising alternative for efficiently estimating expected losses and Value at Risk (VaR). ⚡

## Motivation
Credit risk analysis is crucial for financial institutions to assess the likelihood of borrower defaults and potential portfolio losses. Using quantum algorithms, we can:

- 🖥️ Reduce computational effort compared to classical Monte Carlo simulations.
- 📊 Obtain confidence intervals for expected losses.
- 🔬 Explore quantum applications in finance beyond option pricing.

## Approach / Workflow
1. **Classical Benchmark (Optional)**
   - Simulate defaults using Monte Carlo methods. 🎲
   - Estimate expected portfolio losses and generate loss distributions. 📈

2. **Quantum Approach using QAE**
   - Encode default probabilities and portfolio exposure as a **quantum state**. ⚛️
   - Construct a **loss function** as a quantum circuit. 🧩
   - Apply **Quantum Amplitude Estimation (QAE)** to estimate the expected loss. 🎯
   - Generate a confidence interval for the estimated expected loss. 📉

3. **Comparison and Analysis**
   - Compare classical Monte Carlo results with QAE estimates. ⚖️
   - Evaluate accuracy, efficiency, and potential advantages of quantum methods. 🏎️

## Tech Stack
- **Programming Language:** Python 🐍
- **Quantum Computing Framework:** Qiskit
  - `qiskit` – core quantum computing library
  - `qiskit_finance` – for finance applications and encoding distributions
  - `qiskit.algorithms` – for QAE
  - `qiskit.utils` – for simulators and managing quantum instances
- **Classical Libraries:**
  - NumPy – numerical computations 🔢
  - Matplotlib – plotting probability distributions and loss functions 📊
- **Quantum Backend:** Qiskit simulators (Aer) 🖥️

## Expected Outcome
- Efficient estimation of expected portfolio loss using QAE. ⚡
- Confidence intervals for the expected loss, highlighting uncertainty. 📏
- Comparison of classical vs. quantum methods in terms of accuracy and efficiency. 🏁

## Notes
- This project focuses on **simulators**, so a real quantum computer is not required. 💻
- The workflow is adaptable for different portfolios, default probability distributions, and loss functions. 🔄
