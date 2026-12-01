<div align="center">

# Avnish R. Singh

Bengaluru, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-avnishsingh17-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/avnishsingh17)
[![Email](https://img.shields.io/badge/Email-avnish1708%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:avnish1708@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-4285F4?style=flat-square&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1T9Mi__EAnVZ0-AUoj5aKqMM8nhtlijJz/view?usp=sharing)
[![X](https://img.shields.io/badge/X-avnish__s17-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/avnish_s17)

</div>

---
## About

AI/ML Engineer working on machine learning, LLM applications, and AI infrastructure. Currently a Project Associate at the Indian Institute of Science (IISc), Bengaluru.

My background includes graph neural networks, cybersecurity research, federated learning, and ML systems. I'm currently focused on building reliable AI applications and understanding the systems behind model training, serving, inference, and deployment.

---

## Skills

| Category | Technologies |
|---|---|
| **Languages** | Python, Bash |
| **Machine Learning** | PyTorch, PyTorch Geometric, Scikit-learn, NumPy, Pandas |
| **Deep Learning** | Transformers, CNNs, GNNs, Representation Learning |
| **LLMs and AI Applications** | RAG, LangChain, LangGraph, Agentic Systems, LLM Tool Calling |
| **Retrieval** | FAISS, Qdrant, Embeddings, Reranking |
| **MLOps and Infrastructure** | Docker, Kubernetes, Terraform, Redis |
| **Cloud** | GCP |
| **Monitoring** | Prometheus, Grafana |
| **APIs** | FastAPI, Flask |

---

## Projects

### RAG Assistant

[![GitHub](https://img.shields.io/badge/GitHub-rag__assistant-181717?style=flat-square&logo=github)](https://github.com/avnishs17/rag-assistant)

`LangGraph` `Qdrant` `Jina` `Portkey` `Redis` `Mem0` `Groq` `NeMo Guardrails` `RAGAS` `Docker`

- Built a RAG pipeline with query classification, document retrieval, reranking, citation-grounded generation, and SSE streaming.
- Integrated Jina embeddings and reranking, Qdrant vector search, and LLM routing through Portkey.
- Implemented model failover, Redis-backed caching, conversational memory with Mem0, and guardrails using NeMo Guardrails and Groq Safeguard.
- Added health checks, observability, retrieval evaluation, deterministic tests, and RAGAS-based evaluation.

---

### Agentic CLI: LLM Coding Agent Harness

[![GitHub](https://img.shields.io/badge/GitHub-agentic__cli-181717?style=flat-square&logo=github)](https://github.com/avnishs17/agentic-cli)

`Python` `LLM Tool Calling` `OpenAI-Compatible APIs` `prompt-toolkit` `Rich` `Bash`

- Built a coding-agent harness from scratch with an iterative LLM tool-calling loop.
- Implemented Read, Write, Edit, Rg, and Bash tools with structured tool results and conversation state.
- Added multi-provider/model switching, Bash timeouts, tool-loop limits, and spinning-loop detection.
- Built an interactive REPL with command completion, Markdown rendering, and live tool activity.

---

### MLOps Pipeline with Monitoring

[![GitHub](https://img.shields.io/badge/GitHub-user__survival__prediction-181717?style=flat-square&logo=github)](https://github.com/avnishs17/user_survival_prediction)

`GCP Cloud Storage` `PostgreSQL` `Redis` `Scikit-learn` `Prometheus` `Grafana` `Docker`

- Built a pipeline for data ingestion, feature engineering, class balancing with SMOTE, feature storage, and model training.
- Trained Random Forest models using RandomizedSearchCV.
- Developed a Flask inference service with Prometheus metrics and input drift detection using KSDrift.
- Containerized the monitoring and inference stack with Docker Compose.

---

## Experience

### Project Associate | Indian Institute of Science (IISc), Bengaluru

**September 2026 - Present**  
Middleware and Runtime Systems Lab, Department of Computational and Data Science

- Conducting ablation studies of LLM training systems, including PatrickStar and SkipPar, to evaluate memory management, computation scheduling, and communication efficiency under GPU memory constraints.
- Analyzing scalability limitations of conventional PyTorch training and memory offloading systems, including the trade-offs between increased memory capacity and CPU-GPU communication overhead.
- Investigating scheduling inefficiencies across forward propagation, backward propagation, optimizer-state computation, and data movement.
- Studying opportunities to improve computation-communication overlap, memory utilization, and GPU utilization in large-scale model training.

---

### Junior Research Fellow | NIT Raipur

**July 2024 - February 2026**

Applied graph machine learning and federated learning to cybersecurity, focusing on APT detection, provenance graphs, and edge inference.

#### Provenance Data Collection

- Built a GNS3 cyber range with public and private subnets, Kali Linux attacker machines, and Ubuntu victims instrumented with SPADE.
- Collected system provenance data and stored graphs in Neo4j.
- Simulated normal workflows and attacks, including brute force, reverse shell, and VSFTPD backdoor.
- Extracted session-level JSON graphs and labeled malicious activity using attack timelines and system traces.

#### APT Detection with Graph Neural Networks

- Worked with DARPA E3 datasets, including CADETS, THEIA, and TRACE, alongside StreamSpot, Unicorn, and CICAPT-IIoT 2024.
- Developed self-supervised graph representation learning methods using graph masked autoencoders.
- Applied stacking-based ensembles for malicious node detection on heterogeneous provenance graphs.
- Achieved **99.90% F1-score** and **0.01% false-positive rate** on DARPA E3 THEIA, as reported in the ISAI 2025 paper.

#### Federated Threat Detection

- Evaluated FedNODE using Flower simulation on EdgeIIoTSet with IID client splits.
- Evaluated multi-class classification across 3, 5, 7, and 10 clients.
- Ran fixed 10-round experiments for each client configuration.
- Achieved F1 scores of **0.976 or higher** across tested configurations.

#### Edge Inference Prototype

- Built a prototype with a pretrained graph encoder hosted on a laptop and a classifier deployed on Raspberry Pi 5.
- Streamed graph data through the encoder and transmitted node embeddings to the edge device.
- Ran classifier inference on Raspberry Pi 5 and exported metrics to Prometheus.
- Visualized inference metrics using Grafana.

---

## Publications

| Type | Title | Venue | Year |
|---|---|---|---|
| Journal | GCN-LSTM: A Hybrid Graph Convolutional Network Model for Schizophrenia Classification | *Biomedical Signal Processing and Control*, Elsevier | 2025 |
| Conference | Advanced Persistent Threats Detection Framework for Industrial-IoT System Using Graph-Based Autoencoder and Stacking-Based Ensemble Technique | *International Symposium on Artificial Intelligence*, Springer | 2025 |
| Conference | Fed-NODE: Federated Learning Based Threat Detection Framework for Edge-Based Industrial Internet of Things | *MIND 2025*, MNIT Jaipur | 2025 |
| Book Chapter | Foundations of Edge Intelligence | *Edge Intelligence and Analytics for Internet of Things*, CRC Press | 2025 |

[Full publication list](https://drive.google.com/file/d/1tE0we464Coj7r8zfQQY3Rup2JBGB4gYn/view?usp=sharing)

---

## Education

| Degree | Institution | Year | CGPA |
|---|---|---|---|
| M.Sc. Computational Science and Applications (Data Science) | Banaras Hindu University | 2024 | 8.3 / 10 |
| B.Sc. Computer Science | D.G. Ruparel College, University of Mumbai | 2022 | 8.75 / 10 |

---
