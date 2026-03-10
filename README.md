# Markov Model for Cost-Effectiveness Analysis

This project implements a cohort-based Markov model in Microsoft Excel to evaluate the cost-effectiveness of two treatment strategies (Drug A vs Drug B).

The model estimates lifetime costs, health outcomes (QALYs), and the incremental cost-effectiveness ratio (ICER).

---

## Model Overview

Population: 1000 patients  
Time horizon: 5 cycles  

Health states include disease progression stages and death.

The model calculates:

• Total lifetime costs  
• Quality-adjusted life years (QALYs)  
• Incremental cost-effectiveness ratio (ICER)  
• Net monetary benefit (NMB)

---

## Markov Model Structure

![Markov Model](figures/markov_model_structure.png)

---

## Cost-Effectiveness Plane

Results of probabilistic sensitivity analysis are shown below.

![Cost Effectiveness Plane](figures/cost_effectiveness_plane.png)

---

## Key Results

| Metric | Value |
|------|------|
Total Cost Drug A | €8,398,943  
Total Cost Drug B | €9,250,568  
Total QALYs Drug A | 6317  
Total QALYs Drug B | 7416  

Incremental Cost:

€851,624

Incremental QALYs:

1099

ICER:

$775 per QALY

Willingness-to-Pay Threshold:

$70,000 per QALY

The intervention appears **cost-effective under the assumed threshold**.

---

## Methods

The model applies a cohort Markov simulation with transition probabilities between health states over multiple cycles.

Uncertainty is assessed through probabilistic sensitivity analysis.

---

## Repository Structure



```
Markov-model-health-economics
│
├── models
│   └──  Excel Markov model
│
├── figures
│   ├── visualizations and diagrams
│   └── explain.py
│
├── reports
│   ├── model explanation
│
├── results
│   ├── summary outputs
│  
│
└── README.md
```


---

## Tools

• Microsoft Excel  
• Health economic modeling  
• Probabilistic sensitivity analysis  

---

## Author

Olga Karachyntseva  
Health Economics | Healthcare Data Science