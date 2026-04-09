# CSL7110 Assignment 4 - Clustering and PageRank

**Roll Number:** M25CSA020  
**Course:** CSL7110  

---

## Overview
This assignment covers three parts:
- Part 1: Clustering (Farthest First + KMeans++)
- Part 2: Web Search (Inverted Index)
- Part 3: PageRank on Spark

---

## Part 1: Clustering
- Implemented `kcenter(P,k)` using Farthest First Traversal
- Implemented `kmeansPP(P,k)` using KMeans++ algorithm
- Dataset: UCI Spambase (4601 points, 58 dimensions)
- Both algorithms run in O(|P|×k) time

## Part 2: Web Search
- Built a complete Inverted Index search engine
- Implemented: MySet, MyHashTable, Position, WordEntry, PageIndex, PageEntry, InvertedPageIndex, SearchEngine

## Part 3: PageRank on Spark
- Implemented iterative PageRank on Apache Spark RDD
- Parameters: β=0.8, 40 iterations, 1000 nodes
- Top 5 nodes: 487, 433, 614, 116, 738
- Bottom 5 nodes: 303, 96, 21, 622, 13

---

## Files
- `CSL7110_Assignment_4.ipynb` - Main Jupyter notebook

---

## How to Run
1. Open in Google Colab or Jupyter
2. Run all cells in order
