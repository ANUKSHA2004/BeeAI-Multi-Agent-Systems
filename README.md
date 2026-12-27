# BeeAI Framework – Building Agentic AI Systems

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![BeeAI](https://img.shields.io/badge/Framework-BeeAI-FFB800)
![AI](https://img.shields.io/badge/AI-Multi--Agent-6C63FF)
![Pydantic](https://img.shields.io/badge/Pydantic-Data%20Validation-E92063)

## Overview

This repository explores the development of intelligent, autonomous AI agents and multi-agent systems using the BeeAI Framework. It demonstrates how large language models, custom tools, memory management, structured outputs, and collaborative agents can be integrated to solve real-world problems.

The project progresses from fundamental conversational AI implementations to advanced multi-agent orchestration and human-in-the-loop workflows.

## Key Features

- Autonomous AI agent development
- Multi-agent collaboration and orchestration
- Conversational memory management
- Custom tool and function integration
- Structured outputs using Pydantic
- Requirement-based agent execution
- Human-in-the-loop approval mechanisms
- Asynchronous task execution
- Intelligent workflow automation
- Multi-agent travel planning

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| BeeAI Framework | Agent development and orchestration |
| Large Language Models | Reasoning and response generation |
| Pydantic | Data validation and structured outputs |
| Asyncio | Asynchronous execution |
| Logging | Execution monitoring and debugging |
| GitHub | Version control |

## System Architecture

The following conceptual architecture illustrates how the multi-agent travel planning system coordinates specialized tools, manages user approval, and generates personalized recommendations.

![System Architecture](BeeAI-Architecture.png)

## Project Structure

```text
BeeAI-Multi-Agent-Systems/
├── t1.py
├── t2.py
├── t3.py
├── t4.py
├── t5.py
├── t6.py
├── t7.py
├── t8.py
├── t9.py
├── t10.py
├── t11.py
├── t12.py
├── BeeAI-Architecture.png
├── BeeAI-Sample-Output.png
├── .gitignore
└── README.md
```

## Core Concepts

### 1. Chat Model Integration

Integrates large language models to process natural language queries and generate context-aware responses.

### 2. Memory Management

Maintains conversational context to support meaningful interactions across multiple exchanges.

### 3. Structured Outputs

Uses Pydantic schemas to generate consistent, validated, and reusable data.

### 4. Custom Tool Integration

Extends agent capabilities through custom functions and specialized tools.

### 5. Requirement-Based Agents

Implements agents that follow predefined requirements and execution constraints.

### 6. Multi-Agent Orchestration

Coordinates specialized agents to complete complex tasks through task delegation and collaborative execution.

### 7. Human-in-the-Loop

Introduces user approval before selected tool executions, supporting greater control over agent actions.

## Installation and Setup

### Prerequisites

- Python 3.11 or later recommended
- Git
- Pip
- Access to a compatible LLM provider

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/BeeAI-Multi-Agent-Systems.git
cd BeeAI-Multi-Agent-Systems
```

### Create a Virtual Environment

```bash
python3 -m venv venv
```

### Activate the Environment

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Install Core Dependencies

```bash
pip install beeai-framework pydantic python-dotenv
```

Install any additional provider-specific dependencies required by the individual scripts.

### Environment Configuration

Configure the credentials required by your selected LLM provider.

Example `.env` configuration for OpenAI-based implementations:

```env
OPENAI_API_KEY=your_api_key_here
```

Ensure the application loads the environment variables before execution.

Never commit API keys or sensitive credentials to GitHub.

## Usage

Run individual implementations using the following commands.

```bash
python t1.py
```

Run the multi-agent travel planner.

```bash
python t12.py
```

Review and approve tool execution requests when prompted.

## Featured Application — Multi-Agent Travel Planner

The travel planning application demonstrates how specialized agents and tools collaborate to generate personalized travel recommendations.

### Capabilities

- Destination research
- Cultural and historical insights
- Language assistance
- Local etiquette recommendations
- Personalized itinerary generation
- User-controlled tool execution

### Sample Input

> I am planning a two-week cultural trip to Tokyo and Osaka. I want to experience traditional Japanese culture and historical landmarks. I speak only English and would like guidance on local customs and cultural etiquette.

### Sample Output

![Sample Output](BeeAI-Sample-Output.png)

The illustrated output demonstrates a possible itinerary and is provided for demonstration purposes.

## Workflow

```mermaid
flowchart TD
    A[User Query] --> B[Travel Coordinator]
    B --> C[Task Analysis]
    C --> D[Tool Selection]
    D --> E{User Approval}
    E -->|Approved| F[Specialized Tool Execution]
    E -->|Declined| G[Replan]
    G --> B
    F --> H[Collect Results]
    H --> I{More Information Required}
    I -->|Yes| D
    I -->|No| J[Generate Final Response]
    J --> K[Personalized Travel Plan]
```

## Learning Outcomes

- Understanding agentic AI architecture
- Designing autonomous and collaborative agents
- Implementing memory-aware AI applications
- Developing reusable custom tools
- Validating structured LLM responses
- Managing asynchronous workflows
- Implementing responsible agent execution
- Building modular multi-agent applications

## Future Enhancements

- Interactive Gradio or Streamlit dashboard
- Retrieval-Augmented Generation integration
- Persistent conversational memory
- Real-time travel information integration
- Automated agent performance evaluation
- Docker-based deployment
- Multilingual support

## Acknowledgements

This project was developed as part of the hands-on learning experience in **Building Agentic AI Systems with the BeeAI Framework** through IBM Skills Network.

## References

- [BeeAI Framework](https://github.com/i-am-bee/beeai-framework)
- [Python Documentation](https://docs.python.org/3/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [IBM Skills Network](https://skills.network/)

## Author

**Anuksha Karthikesan**
M.tech Data Science

Artificial Intelligence | Generative AI | Agentic AI | Multi-Agent Systems

