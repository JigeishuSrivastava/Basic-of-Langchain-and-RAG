# 🚀 LangChain RAG Explorer: Ingestion to Vector Search

Maine is project mein **Retrieval-Augmented Generation (RAG)** ke core concepts ko end-to-end implement kiya hai. Iska maqsad documents se meaningful information retrieve karke AI models ko context dena hai.


---

## 🛠️ Tech Stack & Architecture

| Layer | Technology Used |
| :--- | :--- |
| **Framework** | LangChain 🦜🔗 |
| **Embeddings** | HuggingFace & Ollama (Local) |
| **Vector DB** | Chroma DB & FAISS |
| **Data Types** | PDF (.pdf) & Text (.txt) |

---

## 📂 Project Workflow

### 1. Data Ingestion & Processing
* **Loaders:** `PyPDFLoader` aur `TextLoader` ka use karke documents (`attention.pdf`, `speech.txt`) load kiye gaye hain.
* **Chunking:** Documents ko manageable chunks mein divide kiya gaya hai behtar retrieval ke liye.

### 2. Vector Embeddings
* Text chunks ko high-dimensional vectors mein convert karne ke liye **HuggingFace** aur local **Ollama** models ka integration kiya gaya hai.

### 3. Vector Storage & Indexing
* **Chroma DB:** Persistent storage ke liye implement kiya gaya hai.
* **FAISS:** Memory-efficient aur fast similarity search ke liye use kiya gaya hai.

---

## 📁 Repository Structure

* `1- Langchain/`: Core notebooks for embeddings and ingestion.
* `vector-db/`: Storage folders for Chroma and FAISS indexes.
* `requirements.txt`: List of all dependencies for easy setup.
* `.gitignore`: Properly configured to keep the repo clean from `venv` and `.env` files.

---

## 🚀 Getting Started

1. Repo clone karein:
   ```bash
   git clone https://github.
