# Production-Ready RAG AI Agent

A full-stack Retrieval-Augmented Generation (RAG) application built with Python and modern GenAI tools. It allows users to upload PDF documents, process and index their content, and ask questions that are answered using relevant information retrieved from those documents.

The project focuses on more than a basic RAG demo by incorporating background workflows, vector search, and production-oriented reliability concepts.

## Features

- **PDF ingestion:** Load PDF documents and extract their text.
- **Text chunking:** Split extracted content into smaller chunks for retrieval.
- **Embeddings:** Convert document chunks and user queries into vector representations.
- **Vector search:** Store and retrieve relevant document chunks using Qdrant.
- **Context-aware answers:** Use retrieved content to provide answers grounded in the uploaded documents.
- **LLM integration:** Use Google Gemini for embedding and answer generation.
- **Background processing:** Use Inngest to orchestrate document-ingestion and query workflows.
- **API backend:** Use FastAPI to expose application functionality.
- **User interface:** Provide an interface for document ingestion and querying.
- **Production concepts:** Explore asynchronous workflows, retries, rate limiting, throttling, concurrency, and operational reliability.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application language |
| FastAPI | Backend API |
| Inngest | Background job orchestration and workflow execution |
| Qdrant | Vector database for semantic retrieval |
| LlamaIndex | PDF loading and text processing |
| Google Gemini | Embeddings and LLM-powered responses |
| Streamlit | User interface, where used in this implementation |
| Docker | Running supporting services locally |

## How It Works

1. **Upload a PDF:** The user provides a document through the application.
2. **Extract text:** LlamaIndex reads the PDF and extracts its contents.
3. **Chunk the content:** The document text is divided into smaller, manageable chunks.
4. **Generate embeddings:** Gemini converts the chunks into vector embeddings.
5. **Store vectors:** Qdrant stores the embeddings and associated document information.
6. **Submit a question:** The user asks a question about the uploaded document.
7. **Retrieve context:** The question is embedded and used to search Qdrant for relevant chunks.
8. **Generate an answer:** The retrieved context is passed to Gemini, which generates a response grounded in the available document content.

## Architecture

```text
                 PDF Document
                       |
                       v
                Document Ingestion
                       |
                       v
              Text Extraction (LlamaIndex)
                       |
                       v
                  Text Chunking
                       |
                       v
             Gemini Embedding Model
                       |
                       v
                 Qdrant Vector DB
                       ^
                       |
User Question --> Query Embedding
                       |
                       v
                Similarity Search
                       |
                       v
               Retrieved Context
                       |
                       v
                 Gemini LLM
                       |
                       v
                 Final Answer
```

FastAPI exposes the backend functionality, while Inngest coordinates longer-running ingestion and query workflows. The user interface communicates with the application to submit documents and questions.

## Getting Started

### Prerequisites

- Python 3.10 or newer (use the Python version configured in the project)
- Docker Desktop
- Node.js and npm, if required to run the Inngest development server
- A Google Gemini API key
- Access to a Qdrant instance (local or cloud)

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

If the repository includes a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

If the project uses `uv` and includes `pyproject.toml` and `uv.lock`:

```bash
uv sync
```

### 4. Configure environment variables

Create a `.env` file in the project root and add the credentials and connection settings required by your implementation.

```env
GEMINI_API_KEY=your_gemini_api_key
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=
```

Keep your `.env` file private. Never commit API keys or credentials to GitHub. Add `.env` to `.gitignore`.

### 5. Start Qdrant

For a local development instance, you can run Qdrant with Docker:

```bash
docker run -p 6333:6333 -p 6334:6334 qdrant/qdrant
```

For persistent local storage, configure a Docker volume before using the database for documents you want to retain.

### 6. Start the application

Start the FastAPI backend, Inngest development server, and frontend using the entry points configured in your repository.

Typical commands may look like the following; update the module and file paths to match your project:

```bash
uvicorn <backend_module>:app --reload
```

```bash
npx inngest-cli@latest dev
```

```bash
streamlit run <path-to-your-streamlit-app>
```

> The exact entry-point paths and environment-variable names depend on the files in your repository. Replace the placeholders above with the names used by your implementation.

## Example Use Case

1. Upload a PDF containing technical documentation.
2. Wait for the ingestion workflow to extract, chunk, embed, and index the document.
3. Ask a question about the document.
4. The application retrieves relevant chunks from Qdrant.
5. Gemini generates an answer using the retrieved context.

Example questions:

- What are the main topics covered in this document?
- Explain the system architecture described in the PDF.
- What are the key requirements mentioned in the document?

## Production-Oriented Concepts

This project demonstrates important concepts involved in building reliable AI applications:

- Separating document ingestion from question-answering workflows.
- Using a vector database for semantic retrieval.
- Orchestrating longer-running tasks with background workflows.
- Managing API requests and concurrency.
- Considering retries, throttling, and rate limits.
- Structuring an application with a backend API and a separate user interface.

## Future Improvements

- Support additional file formats such as DOCX, TXT, and Markdown.
- Add document-level metadata filtering.
- Display source references for generated answers.
- Add authentication and user-specific document collections.
- Implement automated RAG evaluation and retrieval-quality metrics.
- Add observability, structured logging, and monitoring.
- Deploy the application with managed infrastructure.

## Responsible Use

The generated answers depend on the quality of the uploaded documents, retrieval results, and LLM output. Review important answers against their source documents. Protect uploaded files and API credentials, especially when documents contain confidential or personal information.

## Learning Resource

This project is based on the concepts demonstrated in the following tutorial:

[How to Build a Production-Ready RAG AI Agent in Python – Tech With Tim](https://www.youtube.com/watch?v=AUQJ9eeP-Ls)

## License

No license has been specified. Add a `LICENSE` file if you intend to distribute this project as open source.
