# Awesome AI Agent Reliability [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools for making AI agents reliable in production: durable execution, exactly-once tool calls, evaluation, benchmarks, tracing and structured output.

[![GitHub stars](https://img.shields.io/github/stars/karthikrshet/awesome-ai-agent-reliability?style=flat)](https://github.com/karthikrshet/awesome-ai-agent-reliability/stargazers) [![Last commit](https://img.shields.io/github/last-commit/karthikrshet/awesome-ai-agent-reliability)](https://github.com/karthikrshet/awesome-ai-agent-reliability/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

A demo agent works once. A production agent has to survive retries, timeouts, flaky tools and model changes without double-charging a customer or silently drifting. This list covers the open-source projects that make that possible, from durable execution engines to eval frameworks and tracing.

**74 hand-picked projects**, reviewed and updated every week. If this list saves you time, star it so other developers can find it too.

## Contents

- [Exactly-Once and Durable Execution](#exactly-once-and-durable-execution)
- [Agent Frameworks with State and Control](#agent-frameworks-with-state-and-control)
- [Evaluation Frameworks](#evaluation-frameworks)
- [Benchmarks](#benchmarks)
- [Observability and Tracing](#observability-and-tracing)
- [Regression Testing and CI](#regression-testing-and-ci)
- [Self-Healing Operations](#self-healing-operations)
- [Reference Agents](#reference-agents)
- [Verifiable and Neuro-Symbolic Decisions](#verifiable-and-neuro-symbolic-decisions)
- [Structured Output](#structured-output)
- [Related Lists](#related-lists)
- [More Awesome Lists](#more-awesome-lists)
- [Contributing](#contributing)

## Exactly-Once and Durable Execution

Make long-running agent work survive crashes and retries without repeating side effects.

- [ekam](https://github.com/karthikrshet/ekam) - MCP proxy that dedupes retried write tool calls so each side effect happens once per intent.
- [temporal](https://github.com/temporalio/temporal) - Durable execution platform for long-running, fault-tolerant workflows.
- [restate](https://github.com/restatedev/restate) - Platform for resilient applications that tolerate infrastructure faults.
- [dbos-transact-py](https://github.com/dbos-inc/dbos-transact-py) - Durable Python workflows backed by Postgres.
- [inngest](https://github.com/inngest/inngest) - Workflow orchestration with durable step functions for AI workflows.
- [conductor](https://github.com/conductor-oss/conductor) - Open-source durable workflow and agent orchestration.
- [workflow](https://github.com/TanStack/workflow) - Type-safe durable execution with resumable runs for TypeScript.
- [workflow](https://github.com/durable-workflow/workflow) - Long-running persistent workflows with retries.
- [inferable](https://github.com/inferablehq/inferable) - Reliable AI workflows with human-in-the-loop and durable execution.
- [workflowbuilder](https://github.com/synergycodes/workflowbuilder) - White-label React workflow builder with durable execution on Temporal and human approvals.

**[Back to top](#contents)**

## Agent Frameworks with State and Control

Frameworks that give you explicit control over state, retries and handoffs.

- [langgraph](https://github.com/langchain-ai/langgraph) - Graph-based framework for stateful, resilient agents.
- [openai-agents-python](https://github.com/openai/openai-agents-python) - Lightweight framework for multi-agent workflows with guardrails and tracing.
- [pydantic-ai](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework from the Pydantic team.
- [adk-python](https://github.com/google/adk-python) - Google's code-first toolkit for building, evaluating and deploying agents.
- [dspy](https://github.com/stanfordnlp/dspy) - Program language models with optimizable modules instead of fragile prompts.
- [kaegis-ai](https://github.com/karthikrshet/kaegis-ai) - Open enterprise AI operating system for building, deploying and governing AI applications.
- [adk-go](https://github.com/google/adk-go) - Google's code-first Go toolkit for building and evaluating agents.

**[Back to top](#contents)**

## Evaluation Frameworks

Measure whether your agent actually does the job, and catch regressions.

- [agent-reliability](https://github.com/karthikrshet/agent-reliability) - Reliability platform for tool-using agents with stateful evals, fault injection and CI gates.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Test prompts, agents and RAG with assertions and model comparisons.
- [deepeval](https://github.com/confident-ai/deepeval) - Pytest-style LLM evaluation framework.
- [evals](https://github.com/openai/evals) - Framework and registry of benchmarks for evaluating LLM systems.
- [inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) - UK AISI framework for large language model evaluations.
- [opik](https://github.com/comet-ml/opik) - Debug, evaluate and monitor LLM apps, RAG and agent workflows.
- [giskard-oss](https://github.com/Giskard-AI/giskard-oss) - Evaluation and testing library for LLM agents.
- [trulens](https://github.com/truera/trulens) - Evaluation and tracking for LLM experiments and agents.
- [mlflow](https://github.com/mlflow/mlflow) - Open-source platform to debug, evaluate and monitor agents and models.
- [OpenJudge](https://github.com/agentscope-ai/OpenJudge) - Unified framework for holistic evaluation and quality rewards.
- [ASSERT](https://github.com/responsibleai/ASSERT) - Requirement-driven evaluation harness for agents and LLM apps.
- [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) - Evaluates agent skills and plugins with quality gates and security checks.
- [future-agi](https://github.com/future-agi/future-agi) - End-to-end platform for tracing, evals, simulations and guardrails.
- [claw-eval](https://github.com/claw-eval/claw-eval) - Evaluation harness for LLM agents with human-verified tasks.

**[Back to top](#contents)**

## Benchmarks

Shared tasks for comparing agents and models.

- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Can models resolve real GitHub issues?
- [tau-bench](https://github.com/sierra-research/tau-bench) - Tool-agent-user benchmark for customer-service style agents.
- [AgentBench](https://github.com/THUDM/AgentBench) - Benchmark for evaluating LLMs as agents across environments.
- [AgentBoard](https://github.com/hkust-nlp/AgentBoard) - Analytical evaluation board for multi-turn agents.
- [agentdojo](https://github.com/ethz-spylab/agentdojo) - Measures agent robustness against prompt-injection attacks.
- [AutomationBench](https://github.com/zapier/AutomationBench) - Benchmark for agents on realistic business workflows.
- [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) - Benchmark for browser agents on everyday tasks.
- [MemoryAgentBench](https://github.com/HUST-AI-HYZ/MemoryAgentBench) - Evaluates memory in agents over multi-turn interactions.
- [ParseBench](https://github.com/run-llama/ParseBench) - Document parsing benchmark for AI agents.
- [meta-agents-research-environments](https://github.com/facebookresearch/meta-agents-research-environments) - Meta's platform for evaluating agents in dynamic, realistic scenarios.
- [AIGov Core runtime enforcement benchmark](https://github.com/AIGovDev/aigov-openai-agents-runtime-benchmark) - Reproducible scripted agent-tool trials comparing authorization, signed execution and independently observed effects.

**[Back to top](#contents)**

## Observability and Tracing

See every LLM call, tool call and cost in production.

- [langfuse](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform with tracing, evals and prompt management.
- [phoenix](https://github.com/Arize-ai/phoenix) - AI observability and evaluation built on OpenTelemetry.
- [helicone](https://github.com/Helicone/helicone) - LLM observability with one line of code.
- [openllmetry](https://github.com/traceloop/openllmetry) - OpenTelemetry-based observability for LLM apps.
- [openlit](https://github.com/openlit/openlit) - OpenTelemetry-native agent and LLM observability with evals and guardrails.
- [agentops](https://github.com/AgentOps-AI/agentops) - SDK for agent monitoring, cost tracking and benchmarking.
- [langwatch](https://github.com/langwatch/langwatch) - Agent observability and evals for AI platform teams.
- [langtrace](https://github.com/Scale3-Labs/langtrace) - OpenTelemetry-based end-to-end observability for LLM apps.
- [agent-prism](https://github.com/evilmartians/agent-prism) - React components for visualizing agent traces.
- [tracegraph-ai](https://github.com/karthikrshet/tracegraph-ai) - Builds a Neo4j evidence graph from traces, logs and test results to explain failures.
- [RagaAI-Catalyst](https://github.com/raga-ai-hub/RagaAI-Catalyst) - SDK for agent observability, tracing and evaluation.
- [traccia-py](https://github.com/traccia-ai/traccia-py) - OpenTelemetry SDK that blocks bad tool calls with spend caps and loop limits.
- [neomundi-integrations](https://github.com/neomundi-io/neomundi-integrations) - Links a model call's OpenTelemetry trace to its NeoMundi measurement by recording the API request ID on a span in the same trace.

**[Back to top](#contents)**

## Regression Testing and CI

Turn production failures into tests that block bad merges.

- [Tracely-ai](https://github.com/Jwuthri/Tracely-ai) - Trace-native CI that turns production agent failures into regression tests.
- [agent-trace](https://github.com/Siddhant-K-code/agent-trace) - Shows what a coding agent's session did and did not prove before you merge.
- [failproofai](https://github.com/FailproofAI/failproofai) - Observability and policy enforcement for agent harnesses.
- [runbook-ai](https://github.com/karthikrshet/runbook-ai) - Turns operational runbooks into evidence-gated agent workflows.
- [ratel](https://github.com/ratel-ai/ratel) - Reads every agent run, finds what breaks and proposes a tested fix.

**[Back to top](#contents)**

## Self-Healing Operations

Agents that detect failures and recover services on their own.

- [aegisheal](https://github.com/karthikrshet/aegisheal) - Monitors services, finds the root cause with an AI agent and auto-recovers with restart or rollback.

**[Back to top](#contents)**

## Reference Agents

Open-source agents built with production guardrails you can study and reuse.

- [Paylane-Support-Agent](https://github.com/karthikrshet/Paylane-Support-Agent) - Payments support agent for refunds, verification and escalations, with a code-level policy guard.
- [gp-support-agent](https://github.com/karthikrshet/gp-support-agent) - Deterministic RAG plus agent architecture built with LangChain and LangGraph.
- [Errand-Agent](https://github.com/karthikrshet/Errand-Agent) - Chat agent that books home-service errands and asks only for what it needs.
- [Career-Agents](https://github.com/karthikrshet/Career-Agents) - Multi-agent career platform with an MCP server and token-efficient routing.

**[Back to top](#contents)**

## Verifiable and Neuro-Symbolic Decisions

Combine ML with deterministic rules so every decision can be explained and checked.

- [NeuroSymbolic-AI](https://github.com/karthikrshet/NeuroSymbolic-AI) - Neuro-symbolic multi-agent platform with calibrated models, forward-chaining rules and SHAP explanations.
- [symbolic-neural-risk-platform](https://github.com/karthikrshet/symbolic-neural-risk-platform) - Hybrid decision support that pairs deep learning with deterministic symbolic logic.
- [A-Hybrid-Symbolic-Neural-Framework-for-Interpretable-Decision-Support](https://github.com/karthikrshet/A-Hybrid-Symbolic-Neural-Framework-for-Interpretable-Decision-Support) - Multi-domain neuro-symbolic decision support with interpretable answers.
- [Robust-Learning](https://github.com/karthikrshet/Robust-Learning) - Methods for training reliable models from noisy labels.

**[Back to top](#contents)**

## Structured Output

Get valid, typed output from models every time.

- [instructor](https://github.com/567-labs/instructor) - Structured outputs for LLMs using Pydantic models.
- [outlines](https://github.com/dottxt-ai/outlines) - Guaranteed structured generation with constrained decoding.
- [guidance](https://github.com/guidance-ai/guidance) - Language for constraining and controlling model output.
- [baml](https://github.com/BoundaryML/baml) - Programming language for typed LLM functions and agents.

**[Back to top](#contents)**

## Related Lists

- [awesome-evals](https://github.com/benchflow-ai/awesome-evals) - Resources for building and evaluating AI agents.
- [Awesome-Agent-Harness](https://github.com/Gloriaameng/Awesome-Agent-Harness) - Survey and references on LLM agent harnesses.

**[Back to top](#contents)**

## More Awesome Lists

Other curated lists from the same maintainer:

- [Awesome Tech Jobs India](https://github.com/karthikrshet/awesome-tech-jobs-india) - open AI, data and software jobs in India, updated every day.
- [Awesome MCP Security](https://github.com/karthikrshet/awesome-mcp-security) - open-source tools, scanners, gateways, guardrails and guides for securing Model Context Protocol (MCP) servers, AI agents and agent skills.
- [Awesome Claude Skills](https://github.com/karthikrshet/awesome-claude-skills) - Claude skills, Claude Code plugins and agent skills (SKILL.md) for engineering, design, writing, marketing, research, security and fundraising.
- [Awesome Coding Agents](https://github.com/karthikrshet/awesome-coding-agents) - open-source AI coding agents, terminal agents, IDE agents, autonomous SWE agents, harnesses, code-context tools and benchmarks.
- [Awesome Indian Payments](https://github.com/karthikrshet/awesome-indian-payments) - open-source SDKs, tools and resources for building payments in India.
- [Awesome Open Source Projects](https://github.com/karthikrshet/awesome-open-source-projects) - open source projects by the curator and the community, where anyone can add their own.
- [Awesome Local Emulators](https://github.com/karthikrshet/awesome-local-emulators) - tools that run clouds, databases, payment gateways and AI APIs on your own machine.
- [Awesome Final Year Projects](https://github.com/karthikrshet/awesome-final-year-projects) - projects that computer science students can run, study and build on.
- [Awesome Indian Language AI](https://github.com/karthikrshet/awesome-indian-language-ai) - speech, translation and language model tools for Indian languages.

## Contributing

Know a project that belongs here? Pull requests are welcome. Star this repository first, read the [contributing guide](CONTRIBUTING.md), then add one line in the right section. Please also follow the author, [karthikrshet](https://github.com/karthikrshet), to see new lists and updates.

**The rules in short**

- Open source, maintained, and the install steps work.
- The line is true, and it says if an account, a payment or a hosted service is needed.
- Safe: no malware, no hidden instructions and no secret data collection.
- Say if the project is yours.
- No spam, no fake stars and no paid places. The [GitHub rules](CONTRIBUTING.md#github-rules) apply to everyone.

Found a broken link or an archived project? [Open an issue](https://github.com/karthikrshet/awesome-ai-agent-reliability/issues/new/choose).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

Curated by [Karthik Rajesh Shet](https://github.com/karthikrshet) ([karthikshet.com](https://karthikshet.com)). To the extent possible under law, the curator has waived all copyright to this list.
