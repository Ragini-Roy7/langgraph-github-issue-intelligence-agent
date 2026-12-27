# LangGraph GitHub Issue Intelligence Agent

A read-only, graph-orchestrated LLM application that retrieves one public GitHub issue and produces a structured triage recommendation. A fixed LangGraph workflow controls retrieval and routing; a Groq-hosted model classifies the issue; Pydantic validates the structured response.

The application is intended for review-oriented triage, not as an issue-management bot. It does not create or modify GitHub issues, and `needs_human_review` is a terminal status signal—not an approval step, notification, or assigned review task. The primary workflow supports public issues only.

**Key technologies:** Python, LangGraph, LangChain Core, LangChain Groq, Groq, Pydantic, HTTPX, and python-dotenv.

## Why this architecture?

Issue classification is a bounded task suitable for an LLM; fetching data, managing workflow state, validating output, and deciding the next application step do not need to be delegated to a model. Keeping those responsibilities in application code makes the workflow inspectable and its routing repeatable, while acknowledging that the model's classification and confidence remain probabilistic.

The implementation separates four concerns:

- **Orchestration:** LangGraph defines the nodes, state transitions, and conditional edges.
- **Inference:** LangChain composes a fixed prompt with the configured Groq chat model for classification only.
- **Validation:** the model response is requested in JSON mode using the `TriageResult` Pydantic schema.
- **Routing:** application code evaluates the validated confidence and missing-information list to choose a terminal status.

This is a fixed, single-pass graph, not an autonomous tool-using loop. The model cannot choose tools, alter the graph, or write to GitHub.

## Architecture

```mermaid
flowchart TD
    U[Terminal CLI: owner, repo, issue number] --> G[LangGraph: TriageState]
    G --> F[fetch_issue_node]
    F -->|HTTPX GET, 10 s timeout| GH[GitHub REST API: public issue]
    GH -->|Issue data; body capped at 4,000 chars| F
    F -->|Fetch error| E[Graph ends with error]
    E --> CLIERR[CLI prints GitHub error]
    F -->|Issue fetched| C[classify_issue_node]
    C --> P[LangChain prompt]
    P --> M[ChatGroq: openai/gpt-oss-20b]
    M -->|JSON-mode response| V[Pydantic TriageResult validation]
    V -->|Validated result| R{confidence < 0.65<br/>or missing information?}
    R -->|Yes| H[review_node<br/>status: needs_human_review]
    R -->|No| D[complete_node<br/>status: completed]
    H --> END1([Graph ends])
    D --> END2([Graph ends])
    END1 --> OUT[CLI prints triage and status]
    END2 --> OUT
```

## Workflow and execution lifecycle

The interactive entry point is `main.py`. It collects an owner, repository name, and issue number, constructs the initial `TriageState`, and invokes the compiled graph.

1. **Fetch (`fetch_issue_node`)** calls `fetch_github_issue`. The client makes an unauthenticated `GET` to GitHub's issue endpoint with a 10-second HTTPX timeout. It returns the issue number, title, body, state, labels, and URL. The body is truncated to its first 4,000 characters.
2. **Fetch routing** ends the graph if the state contains an error; otherwise it proceeds to classification.
3. **Classify (`classify_issue_node`)** creates the configured `ChatGroq` model, composes `triage_prompt` with JSON-mode structured output using `TriageResult`, invokes the chain with the issue title, body, labels, and state, then stores the validated model as a dictionary in graph state.
4. **Classification routing** sends the result to review when `confidence < 0.65` or `missing_information` is non-empty. Otherwise, it sends the result to completion. A confidence of exactly `0.65` with no missing information follows the completion route.
5. **Terminal nodes** set `status` to either `needs_human_review` or `completed` and end the graph. The CLI prints the issue, triage result, and status.

The graph's state carries the CLI inputs and, as execution proceeds, the fetched issue, triage result, error string, and terminal status. The statuses describe this run; they do not represent or change the issue's GitHub state.

**Errors:** GitHub client request and HTTP-status errors are converted to `RuntimeError`s, then the fetch node catches exceptions and stores their message in `error`. The graph ends and the CLI prints that error. Classification, configuration, and model errors are not converted into a triage result; they propagate out of `app.invoke`. Invalid numeric input for the issue number also fails at CLI input parsing.

## Technology stack

| Technology | Responsibility | Architectural purpose |
| --- | --- | --- |
| LangGraph | `StateGraph`, nodes, conditional edges, and graph compilation | Makes the workflow and terminal routing explicit |
| LangChain Core | `ChatPromptTemplate` and runnable composition | Connects the prompt to structured model inference |
| LangChain Groq | `ChatGroq` integration | Provides the application’s Groq chat-model client |
| Groq | Hosts the configured `openai/gpt-oss-20b` model | Performs issue classification from supplied issue evidence |
| Pydantic | `TriageResult` schema and field validation | Enforces output types, category/priority choices, and confidence bounds |
| HTTPX | GitHub REST API request | Provides a synchronous request with an explicit 10-second timeout |
| python-dotenv | Loads `.env` values | Makes `GROQ_API_KEY` available to the application |

The source configures `temperature=0` and `max_retries=2` for `ChatGroq`. These settings do not make model output deterministic or guarantee a successful response.

## Structured output contract

`app/schemas.py` defines the `TriageResult` response:

| Field | Type and allowed values | Meaning |
| --- | --- | --- |
| `category` | Literal: `bug`, `feature_request`, `documentation`, `question`, `other` | Suggested issue category |
| `priority` | Literal: `critical`, `high`, `medium`, `low` | Suggested priority |
| `summary` | `str` | Concise issue summary |
| `reasoning` | `str` | Explanation for the selected category and priority |
| `suggested_labels` | `list[str]` | Proposed labels; not applied to GitHub |
| `missing_information` | `list[str]` | Information that would help assess the issue |
| `confidence` | `float` from `0` to `1`, inclusive | Model-estimated confidence used by the application’s routing rule |

All seven fields are required. The schema constrains category and priority to their listed values and bounds confidence to `[0, 1]`. It converts a string-valued `missing_information` to a one-item list, or to an empty list when the string is blank. The other fields have type validation but no additional length or content rules. Additional keys are not explicitly forbidden by the Pydantic model. JSON-mode structured output and schema validation enforce the expected fields at the model boundary; they do not establish that the content is factually correct.

Confidence is generated by the model and is **not a calibrated probability**. Treat it as one review signal, not as a measured likelihood that the classification is correct.

## Repository structure

```text
.
├── app/
│   ├── config.py             # GROQ_API_KEY loading and ChatGroq configuration
│   ├── github_client.py      # Read-only public GitHub issue REST client
│   ├── graph.py              # Graph construction and conditional routing
│   ├── nodes.py              # Fetch, classify, review, and completion nodes
│   ├── prompts.py            # Classification instructions and prompt template
│   ├── schemas.py            # Pydantic TriageResult contract
│   └── state.py              # LangGraph TriageState TypedDict
├── scripts/
│   └── smoke_test_groq.py    # Manual live Groq connectivity/model check
├── tests/
│   └── test_github_client.py # Manual live GitHub API check; not an automated test
├── .env.example              # Example Groq API key variable
├── requirements.txt          # Empty; dependencies are not pinned
├── main.py                   # Primary interactive CLI entry point
├── demo.py                   # Standalone conditional-routing example
├── triage.py                 # Separate experimental Google GenAI agent
├── triage.txt                # Text artifact; not used by the main application
└── import httpx.txt          # Scratch text artifact; not used by the main application
```

`main.py` is the entry point for the primary Groq-backed application. `demo.py` is a small standalone LangGraph routing example, not part of issue triage. `triage.py` is a separate experiment using a LangChain agent, Google GenAI, and `GOOGLE_API_KEY`; it is not used by the primary graph and requires separate dependencies. The `.txt` artifacts are not imported by the application.

## Setup and installation

### Prerequisites

- Python 3.11 or later is recommended. The repository does not declare or enforce a Python version.
- A Groq API key for classification.
- Network access to `api.github.com` and Groq.

The repository's `requirements.txt` is currently empty, and dependency versions are not pinned. Install the packages used by the primary application explicitly:

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install langgraph langchain-core langchain-groq httpx pydantic python-dotenv
cp .env.example .env
```

**Windows PowerShell**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install langgraph langchain-core langchain-groq httpx pydantic python-dotenv
Copy-Item .env.example .env
```

Edit `.env` and set your key:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

Keep API keys private. `.env` is excluded by `.gitignore`; do not commit it or paste the key into source files, issue content, or logs.

## Running the application

From the repository root, activate the virtual environment, configure `.env`, then run:

```bash
python main.py
```

For example, the prompts accept:

```text
GitHub owner: langchain-ai
Repository name: langgraph
Issue number: 1
```

The following is an **illustrative output format**, not the result of an actual run. Model-generated content varies:

```text
--- ISSUE TRIAGE REPORT ---
Issue: Example issue title
URL: https://github.com/owner/repo/issues/123
Triage: {'category': 'bug', 'priority': 'medium', 'summary': 'Example summary', 'reasoning': 'Example rationale', 'suggested_labels': ['bug'], 'missing_information': [], 'confidence': 0.78}
Status: completed
```

## Testing and verification

The repository does not contain an automated pytest unit or integration suite. Despite its location and filename, `tests/test_github_client.py` is a manually run live API smoke check: it fetches one fixed public issue and prints the response; it contains no assertions.

Run the available checks manually from the repository root:

```bash
python tests/test_github_client.py
python scripts/smoke_test_groq.py
```

The GitHub check requires network access and is subject to GitHub's unauthenticated API rate limits. The Groq check requires a valid `GROQ_API_KEY`, network access, and model availability; it sends a live prompt to the configured model. These checks are not offline tests and do not verify the end-to-end graph or guarantee classification quality.

## Engineering decisions and trade-offs

- **LangGraph for explicit orchestration:** node boundaries and conditional edges make the sequence and terminal outcomes inspectable. This adds a framework dependency for a small workflow, in exchange for a clear graph representation.
- **Pydantic for structured validation:** category, priority, confidence bounds, and field types are checked at the model-output boundary. Validation cannot confirm that a recommendation is true or supported by the issue.
- **Confidence-based deterministic routing:** application code, not the model, applies the `0.65` threshold and missing-information check. This makes the branch rule explicit, but the model-generated confidence is not calibrated and should not be treated as a reliable probability.
- **Read-only GitHub integration:** unauthenticated retrieval of one public issue limits the application's permissions and avoids accidental issue mutations. Private issues and write operations are outside the current scope.
- **Input truncation:** limiting the issue body to 4,000 characters bounds one potentially large prompt field and reduces unnecessary input. This can omit relevant details near the end of long issue descriptions; title and labels are not similarly truncated.
- **Single-pass graph instead of an autonomous agent loop:** this application has no model-selected tools, repeated planning, or self-directed actions. A fixed fetch/classify/route lifecycle is easier to inspect and limits what inference can control, but does not support follow-up questions or iterative investigation.
- **Review status instead of a human approval workflow:** `needs_human_review` communicates that a result merits inspection, but the application does not pause for approval, notify a reviewer, or persist a review task.
- **External issue data:** issue title, truncated body, labels, and state are sent to Groq for classification. Do not process confidential or sensitive issue content unless its use with the configured service is allowed by your data-handling policies.

## Current scope and limitations

- One public GitHub issue per interactive run; no authentication or private-repository support.
- No GitHub write operations, approval UI, notification, assignment, or issue updates.
- No persistence, web UI, API server, batch processing, or telemetry.
- Live GitHub and Groq availability are required for the corresponding workflow steps.
- Dependencies are not pinned in `requirements.txt`, so environment reproducibility is not currently specified.
