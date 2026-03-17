# Event-Driven Agentic Document Workflows

An event-driven AI system that automates end-to-end document processing using agentic workflows, Retrieval-Augmented Generation (RAG), and human-in-the-loop feedback.

This project demonstrates how to design asynchronous, modular pipelines that parse forms, retrieve relevant context from source documents, and generate structured responses, while supporting iterative refinement through user feedback.

---

## Overview

The system processes documents through an event-driven architecture where each step is executed as a workflow node. It supports:

- Parsing structured and unstructured documents
- Retrieving relevant context using RAG
- Generating answers mapped to form fields
- Iterative correction using human feedback
- Voice-based interaction for multimodal input

---

## Architecture

The workflow is built as a directed event-driven pipeline with:

- Event triggers initiating workflow execution
- Modular nodes handling parsing, retrieval, and generation
- Conditional branching for decision-making
- Looping for iterative refinement
- Concurrent execution for performance optimization

Core components:

- Agent orchestration layer (LlamaIndex workflows)
- Vector store for retrieval
- Query engine for contextual answering
- Feedback handler for human-in-the-loop corrections

---

## Project Structure

### 1. Building a Workflow  
Implements a basic event-driven workflow with sequential and asynchronous execution of steps.

### 2. Adding RAG  
Integrates document parsing, vector storage, and retrieval-based query engine for contextual answering.

### 3. Form Parsing  
Extracts form fields, converts them into structured queries, and prepares inputs for the RAG pipeline.

### 4. Human in the Loop  
Incorporates feedback mechanisms allowing users to refine outputs and trigger re-processing.

### 5. Use Your Voice  
Adds multimodal interaction by enabling voice-based feedback and input to the workflow.

---

## Pipeline Flow

1. Parse source document and build vector index  
2. Parse target form and extract required fields  
3. Convert fields into queries  
4. Retrieve relevant context using RAG  
5. Generate structured answers for each field  
6. Accept human feedback and refine responses  
7. Output completed form  

---

## Setup

```bash
git clone https://github.com/your-username/Event-Driven-Agentic-Document-Workflows.git
cd Event-Driven-Agentic-Document-Workflows
pip install -r requirements.txt
export OPENAI_API_KEY=your_key_here
```
## Key Concepts
- Event-driven architecture for AI systems
- Agentic workflows with orchestration logic
- Retrieval-Augmented Generation (RAG)
- Human-in-the-loop feedback systems
- Multimodal interaction with voice input

## Use Cases
- Automated form filling from documents
- Intelligent document processing pipelines
- Compliance and financial document extraction
- Workflow automation with human oversight

## Future Improvements
- Add evaluation pipelines for response quality
- Introduce streaming and async execution for lower latency
- Integrate scalable vector databases
- Deploy as a production API service

## Tech Stack

- Python
- LlamaIndex
- OpenAI APIs
- Vector Stores
- Jupyter Notebooks
