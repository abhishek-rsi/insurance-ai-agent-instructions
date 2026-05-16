# Insurance AI Agent

A retrieval-augmented generation (RAG) assistant that answers insurance-related questions from exam PDFs. Chat via a **Gradio web UI**, powered by [LangChain](https://python.langchain.com/), [ChromaDB](https://www.trychroma.com/), and [Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/).

## Features

- Loads PDFs from a local knowledge-base folder and indexes them with sentence embeddings
- Retrieves relevant chunks and generates concise answers with Azure OpenAI
- Interactive **Gradio** chat UI with source citations

## Prerequisites

| Requirement | Notes |
|-------------|--------|
| **Python 3.12** | Recommended; 3.11+ may work with the pinned dependencies |
| **Git** | To clone the repository |
| **Azure OpenAI** | Chat deployment for full Q&A (UI loads without it but cannot answer) |
| **~2 GB disk** | Virtual environment, embedding model cache, and dependencies |

## Project structure

```
insurance-ai-agent/
├── app.py                    # Gradio UI entry point
├── rag_pipeline.py           # RAG setup (embeddings, Chroma, Azure chain)
├── requirements.txt
├── .env.example              # Copy to .env and fill in Azure values
├── run.bat                   # Windows shortcut to start the UI
├── Insurance Exam Documents/ # PDF knowledge base (auto sample PDF if empty)
└── scripts/create_sample_kb.py
```

## Setup

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd insurance-ai-agent
```

### 2. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** The first install can take several minutes (PyTorch, sentence-transformers, Gradio, Chroma, etc.).

### 4. Configure Azure OpenAI

1. Copy the example environment file:

   ```bash
   copy .env.example .env    # Windows
   # cp .env.example .env    # macOS / Linux
   ```

2. Create an [Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/how-to/create-resource) resource and a **chat model deployment**.

3. Edit `.env` and set:

   | Variable | Description |
   |----------|-------------|
   | `AZURE_OPENAI_API_KEY` | API key from Azure Portal |
   | `AZURE_OPENAI_ENDPOINT` | e.g. `https://your-resource.openai.azure.com/` |
   | `AZURE_OPENAI_CHAT_DEPLOYMENT` | Deployment name of your chat model |
   | `OPENAI_API_VERSION` | API version (default in `.env.example`: `2024-02-15-preview`) |

   See the [Azure OpenAI quickstart](https://learn.microsoft.com/azure/ai-services/openai/chatgpt-quickstart).

### 5. Knowledge base (PDFs)

Place `.pdf` files in:

```
Insurance Exam Documents/
```

If the folder has no PDFs on first run, the app creates a sample file via `scripts/create_sample_kb.py`. Add your own exam or study PDFs to improve answers.

## Run the app

**Windows:** double-click `run.bat`, or with the venv activated:

```bash
python app.py
```

Open **http://127.0.0.1:7860** in your browser.

The first launch may take **5–15 minutes** while the embedding model downloads and the vector index is built.

## Configuration

All secrets and endpoints live in `.env` (never commit this file). Use `.env.example` as a template.

Without Azure configuration, the UI starts but chat replies prompt you to configure Azure and restart the app.

## Troubleshooting

| Issue | What to do |
|-------|------------|
| `No .venv found` (`run.bat`) | Create the venv and run `pip install -r requirements.txt` |
| `ModuleNotFoundError: gradio_client` | Activate `.venv` and run `pip install -r requirements.txt` (installed via `gradio`) |
| UI loads but no LLM answers | Fill all four Azure variables in `.env` and restart |
| Very slow first start | Normal: embedding download + Chroma indexing |
| Port 7860 in use | Stop the other process or change `server_port` in `app.py` |

## How it works

1. **Load & chunk** — PDFs from `Insurance Exam Documents/` are split with `RecursiveCharacterTextSplitter`.
2. **Embed & index** — Chunks are embedded with `all-MiniLM-L6-v2` and stored in Chroma.
3. **Retrieve & generate** — User questions trigger similarity search; Azure OpenAI answers using retrieved context (RAG).

## Tech stack

- LangChain, LangChain-Community, LangChain-OpenAI
- ChromaDB, Sentence Transformers, PyPDF
- Gradio, FastAPI, python-dotenv

## License

See repository license (if applicable).
