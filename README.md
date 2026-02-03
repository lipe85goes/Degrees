# Degrees of Separation

This project was developed as part of **Harvard's CS50 Introduction to Artificial Intelligence with Python**.

## 🎯 Objective
The goal of this project is to find the shortest path between any two actors by identifying a chain of movies that connects them. For example, if Emma Watson and Jennifer Lawrence are the inputs, the program finds the fewest number of movies linking them together.

## 🧠 How it Works
The program treats the IMDb data as a **graph problem**:
* **Nodes**: Represent people (actors/actresses).
* **Edges**: Represent movies that two people starred in together.
* **Algorithm**: It implements **Breadth-First Search (BFS)**. Since BFS explores all neighbors at the current depth before moving deeper, it is guaranteed to find the *shortest* path between the source and the target.



## 🛠️ Features
- Loads large-scale CSV datasets containing thousands of actors and movies.
- Efficiently handles search queries even with missing connections (returning "Not connected").
- Utilizes custom `Node`, `StackFrontier`, and `QueueFrontier` classes to manage the search space.

## 🚀 How to Run
1. Ensure you have Python installed.
2. Clone this repository.
3. Run the following command in your terminal:
   ```bash
   python degrees.py large
