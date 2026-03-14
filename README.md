# Will the Customer Accept the Coupon?

## Practical Application 1 — PG Program in AI & Machine Learning (Berkeley / Emeritus)

[View the Jupyter Notebook](./prompt.ipynb)

---

## Overview

This project investigates a real-world dataset from the UCI Machine Learning Repository to answer the question: **Will a driver accept a coupon delivered to their cell phone while driving?**

The dataset was collected via a survey on Amazon Mechanical Turk and describes various driving scenarios (destination, weather, time, passenger type, etc.). Respondents indicated whether they would accept a coupon — "right away", "later before it expires" (both labeled **Y=1**), or "no" (**Y=0**).

Five coupon types are examined:
- Bar
- Coffee House
- Carry Out & Take Away
- Restaurant (< $20)
- Restaurant ($20–$50)

---

## Key Findings

### Overall Acceptance
- Approximately **56.8%** of all coupons in the dataset were accepted (Y=1).
- **Carry Out & Take Away** and **cheap restaurants (< $20)** had the highest acceptance rates (>70%).
- **Bar** coupons had the lowest overall acceptance (~41%).

### Bar Coupon Analysis
- Drivers who visited bars **more than 3 times a month** accepted bar coupons at a much higher rate (~76%) compared to those who went 3 or fewer times (~37%).
- Drivers **over age 25** who go to bars more than once a month accepted bar coupons at ~69% vs ~56% for all others.
- Drivers with **no kid passengers** and occupations outside farming/fishing/forestry showed significantly higher bar coupon acceptance (~71%).
- The combination of: going to bars >1/month AND (no kids + non-widowed, OR under 30, OR frequent cheap restaurant visitors with income <$50K) yielded acceptance rates of **~72%**.

### Coffee House Coupon Analysis (Independent Investigation)
- **Young drivers (21–26)** and those going to coffee houses **1–3 times/month** accepted Coffee House coupons at the highest rates.
- Acceptance was higher when the **weather was sunny** and **time was 10AM or 2PM**.
- Drivers traveling with **friends or partners** accepted coffee house coupons more than those traveling alone or with kids.
- Drivers with **no urgent destination** were more receptive than those heading to work or home.

---

## Recommendations

1. **Target bar coupons** at younger adults (21–30) who already frequent bars, especially when traveling with friends and without children.
2. **Coffee House coupons** perform best mid-morning/afternoon on sunny days — target commuters with no fixed destination.
3. **Carry-out coupons** are broadly accepted and are a safe default for any demographic.
4. Avoid sending **bar coupons** to drivers over 25 with infrequent bar visits or those carrying children.

---

## Repository Structure

```
practical-application-1-coupon-acceptance/
├── prompt.ipynb        # Jupyter Notebook with full analysis
├── data/
│   └── coupons.csv     # UCI dataset
└── README.md           # This file
```

---

## Tools & Libraries
- Python 3
- pandas
- matplotlib
- seaborn
- numpy
