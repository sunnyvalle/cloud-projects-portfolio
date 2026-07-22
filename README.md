# Cloud Infrastructure & Big Data Architecture Portfolio
Welcome! This repository functions as a documentation-first engineering portfolio for some successful enterprise projects. It shows only abstracted and high level overview of whole project done for the customer. To comply with professional standards and corporate intellectual property regulations, the underlying deployment source code remains in enterprise private repositories. If you'd like to know more about the projects and technical details, let me know and I will be happy to go through. 

Below are the architectural breakdowns, core design patterns, and benchmarking results of enterprise workloads I have designed and implemented.

---

## Featured Architectures & Enterprise Workloads

### 1. Apache Iceberg Wide Tables Benchmarking
* **Core Stack:** Apache Iceberg, Object Storage, Cloud Data Warehouses
* **The Challenge:** Performance degradation handling exceptionally wide analytical tables (1,500+ columns).
* **The Solution:** Implemented a benchmarking framework testing storage optimization, file-pruning, and metadata indexing layouts. 

```mermaid
graph TD
    Data(Raw Enterprise Data: 1500+ Columns) -->|Optimized Storage Layout| Iceberg[Apache Iceberg Metadata Layer]
    Iceberg -->|File Pruning & Indexing| Query(Analytical Data Warehouse Queries)
    Query -->|Result| Output(Reduced Query Scan Times)
    style Iceberg fill:#232F3E,stroke:#333,stroke-width:1px,color:#fff
    style Data fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Query fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Output fill:#1A73E8,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
```

---

### 2. AWS SageMaker Unified Studio CI/CD Workflows
* **Core Stack:** Amazon SageMaker Unified Studio (SMUS), AWS EMR, Python, Git
* **The Challenge:** Long feedback loops testing, editing, and running complex CI/CD code against scalable compute within unified studio spaces.
* **The Solution:** Engineered a custom pipeline workaround enabling rapid iterative testing of workflows directly against on-demand scalable compute nodes.

```mermaid
graph LR
    IDE(SageMaker Studio IDE) -->|Rapid Code Edit| Pipeline[Custom CI/CD Pipeline Workaround]
    Pipeline -->|Single Iteration Execution| EMR(AWS EMR Scalable Compute)
    EMR -->|Instant Feedback| IDE
    style Pipeline fill:#232F3E,stroke:#333,stroke-width:1px,color:#fff
    style IDE fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style EMR fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
```

---

### 3. High-Performance Spark on Amazon EKS & SageMaker Integration
* **Core Stack:** Apache Spark, Amazon EKS, Amazon EFS, SageMaker Unified Studio
* **The Challenge:** Maintaining shared code access and immediate synchronization between transient distributed Spark worker nodes and data science IDE environments.
* **The Solution:** Designed an end-to-end framework running scalable Spark workloads on Kubernetes, utilizing Amazon Elastic File System (EFS) as a zero-latency shared code plane.

```mermaid
graph LR
    User(SageMaker Studio IDE) -->|Mounts & Writes Code| EFS[(Amazon EFS Share)]
    EFS -->|Zero-Latency Code Sync| Workers(Transient Spark Workers)
    Workers -->|Distributed Workload Run| EKS(Amazon EKS Cluster)
    style EFS fill:#232F3E,stroke:#333,stroke-width:1px,color:#fff
    style User fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Workers fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style EKS fill:#1A73E8,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
```

---

### 4. Financial Services Fraud Detection Engine
* **Core Stack:** AWS Redshift ML, PL/pgSQL, Cloud Data Warehousing
* **The Challenge:** Building low-latency, automated fraud flags for banking/FSI data streams within the analytical data layer.
* **The Solution:** Developed a working Proof of Concept using Redshift ML templates to trigger predictive ML models inside pure SQL-based workflows, eliminating external compute data movement.

```mermaid
graph TD
    Streams(FSI / Banking Data Streams) -->|Ingest| Redshift(AWS Redshift Warehouse Layer)
    Redshift -->|Pure PL/pgSQL SQL Workflow| ML[Built-in Redshift ML Templates]
    ML -->|Zero In-Transit Movement| Flag(Low-Latency Automated Fraud Flags)
    style ML fill:#232F3E,stroke:#333,stroke-width:1px,color:#fff
    style Streams fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Redshift fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Flag fill:#1A73E8,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
```

---

### 5. Automated Data Quality Engineering Quickstart
* **Core Stack:** AWS Glue Data Quality, Apache Spark, AWS Glue, AWS CloudFormation
* **The Challenge:** Hardcoded, fragile testing mechanisms validating schema updates and production row counts.
* **The Solution:** Built a completely decoupled, configurable framework deploying automated open-source data quality checks directly into distributed AWS Glue workflows using standard parameter rulesets.

```mermaid
graph LR
    Data(Ingested Data Pools) -->|Glue Job Run| Rules[Configurable Parameter Rulesets]
    Rules -->|Deequ Evaluation Engine| Status{Pass / Fail}
    Status -->|Pass| Target(Clean Production Layer)
    Status -->|Fail| Alerts(CloudWatch Quarantines & Alarms)
    style Rules fill:#232F3E,stroke:#333,stroke-width:1px,color:#fff
    style Data fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Target fill:#1A73E8,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Alerts fill:#D13438,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
```

---

### 6. Hybrid Cloud Big Data Migrations (HPE Ezmeral to AWS EMR)
* **Core Stack:** HPE Ezmeral, HBase, AWS EMR, HDFS/S3, Migration Playbooks
* **The Challenge:** Moving critical, low-latency NoSQL HBase clusters from on-premise hardware to native cloud structures without risking application downtime.
* **The Solution:** Documented complete technical reference migration patterns, state cutover sync metrics, and automated cluster provisioning scripts to abstract migration complexities.

```mermaid
graph TD
    HPE(On-Premise HPE Ezmeral HBase) -->|Data Sync Pipeline| S3[(Amazon S3 / Storage Target)]
    S3 -->|Hydrate Cluster| EMR(Transient AWS EMR HBase Nodes)
    EMR -->|Validate Consistency| Active(Live Application Cutover)
    style S3 fill:#232F3E,stroke:#333,stroke-width:1px,color:#fff
    style HPE fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style EMR fill:#FF9900,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
    style Active fill:#1A73E8,stroke:#333,stroke-width:1px,color:#fff,rx:10,ry:10
```

---

### 7. Legacy Modernization (Apache Hive & Pig Workshops)
* **Core Stack:** Apache Hive, Apache Pig, Hadoop Core Ecosystems, MapReduce
* **The Challenge:** Demonstrating an understanding of underlying distributed computing origins to help enterprise customers migrate old Hadoop ecosystems.
* **The Solution:** Maintain active end-to-end architectures utilizing MapReduce abstractions for processing financial Nifty Stock Exchange metrics within classic data lake formats.

---

### 8. Quantitative Market Analysis Engine (Nasdaq Analytics)
* **Core Stack:** Python, Pandas, Predictive Modelling Core Libraries
* **The Challenge:** Designing non-inducing, decoupled quantitative models capable of running market predictive algorithms on volatile financial time-series structures.
* **The Solution:** Abstracted localized analytics into a pure educational platform isolating compute execution layers from financial data feeds.

---

## Primary Core Competencies
* **Data Engineering & Table Formats:** Distributed Analytics (Apache Spark, Hive, Pig), Open Table Design (Apache Iceberg)
* **Cloud Infrastructure & Containers:** Distributed Orchestration (Kubernetes/EKS), Shared Storage Matrices (EFS), CI/CD Automation
* **Analytical Machine Learning:** Database Machine Learning (Redshift ML), SageMaker Operations Ecosystems
* **Data Governance & Migrations:** Hybrid-to-Cloud Playbooks, Production Data Quality Controls (Deequ Engine)
