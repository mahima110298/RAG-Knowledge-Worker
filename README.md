# RAG Knowledge Worker

> [Live demo](https://rag-knowledge-worker.onrender.com) (free-tier hosting — spins down after 15 min idle, first load can take ~30s to wake up).

A Retrieval-Augmented Generation (RAG) chatbot that answers questions about **Insurellm**, a fictional insurance technology company. It loads markdown documents from the `knowledge-base/`, embeds them into a Chroma vector store, and uses an OpenAI LLM to answer questions grounded in the retrieved context.

![RAG Knowledge Worker demo — answering a question with retrieved source context](docs/demo.gif)

![Screenshot](docs/screenshot.png)

## Project Structure

```
.
├── app.py                  # Gradio chat UI (entry point)
├── evaluator.py            # Gradio evaluation dashboard
├── implementation/
│   ├── ingest.py           # Build the vector store from knowledge-base/
│   └── answer.py           # RAG pipeline: retrieve + answer
├── pro_implementation/     # Advanced variant: query rewriting + reranking
│   ├── ingest.py
│   └── answer.py
├── evaluation/             # Retrieval / answer-quality evaluation
│   ├── eval.py
│   ├── test.py
│   └── tests.jsonl
├── knowledge-base/         # Source documents (company, contracts, employees, products)
└── requirements.txt
```

## Setup

1. **Create a virtual environment and install dependencies**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Set your OpenAI API key**

   Create a `.env` file at the project root:

   ```
   OPENAI_API_KEY=sk-...
   ```

3. **Build the vector store**

   ```bash
   python implementation/ingest.py
   ```

4. **Launch the chat app**

   ```bash
   python app.py
   ```

   The app opens at http://127.0.0.1:7860/.

## How It Works

- **Ingest** (`implementation/ingest.py`) — loads `*.md` files from `knowledge-base/`, splits them into 500-char chunks (200 overlap), embeds with `text-embedding-3-large`, and persists to `vector_db/` via Chroma.
- **Answer** (`implementation/answer.py`) — retrieves the top-k chunks for the user's question, formats them as context in a system prompt, and calls `gpt-4.1-nano` to generate an answer.
- **UI** (`app.py`) — Gradio Blocks: chat on the left, retrieved context on the right.

## Evaluation

Run the evaluation dashboard:

```bash
python evaluator.py
```

It scores retrieval (MRR, nDCG, keyword coverage) and answer quality (accuracy, completeness, relevance) against `evaluation/tests.jsonl`.

## Models

- Embeddings: `text-embedding-3-large`
- Chat: `gpt-4.1-nano`
- Vector store: Chroma (local, persisted to `vector_db/`)
