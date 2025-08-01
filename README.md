# Event Driven Agent Doc Workflow


This project provides an event-driven workflow for document processing using intelligent agents. It is designed to parse, analyze, and manage documents such as forms and resumes, leveraging modern AI and RAG (Retrieval-Augmented Generation) techniques.

## LlamaIndex Integration
This project uses [LlamaIndex](https://www.llamaindex.ai/) for document parsing, retrieval, and RAG workflows. LlamaIndex enables efficient indexing and querying of documents, making it easier to build advanced document understanding pipelines.

**Key LlamaIndex Features Used:**
- Document indexing and retrieval
- Integration with RAG pipelines
- Parsing and chunking of unstructured data

For more information, see the [LlamaIndex documentation](https://docs.llamaindex.ai/).

## Features
- Event-driven architecture for document workflows
- Intelligent form and resume parsing
- Integration with LlamaIndex and RAG for enhanced document understanding
- Modular helper utilities
- Example workflows and HTML visualizations

## Project Structure
- `agent_doc_workflow.ipynb` — Main notebook for agent-driven document workflows
- `form_parsing.ipynb` — Notebook for form parsing logic
- `rag.ipynb` — Notebook for RAG-based document processing
- `helper.py` — Helper functions and utilities
- `requirements.txt` — Python dependencies
- `workflows/` — HTML visualizations of workflows
- `data/` — Example PDF documents
- `storage/` — Vector stores and document stores

## Getting Started
1. **Clone the repository**
2. (Optional) Create and activate a virtual environment
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebooks in Jupyter and follow the instructions in each notebook.

## Requirements
- Python 3.8+
- Jupyter Notebook or JupyterLab

## Usage
- Use the provided notebooks to experiment with document parsing and workflow automation.
- Visualize workflows using the HTML files in the `workflows/` directory.

## License
This project is provided for educational and research purposes.
