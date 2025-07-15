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


```mermaid
graph TD
    A[User Input] --> B[Intent Classifier]
    B --> C{Route Decision}
    C -->|Q&A| D[Q&A Agent]
    C -->|Summarization| E[Summary Agent️]
    C -->|Calculation| F[Calculator Agent]
    
    D --> G[Memory Update]
    E --> G
    F --> G
    
    G --> H[Response]
    
    I[Document Retriever️] --> D
    I --> E
    I --> F
    
    J[Tool Logger] --> D
    J --> E  
    J --> F
```

## Project Structure

```
doc_assistant_project/
├── src/
│   ├── schemas.py        # Pydantic models
│   ├── retrieval.py      # Document retrieval
│   ├── tools.py          # Agent tools
│   ├── prompts.py        # Prompt templates
│   ├── workflow.py       # LangGraph workflow
│   └── agent.py          # Main agent
├── sessions/            # Saved conversation sessions
├── main.py              # Entry point
├── requirements.txt     # Dependencies
└── README.md           # This file
```

## Getting Started

### Prerequisites
- Python 3.9+
- OpenAI API key

### Installation

1. Clone the repository:
```bash
cd /Users/gp/GolangProjects/doc_assistant_project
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
