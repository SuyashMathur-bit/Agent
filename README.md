# AI Agents — Learning and Experimentation

A hands-on learning repository exploring the development of AI agents, inspired by the [**Hugging Face AI Agents Course**](https://huggingface.co/learn/agents-course).

This repository documents my journey of understanding how AI agents work, how they interact with external tools, how LLMs make tool-selection decisions, and how different agent frameworks can be used to build intelligent applications.

The project is currently in its early development stage, with experiments, notebooks, and implementations being added as I continue learning.

## Overview

The primary goal of this repository is to develop a practical understanding of agentic AI through experimentation and implementation.

Topics explored include:

- Fundamentals of AI agents and agent architecture.
- Tool calling and function integration.
- LLM-powered decision-making.
- Agent orchestration using LangGraph.
- Building agents with Hugging Face smolagents.
- Running open-source LLMs locally using Ollama.
- Exploring LoRA fine-tuning using PEFT.
- Basic agent evaluation and observability.

## Repository Structure

```text
Agent/
│
├── FirstAgent.ipynb
│   └── First LangGraph-based AI agent
│
├── Untitled8_Colab_fixed.ipynb
│   └── Hugging Face smolagents implementation
│
├── LoRa.ipynb
│   └── LoRA fine-tuning and tool-use experiments
│
└── train-00000-of-00001.parquet
    └── Dataset used for guest information retrieval
```

## Experiments and Implementations

### 1. First AI Agent — LangGraph

**Notebook:** `FirstAgent.ipynb`

An initial implementation exploring how an LLM can interact with multiple tools through an agent workflow.

Key concepts:

- LangGraph `StateGraph` for agent orchestration.
- `ToolNode` for executing external tools.
- `tools_condition` for conditional tool routing.
- Tool binding with an LLM.
- Local inference using Qwen 2 through Ollama.

**Tools explored:**

- DuckDuckGo Search — web information retrieval.
- Weather Information — basic weather tool experiment.
- Hugging Face Hub Statistics — retrieving model information.
- Guest Information Retriever — searching guest records using BM25.

### 2. Hugging Face smolagents

**Notebook:** `Untitled8_Colab_fixed.ipynb`

Experimenting with the Hugging Face smolagents framework to understand code-based agents and tool integration.

Topics include:

- `CodeAgent` implementation.
- Custom tool development.
- Connecting Qwen 2 (7B) through Ollama.
- Using LiteLLM for model integration.
- Gradio-based user interface.
- Running experiments in Google Colab.

### 3. LoRA Fine-Tuning and Tool-Use Experiments

**Notebook:** `LoRa.ipynb`

An introductory experiment exploring parameter-efficient fine-tuning and the relationship between language models and external tools.

Topics include:

- Qwen 2.5 model experimentation.
- LoRA configuration using PEFT.
- Preparing a small instruction-style dataset.
- Fine-tuning and saving LoRA adapters.
- Exploring how an LLM can be exposed to external tool descriptions.
- Experimenting with web search functionality.

## Technology Stack

| Technology        | Purpose                         |
| ----------------- | ------------------------------- |
| Python            | Core programming language       |
| Hugging Face      | Models and agent learning       |
| LangGraph         | Agent orchestration             |
| LangChain         | Tool integration                |
| smolagents        | Agent development               |
| Ollama            | Local LLM inference             |
| Qwen 2 / Qwen 2.5 | Open-source language models     |
| PEFT              | Parameter-efficient fine-tuning |
| LoRA              | Model adaptation                |
| BM25              | Information retrieval           |
| DuckDuckGo        | Web search                      |
| Gradio            | Interactive interface           |
| Langfuse          | Agent observability and tracing |
| Google Colab      | Experimentation environment     |

## Getting Started

Most experiments are designed to run in Google Colab.

1. Clone the repository:

   ```bash
   git clone https://github.com/SuyashMathur-bit/Agent.git
   ```

2. Open the repository notebooks in Google Colab.

3. Install the dependencies specified in the respective notebooks.

4. Configure the required model and inference environment.

5. Execute the notebook cells sequentially.

**Note:** Some experiments require additional configuration, such as installing Ollama, downloading model weights, or configuring API credentials.

## Learning Objectives

Through this repository, I aim to understand:

- How AI agents differ from traditional LLM applications.
- How models decide when and which tools to use.
- How tool calling works internally.
- How agent workflows are designed using graphs.
- How local models can be integrated into agent architectures.
- How fine-tuning and tool integration relate to each other.
- How to evaluate agent behavior and trace execution.

## Current Status

**Early Development — Learning and Experimentation**

This repository is a work in progress. The current implementations are educational experiments rather than production-ready systems.

I will continue expanding it with more advanced agent architectures, tool integrations, model experiments, and evaluation techniques.


## Learning Resources

- [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course)
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [Hugging Face smolagents](https://huggingface.co/docs/smolagents/index)
- [Hugging Face PEFT](https://huggingface.co/docs/peft/index)
- [Ollama Documentation](https://ollama.com/)

---

**Author:** Suyash Mathur

**Repository:** [AI Agents — GitHub](https://github.com/SuyashMathur-bit/Agent)

*Learning, building, experimenting, and understanding Agentic AI one implementation at a time.*
