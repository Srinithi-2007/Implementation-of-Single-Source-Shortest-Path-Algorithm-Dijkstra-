# Dijkstra's Algorithm – Single-Source Shortest Path

An interactive web-based demonstration of **Dijkstra's Algorithm** for finding the shortest paths from a single source vertex to all other vertices in a weighted graph.

The project is based on the **CS5303 – Design and Analysis of Algorithms (DAA) Lab** implementation of Dijkstra's Algorithm using a **Min-Heap / Priority Queue**.

## 📌 Project Overview

Dijkstra's Algorithm is a greedy algorithm used to find the shortest path between a source vertex and every other vertex in a weighted graph.

This project provides a visual and interactive way to understand how the algorithm works.

Users can:

* Select a source vertex.
* Run Dijkstra's Algorithm.
* View the shortest distance to every vertex.
* View the shortest path from the selected source.
* Visualize the graph and shortest-path tree.
* Study the corresponding Python implementation.
* Understand the algorithm and its complexity.

## 🎯 Objectives

The main objectives of this project are:

1. Implement Dijkstra's Single-Source Shortest Path algorithm.
2. Use a priority queue / Min-Heap approach.
3. Display shortest distances from the source vertex.
4. Reconstruct and display the shortest paths.
5. Provide a visual representation of the graph.
6. Make the Dijkstra algorithm easier to understand through an interactive webpage.

## 🧠 Algorithm Used

### Dijkstra's Algorithm

Given a weighted graph and a source vertex:

1. Initialize the distance of the source as `0`.
2. Initialize the distance of every other vertex as `∞`.
3. Insert the source vertex into a Min-Heap.
4. Extract the vertex having the smallest distance.
5. Examine all its neighboring vertices.
6. Perform **edge relaxation**.
7. If a shorter path is found:

   * Update the distance.
   * Store the previous vertex.
   * Insert the updated distance into the priority queue.
8. Continue until all reachable vertices are processed.
9. Use the `prev` array to reconstruct the shortest paths.

## 📊 Example Graph

The project uses the following adjacency-list representation:

```python
graph = {
    0: [(1, 4), (2, 1)],
    1: [(3, 1)],
    2: [(1, 2), (3, 5)],
    3: [(4, 3)],
    4: [(5, 2)],
    5: []
}
```

The graph contains 6 vertices:

```text
0 → 1 (4)
0 → 2 (1)
2 → 1 (2)
1 → 3 (1)
2 → 3 (5)
3 → 4 (3)
4 → 5 (2)
```

For source vertex `0`, the shortest paths are:

| Vertex | Distance | Shortest Path         |
| -----: | -------: | --------------------- |
|      0 |        0 | 0                     |
|      1 |        3 | 0 → 2 → 1             |
|      2 |        1 | 0 → 2                 |
|      3 |        4 | 0 → 2 → 1 → 3         |
|      4 |        7 | 0 → 2 → 1 → 3 → 4     |
|      5 |        9 | 0 → 2 → 1 → 3 → 4 → 5 |

## 🖥️ Features

### 1. Interactive Source Selection

The user can select any vertex from the dropdown menu as the source.

### 2. Graph Visualization

The webpage displays the graph with:

* Vertices
* Directed edges
* Edge weights
* Shortest-path tree highlighting

### 3. Shortest Path Results

After running the algorithm, the webpage displays:

* Vertex number
* Minimum distance from the source
* Shortest path

### 4. Python Implementation

The webpage also displays the original Python implementation of Dijkstra's Algorithm for educational reference.

### 5. Algorithm Explanation

The webpage contains a step-by-step explanation of the algorithm.

## 🛠️ Technologies Used

* **HTML5** – Webpage structure
* **CSS3** – Styling and responsive layout
* **JavaScript** – Interactive Dijkstra implementation and graph visualization
* **Python** – Reference implementation of Dijkstra's Algorithm

## 📁 Project Structure

```text
dijkstra-project/
│
├── dijkstra_webpage.html
└── README.md
```

## 🚀 How to Run

### Method 1 – Open Directly

1. Download or clone the repository.
2. Locate:

```text
dijkstra_webpage.html
```

3. Double-click the file.
4. It will open in your browser.

No server or installation is required.

### Method 2 – Using VS Code

1. Open the project folder in VS Code.
2. Open `dijkstra_webpage.html`.
3. Use the **Live Server** extension if installed.
4. Open the generated local webpage.

## 🔍 How to Use

1. Open the webpage.
2. Select a source vertex from the dropdown.
3. Click **Run Dijkstra**.
4. The algorithm calculates the shortest paths.
5. View the results in the table.
6. Observe the highlighted shortest-path tree.
7. Select another source vertex and run the algorithm again.

## ⏱️ Complexity Analysis

Using a Min-Heap / Priority Queue:

### Time Complexity

[
O((V + E)\log V)
]

where:

* `V` = number of vertices
* `E` = number of edges

### Space Complexity

[
O(V)
]

The algorithm stores:

* Distance array
* Previous-vertex array
* Visited set
* Priority queue

## ⚠️ Important Limitation

Dijkstra's Algorithm works correctly when all edge weights are **non-negative**.

It should not be used directly for graphs containing negative edge weights.

For graphs with negative weights, algorithms such as **Bellman-Ford** should be considered.

## 📚 Learning Outcomes

After completing this project, students can understand:

* Single-Source Shortest Path problems
* Greedy algorithms
* Priority queues
* Min-Heap concepts
* Edge relaxation
* Distance and predecessor arrays
* Path reconstruction
* Graph representation using adjacency lists
* Time and space complexity analysis

## 🎓 Academic Information

**Subject:** CS5303 – Design and Analysis of Algorithms

**Experiment:** Implementation of Single-Source Shortest Path Algorithm – Dijkstra

**Department:** Computer Science and Engineering

## 👩‍💻 Author

**Srinithi R**

Computer Science and Engineering

## 📄 License

This project is intended for educational and academic purposes.
https://srinithi-2007.github.io/Implementation-of-Single-Source-Shortest-Path-Algorithm-Dijkstra-/
