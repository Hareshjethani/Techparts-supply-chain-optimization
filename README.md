# Supply Chain Optimization System

### TechParts Inc. – Electronic Manufacturer

## 📌 Project Overview

TechParts Inc. is a mid-sized electronic components manufacturer operating **10 production facilities** and **10 regional warehouses** across the United States.
This project develops a **data-driven Supply Chain Optimization System** using **Operations Research techniques** to address production inefficiencies, poor task allocation, and high transportation costs.

The system integrates:

* **Linear Programming (LP)**
* **Assignment Problem (Hungarian Algorithm)**
* **Transportation Problem (VAM + LP)**

All data used in this project is **realistically simulated** based on electronics manufacturing and logistics standards.

---

## 🚩 Problem Statement

TechParts Inc. faces three major challenges:

### 1️⃣ Inefficient Production Allocation

* Manual resource allocation leads to **15–25% lower profits**
* Poor utilization of labor, materials, and machine capacity

### 2️⃣ Suboptimal Task Assignment

* 10 specialized tasks assigned manually to 10 workers
* Completion time inflated by **20–30%**
* Current: ~65 hrs → Optimal: **49 hrs**

### 3️⃣ High Distribution Costs

* Ad-hoc shipping routes increase logistics cost
* Current cost: **$45,500**
* Optimized cost: **$40,080**

📉 **Estimated annual loss:** $2–3 million
📈 **Goal:** Optimize decisions using mathematical optimization.

---

## 🧮 Mathematical Formulation

### 🔹 Data Simulation Methodology

* Product margins, worker-task times, and shipping costs are simulated
* Meets requirements of **≥10 decision variables** and **≥10 constraints** per problem

---

### 🔹 Linear Programming (Production Optimization)

**Objective:** Maximize Profit

[
Z = 50x₁ + 80x₂ + 60x₃ + 70x₄ + 55x₅ + 90x₆ + 75x₇ + 85x₈ + 95x₉ + 65x₁₀
]

**Constraints:**

* 10 resource constraints (labor, raw material, machine time, etc.)
* 10 market demand limits
* Non-negativity

**Solver:**

* `scipy.optimize.linprog` (HiGHS – Simplex / Interior Point)
* Sensitivity analysis (slack & shadow prices included)

---

### 🔹 Assignment Problem (Task Allocation)

**Objective:** Minimize total completion time

[
\text{Min } Z = \sum \sum c_{ij} x_{ij}
]

**Constraints:**

* Each worker assigned exactly one task
* Each task assigned exactly one worker
* Binary decision variables

**Solver:**

* Hungarian Algorithm (`scipy.optimize.linear_sum_assignment`)

---

### 🔹 Transportation Problem (Distribution Optimization)

**Objective:** Minimize shipping cost

[
\text{Min } Z = \sum \sum c_{ij} x_{ij}
]

**Details:**

* 10 factories → 10 warehouses
* Total supply = Total demand = **5,600 units**
* Cost range: **$5–$24/unit** (GPS-based distances)

**Solvers:**

* Vogel’s Approximation Method (Initial solution)
* Linear Programming (Optimal solution)

---

## 📊 Results

### ✅ Linear Programming Results

* **Maximum Profit:** `$93,326`
* Only **5 out of 10 products** selected (C, D, E, G, I)
* Products C, E, G, I operate at **100% market capacity**
* Product I yields the highest total profit

---
<img width="698" height="423" alt="image" src="https://github.com/user-attachments/assets/35a8af49-46ff-49ed-836d-eb6463bb6904" />
<img width="692" height="474" alt="image" src="https://github.com/user-attachments/assets/25e3a942-9927-45b3-9a4a-a13a5dbb0cb1" />



### ✅ Assignment Problem Results

* **Optimal Completion Time:** `49.0 hours`
* Average task time: `4.9 hours`
* Time range: `3.0 – 6.0 hours`
* Achieved using Hungarian Algorithm

---
<img width="784" height="506" alt="image" src="https://github.com/user-attachments/assets/8b416046-c36d-4f10-88eb-2c41188dddeb" />
<img width="819" height="521" alt="image" src="https://github.com/user-attachments/assets/70c9985d-26ec-416f-b5d9-206cbab6aa24" />



### ✅ Transportation Problem Results

* **Minimum Cost:** `$40,080`
* Random allocation estimate: `$48,000`
* Greedy approach estimate: `$42,500`
* **Savings per cycle:** `$2,420 – $7,920`

---
<img width="821" height="545" alt="image" src="https://github.com/user-attachments/assets/9ea95589-909c-4865-8017-816b35d62bc1" />
<img width="840" height="547" alt="image" src="https://github.com/user-attachments/assets/11aee7bb-dcbb-46b7-900d-d630923c6dc5" />


## ⚡ System Performance

| Module                 | Solve Time                  |
| ---------------------- | --------------------------- |
| Linear Programming     | 0.08 sec                    |
| Assignment Problem     | 0.02 sec                    |
| Transportation Problem | 0.05 sec                    |
| API Response Time      | <160 ms                     |
| Scalability            | Tested up to 50×50 matrices |

---

## 🧑‍💻 Technologies Used

* **Python**
* **NumPy**
* **SciPy**
* **Pandas**
* **Matplotlib (Visualization)**
* **Operations Research Algorithms**

---

## 📂 Project Structure

```
├── data/
│   ├── simulated_inputs.csv
├── lp_optimization.py
├── assignment_problem.py
├── transportation_problem.py
├── results/
│   ├── reports
│   └── plots
├── README.md
└── requirements.txt
```

---

## 🎯 Conclusion

This project demonstrates how **Operations Research techniques** can significantly improve supply chain efficiency. By optimizing production planning, workforce allocation, and logistics distribution, TechParts Inc. achieves:

* Higher profitability
* Reduced operational costs
* Faster task completion
* Scalable decision-making framework

---

## 📌 Author

**TechParts Supply Chain Optimization System**
Academic / Industrial Optimization Project

