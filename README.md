# Optimization I – Project 1  
## Conditional Value-at-Risk (CVaR) Portfolio Optimization

**Course Project | Optimization I | MS in Business Analytics**

---

##  Project Overview
This project focuses on portfolio optimization using **Conditional Value-at-Risk (CVaR)** as a risk measure.  
Unlike traditional variance-based approaches, CVaR explicitly models **tail risk**, making it more suitable for risk-averse portfolio construction.

The objective is to construct an optimal portfolio that minimizes downside risk while satisfying investment and feasibility constraints using a linear programming formulation.

---

## Problem Statement
Traditional portfolio optimization methods often fail to capture extreme losses during adverse market conditions.  
This project addresses the problem by:
- Modeling portfolio risk using CVaR
- Optimizing asset allocation under downside risk constraints
- Evaluating portfolio robustness using out-of-sample data

---

##  Data Description
The project uses historical stock return data split across two time periods:

- **2019 Dataset:** Used for model training and optimization  
- **2020 Dataset:** Used for out-of-sample validation  

The datasets consist of daily returns for multiple assets and are provided as CSV files.

---

## Methodology

### CVaR Optimization Framework
- Formulated a **linear programming** model to minimize CVaR
- Used Value-at-Risk (VaR) as an intermediate variable
- Modeled tail losses beyond the VaR threshold

### Constraints
- Full investment constraint (weights sum to 1)
- Non-negativity constraints on asset weights
- Confidence level (β) selection for CVaR estimation

### Evaluation
- Compared in-sample and out-of-sample portfolio performance
- Analyzed sensitivity to different CVaR confidence levels
- Evaluated stability of optimal weights across datasets

---

## Tools & Technologies
- Optimization modeling (Linear Programming)
- Python / R (depending on implementation)
- CSV-based financial datasets
- Numerical optimization solvers

---

## Key Learnings
- CVaR provides stronger protection against extreme losses than variance-based measures
- Optimal portfolios differ significantly when tail risk is explicitly considered
- Out-of-sample testing is critical for validating portfolio robustness
- Optimization results are highly sensitive to confidence level selection

---

## Repository Contents
- **2 CSV Files:** Historical asset return data (2019 & 2020)
- **1 Code File:** CVaR optimization model implementation
- **1 Report (PDF):** Mathematical formulation, analysis, and results

---

## How to Run
1. Load the CSV datasets into the working directory
2. Execute the optimization code file
3. Review output portfolio weights and CVaR metrics
4. Compare in-sample vs out-of-sample performance

---

## Note
This project was completed as part of a graduate-level Optimization course.  
The repository is intended to demonstrate optimization modeling, risk-aware decision-making, and analytical reasoning rather than production deployment.
