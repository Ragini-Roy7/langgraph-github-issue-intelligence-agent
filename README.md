# LangGraph GitHub Issue Intelligence Agent

A focused, terminal-based proof of concept for turning a public GitHub issue into a structured, reviewable triage suggestion. The workflow combines **LangGraph** for explicit orchestration, **LangChain** for prompt-to-model composition, **Groq** for inference, and **Pydantic** for validating the model response.

> **Safety and scope:** This project is read-only. It suggests a classification; it does not create, edit, label, assign, or close GitHub issues. Low-confidence or incomplete results are marked for human review, but the current CLI does not pause for approval or create a review task.

## Why this project

Issue triage is a useful example of where an LLM should be one bounded step in a controlled application workflow—not the owner of the entire process. This POC separates data retrieval, model classification, output validation, and deterministic routing so a reviewer can see what the system decided and why.

It demonstrates:

- **Graph-based orchestration:** a typed state moves through fetch, classify, and terminal routing nodes.
- **Structured LLM output:** a Pydantic schema constrains categories, priorities, and confidence values.
- **Human-in-the-loop routing:** a deterministic threshold and missing-information check flag uncertain results.
- **External API integration:** issue data is retrieved from GitHub's REST API with timeouts and explicit fetch errors.
- **Prompt and data boundaries:** the prompt instructs the model to use supplied issue evidence and not invent missing details; issue bodies are capped before inference.

## Workflow

```mermaid
flowchart TD
    A([START]) --> B[Fetch public GitHub issue]
    B -->|Fetch error| Z([END with error])
    B -->|Issue fetched| C[Classify with Groq]
    C --> D{confidence < 0.65<br/>or missing information?}
    D -->|Yes| E[Set status: needs_human_review]
    D -->|No| F[Set status: completed]
    E --> Z
    F --> Z
```

1. The CLI collects a repository owner, repository name, and issue number.
2. `fetch_issue_node` calls the GitHub REST API and returns the issue title, body, state, labels, and URL. The body is truncated to **4,000 characters**.
3. `classify_issue_node` builds a LangChain prompt and invokes the configured Groq chat model with JSON-mode structured output.
4. Pydantic validates the result against `TriageResult`; the graph then routes on the returned confidence and missing-information list.
5. The CLI prints the source issue, triage object, and final workflow status.

The review route currently records a status and ends the graph. It is a review signal, not an interactive approval gate.

## Technology and design

| Component | Role in this project |
| --- | --- |
| **LangGraph** | Defines the `StateGraph`, node boundaries, conditional edges, and end states. |
| **LangChain Core** | Composes `ChatPromptTemplate` with the model's structured-output runnable. |
| **LangChain Groq** | Connects to Groq using `ChatGroq`. |
| **Groq** | Hosts the configured `openai/gpt-oss-20b` model. |
| **Pydantic** | Validates the model response, including enum values and confidence range. |
| **HTTPX** | Fetches issue data from GitHub with a 10-second timeout. |
| **python-dotenv** | Loads `GROQ_API_KEY` from the local `.env` file. |

The primary workflow is a **fixed, single-pass graph**, not a tool-calling agent loop. The graph determines which application step runs next; the LLM is only used for classification. The GitHub request is unauthenticated and intended for public issues.

## Triage contract

`app/schemas.py` defines the `TriageResult` model. The response contains:

| Field | Contract |
| --- | --- |
| `category` | `bug`, `feature_request`, `documentation`, `question`, or `other` |
| `priority` | `critical`, `high`, `medium`, or `low` |
| `summary` | Concise issue summary |
| `reasoning` | Explanation for the selected category and priority |
| `suggested_labels` | Proposed labels; suggestions only |
| `missing_information` | Information needed to assess the issue |
| `confidence` | Number from `0` to `1`; a model estimate, **not a calibrated probability** |

For compatibility with model output, a string-valued `missing_information` is normalized to a one-item list (or an empty list if blank). The graph sets `needs_human_review` when confidence is below `0.65` **or** the list is non-empty; otherwise it sets `completed`. These statuses describe this run, not the issue's GitHub state.

## Quick start

### Prerequisites

- Python **3.11+**
- A [Groq API key](https://console.groq.com/keys)
- Network access to `api.github.com` and Groq

The repository's `requirements.txt` is currently empty and dependencies are not pinned. Install the packages used by the main workflow explicitly:

```bash
python -m venv .venv
```

Activate the environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

Install dependencies and configure the key:

```bash
python -m pip install --upgrade pip
python -m pip install langgraph langchain-core langchain-groq httpx pydantic python-dotenv
```

Copy `.env.example` to `.env`, then set the key:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

For example, create the file with `cp .env.example .env` on macOS/Linux or `Copy-Item .env.example .env` in PowerShell, then replace the placeholder value.

Keep `.env` private; it is excluded by `.gitignore`. Never commit an API key.

### Run

From the repository root:

```bash
python main.py
```

Example inputs:

```text
GitHub owner: langchain-ai
Repository name: langgraph
Issue number: 1
```

The program prints the issue title and URL, the validated triage fields, and either `needs_human_review` or `completed`. GitHub fetch failures are printed as errors. Model/configuration errors are not converted into successful-looking triage output.

## Repository map

```text
.
├── app/
│   ├── config.py                 # Loads GROQ_API_KEY and configures ChatGroq
│   ├── github_client.py          # Public GitHub issue REST API client
│   ├── graph.py                 # StateGraph, conditions, and graph compilation
│   ├── nodes.py                 # Fetch, classify, review, and completion nodes
│   ├── prompts.py               # Classification instructions and input template
│   ├── schemas.py               # Pydantic TriageResult contract
│   └── state.py                 # LangGraph TriageState TypedDict
├── scripts/
│   └── smoke_test_groq.py        # Manual Groq connectivity/model smoke check
├── tests/
│   └── test_github_client.py     # Manual live GitHub API smoke check
├── .env.example                  # Example environment variable
├── requirements.txt              # Currently empty; dependencies are not pinned
├── main.py                       # Interactive CLI for the primary graph
├── demo.py                       # Small, separate LangGraph conditional-routing demo
├── triage.py                     # Experimental Google GenAI/LangChain agent prototype
├── triage.txt                    # Text copy of the experimental prototype
└── import httpx.txt              # Scratch text artifact; not part of the main workflow
```

`main.py` is the entry point for the Groq-backed LangGraph application. `demo.py` is a standalone routing example. `triage.py` is a separate experiment using Google GenAI, not the primary application; it prompts for a Google API key and needs optional `langchain` and `langchain-google-genai` packages plus `GOOGLE_API_KEY`. The `.txt` artifacts are not imported by the main application.

## Smoke checks

These scripts make live network/API calls; they are manual smoke checks, not a pytest-based automated test suite:

```bash
python tests/test_github_client.py
python scripts/smoke_test_groq.py
```

The GitHub script fetches a fixed public issue. The Groq script requires a valid `GROQ_API_KEY` and sends a prompt to the configured model.

## Security, privacy, and current limitations

- **Read-only integration:** the application has no GitHub write operations, authentication, or private-repository support.
- **External data processing:** issue title, body, labels, and state are sent to Groq for classification. Do not submit confidential or sensitive issue data unless your organization's data-handling policy permits it.
- **Model uncertainty:** Pydantic validates shape and bounds, not factual correctness. The confidence is generated by the model and is not calibrated.
- **Human review is a flag only:** no approval UI, interrupt/resume flow, assignment, or notification is implemented.
- **No persistence or service layer:** state is in-memory for a single CLI run; there is no database, API server, web UI, batch mode, or telemetry.
- **Operational constraints:** GitHub requests are unauthenticated and subject to public API rate limits. Network and Groq availability are required.
- **Dependency management:** dependencies are not recorded or pinned in `requirements.txt`, so reproducibility across environments is not yet addressed.

## Technical feasibility demonstrated

**GitHub Issue Intelligence Agent | Python, LangGraph, LangChain, Groq, Pydantic**

> This POC demonstrates a technically feasible pattern for combining deterministic workflow control with bounded LLM inference: live public-issue retrieval, graph-based state transitions, structured model output, Pydantic validation, and confidence-based routing can work together in a dependable application workflow.

Optional technical detail for a project description:

> Designed explicit fetch/classify/review/complete nodes and conditional routing in LangGraph; composed a prompt and Groq model with LangChain; enforced category, priority, and confidence constraints using a Pydantic schema.

Keep claims aligned with the current implementation: this project produces triage recommendations but does not modify GitHub issues or implement a human approval workflow.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `GROQ_API_KEY is missing from .env` | Confirm `.env` exists at the repository root and contains a valid `GROQ_API_KEY`. |
| GitHub API error | Check the owner, repository, issue number, public visibility, and current unauthenticated API rate limit. |
| `Unable to connect to GitHub.` | Check network access to `api.github.com`. |
| `needs_human_review` | The model returned confidence below `0.65` or listed missing information; inspect the result manually. |
| Groq smoke check or classification fails | Check the key, network, account/model availability, and installed compatible dependencies. |
