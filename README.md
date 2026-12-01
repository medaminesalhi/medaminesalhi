from pathlib import Path
from urllib.parse import quote
from zipfile import ZipFile, ZIP_DEFLATED

account = "medaminesalhi"
github = f"https://github.com/{account}"
linkedin = "https://www.linkedin.com/in/mohamed-amine-salhi-429a52248/"
email = "salhiamine.contact@gmail.com"


def banner(background, grid, title, subtitle):
    return f"""<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 182">
  <title>Mohamed Amine Salhi — Data Engineering, DevOps, MLOps and Agentic AI</title>
  <defs>
    <pattern id="grid" width="28" height="28" patternUnits="userSpaceOnUse">
      <path d="M28 0H0V28" fill="none" stroke="{grid}" stroke-width="1"/>
    </pattern>
    <clipPath id="frame"><rect x="1" y="1" width="958" height="180" rx="14"/></clipPath>
  </defs>
  <g clip-path="url(#frame)">
    <rect width="960" height="182" fill="{background}"/>
    <rect width="960" height="182" fill="url(#grid)"/>
  </g>
  <rect x="1" y="1" width="958" height="180" rx="14" fill="none" stroke="{grid}"/>
  <g text-anchor="middle" font-family="Segoe UI,Arial,sans-serif">
    <text x="480" y="84" font-size="48" font-weight="700" fill="{title}">Mohamed Amine Salhi</text>
    <path d="M432 103h96" stroke="{title}" stroke-width="2"/>
    <text x="480" y="137" font-size="15" letter-spacing="2" fill="{subtitle}">DATA ENGINEERING · DEVOPS · MLOPS · AGENTIC AI</text>
  </g>
</svg>"""


def badge(name, color, logo=None):
    url = f"https://img.shields.io/badge/{quote(name, safe='')}-{color}?style=flat-square"
    if logo:
        url += f"&logo={logo}&logoColor=white"
    return f"![{name}]({url})"


stack = {
    "Languages & analysis": [
        ("Python", "3776AB", "python"), ("SQL", "334155"),
        ("pandas", "150458", "pandas"), ("Jupyter", "A94914", "jupyter"),
    ],
    "Data engineering": [
        ("PySpark", "A44413", "apachespark"), ("Airflow", "14758A", "apacheairflow"),
        ("DuckDB", "363636", "duckdb"), ("Hadoop", "17647D", "apachehadoop"),
    ],
    "Lakehouse & storage": [
        ("Apache Iceberg", "246484"), ("Delta Lake", "075985"),
        ("Parquet", "216E78"), ("PostgreSQL", "4169A1", "postgresql"),
    ],
    "DevOps & infrastructure": [
        ("Docker", "1469AA", "docker"), ("Kubernetes", "326CE5", "kubernetes"),
        ("Ansible", "252525", "ansible"), ("Vagrant", "1858CA", "vagrant"),
    ],
    "MLOps & observability": [
        ("DVC", "6547A5", "dvc"), ("MLflow", "176599", "mlflow"),
        ("Prometheus", "B83A27", "prometheus"), ("Grafana", "984700", "grafana"),
    ],
}

rows = "\n".join(
    f"| **{area}** | {' '.join(badge(*tool) for tool in tools)} |"
    for area, tools in stack.items()
)

readme = f"""<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <img src="./assets/banner-light.svg" width="100%" alt="Mohamed Amine Salhi · Data Engineering · DevOps · MLOps · Agentic AI">
  </picture>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username={account}&amp;label=Profile%20views&amp;color=2457C5&amp;style=flat-square" alt="Profile views">
</p>

## ✦ About me

I’m a final-year **Data Engineering** student at the **Faculté des Sciences de Sfax, Université de Sfax**, in Tunisia. I build pipelines for data that changes over time. In my healthcare projects, that means tracing a curated record back to its source and deciding which version of a case to keep when a new quarterly report arrives.

I also work on **DevOps and MLOps**. I use Ansible to reproduce infrastructure and workload traces to study when Kubernetes needs more capacity. My interest in **agentic AI** is data governance: I’m exploring how an agent could recommend access based on policy, explain its reasoning, and leave approval with the data owner.

**I’m seeking a six-month final-year internship (PFE) starting in February 2027**, focused on data engineering, DevOps, or MLOps.

[{badge("Email", "31547B", "gmail")}](mailto:{email})
[{badge("LinkedIn", "0A66C2")}]({linkedin})

## ✦ Technology stack

| Area | Technologies |
| :--- | :--- |
{rows}

## ✦ Selected projects

### MediGovern AI · Data quality and governance

A drug safety case can appear in more than one quarterly FDA release. I built a Delta Lake pipeline that preserves report history and maintains one current record per case. Across three quarterly loads, it consolidated **1.17 million cases**. Data quality checks also flagged drug records without a matching case report.

`Python` · `Delta Lake` · `DuckDB` · `PyArrow` · `SeaweedFS`

### [Medical Data Lakehouse]({github}/Data_Lakehouse_medical) · Healthcare analytics

I combined synthetic patient, encounter, and observation records from PostgreSQL, CSV, and JSONL. Airflow coordinates incremental loads, while PySpark validates the incoming data and writes Iceberg tables for SQL analysis.

`PySpark` · `Apache Iceberg` · `Airflow` · `PostgreSQL` · `Docker`

### [KubeScale AI]({github}/Kubescale-AI) · Predictive autoscaling

Can a CPU forecast give Kubernetes enough time to start a pod before demand peaks? I use Bitbrains and Alibaba workload traces to investigate that question. I measure underprediction during peaks separately because average error can hide the spikes that matter for scaling.

`Python` · `Kubernetes` · `DVC` · `Prometheus` · `Ansible`

### Infrastructure labs

| Project | What to explore |
| :--- | :--- |
| [Big Data Analytics Architecture Lab]({github}/Big-Data-Analytics-Architecture-Lab) | Ansible roles for a three-VM Hadoop cluster and a service map showing how HDFS, YARN, Hive, HBase, and ZooKeeper fit together. |
| [Secure Multisite Infrastructure]({github}/secure-multisite-ha-infrastructure) | Two lab networks connected over IPsec, with HAProxy and Keepalived sharing a virtual IP in front of a MySQL-backed application. |

---

[Repositories]({github}?tab=repositories) · [Pull requests](https://github.com/search?q=is%3Apr+author%3A{account}&type=pullrequests) · [Code reviews](https://github.com/search?q=is%3Apr+reviewed-by%3A{account}&type=pullrequests)
"""

output = Path("medaminesalhi-profile.zip")
files = {
    "README.md": readme,
    "assets/banner-light.svg": banner("#FAFCFF", "#DEE7F2", "#2457C5", "#405575"),
    "assets/banner-dark.svg": banner("#101822", "#253448", "#84AFFF", "#BED0E6"),
}

with ZipFile(output, "w", compression=ZIP_DEFLATED) as archive:
    for name, content in files.items():
        archive.writestr(name, content.encode("utf-8"))

with ZipFile(output) as archive:
    assert archive.testzip() is None
    assert set(archive.namelist()) == set(files)

print(f"Created {output.resolve()}")
