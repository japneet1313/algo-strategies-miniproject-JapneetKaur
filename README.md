Algorithm Strategies Mini Project
| Strategy            | Algorithm           | Time Complexity | Space Complexity | Key Characteristics                            | Real-World Use Case                        |
| ------------------- | ------------------- | --------------- | ---------------- | ---------------------------------------------- | ------------------------------------------ |
| Divide & Conquer    | Merge Sort          | O(n log n)      | O(n)             | Recursively divides problem and merges results | Large-scale data sorting, external sorting |
| Greedy              | Fractional Knapsack | O(n log n)      | O(1)             | Makes locally optimal choices                  | Resource allocation, scheduling            |
| Dynamic Programming | 0/1 Knapsack        | O(nW)           | O(nW)            | Stores intermediate results                    | Optimization, budgeting                    |

# Overview

This project demonstrates the implementation and comparison of different algorithmic strategies used in problem-solving.

**Strategies Included**

1.Divide and Conquer (Merge Sort)
2.Brute Force (Bubble Sort)
3.Greedy Algorithm (Activity Selection)
4.Dynamic Programming (0/1 Knapsack)

# Objective
1.Analyze performance
2.Compare scalability
3.Understand real-world usage

# Implemented Algorithms
**Merge Sort (Divide & Conquer)**

Breaks the array into smaller subarrays and merges them in sorted order.

Time Complexity: O(n log n)
Space Complexity: O(n)
**Bubble Sort (Brute Force)**

Compares adjacent elements and swaps them until sorted.

Time Complexity: O(n²)
Space Complexity: O(1)
**Activity Selection (Greedy)**

Selects maximum number of non-overlapping activities.

Strategy: Earliest Finish Time
Time Complexity: O(n log n)
** 0/1 Knapsack (Dynamic Programming)**

Maximizes profit within weight constraints using DP table.

Time Complexity: O(n × W)
Space Complexity: O(n × W)
# Performance Analysis
** Bubble Sort**
1.Execution time increases rapidly
2.Inefficient for large datasets
3.ollows O(n²) growth
**Merge Sort**
1.Execution time increases gradually
2.fficient for large datasets
3.Follows O(n log n)
# Output Screenshots
# Merge Sort
<img width="1273" height="706" src="https://github.com/user-attachments/assets/277e4a40-ca74-4ae2-859c-887d145e9a5b" />
# Sorting Comparison
<img width="1273" height="706" src="https://github.com/user-attachments/assets/a642af45-91b4-4bd5-9f0f-bff173b6f4b6" />
# Greedy (Activity Selection)
<img width="1273" height="706" src="https://github.com/user-attachments/assets/3cf44967-82ab-4f12-8cbb-430bdeae631f" />
# Dynamic Programming (Knapsack)
<img width="1273" height="706" src="https://github.com/user-attachments/assets/b685e9d5-1fc7-4fa3-9a5a-05a87fffeca6" />
# Key Observations

✔ Bubble Sort is inefficient for large datasets
✔ Merge Sort performs significantly better
✔ Performance gap increases with input size
✔ Merge Sort is scalable and practical

# Why the Graph Looks This Way
Bubble Sort
Performs repeated comparisons
Many unnecessary swaps
Quadratic growth
Merge Sort
Recursive division
Efficient merging
Reduced complexity
# How to Run
pip install matplotlib
python algo_project.py
# Environment Setup
python -m venv .venv
.venv\Scripts\activate
pip install matplotlib numpy memory_profiler jupyterlab
📓 Jupyter Notebook

# Includes:

Input
Logic
Output
Complexity
Graphs
# Profiling & Visualization
Time measured using time module
Graphs using matplotlib
Memory analysis using memory_profiler
👩‍💻 Author

Japneet Kaur
B.Sc. (Hons) Computer Science
K.R. Mangalam University
