# MCP Chatbot & Tooling (DeepLearning.AI Course Project)

This repository contains work completed as part of the DeepLearning.AI course  
**“MCP: Build Rich-Context AI Apps with Anthropic.”**

The project focuses on developing a practical understanding of **Model Context Protocol (MCP)** by building a multi-server, tool-enabled chatbot that integrates Claude models with external context providers.

---

## Overview

The goal of this project is to explore how MCP enables large language models to interact with external tools, resources, and services in a **structured, protocol-driven way**, rather than through ad-hoc prompt engineering.

Concretely, this repository demonstrates:

- How to run multiple MCP servers (filesystem, web fetch, research/arXiv)
- How to connect to those servers over stdio using MCP client sessions
- How to discover tools, prompts, and resources dynamically
- How to route model tool calls to the correct MCP server
- How to manage lifecycle, cleanup, and shutdown in an async MCP application
- How Anthropic’s Claude models reason over tools using MCP

---

## Key Components

### MCP Chatbot
A command-line chatbot powered by Anthropic’s Claude models that:
- Accepts natural language queries
- Decides when to call tools exposed by MCP servers
- Executes those tools via MCP client sessions
- Feeds structured results back to the model for further reasoning

### MCP Servers
The chatbot connects to multiple MCP servers, including:
- **Filesystem server** – controlled access to local files
- **Fetch server** – safe, read-only web requests
- **Research server** – domain-specific tools (e.g. arXiv search, paper retrieval)

Servers are launched as subprocesses and communicated with over stdio, following the MCP specification.

### Configuration-Driven Architecture
Server connections are defined declaratively via `server_config.json`, allowing:
- Easy addition/removal of servers
- Environment-specific setups without code changes
- Clear separation between orchestration and implementation

---

## What This Project Is (and Is Not)

**This project is:**
- A learning-focused implementation of MCP concepts
- A reference architecture for tool-enabled LLM applications
- A practical exploration of protocol-based AI system design

**This project is not:**
- A production-ready chatbot
- A polished user interface
- A general-purpose AI assistant

---

## Learning Outcomes

Through this work, the repository demonstrates:
- How MCP formalizes the boundary between models and tools
- Why strict message ordering matters in tool-based LLM systems
- How async process management and stdio-based IPC underpin MCP
- The distinction between model reasoning (Claude) and protocol enforcement (Anthropic + MCP)

---

## Acknowledgements

This work was developed as part of the DeepLearning.AI course  
**“MCP: Build Rich-Context AI Apps with Anthropic.”**

Claude models are provided by **Anthropic**, and the MCP specification is developed by Anthropic as an open protocol for tool-augmented AI systems.
