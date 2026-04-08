# CSL7110 - Assignment 4: Clustering and PageRank

**Name:** Rahul Agarwal
**Roll No:** M25DE1040

## Structure

```
.
├── CSL7110_Assignment4.ipynb          # main notebook with all 3 parts
├── M25DE1040_CSL7110_Assignment4.pdf  # report
├── Assignment 4- datasets/
│   ├── Q1- UCI Spam clustering/       # spambase dataset (4601 points, 57 features)
│   ├── Q2- webSearch/                 # webpages, actions.txt, answers.txt
│   └── Q3- PageRank/                  # small.txt and whole.txt graphs
└── README.md
```

## Parts

### Part 1 - Clustering
- Farthest-First Traversal (k-center) and K-Means++ on the UCI Spam dataset
- 4 functions: `readVectorsSeq`, `kcenter`, `kmeansPP`, `kmeansObj`
- Both run in O(|P| x k) using incremental min-distance array

### Part 2 - Web Search (Inverted Index)
- Builds an inverted index over a set of webpages
- Classes: MySet, Position, WordEntry, PageIndex, PageEntry, MyHashTable, InvertedPageIndex, SearchEngine
- Handles stop words, punctuation, plural normalization
- All 11 queries from actions.txt match answers.txt

### Part 3 - PageRank on Spark
- Iterative PageRank with beta=0.8, 40 iterations
- Small graph validation: top score = 0.036 (matches expected)
- Whole graph (1000 nodes): top 5 and bottom 5 reported

## How to Run

Needs Python 3.10+, Java 17, and PySpark.

```bash
pip install pyspark numpy
```

Open `CSL7110_Assignment4.ipynb` in Jupyter and run all cells. Make sure `JAVA_HOME` is set to your Java 17 path.