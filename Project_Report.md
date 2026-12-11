# Capstone Project Report: AI Product Discovery and Planning Assistant


## 1. Introduction

• 1.1 Problem Statement: Product teams spend excessive manual effort analyzing business problems, defining personas, prioritizing features, and drafting proposals—leading to inconsistent output depth and poor scalability across ideas.<br/>
• 1.2 Project Objective: Build an automated AI Innovation and Product Design Studio tailored for Technology Consulting that accelerates product discovery and standardizes planning decisions.<br/>
• 1.3 Target Constraints & Scope: Designed to be affordable, transparent, and maintainable by a small product-development team, taking a single supplied business requirement end-to-end across four sequential tasks.

## 2. Implementation Overview

• 2.1 Underlying Reasoning Engine (Azure OpenAI): Configuration of AzureChatOpenAI and LiteLLM routing via environment variables for secure, low-temperature structured inference.<br/>
• 2.2 Task 1 — Product Discovery Agent Design (LangChain):<br/>
	• Schema enforcement using Pydantic (ProductDiscoveryReport, UserPersona, CoreFeature).<br/>
	• Tool-calling design (estimate_market_sizing and evaluate_constraint_alignment) and input validation inside ProductDiscoveryAgent. <br/>
• 2.3 Task 2 — Stateful Planning Workflow & Routing Logic (LangGraph):<br/>
	• Design of the shared PlanningState (TypedDict) tracking requirements, scope, RICE-prioritized features, feasibility, roadmap, and review metadata.<br/>
	• Execution flow across the 8 workflow nodes and conditional routing (route_after_review) enforcing quality approval or a bounded MAX_REVISIONS safeguard. <br/>
• 2.4 Task 3 — Multi-Agent Collaboration Pattern (Google ADK & Serial Review): <br/>
	• Asynchronous execution (asyncio.gather + InMemorySessionService) of three scoped specialist agents (Product Analyst, Solution Design, Product Manager). <br/>
	• Sequential handoff pipeline (SequentialAgent) passing outputs from Product Reviewer to Final Strategy Agent. <br/>
• 2.5 Task 4 — Framework Comparison Methodology:
	• Definition of framework profiles, expected product-planning concepts, quantitative scoring formulas (output presence, word count, concept coverage), and best-practice checklist evaluation. <br/>

## 3. Results & Empirical Evidence

(Paste your executed notebook outputs and reference your screenshots here)
• 3.1 Product Discovery Report (Task 1 Output):
	• Generated product name, problem analysis, two target personas, and five prioritized core features. <br/>
• 3.2 Finalized Product Plan (Task 2 Output):
	• Tabular summary of RICE-prioritized features and phased delivery roadmap. <br/>
	• Review score, revision count, and finalized proposal summary. <br/>
• 3.3 Multi-Agent Collaboration Outputs (Task 3 Output): <br/>
	• Agent execution status and word-count table.
	• Consolidated specialist insights and final executive strategy. <br/>
• 3.4 Framework Ranking & Final Recommendation (Task 4 Output): <br/>
	• Empirical comparison table (Word Count, Concept Coverage %, Capability Score, Rank). <br/>
	• Evidence-based justification for recommending LangGraph (or your top-scoring framework) as the primary orchestration framework for a small product team. <br/>
	• Best-practice coverage score and overall task validation table. <br/>

## 4. Conclusion

• 4.1 Key Insights: Trade-offs observed between linear chains (LangChain), cyclic state graphs (LangGraph), and role-based multi-agent runners (Google ADK). <br/>
• 4.2 Project Limitations: Reliance on in-memory session state, single-concept scope, and static mock analysis tools rather than live market APIs. <br/>
• 4.3 Future Enhancements: Integrating persistent database checkpointers (PostgreSQL/Redis), live web/competitor search tools, human-in-the-loop approval gates, and a lightweight web UI. <br/>