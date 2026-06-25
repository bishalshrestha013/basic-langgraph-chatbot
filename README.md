# LangGraph Chatbot

A minimal conversational chatbot built with [LangGraph](https://github.com/langchain-ai/langgraph) and a [Streamlit](https://streamlit.io/) chat UI. The backend wires an OpenAI-compatible chat model into a single-node LangGraph that maintains conversation memory across turns via a checkpointer.

## Features

- Single-node LangGraph conversation graph
- Conversation memory through LangGraph's `InMemorySaver` checkpointer (keyed by `thread_id`)
- Streamlit chat interface with in-session message history
- Works with any OpenAI-compatible API via configurable base URL

## Architecture

```
streamlit_frontend.py  ──invoke──>  langgraph_backend.py
   (Streamlit chat UI)                 (LangGraph + ChatOpenAI)
```

- [langgraph_backend.py](langgraph_backend.py) — defines `ChatState`, a `chat_node` that calls the LLM, compiles the graph, and attaches an in-memory checkpointer.
- [streamlit_frontend.py](streamlit_frontend.py) — renders the chat UI, tracks message history in session state, and invokes the compiled graph per user message.

## Requirements

- Python 3.10+
- An OpenAI API key (or any OpenAI-compatible endpoint)

## Setup

1. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Create a `.env` file from the example and fill in your credentials:

   ```bash
   cp .env.example .env
   ```

   ```dotenv
   OPENAI_API_KEY=your-api-key-here
   OPENAI_BASE_URL=https://api.openai.com/v1
   ```

   `OPENAI_BASE_URL` is optional — set it only when targeting an OpenAI-compatible provider other than OpenAI.

## Usage

Launch the Streamlit app:

```bash
streamlit run streamlit_frontend.py
```

Open the URL shown in the terminal (usually `http://localhost:8501`) and start chatting.

## How it works

Each user message is appended to the graph state and sent through `chat_node`, which calls the chat model and appends the response. The `add_messages` reducer accumulates the conversation, and the `InMemorySaver` checkpointer persists state per `thread_id` (currently fixed to `thread-1`), so the model sees the full history within a session.

> **Note:** Memory is in-memory only and resets when the backend process restarts. Swap `InMemorySaver` for a persistent checkpointer to keep history across runs.
