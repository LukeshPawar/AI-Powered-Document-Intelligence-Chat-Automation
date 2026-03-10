# 📄 Chat with PDF Docs Using AI (with Source Citations)

An **n8n workflow** that lets you chat with PDF documents using AI — and get back answers with exact source citations (file name + line numbers). Built with OpenAI embeddings, Pinecone vector storage, and a structured LLM chain.

---

## 🧠 What This Workflow Does

This workflow has two distinct phases:

1. **Setup Phase** — Fetches a PDF from Google Drive, splits it into chunks, embeds them, and stores them in a Pinecone vector database.
2. **Chat Phase** — Accepts a user question via chat, retrieves the most relevant chunks from Pinecone, sends them to an LLM, and returns an answer with citations.

---

## 🗺️ Workflow Architecture

```
┌─────────────────────────────────────────────────────────┐
│  PHASE 1: Ingest PDF into Vector Database               │
│                                                         │
│  Manual Trigger                                         │
│       │                                                 │
│       ▼                                                 │
│  Set Google Drive File URL                              │
│       │                                                 │
│       ▼                                                 │
│  Download File (Google Drive)                           │
│       │                                                 │
│       ▼                                                 │
│  Add Metadata (file name, extension, URL)               │
│       │                                                 │
│       ▼                                                 │
│  Add to Pinecone Vector Store ◄── Embeddings OpenAI     │
│                               ◄── Default Data Loader   │
│                               ◄── Recursive Text Splitter│
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  PHASE 2: Chat with the Document                        │
│                                                         │
│  Chat Trigger (user sends question)                     │
│       │                                                 │
│       ▼                                                 │
│  Set Max Chunks (default: 4)                            │
│       │                                                 │
│       ▼                                                 │
│  Get Top Chunks from Pinecone ◄── Embeddings OpenAI     │
│       │                                                 │
│       ▼                                                 │
│  Prepare Chunks (format context)                        │
│       │                                                 │
│       ▼                                                 │
│  Answer Query via LLM Chain ◄── OpenAI Chat Model       │
│                             ◄── Structured Output Parser│
│       │                                                 │
│       ▼                                                 │
│  Compose Citations                                      │
│       │                                                 │
│       ▼                                                 │
│  Generate Final Response (answer + citations)           │
└─────────────────────────────────────────────────────────┘
```

---

## 🔧 Nodes Explained

### Phase 1 — PDF Ingestion

| Node | Type | Purpose |
|------|------|---------|
| **When clicking "Execute Workflow"** | Manual Trigger | Starts the ingestion pipeline manually |
| **Set file URL in Google Drive** | Set | Stores the Google Drive file URL to fetch |
| **Download file** | Google Drive | Downloads the PDF file as binary data |
| **Add in metadata** | Code | Attaches `file_name`, `file_ext`, and `file_url` as metadata to each item |
| **Embeddings OpenAI** | OpenAI Embeddings | Converts text chunks into vector embeddings for storage |
| **Default Data Loader** | Document Loader | Loads the binary PDF data and attaches metadata (file URL, file name) |
| **Recursive Character Text Splitter** | Text Splitter | Splits PDF content into chunks (`3000` chars, `200` char overlap) |
| **Add to Pinecone vector store** | Pinecone (insert) | Stores embedded chunks in the `test-index` Pinecone index |

### Phase 2 — AI Chat

| Node | Type | Purpose |
|------|------|---------|
| **Chat Trigger** | Chat Trigger | Receives the user's chat message |
| **Set max chunks to send to model** | Set | Sets how many top-matching chunks to retrieve (default: `4`) |
| **Get top chunks matching query** | Pinecone (load) | Performs vector similarity search and retrieves top-K relevant chunks |
| **Embeddings OpenAI2** | OpenAI Embeddings | Embeds the user query for similarity search |
| **Prepare chunks** | Code | Formats retrieved chunks into numbered context blocks for the prompt |
| **Answer the query based on chunks** | LLM Chain | Sends the context + question to the LLM and asks for an answer with chunk indexes |
| **OpenAI Chat Model** | OpenAI Chat | The LLM that generates the answer (GPT model) |
| **Structured Output Parser** | Output Parser | Parses the LLM response into `{ answer: string, citations: number[] }` |
| **Compose citations** | Set | Maps citation chunk indexes back to human-readable source references (file name + line range) |
| **Generate response** | Set | Combines the answer and citations into the final chat response |

---

## ⚙️ Configuration

### Prerequisites

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- **Pinecone** account with an index created (`1536` dimensions for OpenAI embeddings)
- **OpenAI** API key
- **Google Drive** OAuth2 credentials

### Step-by-Step Setup

**1. Configure Credentials**

Add the following credentials in n8n:
- `OpenAI API` — used by both embedding nodes and the chat model
- `Google Drive OAuth2` — used to download the PDF
- `Pinecone API` — used by both vector store nodes

**2. Create a Pinecone Index**

In your Pinecone dashboard:
- Create an index named `test-index` (or choose your own name)
- Set dimensions to **1536** (required for OpenAI `text-embedding-ada-002`)
- Update both Pinecone nodes in the workflow to reference your index

**3. Set Your PDF File**

In the **"Set file URL in Google Drive"** node, replace the default URL with the Google Drive share link of your own PDF:
```
https://drive.google.com/file/d/YOUR_FILE_ID/view
```
> The default file is the **Bitcoin whitepaper** — great for testing!

**4. Ingest the PDF (Run Once)**

Click **"Test Workflow"** to run Phase 1. This will:
- Download the PDF
- Split it into overlapping chunks
- Embed each chunk with OpenAI
- Store all chunks in Pinecone

> ⚠️ Running Phase 1 multiple times will insert **duplicate copies** into Pinecone. Only run it once per document.

**5. Start Chatting**

Click the **"Chat"** button to open the chat interface and start asking questions about your document.

---

## 💬 Example Usage

**Question:**
> *Which email provider does the creator of Bitcoin use?*

**Response:**
> Satoshi Nakamoto used a `@gmx.com` email address.
> `[bitcoin.pdf, lines 1-12]`

---

## 🛠️ Customization

| What to change | Where |
|---|---|
| Number of chunks sent to LLM | **"Set max chunks to send to model"** node → change `chunks` value |
| Chunk size / overlap | **"Recursive Character Text Splitter"** node → adjust `chunkSize` and `chunkOverlap` |
| Pinecone index name | Both **Pinecone** nodes → update the index selection |
| OpenAI model | **"OpenAI Chat Model"** node → select a different model |
| PDF source | **"Set file URL in Google Drive"** node → replace URL |

---

## 📦 Tech Stack

- **[n8n](https://n8n.io/)** — Workflow automation platform
- **[OpenAI](https://openai.com/)** — Embeddings (`text-embedding-ada-002`) + Chat completion
- **[Pinecone](https://www.pinecone.io/)** — Vector database for semantic search
- **[Google Drive](https://drive.google.com/)** — PDF file source

---

## 📁 File Structure

```
workflow.json          # The n8n workflow export (import this into n8n)
README.md              # This file
```

---

## 🚀 Getting Started (Quick)

```bash
# 1. Import workflow.json into your n8n instance
# 2. Add your OpenAI, Pinecone, and Google Drive credentials
# 3. Create a Pinecone index with 1536 dimensions
# 4. Click "Test Workflow" to ingest your PDF
# 5. Click "Chat" to start asking questions!
```

---

## 📝 Notes

- The workflow uses **metadata tagging** so citations always reference the correct source file and line range.
- The LLM is explicitly instructed to only answer from the provided context and to cite chunk indexes — reducing hallucinations.
- The `Structured Output Parser` enforces a consistent JSON response schema: `{ answer, citations[] }`.

---

## 📄 License

MIT — free to use, modify, and distribute.
