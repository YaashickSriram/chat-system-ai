# AI Chat System — Architecture

## Overview
POC AI Chat System using FastAPI, LangGraph ReAct agents, Azure OpenAI (GPT-4o), and Snowflake as data source.

## Data Flow
Snowflake DB → CSV Snapshot (snapshots/) → Pandas DataFrame → ReAct Tools → LangGraph Agent → FastAPI → User

## Module Responsibilities

| Module | Responsibility | Must NOT |
|---|---|---|
| app/data/ | Snowflake connection, CSV sync, DataFrame loading | Contain business logic |
| app/tools/ | Pandas-based query tools (5 tools) | Call Snowflake directly |
| app/agent/ | LangGraph ReAct agent, tool wiring, system prompt | Format API responses |
| app/main.py | FastAPI routes only | Contain agent logic |
| app/config.py | Env loading and validation | Have default secrets |

## Tools
1. List Tool — filter by column/value, return list
2. Comparison Tool — compare two subsets
3. Aggregation Tool — group by dimension, compute stats
4. Direct Query Tool — parameterized structured lookup
5. Trend Analysis Tool — time-series grouping

## Key Constraints
- Agent must ONLY reference data returned by tools (no hallucination)
- CSV snapshot decouples LLM from live DB calls
- All tool errors must return strings, never raise to the agent
- max_iterations=10 on LangGraph agent (anti-loop guard)