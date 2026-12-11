# AI Product Discovery and Planning Assistant (Agentic AI Studio)

An end-to-end AI Innovation and Product Design Studio that transforms raw business requirements into structured product concepts, prioritized feature backlogs, technical feasibility assessments, phased roadmaps, and executive product proposals.
This project demonstrates how distinct agentic frameworks complement different stages of the same product-planning lifecycle—combining LangChain, LangGraph, Google ADK (via LiteLLM), and Azure OpenAI.

## Architecture Overview

The pipeline executes four sequential, state-dependent tasks:
1. Task 1 — Product Discovery Agent (LangChain): Validates business input, invokes product-analysis tools (estimate_market_sizing, evaluate_constraint_alignment), and extracts a Pydantic-validated ProductDiscoveryReport containing 1 product name, 2 user personas, and 5 core features.
2. Task 2 — Stateful Product Planning Workflow (LangGraph): Executes an 8-node StateGraph (analyze_requirements → prioritize_features → assess_feasibility → create_roadmap → generate_proposal → review_proposal) with conditional routing that loops through revise_proposal until approved or a revision limit is reached.
3. Task 3 — Multi-Agent Collaboration (Google ADK + LiteLLM): Runs three specialized agents asynchronously (Product Analyst, Solution Design, Product Manager) with scoped instructions and word limits, followed by a serial review workflow (Product Reviewer → Final Strategy Agent).
4. Task 4 — Framework Comparison & Best Practices (pandas + LangChain): Evaluates each framework on empirical outputs (word count, concept coverage, capability score), ranks them, recommends a primary framework, and verifies overall completion status.

## Repository Structure

<pre>
ASCII
├── product_discovery_assistant.ipynb   # Main executable Jupyter Notebook (Tasks 1–4)
├── requirements.txt                    # Python dependencies
├── .env.example                        # Template for environment variables (no secrets)
├── .gitignore                          # Excludes .env, virtual environments, and cache files
├── screenshots/                        # Validated output screenshots for Tasks 1–4
│   ├── task1_discovery_report.png
│   ├── task2_planning_tables.png
│   ├── task3_agent_status.png
│   └── task4_comparison_summary.png
└── docs/
    └── Project_Report.md               # Comprehensive project documentation
</pre>

## Setup & Installation


1. Prerequisites

* Python 3.10+
* Visual Studio Code (with Jupyter extension) or JupyterLab
* An active Azure OpenAI deployment (endpoint, API key, API version, and deployment name)

2. Clone & Create Virtual Environment
<pre>
bash
git clone <your-public-repo-url>
cd <your-repo-folder>

python -m venv .venv</pre>
#### On Windows:
<pre>.venv\Scripts\activate</pre>
#### On macOS/Linux:
<pre>source .venv/bin/activate</pre>


3. Install Dependencies
<pre>
bash
pip install -r requirements.txt
</pre>

### Azure OpenAI Configuration

Create a .env file in the project root directory (never commit .env to GitHub):
<pre>
#.env file
AZURE_OPENAI_ENDPOINT="https://<your-resource-name>.openai.azure.com/"
AZURE_OPENAI_API_KEY="<your-azure-openai-api-key>"
AZURE_OPENAI_API_VERSION="2024-08-01-preview"
AZURE_OPENAI_DEPLOYMENT_NAME="<your-deployment-name>"
</pre>

## How to Run the Notebook

1. Open the project folder in Visual Studio Code.
2. Open product_discovery_assistant.ipynb and select your activated venv Python kernel.
3. Run all cells sequentially from top to bottom (Run All):
    
	* Task 1 consumes the supplied business requirement and saves discovery_report.
	* Task 2 initializes PlanningState from discovery_report and outputs tabular prioritized features and roadmap phases.
	* Task 3 consumes task2_output["final_plan"] asynchronously and outputs the multi-agent status table and consolidated strategy.
	* Task 4 aggregates outputs from Tasks 1–3 to generate the framework ranking, best-practice score, and final validation status.
    



