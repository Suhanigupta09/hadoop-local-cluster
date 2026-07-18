# Local Hadoop Cluster (Docker)

Multi-node **Hadoop 3.3.6** cluster for local development and labs.

## Setup guide

**Start here:** [HADOOP-STUDENT-GUIDE.md](./HADOOP-STUDENT-GUIDE.md)

Step-by-step setup for Mac, Windows, and Linux — prerequisites, start, verify, HDFS commands, MapReduce exercises, troubleshooting.

## Hands-on guide (Jupyter)

**Notebook:** [Hadoop-Local-Cluster-Guide.ipynb](./Hadoop-Local-Cluster-Guide.ipynb)

ShopStream e-commerce walkthrough — all 7 containers, HDFS uploads, MapReduce on reviews, AWS mapping. Sample data in `data/ecommerce/`.

## Quick start

```bash
git clone https://github.com/manangupta12/aws-data-engineering-course.git
cd aws-data-engineering-course/hadoop-local-docker

docker pull neshkeev/hadoop:3.3.6-jdk-11
docker compose up -d
docker compose ps
```# 🐘 Hadoop Local Cluster using Docker

![Hadoop](https://img.shields.io/badge/Hadoop-3.3.6-yellow?logo=apachehadoop)
![Docker](https://img.shields.io/badge/Docker-Containers-blue?logo=docker)
![HDFS](https://img.shields.io/badge/HDFS-Distributed%20Storage-success)
![YARN](https://img.shields.io/badge/YARN-Resource%20Manager-orange)
![MapReduce](https://img.shields.io/badge/MapReduce-Batch%20Processing-red)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📌 Project Overview

This project demonstrates how to build and run a **multi-node Hadoop Local Cluster** using **Docker**. The cluster includes HDFS, YARN, MapReduce, History Server, and Proxy Server to simulate a real distributed data processing environment.

A fictional e-commerce company **ShopStream** is used as the example dataset. Orders, product reviews, and clickstream data are stored in HDFS and processed using Hadoop MapReduce jobs.

The project covers the complete Hadoop workflow:

- Setting up a Hadoop cluster using Docker
- Uploading datasets into HDFS
- Managing distributed storage
- Running MapReduce jobs
- Monitoring jobs using YARN
- Viewing completed jobs in the History Server

This project helped me understand how Hadoop components work together to process large-scale batch data efficiently.

---

# 🏗️ Hadoop Architecture

```

                     Client
                        │
                        ▼
               +----------------+
               |   NameNode     |
               |  (HDFS Master) |
               +----------------+
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
 +---------------+ +---------------+ +---------------+
 |  DataNode 1   | |  DataNode 2   | |  DataNode 3   |
 +---------------+ +---------------+ +---------------+

                        │
                        ▼

               +------------------+
               | ResourceManager  |
               +------------------+
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
 +---------------+ +---------------+ +---------------+
 | NodeManager 1 | | NodeManager 2 | | NodeManager 3 |
 +---------------+ +---------------+ +---------------+

                        │
                        ▼
                  MapReduce Jobs

```

---

# 📌 Hadoop Components Used

| Component | Purpose |
|-----------|---------|
| HDFS | Distributed file storage |
| NameNode | Stores HDFS metadata |
| DataNode | Stores file blocks |
| YARN | Resource management and job scheduling |
| ResourceManager | Assigns resources to jobs |
| NodeManager | Executes tasks on worker nodes |
| MapReduce | Batch data processing framework |
| History Server | Displays completed job history |
| Proxy Server | Provides access to running applications |

---

Full commands with explanations: [HADOOP-STUDENT-GUIDE.md](./HADOOP-STUDENT-GUIDE.md)

## Web UIs

| Service | URL |
|---------|-----|
| HDFS NameNode | http://localhost:9870 |
| YARN ResourceManager | http://localhost:8088 |
| MapReduce History | http://localhost:19888 |

HDFS RPC on host port **9900** (internal `namenode:9000`).

## Cluster services

| Container | Role |
|-----------|------|
| `namenode` | HDFS NameNode |
| `worker-1`, `worker-2`, `worker-3` | HDFS DataNode + YARN NodeManager |
| `resourcemanager` | YARN scheduler |
| `historyserver` | Job history |
| `proxyserver` | YARN app proxy |

Image: [neshkeev/hadoop:3.3.6-jdk-11](https://hub.docker.com/r/neshkeev/hadoop) (amd64 + arm64).

## Stop / reset

```bash
docker compose down           # stop
docker compose down -v        # stop + wipe HDFS
```

## Run the guide notebook

```bash
cd hadoop-local-docker
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements-notebook.txt
jupyter notebook Hadoop-Local-Cluster-Guide.ipynb
```

Ensure the Hadoop cluster is running first (`docker compose up -d` — see [HADOOP-STUDENT-GUIDE.md](./HADOOP-STUDENT-GUIDE.md)).

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Docker | Containerized Hadoop Cluster |
| Apache Hadoop 3.3.6 | Distributed Data Processing |
| HDFS | Distributed File Storage |
| YARN | Resource Management |
| MapReduce | Batch Data Processing |
| PowerShell | Cluster Management Commands |
| Git & GitHub | Version Control |

---

# 📂 Project Structure

```text
hadoop-local-cluster/
│
├── data/
│   ├── ecommerce/
│   │   ├── orders.csv
│   │   ├── clickstream.csv
│   │   └── product_reviews.txt
│   └── sample.txt
│
├── screenshots/
│
├── scripts/
│
├── docker-compose.yml
├── HADOOP-STUDENT-GUIDE.md
└── README.md
```

---

# 🚀 Features

- Multi-node Hadoop Cluster using Docker
- Distributed Storage using HDFS
- YARN Resource Management
- MapReduce WordCount Example
- MapReduce Grep Example
- ShopStream E-commerce Dataset
- History Server Integration
- Docker-based Local Development Environment
- Beginner Friendly Hadoop Setup
- GitHub Portfolio Ready Project

---

# 📊 Dataset Used

This project uses a fictional **ShopStream** e-commerce dataset consisting of:

| Dataset | Description |
|----------|-------------|
| orders.csv | Customer order records |
| product_reviews.txt | Customer product reviews |
| clickstream.csv | User browsing activity |

These datasets are uploaded into HDFS and processed using Hadoop MapReduce jobs.

---

# ⚙️ Prerequisites

Before running this project, make sure the following are installed:

- Docker Desktop
- Git
- PowerShell (Windows)
- 8 GB RAM recommended

---

# ▶️ Running the Hadoop Cluster

Clone the repository:

```bash
git clone https://github.com/Suhanigupta09/hadoop-local-cluster.git
```

Move into the project directory:

```bash
cd hadoop-local-cluster
```

Start the Hadoop cluster:

```bash
docker compose up -d
```

Verify running containers:

```bash
docker ps
```

Open the Hadoop web interfaces:

| Service | URL |
|---------|-----|
| NameNode | http://localhost:9870 |
| ResourceManager | http://localhost:8088 |
| History Server | http://localhost:19888 |

---

# 📂 HDFS Workflow

The ShopStream datasets are uploaded into HDFS using the following directory structure:

```text
/shopstream
│
├── raw
│   ├── orders
│   ├── reviews
│   └── clickstream
│
└── processed
```

Workflow:

1. Create HDFS directories.
2. Copy datasets into the NameNode container.
3. Upload datasets to HDFS.
4. Verify uploaded files.
5. Process data using MapReduce.

---

# 🔄 MapReduce Jobs

## 1. WordCount Job

The WordCount job counts the frequency of each word in the product reviews dataset.

Input:

```text
product_reviews.txt
```

Output:

```text
review_wordcount/
```

Example Output:

```text
delivery     2
excellent    2
quality      2
```

---

## 2. Grep Job

The Grep example searches review records containing the keyword **delivery**.

Input:

```text
product_reviews.txt
```

Output:

```text
delivery_reviews/
```

This demonstrates how Hadoop can efficiently search through large datasets.

---
# 📸 Project Screenshots

## Docker Containers

![Docker](screenshots/01-docker-ps.png)

---

## HDFS Directory Structure

![HDFS Folders](screenshots/01-shopstream-hdfs-folders.png)

---

## HDFS Browser

![HDFS Browser](screenshots/02-docker.png)

---

## Orders Uploaded to HDFS

![Orders Upload](screenshots/02-hdfs-orders-upload.png)

---

## YARN Cluster Nodes

![YARN Nodes](screenshots/03-yarn-nodes.png)

---

## Running & Completed Applications

![Applications](screenshots/application.png)

---

## History Server

![History Server](screenshots/history-server.png)

---

## WordCount Output

![WordCount](screenshots/mapcount.png)

---

# 📚 Learning Outcomes

Through this project, I learned:

- Hadoop Cluster Architecture
- Docker-based Hadoop Deployment
- HDFS File Management
- Uploading Files into HDFS
- Running MapReduce Jobs
- WordCount Processing
- Grep Processing
- Monitoring Jobs using YARN
- Viewing Completed Jobs using History Server
- Managing Distributed Storage

---

# 🚀 Future Improvements

- Add Apache Spark Integration
- Perform ETL using Hive
- Connect Hadoop with AWS S3
- Process Large-scale Datasets
- Build Data Pipelines using Airflow
- Deploy on AWS EMR

---

# 👩‍💻 Author

**Suhani Gupta**

BCA Student | Aspiring Data Engineer

GitHub: https://github.com/Suhanigupta09

---

⭐ If you found this project useful, consider giving it a star.