# intake-agent

> Converts unstructured intake requests into validated structured work orders.

![CI](https://github.com/Jlowpez/intake-agent/actions/workflows/ci.yml/badge.svg)
![Phase](https://img.shields.io/badge/phase-2__in__development-06b6d4)
![Status](https://img.shields.io/badge/status-placeholder-yellow)

## Status

This agent is currently in development as part of a 42-week agentic AI portfolio build.
Active development begins **Week 10 (Phase 2)**. Full README, architecture diagrams, eval results, and demo will be published at Phase 2 completion.

## What This Agent Does

`intake-agent` accepts unstructured natural-language requests (e.g., emails, form submissions, verbal descriptions) and converts them into validated, structured work orders. It detects missing required fields, asks targeted clarification questions, and maps requests to the appropriate procedures — dramatically reducing manual intake processing time.

## Agentic Pattern: Structured Output Agent + Tool Use

The agent uses an LLM to extract structured data from free text, then validates the output against a schema using tool calls. A clarification loop handles incomplete inputs by generating targeted follow-up questions.

## Evaluation Targets

| Metric | Target | Method |
|--------|--------|--------|
| Field Extraction | ≥90% | 20 test scenarios, field-by-field |
| Gap Detection | 100% | 5 intentionally incomplete inputs |
| Procedure Mapping | ≥85% | Compare to manual assignments |
| Speed vs Manual | ≥60% faster | Timed comparison |

## Production Path

Replace the synthetic request dataset and procedure mapping table with your organization's data sources. The structured output schema and validation logic are unchanged — only the reference data differs.

## Part of a Larger System

→ [ops-orchestrator](https://github.com/Jlowpez/ops-orchestrator) — full platform view

| Agent | Pattern | Status |
|-------|---------|--------|
| [knowledge-navigator](https://github.com/Jlowpez/knowledge-navigator) | RAG Agent | 🔄 Active |
| **intake-agent** | Structured Output | ⏳ Phase 2 |
| [compliance-checker](https://github.com/Jlowpez/compliance-checker) | Multi-Agent Pipeline | ⏳ Phase 3 |
| [workload-scheduler](https://github.com/Jlowpez/workload-scheduler) | Planner-Executor | ⏳ Phase 4 |
| [ops-orchestrator](https://github.com/Jlowpez/ops-orchestrator) | Orchestrator | ⏳ Phase 5 |
