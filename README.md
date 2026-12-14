<h1 align="center">Yassine Hamdis</h1>
<p align="center"><b>MLOps & Backend Engineering</b> · Final-year CS Engineering student @ ENSA Marrakech</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-PFE%20Internship-2ea44f?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Start-18%20Jan%202027-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Duration-4%E2%80%936%20months-lightgrey?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yassine-hamdis"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:hamdisyassine57@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" /></a>
</p>

---

## About

I build ML systems that keep working after the notebook: streaming pipelines, feature stores, drift monitoring, automated retraining, and the infrastructure underneath them.

I'm looking for a **4–6 month PFE internship starting 18 January 2027** in **MLOps, data engineering, or backend development**.

---

## Featured projects

### [Real-Time Bank Fraud Detection Platform](https://github.com/Yham10/Real-Time-Bank-Fraud-Detection-Platform)
End-to-end streaming ML system with a self-healing retraining loop.

| Metric | Result |
|---|---|
| AUC-ROC | **0.9747** |
| Recall / False positive rate | **83.7%** / **0.04%** |
| End-to-end latency | **5–7 s** |
| SHAP explanation overhead | **~12 ms** per alert |
| Injected drift detected in | **~3 min** (PSI) |

- Kafka → Spark Structured Streaming (broadcast XGBoost) → PostgreSQL
- Prometheus/Grafana alerts trigger an Airflow retrain; MLflow promotes only if AUC is at least as good
- DVC versioning, feature-contract validation at startup to prevent train/serve skew, 13-service Docker Compose stack

`Kafka` `Spark` `XGBoost` `SHAP` `Airflow` `MLflow` `DVC` `Prometheus` `Grafana`

---

### [RecSys Engine: Hybrid ML Recommendation Platform](https://github.com/Yham10/recsys-engine)
PFA internship project at Code212 (Marrakech), Jul–Sep 2026.

- Two-Tower network (PyTorch, InfoNCE) + FAISS retrieval (<1 ms) + hybrid ML/rules post-ranking
- Lambda architecture: batch (Airflow, Feast, PostgreSQL) + real-time (Kafka, Redis delta counters via Lua)
- FastAPI serving at **<80 ms P95**; MLflow quality gates block degraded models; 12-service Docker Compose
- Diagnosed and fixed 13 failures (Feast serialization mismatches, embedding collapse, silent stream errors)

`PyTorch` `FAISS` `Feast` `Redis` `Kafka` `Airflow` `FastAPI` `MLflow`

---

### [OkaneTransfer: Money Transfer Platform](https://github.com/Yham10/okane-transfer)
Secure transfers with JWT auth, RBAC, and KYC/AML workflows. Mobile Money integration, reporting dashboards, AI chatbot, deployed with Docker and GitHub Actions.

`Spring MVC` `Angular` `PostgreSQL` `JWT` `Docker`

---

### [CloudShadow: Server Monitoring Platform](https://github.com/Yham10/CloudShadow)
Microservices monitoring with AI-powered anomaly detection. AWS infrastructure (VPC, EKS, RDS, S3, CloudFront) provisioned with Terraform, packaged with Helm, shipped through GitHub Actions.

`Spring Boot` `React` `FastAPI` `Terraform` `Kubernetes` `Helm` `AWS`

---

## Tech stack

| | |
|---|---|
| **ML & MLOps** | PyTorch · FAISS · Feast · MLflow · Airflow · SHAP · DVC · Drift monitoring (PSI) |
| **Data & Streaming** | Apache Kafka · Spark Structured Streaming · XGBoost · Pandas |
| **Cloud & Infra** | AWS (EC2, VPC, ECR, EKS, Lambda, RDS) · Terraform · Kubernetes · Helm · Docker · Ansible |
| **CI/CD & Monitoring** | Jenkins · GitHub Actions · ArgoCD · GitOps · Prometheus · Grafana |
| **Backend & Frontend** | Java (Spring Boot, Security, Data JPA) · Python (FastAPI) · REST · Angular · React · Tailwind |
| **Databases** | PostgreSQL · Oracle DBA · MySQL · MongoDB · Redis |

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white" />
</p>

---

## Education

- **2024 – present:** Computer Science Engineering Degree (final year), ENSA Marrakech
- **2022 – 2024:** Integrated Preparatory Classes, ENSA Marrakech
- **2021:** Baccalaureate in Mathematics Sciences A (Honors)

---

## Let's talk

If you're hiring for MLOps, data engineering, or backend roles, reach me at **hamdisyassine57@gmail.com** or on [LinkedIn](https://www.linkedin.com/in/yassine-hamdis).
