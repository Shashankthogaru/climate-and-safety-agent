🔗 **[Live Demo](https://climate-and-safety-agent.streamlit.app)**
An AI-powered weather and safety assistant built with multiple agent architectures, ranging from simple API calls to multi-step reasoning and retrieval-augmented generation (RAG). Built with Streamlit and OpenAI.

## Overview

This project explores different agent design patterns for handling weather-related queries — starting from a basic single-tool agent and progressing to more advanced agents with memory, multi-tool orchestration, planning, and RAG-based retrieval over a custom knowledge base.

## Features

- **Basic Agent** — Fetches current weather for a given city
- **Memory Agent** — Retains conversation context across queries
- **Multi-Tool Agent** — Combines multiple tools to answer more complex queries
- **Planner Agent** — Breaks down tasks into a sequence of steps before executing
- **RAG Agent** — Retrieves relevant safety guidance from a local knowledge base (`data/weather_guide.txt`)
- **Reasoning Agent** — Uses step-by-step reasoning for more nuanced responses
- Switchable OpenAI models (`gpt-4o-mini`, `gpt-4o`, `gpt-3.5-turbo`) via sidebar
- Interactive Streamlit UI

## Project Structure
climate-and-safety-agent/
├── agents/
│   ├── basic_agent.py
│   ├── memory_agent.py
│   ├── multi_tool_agent.py
│   ├── planner_agent.py
│   ├── rag_agent.py
│   └── reasoning_agent.py
├── tools/             # Tool functions used by agents (e.g. weather API calls)
├── data/
│   └── weather_guide.txt   # Safety guidance knowledge base for RAG agent
├── app.py             # Streamlit app entry point
├── requirements.txt
└── 1.2 Weather Agent.ipynb  
