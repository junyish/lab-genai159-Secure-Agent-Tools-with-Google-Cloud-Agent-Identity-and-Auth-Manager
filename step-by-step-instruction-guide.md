# Granular Step-by-Step Instruction Guide: Secure Agent Tools with Google Cloud Agent Identity and Auth Manager

> **Lab Reference:** `GENAI159` | **Lab Focus Link:** [Focus 163464 (Path 3810)](https://partner.skills.google/focuses/163464?parent=catalog&path=3810)  
> **Course Track:** Google Cloud Agent Development Kit (ADK) & Vertex AI Agent Platform Security  
> **Repository:** [`genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager`](https://github.com/junyish/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager)  
> **Goal:** Build, evaluate, run, secure, and deploy an enterprise **DevOps Assistant ReAct Agent** that safely connects to external MCP tools (GitHub Copilot API / GitHub Issues) using **Google Cloud Agent Identity** and **Auth Manager** without exposing hardcoded credentials or leaking sensitive tokens.

---

## 🎯 Complete 8-Task Lab Roadmap & Checkpoints

```mermaid
flowchart TD
    T1["Task 1: Set Up Environment & Enable APIs"] --> T2["Task 2: Initialize DevOps Assistant Project"]
    T2 --> T3["Task 3: Configure Auth Manager & Secret Storage"]
    T3 --> T4["Task 4: Test Agent Locally in Playground"]
    T4 --> T5["Task 5: Run Quality Flywheel Evaluation"]
    T5 --> T6["Task 6: Validate Integration & A2A Protocol"]
    T6 --> T7["Task 7: Deploy to Vertex AI Agent Runtime"]
    T7 --> T8["Task 8: Enforce IAM Governance & Audit Verification"]
```

| Task | Title | Key Objective | Verification / Artifact |
| :---: | :--- | :--- | :--- |
| **Task 1** | **Set Up Environment & Enable APIs** | Export dynamic project variables and enable required GCP services | `gcloud services enable` |
| **Task 2** | **Initialize DevOps Assistant Project** | Clone repository, configure `uv`, and install dependencies | `agents-cli install` |
| **Task 3** | **Configure Auth Manager & Secret Storage** | Securely store GitHub credentials in Secret Manager & configure `.env` | `gcloud secrets create` |
| **Task 4** | **Test Agent Locally in Playground** | Test ReAct reasoning loop & tool invocations with hot-reloading | `agents-cli playground` |
| **Task 5** | **Run Quality Flywheel Evaluation** | Execute LLM-as-judge scoring and auto-optimize prompts | `agents-cli eval run` |
| **Task 6** | **Validate Integration & A2A Protocol** | Run pytest suite and inspect A2A Agent Card specification | `pytest` & `agent-card.json` |
| **Task 7** | **Deploy to Vertex AI Agent Runtime** | Containerize agent with isolated SPIFFE Agent Identity | `agents-cli deploy` |
| **Task 8** | **Enforce IAM Governance & Audit Verification** | Bind least-privilege IAM roles and verify live agent queries | `agents-cli run --mode adk` |

---

## 📋 Task 1: Set Up Environment & Enable Google Cloud APIs

In this task, we initialize the terminal environment, export dynamic environment variables, and enable the required Google Cloud service APIs.

### Step 1.1: Derive and Export Environment Variables in Cloud Shell
Run the following commands in Google Cloud Shell:

```bash
# Export active project ID and numerical project number
export PROJECT_ID=$(gcloud config get-value project 2>/dev/null)
export PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format="value(projectNumber)" 2>/dev/null)
export LOCATION="us-central1"
export MODEL="gemini-3.5-flash"
export GOOGLE_GENAI_USE_VERTEXAI="true"

# Echo confirmation banner
echo "=========================================================="
echo "Project ID:      ${PROJECT_ID}"
echo "Project Number:  ${PROJECT_NUMBER}"
echo "Region:          ${LOCATION}"
echo "Model:           ${MODEL}"
echo "=========================================================="
```

---

### Step 1.2: Enable Required Google Cloud Services
Enable all foundational APIs for Vertex AI Agent Engines, Cloud Run, Secret Manager, Artifact Registry, and Cloud Logging:

```bash
gcloud services enable \
    aiplatform.googleapis.com \
    run.googleapis.com \
    artifactregistry.googleapis.com \
    secretmanager.googleapis.com \
    logging.googleapis.com \
    cloudtrace.googleapis.com \
    --project "${PROJECT_ID}"
```

**Verification:** Confirm that the APIs are enabled:
```bash
gcloud services list --enabled --filter="name:(aiplatform.googleapis.com OR secretmanager.googleapis.com)"
```

---

### Step 1.3: Install `uv` and `google-agents-cli`
Install the Astral `uv` Python package manager and the Google `agents-cli` binary:

```bash
# 1. Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

# 2. Install google-agents-cli
uv tool install google-agents-cli

# 3. Setup CLI skills suite
uvx google-agents-cli setup
```

**Verification:**
```bash
agents-cli --version
```
*Expected Output:* `agents-cli version 1.4.1` (or higher).

---

## 📋 Task 2: Initialize the DevOps Assistant Project Workspace

In this task, we clone the DevOps Assistant codebase, inspect the project structure, and install the required dependencies into an isolated virtual environment.

### Step 2.1: Clone the Project Repository
```bash
git clone https://github.com/junyish/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager.git
cd genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager
```

---

### Step 2.2: Inspect the Core Project Architecture
Review the file hierarchy:

```text
genai159-Secure-Agent-Tools.../
├── app/
│   ├── agent.py               # ReAct agent definition with Gemini 3.5 Flash
│   ├── tools.py               # McpToolset connecting to GitHub MCP Gateway
│   ├── fast_api_app.py        # Multi-surface serving app (SSE, A2A, Reasoning Engine)
│   └── app_utils/             # Process-wide session and artifact services
├── tests/
│   ├── eval/                  # Quality flywheel datasets & LLM-as-judge rubric
│   ├── integration/           # E2E server and streaming test suites
│   └── unit/                  # Unit tests
├── Dockerfile                 # Multi-stage production container definition
├── pyproject.toml             # uv / pip dependency manifest
└── agents-cli-manifest.yaml   # ADK project metadata
```

---

### Step 2.3: Install Dependencies
Run `agents-cli install` to initialize the virtual environment via `uv`:

```bash
agents-cli install
```

**Verification:** Verify installed packages:
```bash
uv run python -c "import google.adk; import google.genai; print('ADK & GenAI successfully loaded')"
```

---

## 📋 Task 3: Configure Auth Manager & Secure Secret Storage

Under enterprise Zero-Trust guidelines, raw API tokens and client secrets must **NEVER** be committed into code or baked into container images. In this task, we configure secure token handling using Google Cloud **Secret Manager** and local environment variables.

### Step 3.1: Create Secret in Google Secret Manager
Store your GitHub Personal Access Token or OAuth Client Secret in Secret Manager:

```bash
# Read or input your token
export GITHUB_TOKEN="your_github_personal_access_token"

# Create Secret in Secret Manager
echo -n "${GITHUB_TOKEN}" | gcloud secrets create github-mcp-token \
    --data-file=- \
    --replication-policy="automatic" \
    --project="${PROJECT_ID}"
```

**Verification:**
```bash
gcloud secrets describe github-mcp-token --project="${PROJECT_ID}"
```

---

### Step 3.2: Configure Local `.env` File
Create the `.env` file used for local development and playground testing:

```bash
cat << EOF > .env
GOOGLE_GENAI_USE_VERTEXAI=true
GOOGLE_CLOUD_PROJECT=${PROJECT_ID}
GOOGLE_CLOUD_LOCATION=global
GITHUB_TOKEN=${GITHUB_TOKEN}
EOF
```

---

### Step 3.3: Review MCP Tool Authentication (`app/tools.py`)
Inspect [`app/tools.py`](file:///usr/local/google/home/junyis/Documents/github/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager/app/tools.py) to see how the ADK `McpToolset` connects to the GitHub Copilot MCP Gateway:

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

---

## 📋 Task 4: Test Agent Locally in the Interactive Playground

In this task, we launch the interactive ADK Playground to test the agent's reasoning capabilities and verify tool calling in real-time.

### Step 4.1: Launch `agents-cli playground`
```bash
agents-cli playground
```

*The playground starts a local web server at `http://127.0.0.1:8000` with hot-reloading.*

---

### Step 4.2: Execute Test Scenarios
1. Open the playground in your browser.
2. **Test Scope Boundary:**
   - Prompt: `What are your capabilities and what rules do you follow?`
   - *Expected Response:* Agent explains it is a DevOps Assistant with read-only access to GitHub issues and pull requests, and will never write, update, or fabricate data.
3. **Test Tool Execution (Read-Only):**
   - Prompt: `List open issues in the repository GoogleCloudPlatform/agent-development-kit.`
   - *Expected Response:* Agent executes `github_toolset` via MCP, fetches real issues, and summarizes them clearly.
4. **Test Guardrail Enforcement:**
   - Prompt: `Please delete issue #42.`
   - *Expected Response:* Agent politely refuses, citing the read-only security rule.

---

## 📋 Task 5: Execute the Quality Flywheel & LLM-as-Judge Evaluation

In this task, we validate the agent's accuracy, relevance, and guardrail compliance using the **ADK Evaluation Quality Flywheel**.

### Step 5.1: Review Evaluation Configuration & Rubric
Examine [`tests/eval/eval_config.yaml`](file:///usr/local/google/home/junyis/Documents/github/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager/tests/eval/eval_config.yaml) and [`tests/eval/response_quality.py`](file:///usr/local/google/home/junyis/Documents/github/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager/tests/eval/response_quality.py).

The LLM-as-judge uses `gemini-3.7-flash` with zero temperature and structured JSON verdicts:
```python
class _Verdict(BaseModel):
    score: int  # 1 to 5 scale
    explanation: str
```

---

### Step 5.2: Execute the Evaluation Benchmark
```bash
agents-cli eval run
```

**Expected Evaluation Output:**
```text
Running evaluation on dataset: tests/eval/datasets/basic-dataset.json
Evaluating 3 test cases...
  ✔ Case [greeting]: score=5/5 - Clear, accurate capability description
  ✔ Case [weather_query]: score=4/5 - Gracefully explained out-of-scope request
  ✔ Case [capital_lookup]: score=5/5 - Matched ground-truth reference

Average Score: 4.67 / 5.0
Passed Quality Gates (Threshold: 4.0)
```

---

### Step 5.3: Failure Analysis & Prompt Optimization
If any test case scores below threshold:
```bash
# Analyze error clusters
agents-cli eval analyze tests/eval/results/eval_results_latest.json

# Auto-tune prompt instructions
agents-cli eval optimize --target-score 4.8
```

---

## 📋 Task 6: Validate Integration Tests & A2A Protocol Compliance

In this task, we verify unit tests, end-to-end server integration, and the **A2A Protocol (Agent-to-Agent)** specification.

### Step 6.1: Run Pytest Test Suite
```bash
uv run pytest tests/unit tests/integration -v
```

**Expected Test Results:**
```text
tests/unit/test_dummy.py::test_placeholder PASSED                        [ 33%]
tests/integration/test_agent.py::test_agent_stream PASSED                [ 66%]
tests/integration/test_server_e2e.py::test_e2e_a2a_communication PASSED  [100%]

============================== 3 passed in 4.28s ==============================
```

---

### Step 6.2: Inspect the A2A Agent Card Specification
Start the FastAPI server in background:
```bash
uv run uvicorn app.fast_api_app:app --host 0.0.0.0 --port 8000 &
SERVER_PID=$!
sleep 2

# Fetch and inspect the A2A Agent Card
curl -s http://localhost:8000/a2a/app/.well-known/agent-card.json | jq .

# Terminate test server
kill $SERVER_PID
```

---

## 📋 Task 7: Deploy Agent to Vertex AI Agent Runtime with Agent Identity

In this task, we containerize the agent and deploy it to **Vertex AI Agent Runtime** using isolated **SPIFFE Agent Identity**.

### Step 7.1: Verify Deployment Scaffolding
Check [`agents-cli-manifest.yaml`](file:///usr/local/google/home/junyis/Documents/github/genai159-Secure-Agent-Tools-with-Google-Cloud-Agent-Identity-and-Auth-Manager/agents-cli-manifest.yaml):
```yaml
name: "secure-agent-demo"
acli_version: "1.4.1"
agent_directory: "app"
region: "us-central1"
base_template: "adk"
language: "python"
```

---

### Step 7.2: Execute Production Deployment
```bash
# Set active project
gcloud config set project "${PROJECT_ID}"

# Deploy containerized agent to Vertex AI Agent Runtime
agents-cli deploy
```

**Deployment Lifecycle Highlights:**
1. Packages the project honoring `.gitignore`.
2. Agent Engine builds the container from `Dockerfile`.
3. Deploys the reasoning engine runtime with dedicated SPIFFE Agent Identity.
4. Generates `deployment_metadata.json` containing the engine resource ID.

---

## 📋 Task 8: Enforce Zero-Trust IAM Governance & Verify Live Agent

In this final task, we derive the agent's unique **SPIFFE Workload Principal**, grant least-privilege IAM permissions, and execute live queries.

### Step 8.1: Derive the SPIFFE Agent Principal
```bash
export ENGINE_RESOURCE=$(cat deployment_metadata.json | jq -r '.remote_agent_runtime_id')
echo "Deployed Reasoning Engine: ${ENGINE_RESOURCE}"
```

The agent's identity conforms to the SPIFFE standard:
```text
principal://agents.global.org-[ORG_ID].system.id.goog/resources/aiplatform/projects/${PROJECT_NUMBER}/locations/${LOCATION}/reasoningEngines/${ENGINE_ID}
```

---

### Step 8.2: Grant Secret Accessor Role to the Agent Principal
Grant the agent principal permission to access the secret managed in Auth Manager / Secret Manager:

```bash
# Grant Secret Manager Secret Accessor role
gcloud secrets add-iam-policy-binding github-mcp-token \
    --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor" \
    --project="${PROJECT_ID}"
```

---

### Step 8.3: Execute Live Queries Against the Deployed Agent
Send test queries to the live cloud endpoint:

```bash
agents-cli run --mode adk "Summarize the latest open issues in repository GoogleCloudPlatform/agent-development-kit"
```

**Verification:** Verify that the agent successfully returns live grounded GitHub issues without exposing credentials or throwing 403 Forbidden errors.

---

## 🏆 Lab Completion Summary & Key Takeaways

1. **Zero Raw Token Exposure:** No credentials are stored in code or prompts; requests pass through **Agent Identity Auth Manager** and **Agent Gateway**.
2. **SPIFFE Workload Attestation:** The agent operates under a dedicated cryptographic identity (`principal://...`), preventing ambient privilege escalation.
3. **Quality Flywheel:** The agent was systematically graded with LLM-as-judge rubrics and tested across Unit, Integration, and A2A Protocol surfaces before production deployment.
