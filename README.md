🚀 Basics of LangChain and RAG Pipeline
Is repository mein maine Retrieval-Augmented Generation (RAG) ke core concepts ko implement kiya hai. Isme documents ko load karne se lekar, unhe vector databases mein store karne tak ka pura workflow shaamil hai.

🛠️ Tech Stack & Concepts Covered
Framework: LangChain

Data Ingestion: PDF aur Text files (attention.pdf, speech.txt) ka use karke data load kiya gaya hai.

Embeddings: HuggingFace aur Ollama embeddings ka upyog karke text ko vectors mein convert kiya gaya hai.

Vector Databases: * Chroma DB: Persistent storage ke liye.

FAISS: Fast similarity search ke liye.

📂 Project Structure
dataingestion.ipynb: Documents load karne ka logic.

embedding.ipynb: Different embedding models ka comparison.

chroma_db.ipynb & faiss.ipynb: Vector store creation aur retrieval.

requirements.txt: Project ko run karne ke liye zaroori libraries.

🚀 How to Run
Repo ko clone karein.

pip install -r requirements.txt se saari libraries install karein.

Apne local environment mein notebooks ko run karke RAG pipeline check karein.
