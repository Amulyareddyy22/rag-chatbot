# 📄 RAG Chatbot using Ollama

A Retrieval-Augmented Generation (RAG) chatbot that allows users to ask questions about PDF documents using semantic search and a locally running Large Language Model (Llama 3.2 via Ollama).

---

## 📖 Overview

This project processes PDF documents by extracting text, splitting it into smaller chunks, converting those chunks into vector embeddings, and storing them in ChromaDB. When a user asks a question, the chatbot retrieves the most relevant content and uses Ollama to generate an accurate answer based on the document.

---

## ✨ Features

- 📄 Extract text from PDF documents
- ✂️ Split documents into smaller chunks
- 🧠 Generate embeddings using Sentence Transformers
- 💾 Store embeddings in ChromaDB
- 🔍 Semantic search for relevant information
- 🤖 Answer questions using Llama 3.2 (Ollama)
- 💻 Runs locally without cloud APIs

---

## 🛠️ Tech Stack

- Python
- Ollama
- Llama 3.2
- ChromaDB
- Sentence Transformers
- PyPDF

---

## 📂 Project Structure

```text
rag-chatbot/
│
├── chat.py
├── ingest.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/Amulyareddyy22/rag-chatbot.git
cd rag-chatbot
```

### Create a virtual environment

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Install Ollama

Download Ollama from:

https://ollama.com

Pull the model:

```bash
ollama pull llama3.2
```

---

## 🚀 Usage

### Process the PDF

```bash
python3 ingest.py
```

### Start the chatbot

```bash
python3 chat.py
```

---

## 🏗️ Workflow

```text
PDF
 │
 ▼
Extract Text
 │
 ▼
Split into Chunks
 │
 ▼
Generate Embeddings
 │
 ▼
Store in ChromaDB
 │
 ▼
User Question
 │
 ▼
Retrieve Relevant Chunks
 │
 ▼
Llama 3.2 (Ollama)
 │
 ▼
Answer
```

---

## 🔮 Future Improvements

- Streamlit Web Interface
- Multiple PDF Support
- Chat History
- Source Citations
- Docker Support
- Cloud Deployment

---

## 👩‍💻 Author

**Amulya Reddy**

B.Tech Cyber Security Student

GitHub: https://github.com/Amulyareddyy22

## 📸 Screenshots

### PDF Ingestion

![PDF Ingestion](screenshots/ingest.png)

---

### Chatbot Response

![Chatbot](screenshots/chat.png)

---

### Paper Summary

![Summary](screenshots/summary.png)
