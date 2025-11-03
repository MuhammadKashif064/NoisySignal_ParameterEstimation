# SSP Homework Assignment – Exercise 3  
**Signal Parameter Estimation using Least Squares**

This project was developed as part of the SSP (Statistical Signal Processing) coursework.  
It focuses on estimating unknown signal parameters from noisy data using Python and the Least Squares method.

---

## 📘 Overview
The goal of this task is to model a noisy signal of the form:

\[
y[n] = A + Bn + C \sin(\omega n) + w[n]
\]

where \(w[n]\) is white Gaussian noise.  
The model parameters (A, B, C) are estimated using linear regression, and then an additional exponential feature \(\exp(n)\) is added to test model improvement.

---

## 🧩 Steps Performed
1. Generate a synthetic noisy signal using known parameters (A=2, B=3, C=5, ω=0.5).  
2. Build a design matrix \(X = [1, n, \sin(\omega n)]\).  
3. Estimate parameters using the least-squares method (`np.linalg.lstsq`).  
4. Extend the model with an exponential term \(e^n\) and re-fit.  
5. Plot six figures showing comparisons between the noisy, estimated, and extended models.

---

## 📈 Results
- The estimated parameters are close to the true values.  
- Adding the exponential term slightly changes the model fit, demonstrating how new features affect estimation.  
- Six subplots visualize the original and estimated signals for comparison.

---

## 💻 Technologies Used
- **Python 3.10+**  
- **NumPy** – for matrix operations and least squares estimation  
- **Matplotlib** – for plotting and visualizing results

---

## 🧠 Learning Outcome
This exercise helped understand how linear regression can be used for parameter estimation in signal models.  
It also showed that adding nonlinear features (like exponential terms) can improve the model’s flexibility when fitting real-world data.

---

## 🧾 Files
- `exercise3_signal_estimation.py` – main Python code  
- Output figures – plots generated automatically when the code runs  

---

## 👨‍🎓 Author
Kashif  
Master’s Student – [Your Department or University Name]  
(Replace this line with your real details before uploading)

---

## 🏷️ Tags
`Python` `Signal Processing` `Least Squares` `NumPy` `Matplotlib` `SSP` `Homework`

---

## 📌 How to Run
1. Clone or download the repository.  
2. Open the code in Jupyter Notebook or Google Colab.  
3. Run all cells or execute the script.  
4. View the printed estimated parameters and the generated plots.
