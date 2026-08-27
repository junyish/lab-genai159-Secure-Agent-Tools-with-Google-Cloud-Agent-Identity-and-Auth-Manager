# Comprehensive Step-by-Step Instruction Guide: Secure Agent Tools with Google Cloud Agent Identity and Auth Manager

> **Lab Reference:** `GENAI159` | **Focus Course / Path:** Focus 163464 (Path 3810)  
> **Repository:** [`genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager`](https://github.com/junyish/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager)  
> **Target Framework:** Google Cloud Agent Development Kit (ADK) `v1.4+`, Vertex AI Agent Platform Runtime, Model Context Protocol (MCP), Agent Identity & Auth Manager.  
> **Goal:** Build, evaluate, run, secure, and deploy an enterprise **DevOps Assistant ReAct Agent** that safely connects to external MCP tools (GitHub Copilot API / GitHub Issues) using **Google Cloud Agent Identity** and **Auth Manager** without exposing hardcoded credentials or leaking sensitive tokens.

---

## 🎯 Architectural Overview & Learning Roadmap

```mermaid
flowchart TD
    subgraph S1 ["Phase 1: Environment & Tooling"]
        A1["Install UV & agents-cli"] --> A2["Authenticate gcloud & Setup Project"]
        A2 --> A3["Clone & Inspect DevOps Assistant Project"]
    end

    subgraph S2 ["Phase 2: Agent Logic & MCP Integration"]
        B1["Examine app/agent.py (ReAct Agent)"] --> B2["Configure app/tools.py (GitHub McpToolset)"]
        B2 --> B3["Launch agents-cli playground (Interactive Testing)"]
    end

    subgraph S3 ["Phase 3: Quality Flywheel & Evaluation Loop"]
        C1["Synthesize Test Datasets (agents-cli eval dataset)"] --> C2["Execute LLM-as-Judge Benchmark (agents-cli eval run)"]
        C2 --> C3["Analyze Failures & Optimize Prompts (eval analyze / optimize)"]
    end

    subgraph S4 ["Phase 4: Multi-Surface Integration & A2A Inspector"]
        D1["Run Unit & Integration Tests (pytest)"] --> D2["Verify FastAPI SSE & A2A Agent Card"]
    end

    subgraph S5 ["Phase 5: Secure Production Deployment with Agent Identity"]
        E1["Configure Agent Identity (SPIFFE Attestation)"] --> E2["Attach Auth Manager / Agent Gateway"]
        E2 --> E3["Deploy to Vertex AI Agent Runtime (agents-cli deploy)"]
    end

    S1 --> S2 --> S3 --> S4 --> S5
```

---

## 📋 Task 1: Environment Setup & Prerequisites

In this task, we prepare the local development workstation or Google Cloud Shell environment with the required package managers, Google Cloud SDK, and the Google Agent Development Kit CLI.

### Step 1.1: Set Dynamic Environment Variables
Set your Google Cloud project and target deployment region:

```bash
# Export GCP Project and Region
export PROJECT_ID=$(gcloud config get-value project 2>/dev/null)
export PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format="value(projectNumber)" 2>/dev/null)
export LOCATION="us-central1"
export MODEL="gemini-3.5-flash"
export GOOGLE_GENAI_USE_VERTEXAI="true"

echo "=========================================================="
echo "Project ID:      ${PROJECT_ID}"
echo "Project Number:  ${PROJECT_NUMBER}"
echo "Region:          ${LOCATION}"
echo "Model:           ${MODEL}"
echo "=========================================================="
```

---

### Step 1.2: Enable Google Cloud APIs
Enable the Vertex AI, Cloud Run, Artifact Registry, Secret Manager, and Logging APIs:

```bash
gcloud services enable \
    aiplatform.googleapis.com \
    run.googleapis.com \
    artifactregistry.googleapis.com \
    secretmanager.googleapis.com \
    logging.googleapis.com \
    --project "${PROJECT_ID}"
```

---

### Step 1.3: Install `uv` and `google-agents-cli`
Google ADK uses `uv` for ultra-fast, reproducible dependency management and virtual environments:

```bash
# 1. Install astral-sh uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

# 2. Install google-agents-cli
uv tool install google-agents-cli

# 3. Setup CLI skills
uvx google-agents-cli setup
```

**Verification:**
```bash
agents-cli --version
```
*Expected Output:* `agents-cli version 1.4.1` (or higher).

---

### Step 1.4: Clone the Project Repository & Install Dependencies
Clone the repository and install the project packages:

```bash
git clone https://github.com/junyish/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager.git
cd genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager

# Install dependencies using agents-cli and uv
agents-cli install
```

---

## 📋 Task 2: Configure Agent Logic & GitHub MCP Toolset

In this task, we explore how the agent integrates with external tools via the **Model Context Protocol (MCP)** using the ADK `McpToolset`.

### Step 2.1: Review the DevOps Assistant Agent Logic (`app/agent.py`)
Open [`app/agent.py`](file:///usr/local/google/home/junyis/Documents/github/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager/app/agent.py) to inspect the core ReAct agent definition:

```python
# app/agent.py
from google.adk.agents import Agent
from google.adk.apps import App
from google.adk.models import Gemini
from google.genai import types

from app.tools import github_toolset

import os
import google.auth

_, project_id = google.auth.default()
os.environ["GOOGLE_CLOUD_PROJECT"] = project_id
os.environ["GOOGLE_CLOUD_LOCATION"] = "global"
os.environ["GOOGLE_GENAI_USE_VERTEXAI"] = "True"

INSTRUCTION = """You are the DevOps Assistant. You help developers list and triage their GitHub issues and pull requests.
Your capabilities: You have a GitHub MCP toolset that you can use to perform actions that the user requests.

Rules:
- NEVER write, update, or delete. You are only allowed read access.
- Act on behalf of the signed-in user.
- If a tool returns an authentication or authorization error, guide the user to sign in.
- NEVER fabricate information. Only report real issues returned by tools.
"""

root_agent = Agent(
    name="root_agent",
    model=Gemini(
        model="gemini-3.5-flash",
        retry_options=types.HttpRetryOptions(attempts=3),
    ),
    instruction=INSTRUCTION,
    tools=[github_toolset()],
)

app = App(
    root_agent=root_agent,
    name="app",
)
```

**Key Architectural Insights:**
- **Zero Hallucination Policy:** The system prompt explicitly enforces read-only access and strict factual grounding.
- **Retry Options:** Configured with `types.HttpRetryOptions(attempts=3)` for resilience against transient network spikes.
- **Global Endpoint:** Pinned to `global` for optimal Gemini model routing while runtime engine location is managed dynamically.

---

### Step 2.2: Review the MCP Toolset Definition (`app/tools.py`)
Open [`app/tools.py`](file:///usr/local/google/home/junyis/Documents/github/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager/app/tools.py):

```python
# app/tools.py
from __future__ import annotations
import os
from google.adk.tools.mcp_tool import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

GITHUB_MCP_URL = "https://api.githubcopilot.com/mcp/"
GITHUB_TOKEN = os.environ.get("GITHUB_TOKEN", "")

def github_toolset() -> McpToolset:
    """Returns the McpToolset connecting to the public GitHub Copilot MCP gateway."""
    return McpToolset(
        connection_params=StreamableHTTPConnectionParams(
            url=GITHUB_MCP_URL,
            headers={
                "Authorization": f"Bearer {GITHUB_TOKEN}",
                "X-MCP-Toolsets": "all",
                "X-MCP-Readonly": "true",
            },
        )
    )
```

**Key Security Insights:**
- **Model Context Protocol (MCP):** Connects to remote MCP servers via streamable HTTP (`StreamableHTTPConnectionParams`).
- **Read-Only Enforcement:** Transmits `X-MCP-Readonly: true` in upstream headers.
- **Auth Manager Transition:** While local development uses a temporary `$GITHUB_TOKEN`, production deployments delegate this token handling directly to **Google Cloud Auth Manager / Agent Gateway** to prevent credential exposure.

---

### Step 2.3: Configure Local Environment Variables
Create your local `.env` configuration:

```bash
cat << EOF > .env
GOOGLE_GENAI_USE_VERTEXAI=true
GOOGLE_CLOUD_PROJECT=${PROJECT_ID}
GOOGLE_CLOUD_LOCATION=global
GITHUB_TOKEN=your_github_personal_access_token_here
