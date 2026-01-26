# Tabu Search Optimization – Traveling Salesman Problem (TSP)

This project applies **Tabu Search**, a memory-guided metaheuristic, to solve a simplified **Traveling Salesman Problem (TSP)** involving five cities. The analysis demonstrates how Tabu Search escapes local optima and improves route efficiency through adaptive memory, aspiration criteria, and strategic neighborhood exploration.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Methodology](#methodology)
- [Key Results](#key-results)
- [Supplementary Documents](#supplementary-documents)
- [How to Run](#how-to-run)
- [Contact](#contact)

---

## Overview

The goal of this project is to demonstrate the effectiveness of **Tabu Search**, a metaheuristic optimization technique introduced by Fred Glover, in solving NP-hard combinatorial problems such as the Traveling Salesman Problem.

Through controlled neighborhood exploration and memory-based constraints, the algorithm avoids cycling and local minima while steadily improving solution quality.

---

## Problem Statement

Given a set of **five cities with known coordinates**, determine the shortest possible round-trip route that:
- Visits each city exactly once
- Returns to the starting city

---

# Baseline vs Optimized Results:
- **Initial Tour Cost:** 114  
- **Best Tour Found:** 84  
- **Overall Improvement:** ~26%

---

## Methodology

- **Optimization Approach:** Tabu Search (Metaheuristic)
- **Neighborhood Operator:** 2‑opt (city segment reversal)
- **Memory Structure:** Tabu List (tenure = 5 iterations)
- **Aspiration Criteria:** Allows tabu moves if they improve the global best solution
- **Stopping Criteria:**  
  - 200 total iterations OR  
  - 30 consecutive iterations without improvement
- **Distance Metric:** Euclidean distance between city coordinates
- **Implementation Language:** Python (code not included; results documented)

📌 *Detailed iteration logs, distance matrices, and cost progression are documented in the project report.*

---

## Key Results

- **Final Optimized Route:** A → B → D → E → C → A  
- **Final Tour Cost:** 84  
- **Key Insight:** Aspiration criteria enabled a tabu override that led to the global optimum
- **Algorithm Behavior:** Rapid early improvements followed by convergence plateau, consistent with Tabu Search behavior

📊 *Cost trends and iteration-level analysis are included in the report.*

---

## Supplementary Documents

📄 **Project Report (PDF)**  
[View Report](https://github.com/KiruthikaRamadoss/Tabu-Search-TSP-Optimization/blob/main/Project%20Report%20-%20Kiruthika_Ramadoss.pdf)

📊 **Project Presentation (PPTX)**  
[View Presentation](https://github.com/KiruthikaRamadoss/Tabu-Search-TSP-Optimization/blob/main/Project%20Presentation%20-%20Kiruthika_Ramadoss.pptx)

---

## How to Run

This project focuses on **algorithmic design and analysis**.  
No executable code is required to review the results.

Please refer to the **Project Report** for:
- Distance matrix
- Iteration logs
- Route improvements
- Algorithm behavior analysis

---

## Contact

For inquiries or collaboration:

- [LinkedIn](https://www.linkedin.com/in/kiruthikaramadoss/)
- [GitHub](https://github.com/KiruthikaRamadoss)
- [Email](mailto:kiruthikaramadoss12@gmail.com)
