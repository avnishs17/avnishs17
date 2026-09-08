<div align="center">

# Avnish R. Singh

Mumbai, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-avnishsingh17-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/avnishsingh17)
[![Email](https://img.shields.io/badge/Email-avnish1708%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:avnish1708@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-4285F4?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1mEotJQcisYRNje0WbdnJ0mG_JXIAwNSh/view?usp=sharing)
[![X](https://img.shields.io/badge/X-avnish__s17-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/avnish_s17)

</div>

---

## About

AI Engineer and MLOps practitioner with experience in machine learning research, GenAI applications, and cloud-native deployment. Former Junior Research Fellow at NIT Raipur, where I worked on graph-based threat detection on system provenance graphs (DARPA E3).

Interested in building practical ML and AI systems, including RAG applications, MLOps pipelines, and cloud-native deployment infrastructure.
---

## Skills

| Category | Technologies / Areas |
|---|---|
| **Languages** | Python, SQL, Bash |
| **ML and Deep Learning** | PyTorch, PyTorch Geometric, Scikit-learn, NumPy, Pandas |
| **Graph ML and Cybersecurity Research** | Graph neural networks, node embeddings, provenance graphs, federated learning |
| **LLM and Retrieval** | LangChain, LangGraph, FAISS, RAG |
| **MLOps and Deployment** | Docker, Kubernetes, Redis, model serving, drift monitoring |
| **Cloud and Infrastructure** | GCP (GKE, Artifact Registry, Workload Identity), AWS (EC2, ECR), Terraform |
| **Security Research** | GNS3, Kali Linux, SPADE, Neo4j, attack simulation, provenance data collection |
| **APIs and UI** | FastAPI, Flask, Streamlit |
| **CI/CD and Monitoring** | GitHub Actions, Prometheus, Grafana |

---

## Projects

### RAG Assistant (Kubernetes/Intel/Networking Docs)

[![GitHub](https://img.shields.io/badge/GitHub-rag__assistant-181717?style=flat-square&logo=github)](https://github.com/avnishs17/rag-assistant) &nbsp;`LangGraph` `Qdrant` `Jina` `Portkey` `Redis` `Mem0` `Groq` `NeMo Guardrails` `RAGAS` `Docker`

- Built a RAG assistant with a LangGraph pipeline (query classifier, document retrieval, reranking, citation-grounded generation, SSE streaming), Jina embeddings/reranking, Qdrant vector search, and LLM routing through Portkey
- Implemented model failover, Redis + Mem0 memory, intent guardrails with NeMo Guardrails and Groq Safeguard, plus deterministic and RAGAS-based evaluation
- Added health checks, observability, caching, retrieval evaluation, and cloud deployment workflows across the application stack

---

### Agentic CLI: LLM Coding Agent Harness

[![GitHub](https://img.shields.io/badge/GitHub-agentic__cli-181717?style=flat-square&logo=github)](https://github.com/avnishs17/agentic-cli) &nbsp;`Python` `LLM Tool Calling` `OpenAI-Compatible APIs` `prompt-toolkit` `Rich` `Bash`

- Built a minimal coding-agent harness from scratch implementing an iterative LLM tool-calling loop with Read, Write, Edit, Rg, and Bash tools
- Implemented in-session conversation state, multi-provider/model switching, structured tool results, Bash timeouts, tool-loop limits, and spinning-loop detection
- Built an interactive REPL with live tool activity, command completion, Markdown rendering, and support for OpenAI-compatible endpoints including Nebius and OpenRouter

---

### MLOps Pipeline with Monitoring

[![GitHub](https://img.shields.io/badge/GitHub-user__survival__prediction-181717?style=flat-square&logo=github)](https://github.com/avnishs17/user_survival_prediction) &nbsp;`GCP Cloud Storage` `PostgreSQL` `Redis` `Scikit-learn` `Prometheus` `Grafana` `Docker`

- Pipeline orchestrates ingestion from GCP Cloud Storage, feature engineering with SMOTE class balancing, Redis-backed feature store, and Random Forest training with RandomizedSearchCV
- Flask inference server instrumented with Prometheus for prediction volume tracking and KSDrift-based input drift detection, surfaced in Grafana dashboards
- Full monitoring stack containerized via Docker Compose; reproducible across local and cloud environments
---

## Publications

| Type         | Title                                                                                                                                         | Venue                                                                 | Year |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ---- |
| Journal      | GCN-LSTM: A Hybrid Graph Convolutional Network Model for Schizophrenia Classification                                                         | *Biomedical Signal Processing and Control*, Elsevier **(Q1 Journal)** | 2025 |
| Conference   | Advanced Persistent Threats Detection Framework for Industrial-IoT System Using Graph-Based Autoencoder and Stacking-Based Ensemble Technique | *International Symposium on Artificial Intelligence*, Springer        | 2025 |
| Conference   | Fed-NODE: Federated Learning Based Threat Detection Framework for Edge-Based Industrial Internet of Things                                    | *MIND 2025*, MNIT Jaipur                                              | 2025 |
| Book Chapter | Foundations of Edge Intelligence                                                                                                              | *Edge Intelligence and Analytics for Internet of Things*, CRC Press   | 2025 |

[Full publication list](https://drive.google.com/file/d/1tE0we464Coj7r8zfQQY3Rup2JBGB4gYn/view?usp=sharing)

---

## Research Experience

### Junior Research Fellow, NIT Raipur (Jul 2024 - Feb 2026)

Applied graph ML and federated learning to cybersecurity datasets, with focus on APT detection, provenance graphs, heterogeneous clients, and edge inference feasibility.

**Provenance Data Collection Lab**

- Built a GNS3 cyber range with one public subnet and two private subnets, using Kali Linux attacker machines and Ubuntu victims instrumented with SPADE; stored provenance graphs in Neo4j and extracted session-level JSON graphs with Python
- Simulated normal workflows and kill-chain attacks including brute force, reverse shell, and VSFTPD backdoor; labeled malicious nodes using predefined Kali command timelines and victim-side activity traces

**APT Detection via GNNs on Provenance Graphs**

- Datasets include custom SPADE/GNS3 provenance graphs, DARPA E3 (CADETS, THEIA, TRACE), StreamSpot, Unicorn, and CICAPT-IIoT 2024
- Heterogeneous provenance graphs include process, file, and network activity with multiple edge types
- Self-supervised GNN masked autoencoder for representation learning; stacking-ensemble classifiers for malicious node detection
- 99.90% F1-score and 0.01% false-positive rate on DARPA E3 Theia (per ISAI 2025 paper)

**Federated Threat Detection**

- FedNODE workflow evaluated with Flower simulation on EdgeIIoTSet using IID client splits (Flower's built-in aggregation; client models, training, and evaluation ours)
- Multi-class classification across 3, 5, 7, and 10 clients with fixed 10-round runs for each client configuration
- F1 >= 0.976 across tested client configurations

**Edge Inference Prototype**

- Proof-of-concept edge pipeline with pretrained encoder hosted on laptop and trained classifier hosted on Raspberry Pi 5
- Streaming module passes graph data through the encoder, sends node embeddings to Raspberry Pi 5, and runs classifier inference on-device
- Raspberry Pi 5 computes inference metrics and exports logs to Prometheus; Grafana dashboard runs on the laptop for visualization

---

## Education

| Degree | Institution | Year | CGPA |
|---|---|---|---|
| M.Sc. Computational Science and Applications (Data Science) | Banaras Hindu University | 2024 | 8.3 / 10 |
| B.Sc. Computer Science | D.G. Ruparel College, University of Mumbai | 2022 | 8.75 / 10 |

---
