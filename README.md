<div align="center">

# Hi, I'm Mohaddeseh Tabrizian 👋

### AI/ML Engineer — NLP & Multi-Agent Systems

**M.Sc. Artificial Intelligence @ RPTU · Research Assistant @ DFKI · Kaiserslautern, Germany**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohaddeseh-tabrizian/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mohaddeseh-Tabrizian)

</div>

---

## 🧠 About Me

- 🎓 M.Sc. student in **Artificial Intelligence** at [RPTU Kaiserslautern-Landau](https://rptu.de/) — thesis: *Optimized DNN Inference via LLM-Guided Evolutionary Search*, using an LLM as a "smart mutator" for hardware-aware neural network optimization
- 🔬 Research Assistant at [**DFKI**](https://www.dfki.de/) (German Research Center for AI), Data Science and its Applications group — built a key information extraction pipeline that lifted F1 by ~15 pp over the prior baseline, and own an LLM-based document-understanding tool used by an industry partner
- 📄 Co-author of a peer-reviewed **Springer LNCS paper (NETGCOOP 2025)** on narrative priming in networked multi-agent LLM systems
- 🧭 Current research: **PANDA-LoRe** — entropy-guided preference steering for conflicted user values, targeting pluralistic alignment
- 👩‍🏫 Lecturer & teaching assistant for *Engineering with Generative AI* at RPTU (200+ students, 2 semesters)
- 🏆 **EXIST Women Scholarship** awardee (German Federal Ministry for Economic Affairs and Climate Action) for an AI research-to-product project

## 🔭 Research Interests

| Area | Focus |
|------|-------|
| **LLM Alignment** | Preference steering, pluralistic alignment, DPO / RLHF, reward modeling, LLM evaluation |
| **Multi-Agent LLM Systems** | Cooperation–competition dynamics, narrative priming, agentic workflows & tool use |
| **Document AI & Retrieval** | Key Information Extraction (KIE), OCR, layout understanding, RAG & knowledge graphs |
| **Efficient ML** | LLM-guided evolutionary search, hardware-aware DNN optimization, PEFT / QLoRA, quantization |

## 📄 Publications

**The Power of Stories: Narrative Priming in Networked Multi-Agent LLM Interactions**
G. Großmann, L. Ivanova, S. L. Poduru, **M. Tabrizian**, I. Mesabah, D. A. Selby, S. J. Vollmer
*NETGCOOP 2025, Lecture Notes in Computer Science vol. 16173, pp. 112–122, Springer, 2026*

[![Springer](https://img.shields.io/badge/Springer-Paper-1B222D?style=for-the-badge&logo=springer&logoColor=white)](https://link.springer.com/chapter/10.1007/978-3-032-09315-8_11)
[![arXiv](https://img.shields.io/badge/arXiv-2505.03961-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2505.03961)
[![Code](https://img.shields.io/badge/Code-story--agents-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/storyagents25/story-agents)

> Aligned narrative framing produces stable cooperative equilibria among LLM agents in networked repeated public goods games, while divergent narratives collapse cooperation — with direct implications for AI alignment and multi-agent coordination.

## 🚀 Featured Work

- **PANDA-LoRe — Entropy-Guided Preference Steering** *(M.Sc. research project)*
  A novel inference-time routing mechanism that detects intra-user value conflicts by treating the per-token reward landscape as a density matrix in LoRe basis space and using its von Neumann entropy as a bounded conflict signal. Full PyTorch pipeline (4-bit Llama-2-7B, Skywork reward embedder), evaluated on PRISM against six baselines.

- **[GeminiSensei — Multi-Agent AI Tutor](https://github.com/lonlydwolf/GeminiSensei)** *(Gemini 3 Hackathon, team of 2)*
  Desktop-native tutoring app with a LangGraph-orchestrated multi-agent system (Teacher + Code Reviewer agents), hybrid RAG over SQLite + LanceDB, FastAPI backend, and a Tauri 2.0 / React-TypeScript front end — built TDD with 80%+ test coverage and CI on every PR.

- **Fine-Tuning LLMs for Code Generation (PEFT / QLoRA)**
  Fine-tuned a 7B decoder model with 4-bit QLoRA on a curated 20K-example code-instruction dataset — ~2× pass@1 over the base model, trained on a single 24 GB GPU.

- **ICR — Identifying Age-Related Conditions** *(Kaggle)*
  XGBoost + SVM ensemble for biomedical classification with calibrated log-loss handling for class imbalance.

## 🛠️ Tech Stack

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

### LLMs & Alignment

![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-FFD21E?style=for-the-badge&logoColor=black)
![Transformers](https://img.shields.io/badge/Transformers-FF9D00?style=for-the-badge&logo=huggingface&logoColor=white)
![PEFT / LoRA / QLoRA](https://img.shields.io/badge/PEFT%20·%20LoRA%20·%20QLoRA-6B4FBB?style=for-the-badge)
![DPO / RLHF](https://img.shields.io/badge/DPO%20·%20RLHF-2E7D32?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-D84315?style=for-the-badge)
![LM-Eval-Harness](https://img.shields.io/badge/LM--Eval--Harness-455A64?style=for-the-badge)

### Agents & Retrieval

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-121212?style=for-the-badge)
![DSPy](https://img.shields.io/badge/DSPy-8E24AA?style=for-the-badge)
![AutoGen](https://img.shields.io/badge/AutoGen-0078D4?style=for-the-badge)
![LanceDB](https://img.shields.io/badge/LanceDB-C2185B?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Weaviate](https://img.shields.io/badge/Weaviate-00C853?style=for-the-badge)
![Knowledge Graphs](https://img.shields.io/badge/Knowledge%20Graphs-3949AB?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

### Training & Inference Infrastructure

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Lightning](https://img.shields.io/badge/PyTorch%20Lightning-792EE5?style=for-the-badge&logo=lightning&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![DeepSpeed](https://img.shields.io/badge/DeepSpeed%20·%20FSDP-0062AD?style=for-the-badge)
![vLLM](https://img.shields.io/badge/vLLM-1E88E5?style=for-the-badge)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

### Engineering & MLOps

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/Weights%20%26%20Biases-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=black)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)

### Data & Tooling

![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 👩‍🏫 Teaching & Mentorship

- **Workshop Instructor** — *Coding with Generative AI*, RPTU (Mar 2026)
- **Lecturer** — *RAG & Knowledge Graphs*, Engineering with Generative AI, RPTU (Dec 2025)
- **Teaching Assistant** — *Engineering with Generative AI*, RPTU's largest GenAI course (200+ students, 2 semesters)


## 🤝 Let's Connect

I speak 🇬🇧 English (C1) · 🇩🇪 German (B1) · 🇮🇷 Persian (native), and I'm always happy to talk about LLM alignment, multi-agent systems, document understanding — or to collaborate on interesting ML research.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohaddeseh%20Tabrizian-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohaddeseh-tabrizian/)

</div>
