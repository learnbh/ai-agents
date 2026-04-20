# AI Agent with LangChain

This repository contains four notebooks that move from the high-level LangChain agent API to explicit LangGraph workflows and MCP-based integrations.

## Notebook Overview

1. [`1_intro_agents.ipynb`](1_intro_agents.ipynb)
   Covers the high-level LangChain v1 runtime with `create_agent(...)`, `@tool`, message-based invocation, trace inspection, and checkpoint-backed short-term memory.
2. [`2_more_agents.ipynb`](2_more_agents.ipynb)
   Rebuilds the agent loop with the LangGraph Graph API using explicit state, reducers, routing, graph rendering, streaming, and checkpoint inspection.
3. [`3_agent_workflows.ipynb`](3_agent_workflows.ipynb)
   Focuses on workflow-oriented patterns such as structured output, streaming, and interrupt-driven review flows.
4. [`4_mcp.ipynb`](4_mcp.ipynb)
   Connects LangChain to a local MCP server, loads tools/resources/prompts through `MultiServerMCPClient`, and uses those capabilities through an agent.
## Scope

- understand why `create_agent(...)` is the primary high-level LangChain API
- see how LangChain agents are built on LangGraph
- inspect `HumanMessage`, `AIMessage`, and `ToolMessage` traces directly
- compare a regular LLM call with an agent runtime loop
- work with explicit LangGraph state, reducers, checkpoints, and interrupts
- use structured output and interrupt-driven review boundaries in workflow-style graphs
- integrate external tools, resources, and prompts through MCP

## Architecture at a glance

```mermaid
flowchart LR
    U["User request"] --> N1["Notebook 1: LangChain runtime"]
    N1 --> N2["Notebook 2: LangGraph control flow"]
    N2 --> N3["Notebook 3: workflow patterns"]
    N3 --> N4["Notebook 4: MCP integration"]
    N1 -. "built on" .-> LG["LangGraph runtime"]
    N4 --> MCP["MCP servers"]
```

## Official references

- [LangChain Agents](https://docs.langchain.com/oss/python/langchain/agents)
- [What's new in LangChain v1](https://docs.langchain.com/oss/python/releases/langchain-v1)
- [LangChain Structured Output](https://docs.langchain.com/oss/python/langchain/structured-output)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart)
- [Thinking in LangGraph](https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph)
- [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangChain MCP](https://docs.langchain.com/oss/python/langchain/mcp)
- [MCP Python SDK](https://py.sdk.modelcontextprotocol.io/)

## Setup

All notebooks expect a local `.env` file with:

```text
GROQ_API_KEY=<your groq api key>
```

You can generate a Groq API key for free from the [Groq console](https://console.groq.com/playground).

## Environment

Please make sure you **use this repository as a template** and set up a new virtual environment. You can use the following commands:

### **`macOS`**

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### **`Windows`**

For `PowerShell` CLI:

```PowerShell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For `Git-Bash` CLI:

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The [requirements.txt](requirements.txt) file contains all libraries and dependencies needed to execute the notebooks.

## MCP Support Files

Notebook 4 uses the local MCP server implementation in [support/mcp_ops_server.py](support/mcp_ops_server.py). The notebook reads that file directly and connects to it over stdio so the protocol flow stays visible end to end.

## Mermaid Diagrams

This repo uses Mermaid diagrams in the README and notebooks.

For the best Mermaid experience in VS Code, install:

- [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid)

GitHub also renders Mermaid in standard Markdown views, which makes the diagrams easy to read in pull requests and repository previews.
