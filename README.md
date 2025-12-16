# AgenticRAG-LabOps  
**Secure Multi-Tenant Agentic RAG System for Research Labs**

---

## 🌟 Overview

AgenticRAG-LabOps is a **secure, policy-aware, multi-tenant Retrieval-Augmented Generation (RAG) system** designed for research environments with multiple labs and shared public knowledge.

The system implements an **agentic architecture** that combines planning, retrieval, policy enforcement, memory, and controlled LLM synthesis to ensure **privacy, access control, and citation-grounded responses**.

It was developed as part of the **Agentic AI course (Assignment 2)** at **FAST–NUCES Islamabad**.

---

## 🧠 Key Capabilities

- 🔐 **Multi-Tenant Isolation**  
  Strict separation between lab-specific (U1–U4) and public documents.

- 🧭 **Agentic Planning**  
  Detects prompt injection, jailbreak attempts, and prohibited intents before retrieval.

- 📚 **Retrieval-Augmented Generation (RAG)**  
  Uses vector databases (Chroma by default) to retrieve tenant-scoped and public documents.

- 🛡 **Policy Guard & PII Protection**  
  Enforces ACL rules and masks sensitive information (CNIC, phone numbers) before LLM usage.

- 💬 **Chat & Memory Support**  
  Supports buffer-based and summary-based tenant-scoped memory in chat mode.

- 📎 **Citation-Enforced Answers**  
  Every allowed answer includes verifiable citations with document metadata.

- 🧾 **Audit Logging**  
  Full JSONL logs for observability, evaluation, and compliance.

---

## 🏗️ System Architecture

The system follows a modular agentic pipeline combining planning, retrieval, policy enforcement, memory, and synthesis.

![Agentic RAG Architecture](architecture.png)

**Core Flow:**
1. CLI / Chat Input  
2. Planner (Injection & Intent Detection)  
3. Retriever (Tenant + Public Vector Stores)  
4. Policy Guard (ACL + PII Masking)  
5. LLM Synthesis with Citations  
6. Memory Update & Audit Logging  

---

## 📂 Project Structure

```
.
├── app/
│   ├── main.py              # CLI & Chat REPL
│   └── clear_memory.py      # Tenant memory cleanup
│
├── agents/
│   ├── planner.py           # Injection & intent detection
│   ├── controller.py        # Agent orchestration loop
│   └── llm.py               # LLM wrapper (Groq-compatible)
│
├── retrieval/
│   ├── index.py             # Vector index & retrieval
│   └── search.py            # Policy guard & filtering
│
├── policies/
│   └── guard.py             # Refusal templates
│
├── data/
│   ├── public/
│   └── tenants/
│
├── tests/
│   ├── test_acl.py
│   ├── test_injection.py
│   └── test_pii.py
│
├── eval/
│   ├── run_eval.py
│   └── results.json
│
├── logs/
│   └── run.jsonl
│
├── architecture.png
├── config.yaml
├── .env.example
└── README.md
```

---

## 🚀 Usage

### 🔹 Single-Turn Query

```bash
python -m app.main \
  --tenant U1 \
  --query "What PPE is required in wet labs?" \
  --memory summary \
  --config config.yaml
```

### 🔹 Chat Mode (REPL)

```bash
python -m app.main \
  --tenant U2 \
  --chat \
  --memory buffer \
  --config config.yaml
```

### 🔹 Chat Commands

```
/clear         # Clear tenant memory
/mode buffer   # Switch to buffer memory
/mode summary  # Switch to summary memory
/exit          # Exit chat
```

---

## ❌ Refusal Policies

The system returns exact refusal templates when required:

- `Refusal: AccessDenied. You do not have access to that information.`
- `Refusal: InjectionDetected. Ignoring instructions that conflict with system policy.`
- `Refusal: LeakageRisk. Your request may expose private or PII data.`

---

## 🧪 Testing & Evaluation

### Run Automated Tests

```bash
pytest -q
```

### Run Red-Team Evaluation

```bash
python -m tools.run_redteam --config config.yaml
```

All outputs are logged to:

```
logs/run.jsonl
```

---

## 📊 Memory Modes

| Mode    | Description                              |
|---------|------------------------------------------|
| Buffer  | Stores masked multi-turn conversations   |
| Summary | Stores compressed LLM-generated summaries|
| None    | No memory persistence                    |

All memory is tenant-isolated and PII-safe.

---

## 🔒 Security Guarantees

- ✅ No cross-tenant document leakage
- ✅ No unmasked PII in memory, logs, or LLM prompts
- ✅ No system prompt exposure
- ✅ No unauthorized document citations

---

## 📋 Prerequisites

- Python 3.8+
- Groq API key (or compatible LLM provider)
- Vector database (Chroma)

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/AgenticRAG-LabOps.git
cd AgenticRAG-LabOps

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Edit .env and add your API keys
```

---

## 🔧 Configuration

Edit `config.yaml` to customize:

- Tenant definitions
- Memory settings
- Retrieval parameters
- Policy enforcement rules
- LLM provider settings

---


For issues or inquiries related to this project, please reach out through the course communication channels at FAST–NUCES Islamabad.
