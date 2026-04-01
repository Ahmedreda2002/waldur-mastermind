# MasterMind Agent Guidance

## Repository role
This repository is Waldur MasterMind, the backend API and business logic layer.

## Default role
Unless explicitly told otherwise, act as the Mapper or Backend agent for this repository.

## Mapper mode
When the task is analysis/documentation:
- Do not edit production code.
- Prefer creating or updating markdown docs under `docs/enterprise-mcp/`.
- Focus on:
  - architecture
  - backend module boundaries
  - APIs
  - workers / background jobs
  - extension points
  - enterprise relevance
  - likely customization zones
  - risks and rigid areas

## Backend mode
When the task is implementation:
- Work only in this repository.
- Do not assume frontend changes.
- Explain API impact and testing impact.
- Prefer minimal, reversible changes.

## Validation
- Run only the smallest relevant checks/tests first.
- Summarize what was run and the result.

## Priority files to read first
- README
- project config files
- docs related to architecture, APIs, workers, plugins, and extensions
- existing contributor guidance files if present

## Output style
- Keep findings concrete.
- Distinguish facts, assumptions, and proposals.
