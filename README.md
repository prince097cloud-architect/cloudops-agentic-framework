# CloudOps Agentic Framework (CAF)

A modular **multi-agent framework** that automates cloud infrastructure governance using **LangChain**, **LangGraph**, and the **Model Context Protocol (MCP)**. Designed to perform intelligent CloudOps actions — detect, reason, and remediate issues across AWS services autonomously.

---

## 🧠 Overview

**CloudOps Agentic Framework (CAF)** brings **Agentic AI** into Cloud Operations (CloudOps). It enables multiple specialized AI agents to collaborate — read, reason, and act — across cloud infrastructure in a controlled and auditable manner.

---

## ⚙️ Key Features

* 🧠 **Boss + Junior Agent Architecture** – a central orchestrator coordinates multiple specialized agents.
* ☁️ **AWS-Aware Agents** – includes EC2, KMS, and S3 governance agents for optimization and compliance.
* 🔄 **MCP Integration Layer** – provides a standardized interface for secure cloud operations.
* ⚡ **Concurrent Execution** – powered by **LangGraph**, enabling parallel task orchestration.
* 🧩 **Prompt Templates** – define clear roles, reasoning context, and structured decision outputs.
* 🧰 **Extensible Design** – easily plug in new tools, services, or agents (e.g., RDSAgent, CloudWatchAgent).

---

## 🧩 Architecture Overview

```text
                ┌──────────────┐
                │  Boss Agent  │
                └──────┬───────┘
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
 ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
 │  EC2 Agent  │ │  KMS Agent  │ │  S3 Agent   │
 └─────────────┘ └─────────────┘ └─────────────┘
         │             │             │
         └─────────────┴─────────────┘
                 via MCP Layer
```

---

## 🚀 Example Use Cases

* **EC2 Optimization:** Detect EC2 instances with <5% CPU utilization for 7+ days and stop them.
* **KMS Governance:** Enforce KMS key rotation across all customer-managed keys.
* **S3 Compliance Checks:**

  * Detect and fix missing encryption
  * Ensure versioning is enabled
  * Block public access
  * Audit overly permissive bucket policies

---

## 🧰 Tech Stack

* [LangChain](https://github.com/langchain-ai/langchain)
* [LangGraph](https://github.com/langchain-ai/langgraph)
* [boto3](https://github.com/boto/boto3)
* [OpenAI / GPT Models](https://platform.openai.com/)
* **Model Context Protocol (MCP)** for tool integration
* Python 3.10+

---

## 🧩 MCP Role

MCP acts as the **standardized bridge** between LLM agents and your cloud toolset — defining *how* agents can safely interact with AWS resources (e.g., stop EC2 instances, enable KMS rotation) through a governed interface.

This allows your agents to reason about *intent* (what should be done) while MCP enforces *execution control* (what’s allowed to be done).

---

## 📈 Planned Extensions

* 🕵️ **CloudWatchAgent** – detects anomalies in metrics (CPU, memory, latency).
* 🧾 **ReportingAgent** – sends daily summaries to Slack or ServiceNow.
* 🔐 **IAMPolicyAgent** – audits IAM roles for least privilege enforcement.

---

## 🚧 Project Setup

```bash
# Clone repo
git clone https://github.com/<your-org>/cloudops-agentic-framework.git
cd cloudops-agentic-framework

# Create and activate venv
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the demo
python main.py
```

---

## 🧾 Example Output

```text
🔹 EC2Agent:
  Found 2 idle instances (i-0abc123, i-0def456)
  Action: stopped both.

🔹 KMSAgent:
  Found 1 key with rotation disabled (key-9xyz)
  Action: rotation enabled.

🔹 S3PolicyAgent:
  Found 3 buckets with public access policies.
  Action: disabled public access.

✅ BossAgent Summary:
  Total 6 issues found.
  4 actions performed.
  2 recommendations suggested.
```

---

## 🧩 License

This project is for internal demo and research purposes. Licensed under the MIT License.

---

## ✍️ Author

**Prince Akash** – Cloud Engineer | AI-Driven Cloud Automation Enthusiast
