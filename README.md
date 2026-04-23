# Vectorless RAG

An end-to-end notebook project that demonstrates a reasoning-based Retrieval-Augmented Generation pipeline without a vector database and without arbitrary chunking.

Instead of splitting a document into fixed-size chunks and retrieving by embedding similarity, this project uses a tree-structured document index so an LLM can reason over the document's hierarchy, identify the most relevant sections, and generate grounded answers with citations.
Read the medium article- http://bit.ly/4dNy13b

## Overview

Traditional RAG systems often struggle with long, structured documents such as research papers, reports, legal files, and textbooks. Similarity search is useful, but similarity is not always the same as relevance.

This project explores a different approach:

- Upload a PDF
- Build a hierarchical tree index from the document structure
- Let the LLM reason over the tree to select relevant nodes
- Retrieve only the chosen sections
- Generate a cited answer from those sections

The notebook uses the paper `Agentic AI Autonomous Intelligence.pdf` as the example source document and walks through the full retrieval pipeline step by step.

## Traditional RAG vs Vectorless RAG

![Traditional Vector RAG vs Vectorless RAG](<Traditional Vector RAG VS Vectorless RAG.png>)

The comparison image highlights the key idea behind this repo:

- Traditional vector RAG follows `chunk -> embed -> similarity search -> retrieve`
- Vectorless RAG follows `document -> tree index -> LLM reasoning over structure -> targeted retrieval`

This matters because document structure often carries meaning. A section heading, chapter boundary, or nested subsection can be a stronger signal than nearest-neighbor similarity alone.

## What This Project Demonstrates

- Vectorless retrieval over a PDF using a tree-based document index
- No manual chunking of the source document
- LLM-guided section selection using document structure
- Grounded answer generation from retrieved nodes
- Citations using section titles and page numbers
- A clear notebook-first workflow for experimentation and learning

## Workflow

The notebook in [vectorless-RAG.ipynb](vectorless-RAG.ipynb) follows this pipeline:

1. Load API keys from `.env`
2. Upload the PDF to PageIndex
3. Wait for the tree index to be built
4. Fetch and inspect the document tree
5. Compress the tree into a lightweight representation
6. Ask the LLM to select the most relevant node IDs for a query
7. Retrieve those nodes from the tree
8. Generate a final answer grounded in the retrieved sections

## Project Structure

```text
.
├── Agentic AI Autonomous Intelligence.pdf
├── Traditional Vector RAG VS Vectorless RAG.png
├── vectorless-RAG.ipynb
├── main.py
├── requirements.txt
├── pyproject.toml
└── README.md
```

## Tech Stack

- Python 3.12+
- Jupyter Notebook
- PageIndex
- OpenAI API
- `python-dotenv`
- LangChain ecosystem libraries
- FAISS / Chroma dependencies for experimentation and comparison

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/HiteshM2107/VectorLess-RAG
cd "Vectorless RAG"
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

You can install from either file:

```bash
pip install -r requirements.txt
```

or

```bash
pip install .
```

Note: the notebook also installs `pageindex`, `openai`, and `python-dotenv` directly in one of its cells for quick experimentation.

### 4. Add environment variables

Create a `.env` file in the project root:

```env
PAGEINDEX_API_KEY=your_pageindex_api_key
OPENAI_API_KEY=your_openai_api_key
```

### 5. Run the notebook

```bash
jupyter notebook
```

Open [vectorless-RAG.ipynb](vectorless-RAG.ipynb) and run the cells in order.

## Example Queries

Once the document tree is built, you can ask questions like:

- `How can we integrate ethical and value-based human approaches into Agentic AI systems?`
- `How can Agentic AI be used in disaster management?`
- `Which sections discuss governance or social implications?`

## Why Vectorless RAG Can Be Useful

- It preserves the original structure of the document
- It avoids arbitrary chunk boundaries
- It can improve interpretability during retrieval
- It enables more targeted answers with traceable citations
- It works especially well for structured, high-signal documents

## Current Scope

This repository is primarily a learning and demonstration project. The main implementation lives in the notebook, while `main.py` is currently only a placeholder script.

## Limitations

- The current workflow is notebook-centric rather than productionized
- It depends on external APIs and valid credentials
- Performance and retrieval quality will vary by document type and model choice
- The dependency files include some libraries that are broader than what the notebook strictly needs

## Future Improvements

- Refactor the notebook pipeline into reusable Python modules
- Add a CLI or web app interface for interactive querying
- Compare vectorless retrieval against embedding-based baselines on the same documents
- Add evaluation metrics for retrieval quality and answer grounding
- Support multiple PDFs and a richer document management workflow

## Author

Built as an exploration of structure-aware, reasoning-driven RAG for professional documents.
