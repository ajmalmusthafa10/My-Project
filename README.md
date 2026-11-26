# n8n RAG Telegram Chatbot

An end-to-end Retrieval-Augmented Generation (RAG) system built in **n8n**. This repository contains two decoupled workflows: one for ingesting and indexing documents into a vector database via a web form, and another for answering user queries on Telegram using those indexed documents with persistent chat memory.

---

## 🏗️ Architecture Overview

The system splits document ingestion and query retrieval into two independent n8n workflows sharing a single **Qdrant** vector collection (`My rag`) and **Google Gemini** embeddings:

1. **RAG Indexer (`RAG indexer`)**: Exposes a public n8n Form Trigger to upload files, converts them into vector embeddings using Google Gemini, and inserts them into Qdrant.
2. **Chatbot Retriever (`chatbot retriever`)**: Listens for incoming Telegram messages, maintains conversation context per chat ID via PostgreSQL, queries the Qdrant knowledge base as an AI Agent tool, and replies in a single concise sentence using Groq (`openai/gpt-oss-20b`).

---

## 🛠️ Tech Stack & Integrations

* **Orchestration:** n8n
* **Chat Interface:** Telegram Bot API (Trigger & Send Message)
* **LLM Inference:** Groq (`openai/gpt-oss-20b`)
* **Embeddings:** Google Gemini (`embeddingsGoogleGemini`)
* **Vector Database:** Qdrant (`My rag` collection)
* **Conversation Memory:** PostgreSQL (`Postgres Chat Memory`)

---

## 📋 Prerequisites

Before importing and activating the workflows, ensure you have the following accounts and credentials configured in your n8n instance:

1. **Qdrant Instance** (Cloud or self-hosted) with a collection named **`My rag`** configured to match the output dimensions of Google Gemini's embedding model.
2. **Google Gemini (PaLM) API Key** for generating document and query embeddings.
3. **Groq API Key** for fast LLM inference.
4. **Telegram Bot Token** (created via [@BotFather](https://t.me)).
5. **PostgreSQL Database** for storing chat session histories.

---

## ⚙️ Workflow Breakdown

### 1. `RAG indexer` (Document Ingestion)
* **On form submission (`formTrigger`)**: Generates a web form titled *"Rag Indexer"* with a single binary file upload field (`Upload your file`).
* **Default Data Loader (`documentDefaultDataLoader`)**: Reads the uploaded binary file and prepares it for vectorization.
* **Embeddings Google Gemini (`embeddingsGoogleGemini`)**: Generates vector representations of the document chunks.
* **Qdrant Vector Store (`vectorStoreQdrant` - Insert Mode)**: Upserts the embedded document chunks into the `My rag` Qdrant collection.

### 2. `chatbot retriever` (Telegram AI Agent)
* **Telegram Trigger (`telegramTrigger`)**: Listens for incoming `message` updates from users.
* **AI Agent (`agent`)**: Orchestrates reasoning using the system prompt:
  > *"Answer the user's query in a single sentence. Make use of the tools available to answer the query if you don't know the answer. don't hallucinate. if you don't know the answer even after that just say you don't know."*
* **Groq Chat Model (`lmChatGroq`)**: Powers the agent using `openai/gpt-oss-20b`.
* **Postgres Chat Memory (`memoryPostgresChat`)**: Tracks conversation history per user using `{{ $json.message.chat.id }}` as a custom session key.
* **Qdrant Vector Store (`vectorStoreQdrant` - Retrieve-as-Tool Mode)**: Attached as a semantic search tool allowing the agent to pull relevant facts, policies, or context from `My rag`.
* **Send a text message (`telegram`)**: Sends `{{ $json.output }}` back to the originating Telegram `chatId` with attribution disabled (`appendAttribution: false`).

---

## 🚀 Setup & Installation

1. **Import Workflows:**
   * Open your n8n dashboard.
   * Create two new workflows and import `RAG indexer.json` and `chatbot retriever.json`.
2. **Configure Credentials:**
   * Open each workflow and link your own credentials for **Qdrant**, **Google Gemini**, **Groq**, **Telegram**, and **PostgreSQL**.
3. **Verify Qdrant Collection:**
   * Ensure the `My rag` collection exists in Qdrant and uses the exact same embedding model (`Embeddings Google Gemini`) in both workflows so vector dimensions match.
4. **Activate Workflows:**
   * Toggle both workflows to **Active**.

---

## 💡 Usage

1. **Index Documents:**
   * Open the **On form submission** node in the `RAG indexer` workflow to copy the Production Form URL.
   * Open the URL in your browser, upload a document (e.g., PDF, TXT, MD), and submit.
2. **Query via Telegram:**
   * Open your Telegram bot and send a question related to your uploaded document.
   * The bot will search Qdrant and reply with a single-sentence answer grounded in your data.

---

## ⚠️ Customization Notes

* **Response Length:** To allow multi-sentence answers, edit the prompt inside the **AI Agent** node (`chatbot retriever` workflow) and remove *"Answer the user's query in a single sentence."*
* **Chunking Strategy:** For large documents, consider attaching a **Recursive Character Text Splitter** sub-node to the **Default Data Loader** in `RAG indexer` for finer retrieval granularity.
