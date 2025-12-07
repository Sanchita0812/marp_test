---
marp: true
theme: default
paginate: true
title: Quarterly Earnings Report
description: Interactive financial presentation using Marp
---

<!-- _class: lead -->

# **Q2 Earnings Report**

### Interactive Financial Overview

Prepared by: **Technical Consultant**

📧 **24f2007188@ds.study.iitm.ac.in**

---

## Revenue Snapshot (Markdown Slide)

- **Total Revenue:** \$120M  
- **YoY Growth:** **12%**
- **Net Income:** \$24M
- **EPS:** \$1.32  

---

## Business Units

1. Retail Banking  
2. Corporate Lending  
3. Investment Services  

*All values are illustrative for demo purposes.*

---

## Key KPIs

*(Items will appear incrementally when presenting)*

- Return on Equity (ROE): **15.2%**
- Cost-to-Income Ratio: **49%**
- Non-Performing Assets (NPA): **2.1%**

---

## Risk Engine Code Example

```python
import pandas as pd

def value_at_risk(returns: pd.Series, alpha: float = 0.95):
    """
    Simple historical Value at Risk (VaR) estimate.
    """
    return returns.quantile(1 - alpha)

portfolio_var = value_at_risk(portfolio_returns, alpha=0.99)
print(f"Estimated 99% one-day VaR: {portfolio_var:.2f}")
---

## **Valuation: Net Present Value (NPV)**

We value project cash flows using:

\[
NPV = \sum_{t=1}^{T} \frac{CF_t}{(1+r)^t}
\]

**Where:**

- \(CF_t\): Cash flow at time \(t\)
- \(r\): Discount rate

---

## **Quarterly Valuation Result**

\[
NPV = \$18.4M,\quad r = 8\%
\]

A positive NPV indicates value creation and supports strategic continuation of capital investments.

---

## **Next Steps**

- Deep dive by business unit
- Scenario analysis for H2
- Refinement of risk models

---

## **Thank You!**

### Questions?

📧 **24f2007188@ds.study.iitm.ac.in**

<!-- _class: notes -->

**Speaker Notes:**

- Emphasize that NPV is a standard tool in capital budgeting
- Highlight why a positive NPV supports moving forward
- Connect valuation insights with proposed next steps

---
