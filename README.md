# RAG-Based Customer Support System

## Overview

An AI-powered customer support system that uses Retrieval-Augmented Generation (RAG) to answer telecom customer queries. It retrieves relevant information from FAQs, resolved support tickets and a telecom service guide, and uses a large language model to generate context-aware responses.

## Features

- Conversational interface for customer support.
- Information retrieval from CSV, SQLite and PDF data sources.
- Semantic search using Hugging Face embeddings and ChromaDB.
- Context-aware answer generation using Groq.
- Assistance with billing, connectivity, SIM issues and roaming.
- Prompt-based restriction of unrelated or unsupported queries.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Application development |
| LangChain | RAG pipeline |
| Hugging Face MiniLM | Text embeddings |
| ChromaDB | Vector storage and retrieval |
| Groq | LLM inference |
| Streamlit | User interface |
| SQLite | Support ticket storage |
| PyPDF | PDF text extraction |

## System Architecture

```text
FAQs (CSV) + Support Tickets (SQLite) + Telecom Guide (PDF)
                         |
              Data ingestion and preprocessing
                         |
               Hugging Face embeddings
                         |
                ChromaDB vector store
                         |
User question --> Semantic retrieval
                         |
                Retrieved context + prompt
                         |
                     Groq LLM
                         |
               Response in Streamlit
```

## Project Structure

```text
rag-customer-support-system/
├── data/
│   ├── faq.csv
│   ├── tickets.db
│   └── telecom_guide.pdf
├── chroma_store/       # Generated vector database
├── ingest_faq.py       # FAQ ingestion
├── ingest_pdf.py       # PDF ingestion and chunking
├── ingest_tickets.py   # Support ticket ingestion
├── retriever.py        # Semantic retrieval
├── rag_chain.py        # RAG pipeline
├── app.py              # Streamlit application
├── main.py             # Command-line interface
├── requirements.txt
├── .env                # Local API configuration
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Prerequisites

- Python 3.11 (recommended)
- Groq API key
- Internet connection for the initial model download and LLM requests

Download and extract the project, then open its root folder in VS Code.

### 2. Create a virtual environment (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 4. Configure the API key

Create a `.env` file in the project root. Obtain a key from [Groq Console](https://console.groq.com/keys).

```env
GROQ_API_KEY=your_api_key_here
```

Never commit your API key or `.env` file to GitHub. Ensure the model configured in `rag_chain.py` is available through Groq.

### 5. Build the vector database

```powershell
python ingest_faq.py
python ingest_pdf.py
python ingest_tickets.py
```

Run these scripts for the initial setup. If a populated `chroma_store` already exists with unchanged data and embeddings, skip this step.

### 6. Run the application

```powershell
python -m streamlit run app.py
```

Open http://localhost:8501 in your browser.

## Example Queries

- Why is my mobile internet slow?
- How do I activate international roaming?
- Why is my SIM card not detected?
- Why is my mobile bill higher than usual?

## Future Enhancements

- Display source citations with answers.
- Add conversational memory for follow-up questions.
- Implement hybrid search and reranking.
- Evaluate retrieval accuracy and answer faithfulness.
- Add support ticket creation and escalation.

