<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=rounded&amp;color=0:102447,100:245CC4&amp;height=155&amp;text=Mohamed%20Amine%20Salhi&amp;fontColor=FFFFFF&amp;fontSize=42&amp;fontAlignY=47&amp;desc=DATA%20ENGINEERING%20%20%C2%B7%20%20DEVOPS%20%20%C2%B7%20%20MLOPS%20%20%C2%B7%20%20AGENTIC%20AI&amp;descSize=14&amp;descAlignY=72" alt="Mohamed Amine Salhi — Data Engineering, DevOps, MLOps and Agentic AI">
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=medaminesalhi&amp;label=Profile%20views&amp;color=245CC4&amp;style=flat-square" alt="Profile views">
</p>

## About me

I’m a final-year **Data Engineering** student at the **Faculté des Sciences de Sfax, Université de Sfax**, in Tunisia. I build data pipelines and the infrastructure they run on. My projects range from reconciling quarterly drug safety reports into a single case history to studying how far ahead Kubernetes needs to see a demand spike to scale in time.

My work spans **DevOps** and **MLOps**, especially infrastructure automation, observability, and reproducible forecasting experiments. In **agentic AI**, I’m interested in a specific governance problem: how can an agent explain why a data access request should be approved, while leaving the decision with the person responsible?

**Open to a six-month final-year engineering internship (PFE) starting in February 2027**, with a focus on data engineering, DevOps, or MLOps.

[![Email Mohamed Amine](https://img.shields.io/badge/Email-Contact%20me-245CC4?style=flat-square&logo=gmail&logoColor=white)](mailto:salhiamine.contact@gmail.com)
[![LinkedIn profile](https://img.shields.io/badge/LinkedIn-Mohamed%20Amine%20Salhi-0A66C2?style=flat-square)](https://www.linkedin.com/in/mohamed-amine-salhi-429a52248/)

## Technology stack

| Area | Technologies |
| :--- | :--- |
| **Languages & analysis** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-334155?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |
| **Data engineering** | ![PySpark](https://img.shields.io/badge/PySpark-B45309?style=flat-square&logo=apachespark&logoColor=white) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-292929?style=flat-square&logo=duckdb&logoColor=FFF000) ![Hadoop](https://img.shields.io/badge/Hadoop-155E75?style=flat-square&logo=apachehadoop&logoColor=white) |
| **Storage & lakehouse** | ![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-175D82?style=flat-square) ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-075985?style=flat-square) ![Parquet](https://img.shields.io/badge/Parquet-216E78?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **DevOps & infrastructure** | ![Docker](https://img.shields.io/badge/Docker-1469AA?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-252525?style=flat-square&logo=ansible&logoColor=white) ![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=flat-square&logo=vagrant&logoColor=white) |
| **MLOps & observability** | ![DVC](https://img.shields.io/badge/DVC-6547A5?style=flat-square&logo=dvc&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-176599?style=flat-square&logo=mlflow&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-B83A27?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-984700?style=flat-square&logo=grafana&logoColor=white) |

## Selected projects

### MediGovern AI · Data governance

A drug safety case can appear in multiple quarterly FDA releases. I built a Delta Lake pipeline that preserves the report history and maintains a current view with one record per case. Across three quarterly loads, it consolidated **1.17 million cases**. YAML data contracts also surfaced drug records with no matching case report.

**Built with** `Python` · `Delta Lake` · `DuckDB` · `PyArrow` · `SeaweedFS`

### [KubeScale AI](https://github.com/medaminesalhi/Kubescale-AI) · Predictive Kubernetes autoscaling

Can a CPU forecast give Kubernetes enough time to start another pod before demand peaks? I use Bitbrains and Alibaba workload traces to study that question. I evaluate underprediction during spikes separately from average error because a forecast can look accurate overall and still miss the moments that matter for scaling.

**Built with** `Python` · `Kubernetes` · `DVC` · `Prometheus` · `Ansible`

### [Medical Data Lakehouse](https://github.com/medaminesalhi/Data_Lakehouse_medical) · Healthcare analytics

I brought synthetic patient, encounter, and observation records from PostgreSQL, CSV, and JSONL into one lakehouse. Airflow coordinates incremental loads, and PySpark validates and transforms the records into Iceberg tables for SQL analysis.

**Built with** `PySpark` · `Apache Iceberg` · `Airflow` · `PostgreSQL` · `Docker`

### Infrastructure labs

| Repository | What you’ll find |
| :--- | :--- |
| [Big Data Analytics Architecture Lab](https://github.com/medaminesalhi/Big-Data-Analytics-Architecture-Lab) | Ansible roles for a three-VM Hadoop cluster, with a service map showing how HDFS, YARN, Hive, HBase, and ZooKeeper fit together. |
| [Secure Multisite Infrastructure](https://github.com/medaminesalhi/secure-multisite-ha-infrastructure) | Two lab networks connected over IPsec. HAProxy and Keepalived provide a shared virtual IP in front of a web application backed by MySQL. |

[Browse all repositories](https://github.com/medaminesalhi?tab=repositories) · [Pull requests](https://github.com/search?q=is%3Apr+author%3Amedaminesalhi&type=pullrequests) · [Code reviews](https://github.com/search?q=is%3Apr+reviewed-by%3Amedaminesalhi&type=pullrequests)
