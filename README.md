# Mouwakib-Doc Multi-Agent RAG Assistant

Mouwakib-Doc is a notebook-based multi-agent/RAG prototype for Moroccan administrative procedures. It combines a local Markdown knowledge base, FAISS vector search, LangChain tools, and OpenAI chat models to answer administrative questions and generate personalized document checklists.

## Project Overview

The assistant is designed to help users understand Moroccan administrative procedures such as passport requests, CNSS-related procedures, legalization/signature procedures, and construction permits.

It uses:

- Retrieval-Augmented Generation (RAG) over local Markdown documents
- FAISS for vector similarity search
- OpenAI embeddings for document indexing
- LangChain agents and tools
- A custom checklist generator tool
- Dynamic model selection for more complex or legal-sensitive requests

## Repository Structure

```text
Multi-Agent/
├── RAG_Agent.ipynb      # Main notebook containing the full RAG agent workflow
├── admin_kb/            # Markdown knowledge base expected by the notebook
│   └── *.md             # Administrative procedure documents
├── .env                 # Local environment variables, not committed
└── README.md
```

> Note: The notebook expects an `admin_kb/` folder in the project root. Add your Markdown procedure files there before running the RAG pipeline.

## Features

- Loads administrative procedure documents from `admin_kb/*.md`
- Splits documents into searchable chunks
- Builds a FAISS vector database with `text-embedding-3-small`
- Creates a retrieval tool for knowledge-base search
- Generates custom document checklists based on user profile details
- Switches between basic and advanced OpenAI models depending on query complexity
- Responds in French with a clear administrative structure

## Requirements

Install the Python dependencies below before running the notebook:

```bash
pip install python-dotenv langchain langchain-openai langchain-community langchain-text-splitters faiss-cpu tiktoken jupyter
```

You also need an OpenAI API key.

## Environment Variables

Create a `.env` file in the project folder:

```env
OPENAI_API_KEY=your_openai_api_key_here
BASIC_MODEL_NAME=gpt-3.5-turbo
ADVANCED_MODEL_NAME=gpt-4-turbo
```

`BASIC_MODEL_NAME` and `ADVANCED_MODEL_NAME` are optional. If they are not set, the notebook uses its default model names.

## How to Run

1. Clone or download this repository.
2. Create the `admin_kb/` folder in the project root if it does not already exist.
3. Add Markdown files describing administrative procedures inside `admin_kb/`.
4. Create a `.env` file with your OpenAI API key.
5. Open the notebook:

```bash
jupyter notebook RAG_Agent.ipynb
```

6. Run the cells from top to bottom.
7. Test the assistant with a request such as:

```python
sample_request = """
Je veux demander un passeport marocain pour mon fils de 15 ans.
Donne moi les documents a fournir et verifie la procedure.
"""

print(run_mouwakib_doc(sample_request))
```

## Main Components

### Knowledge Base Loading

The notebook loads Markdown files from `admin_kb/`, splits them into chunks, and indexes them in a FAISS vector store.

### Retrieval Tool

The retriever is exposed as a LangChain tool so the agent can search the knowledge base before answering.

### Checklist Generator

The `generate_document_checklist` tool creates a personalized checklist depending on details such as:

- Procedure type
- Minor/adult applicant
- Company or individual profile
- Representative/proxy usage
- Legal or construction-permit context

### Dynamic Model Selection

The agent uses a lighter model for standard requests and switches to a more advanced model when the query contains legal or complex procedure keywords such as `loi`, `juridique`, `permis de construire`, or `contentieux`.

## Example Use Cases

- Passport document checklist for a minor
- CNSS registration procedure support
- Signature legalization requirements
- Construction permit checklist with representative/proxy context
- Administrative guidance with retrieved context from local files

## Important Notes

This project is an educational prototype. It does not provide official legal advice or replace verified information from Moroccan public administrations. Procedures and required documents can vary by commune, office, or administrative context, so outputs should be checked against official sources.

## License

This project is provided for academic and educational use. Add a license file if you plan to publish or distribute it publicly.
