# DocDacity Intelligent Document Assistant

An AI Document Assistant built with LangChain and LangGraph that can answer questions and provide summaries on stored documents.

## Project Overview

This project implements LangGraph document assistant/agent that demonstrates:
- Multi-step LangChain workflows with tool usage
- Structured output parsing with Pydantic
- State management and conversation memory
- LangGraph workflow orchestration
- Simulated retrieval

## Architecture

![](./docs/langgraph_agent_architecture.png)

## Project Structure
```
doc_assistant_project/
├── src/
│   ├── schemas.py        # Pydantic models
│   ├── retrieval.py      # Document retrieval
│   ├── tools.py          # Agent tools
│   ├── prompts.py        # Prompt templates
│   ├── agent.py          # LangGraph workflow
│   └── assistant.py      # Main agent
├── sessions/             # Saved conversation sessions
├── main.py               # Entry point
├── requirements.txt      # Dependencies
└── README.md             # This file
```

## Getting Started

### Prerequisites
- Python 3.9+
- OpenAI API key

### Installation

1. Clone the repository:
```bash
cd <repository_path>
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Create a `.env` file:
```bash
cp .env.example .env
# Edit .env and add your OpenAI API key
```

### Running the Assistant

```bash
python main.py
```

## Usage Examples

### Example 1: Question Answering
```
Prompt: What's the total amount in invoice INV-001?
```

### Example 2: Document Summarization
```
Prompt: Summarize all contracts in the system
```

### Example 3: Calculations
```
Prompt: Calculate the sum of all invoice totals
```
