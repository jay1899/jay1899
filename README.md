<div align="center">

# Jay Saini

**Software Development Engineer @ ScoreMe Solutions**

AI/ML Systems · High-Performance Backend · Cloud Infrastructure

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jaysaini0/)
[![Medium](https://img.shields.io/badge/Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@jaysaini)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Jaysaini1899@gmail.com)

</div>

---

## About

I design and operate ML inference systems, autonomous agents, and backend services in a regulated fintech environment. My day-to-day involves solving hard problems at the intersection of model performance, system reliability, and regulatory compliance — making sure models serve correctly at scale under strict latency and uptime contracts.

## Production Systems

| System | Stack | Scale |
|--------|-------|-------|
| **Voice-Based Loan Assistant** | LangGraph · MCP · OpenAI | 92% autonomous task completion, 18% drop-off reduction |
| **NLP Transaction Parser** | PyTorch · CRF · Triton · ONNX | 98.3 F1 across 45 entity classes, 300K+ daily inferences |
| **Bank Statement Extraction** | C++ · gRPC · Multithreaded | 100K+ daily requests, 400ms p95 latency |
| **Loan Onboarding Backend** | REST · AWS · CloudWatch | 50K+ daily users, 99.5% uptime, p95 < 2s |

## Problems I Solve Daily

**Keeping autonomous agents deterministic in production** — LLM-based systems are inherently non-deterministic. I architect state machines (LangGraph) with explicit transition logic, tool-level validation, and policy guardrails so that a voice-based loan assistant can operate autonomously in a regulated financial system without unpredictable behavior. The system handles 50K+ daily onboarding sessions with compliance guarantees.

**Serving ML at low latency under traffic spikes** — A sequence-labeling model (Transformer + CRF, 45 entity classes) needs to parse 300K+ financial transactions daily with sub-1s response time. I manage the full lifecycle: ONNX export, bf16 mixed-precision quantization, deployment on NVIDIA Triton, and inference-aware batching — all while maintaining 98.3 macro-F1 in production.

**Squeezing performance out of document processing** — Bank statement parsing is CPU-bound, schema-heavy, and latency-sensitive. I built this as a C++ gRPC microservice with multi-threaded parsing pipelines and strict validation contracts. It handles 100K+ daily requests at 400ms p95 — a problem where Python simply cannot meet the SLA.

**Reducing annotation cost without sacrificing data quality** — Training NLP models at scale requires labeled data, but manual annotation is expensive and slow. I built retrieval-assisted verification (ColBERT + FAISS) with LLM-based validation to cut annotation effort by 50% while maintaining dataset quality under continuous model iteration.

**Observability under operational load** — When a service serving 50K+ users has a latency regression at 2am, you need answers fast. I implemented CloudWatch-based SLIs (p95 latency, error rate breakdowns) and automated alerting that cut incident time-to-resolution by 60%.

## Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=google&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![NVIDIA](https://img.shields.io/badge/Triton-76B900?style=flat-square&logo=nvidia&logoColor=white)

</div>

**AI/ML** — LLMs · LangGraph · RAG · Transformers · ONNX · TensorRT · SageMaker · Vertex AI  
**Infrastructure** — AWS Lambda · Bedrock · SQS · CloudWatch · Cloud Run · BigQuery  
**Backend** — gRPC · Async Python · MCP · RabbitMQ · Distributed Tracing · MLOps/LLMOps

## Featured Work

**AI-Powered Governance Platform** — *Google GenAI Hackathon, 2nd Runner-Up (100+ teams)*  
Ticket intelligence system combining BigQuery analytics with FAISS-based RAG for contextual triage, Vertex AI time-series SLA breach prediction, and production-grade escalation workflows (IAM RBAC, VPC isolation, Pub/Sub triggers).

## Writing

[**From Seconds to Speed: A Developer's Guide to Cutting LLM Latency by 40%**](https://medium.com/@jaysaini) — Inference optimization techniques applied in production serving pipelines.

## GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=jay1899&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=jay1899&layout=compact&theme=tokyonight&hide_border=true)

</div>

## Education

- **M.Tech, Information Technology** — Netaji Subhas University of Technology, Delhi (2024)
- **B.Tech, Computer Science** — Rajasthan Technical University (2021)
- **Certifications** — Google Cloud Big Data & ML Fundamentals · Deep Learning A-Z

---

<div align="center">

*Building systems where ML meets production reliability.*

</div>
