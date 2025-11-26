# rag-aerospace-systems-assistant  

A Retrieval-Augmented Generation (RAG) demo that answers questions over **Aerospace Systems Engineering** documents using **LangChain + FastAPI**.

Typical documents you might load:

- System requirements specifications  
- Interface control documents (ICDs)  
- Certification standards (e.g., DO-178C, DO-254, ARP 4754A, MIL-STD)  
- Architecture descriptions and design reports  

The goal of this repo is to show:

- Practical **GenAI application development** in an engineering context  
- Use of **LangChain** for RAG over technical PDFs  
- A clean, modular backend API that could sit behind MBSE / PLM tools

---

## Architecture

```text
rag-aerospace-systems-assistant/
├── README.md
├── requirements.txt
├── .env.example
├── app/
│   └── main.py               # FastAPI app with /ask and /health endpoints
├── rag/
│   ├── __init__.py
│   ├── config.py             # Paths, model names, etc.
│   ├── loader.py             # Load and chunk documents from data/
│   ├── vectorstore.py        # Build / load FAISS vector store
│   └── chain.py              # LangChain RAG chain + system prompt
├── data/
│   └── sample_docs/          # Place aerospace systems docs here
│       └── README.md
└── scripts/
    └── ingest.py             # Ingest docs and build the vector store
