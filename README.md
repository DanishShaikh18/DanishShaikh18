# Danish Shaikh

**Applied AI · LLM evaluation · Cloud engineering**  
Navi Mumbai, India · [LinkedIn](https://www.linkedin.com/in/danish-shaikh-b6442a212/) · [Email](mailto:danish89761@gmail.com) · [LeetCode](https://leetcode.com/u/danishshaikh18/)

I build AI applications in Python. I’m especially interested in what happens when an agent has conflicting information, needs someone to review a decision, or generates code for the wrong API version.

## Current research · [CloudBench AI](https://github.com/DanishShaikh18/cloudbench-ai)

**Can a model write code for the version of a cloud API you actually use?**

For my MCA research, I compared four approaches using the same model on 20 tasks involving Google Cloud, Python SDKs, Terraform and debugging. Eleven tasks specified a package or provider version.

| Approach | Fully correct | Version compatible |
| --- | ---: | ---: |
| Base model | 6/20 | 10/11 |
| Retrieval-augmented generation (RAG) | 14/20 | 11/11 |
| Supervised fine-tuning (SFT) | 8/20 | 6/11 |
| Retrieval-augmented fine-tuning (RAFT) | 16/20 | 11/11 |

Both retrieval approaches passed every version check, yet both missed some tasks. That’s why I score version compatibility and overall correctness separately.

This is a small pilot. I didn’t run generated code against live cloud services or apply Terraform changes.

[Explore the tasks](https://github.com/DanishShaikh18/cloudbench-ai/blob/HEAD/frontend/src/data/benchmark_tasks.json) · [Read the rubric](https://github.com/DanishShaikh18/cloudbench-ai/blob/HEAD/frontend/src/data/rubric.json) · [Inspect the results](https://github.com/DanishShaikh18/cloudbench-ai/blob/HEAD/frontend/src/data/semantic_metrics_verified.json)

## Selected projects

| Project | What I built |
| --- | --- |
| [Bank Research Gateway](https://github.com/DanishShaikh18/Bank-Research-Gateway) | A Google ADK agent that routes questions between internal policies and web search, with checks for sensitive data before external calls. |
| [Expense Approval Agent](https://github.com/DanishShaikh18/Expense-Approval-Agent) | A LangGraph workflow that checks receipts for duplicates and policy violations in parallel, then saves progress when a reviewer needs to step in. |
| [Log-to-JSON Parser](https://github.com/DanishShaikh18/Fine-Tuned-Log-to-JSON-Parser) | A Llama 3.2 1B model fine-tuned with QLoRA to extract structured data from logs. I deployed it for CPU inference on Cloud Run. |
| [Multi-Agent RAG](https://github.com/DanishShaikh18/Multi-Agent-RAG-System) | A document assistant that retrieves passages with FAISS, removes duplicate results and cites the source pages. |
| [LLM Evaluation Pipeline](https://github.com/DanishShaikh18/LLM-Evaluation-Pipeline) | An LLM judge that compares generated answers with references and explains its scores for correctness, completeness, relevance and hallucination risk. |

## Tools I use

- **AI and retrieval** · LangGraph, Google ADK, LangChain, Gemini, FAISS, ChromaDB, pgvector
- **Model training and inference** · Unsloth, QLoRA, GGUF, llama.cpp
- **Backend and cloud** · Python, FastAPI, PostgreSQL, Docker, Google Cloud, Terraform, GitHub Actions

## Beyond code

I’m completing my MCA in 2027. I’ve contributed to healthcare software, led operations at GDG on Campus and co-founded Vertex, a developer community that grew to 450+ members.

*A little better with every iteration.*
