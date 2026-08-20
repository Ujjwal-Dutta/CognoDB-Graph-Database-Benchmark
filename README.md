## 📊 Dataset

This benchmark uses a graph dataset containing:

* 👤 **Nodes:** 398,187
* 🔗 **Relationships:** 300,000
* 🧑‍💻 **Node type:** `Person`
* 🔄 **Relationship type:** `FOLLOWS`

The **same dataset and relationship workload** were used across all five graph databases to maintain consistency and ensure a fair comparison:

1. 🟢 CognoDB
2. 🔵 Neo4j
3. 🟠 Memgraph
4. 🟣 ArangoDB
5. 🟡 FalkorDB

# 🚀 CognoDB Graph Database Benchmark

A reproducible performance benchmark comparing **CognoDB, Neo4j, Memgraph,
ArangoDB, and FalkorDB** using a common social-network graph workload.

The benchmark evaluates:

- 📥 Data ingestion
- 🕸️ 1-hop, 2-hop and 3-hop traversal
- 🔎 Point lookup
- ⚡ Indexed lookup
- 📊 Aggregation
- 🔀 Concurrent mixed workloads
- 📈 P50 / P95 latency
- 🚀 Throughput
- 💻 Resource characteristics

The objective is to provide a transparent, workload-specific comparison
under documented experimental conditions.

### 📁 Dataset Files

The dataset used for the benchmark is included in the repository under [`datasets/`](datasets/):

```text
datasets/
├── benchmark_nodes_398187.csv
└── benchmark_relationships_300000.csv
```

* `benchmark_nodes_398187.csv` contains the **398,187 Person nodes**.
* `benchmark_relationships_300000.csv` contains the **300,000 FOLLOWS relationships**.


### 🔬 Reproducibility

The benchmark notebook documents the process used to load and prepare the dataset for each database.

To reproduce the experiments:

1. 📥 Obtain the repository and dataset files.
2. 📓 Open `benchmarks/CognoDB_Benchmark.ipynb`.
3. ⚙️ Install the dependencies listed in `requirements.txt`.
4. 🗄️ Configure the required graph-database connections.
5. ▶️ Execute the benchmark workflow using the same dataset.
6. 📈 Compare the generated results using the files in `results/`.
## 📄 Full Benchmark Report

📘 **[View the Complete Benchmark Report](Reports/CognoDB_Final_Performance_Benchmark_Report.docx)**

### ⚙️ Installation

Clone the repository and install the required Python dependencies:

```bash
git clone https://github.com/Ujjwal-Dutta/CognoDB-Graph-Database-Benchmark.git
cd CognoDB-Graph-Database-Benchmark
pip install -r requirements.txt


Using the same dataset, workload size, and benchmark methodology across all five databases helps maintain consistency in the experimental comparison.

