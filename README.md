# 🦙 Course Material Assistant - RAG Pipeline

A powerful **Retrieval-Augmented Generation (RAG)** system that transforms educational documents into an intelligent chatbot. Upload PDF course materials and ask questions—the system retrieves relevant content and generates answers using **Meta Llama 3 (8B)**.

## ✨ Features

- **Advanced LLM:** Meta Llama 3 8B Instruct model for intelligent responses
- **Efficient Execution:** 4-bit quantization (NF4) via `bitsandbytes` for optimized performance
- **Vector Search:** ChromaDB for fast semantic document retrieval
- **Persistent Storage:** Embeddings saved to avoid re-indexing
- **Incremental Processing:** Tracks indexed files to skip already-processed documents
- **Context-Aware:** Strict prompt engineering ensures answers are grounded in provided materials
- **Multi-Format Support:** Process PDF documents with intelligent chunking

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | Python 3.x |
| **Orchestration** | LangChain |
| **Vector DB** | ChromaDB |
| **LLM** | Hugging Face Transformers (Meta Llama 3) |
| **Embeddings** | sentence-transformers/all-MiniLM-L6-v2 |
| **Quantization** | bitsandbytes (4-bit NF4) |
| **Notebook** | Jupyter / Google Colab |

## 📋 Prerequisites

- **Google Account** (for Colab and Google Drive access)
- **Hugging Face Account** with [API token](https://huggingface.co/settings/tokens)
- **Model Access:** Accept terms for [Meta Llama 3 8B Instruct](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct)
- **GPU Access:** Google Colab's free T4 GPU (or your local NVIDIA GPU)

## 🚀 Quick Start (Google Colab)

1. Open `rag.ipynb` in [Google Colab](https://colab.research.google.com)
2. Add your Hugging Face token as a secret (key icon 🔑 → `HF_TOKEN`)
3. Execute the setup cell to install dependencies
4. Upload PDF files to the `/data` folder (automatically created in Drive)
5. Run the indexing cell to process documents
6. Start the interactive chat session

## 🖥️ Local Setup

```bash
# Clone the repository
git clone https://github.com/YassineElALAMI/Course-Material-Assistant.git
cd Course-Material-Assistant

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook rag.ipynb
```

Set your Hugging Face token as an environment variable:
```bash
export HF_TOKEN="your_token_here"  # On Windows: set HF_TOKEN=your_token_here
```

## 📂 Project Structure

```
Course-Material-Assistant/
├── rag.ipynb                  # Main Jupyter notebook
├── data/                      # PDF documents (user-uploaded)
├── chroma_db/                 # Vector database storage
├── models/                    # Cached model files
├── indexed_files.txt          # Tracks processed documents
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## 📖 How It Works

1. **Document Upload:** Add PDF files to the `data/` directory
2. **Chunking:** Large documents are split into manageable chunks
3. **Embedding:** Text chunks are converted to vector embeddings
4. **Storage:** Embeddings are stored in ChromaDB for fast retrieval
5. **Query:** Questions are embedded and matched against stored chunks
6. **Generation:** Llama 3 generates answers based on retrieved context

## 🔐 Security

- API tokens are managed through Colab secrets (not hardcoded)
- Use environment variables for local development
- Never commit credentials to version control