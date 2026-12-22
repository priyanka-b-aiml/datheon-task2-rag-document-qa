![RAG Banner](https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,40:4338CA,100:06B6D4&height=220&section=header&text=RAG%20Document%20Q%26A&fontSize=36&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Datheon%20Internship%20%7C%20Task%202&descAlignY=58&descSize=17)

<div align="center">

# 📚 RAG Document Q&A Assistant

### Ask questions. Retrieve context. Generate grounded answers.

A Python-based **Retrieval-Augmented Generation (RAG)** application that loads PDF and TXT documents, retrieves relevant information using vector similarity search, and generates answers using Google Gemini.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-6C47FF?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

</div>

---

## 🌟 Project Overview

This project demonstrates how **Retrieval-Augmented Generation (RAG)** combines document retrieval with a language model to answer questions using relevant document context.

Instead of relying only on the language model's general knowledge, the application retrieves relevant text chunks from the provided documents and supplies them as context for answer generation.

## ✨ Features

- 📄 **PDF and TXT Support** — Load text from PDF and plain-text files.
- ✂️ **Recursive Text Chunking** — Split documents into manageable chunks with overlap.
- 🧠 **Text Embeddings** — Convert text into numerical vectors using Sentence Transformers.
- 🗄️ **Vector Database** — Store document chunks in ChromaDB.
- 🔎 **Semantic Retrieval** — Retrieve relevant chunks for a user's question.
- 🤖 **AI-Powered Answers** — Generate context-based answers using Google Gemini.
- 🛡️ **Context-Grounded Responses** — Instruct the model to avoid unsupported answers.
- ❓ **Out-of-Context Handling** — Return a fallback message when the answer is unavailable.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | Document processing and retrieval workflow |
| RecursiveCharacterTextSplitter | Text chunking |
| Sentence Transformers | Text embeddings |
| ChromaDB | Vector storage and similarity search |
| PyPDF | PDF text extraction |
| Google Gemini API | Answer generation |
| Kaggle Notebooks | Development and testing |

## 🔄 How It Works

```mermaid
flowchart TD
    A[📄 PDF or TXT Document] --> B[📖 Extract Text]
    B --> C[✂️ Recursive Text Chunking]
    C --> D[🧠 Generate Embeddings]
    D --> E[(🗄️ ChromaDB Vector Store)]
    F[❓ User Question] --> G[🔎 Similarity Search]
    E --> G
    G --> H[📚 Retrieve Relevant Context]
    H --> I[🤖 Google Gemini]
    I --> J[💬 Context-Based Answer]

    style A fill:#DBEAFE,stroke:#2563EB,color:#111827
    style E fill:#EDE9FE,stroke:#7C3AED,color:#111827
    style I fill:#D1FAE5,stroke:#059669,color:#111827
    style J fill:#CFFAFE,stroke:#0891B2,color:#111827
```

## 🧪 Example Questions

**Question:** What is machine learning?

**Expected answer:** Machine Learning is a branch of AI that enables computers to learn patterns from data and make predictions.

**Question:** What is deep learning?

**Expected answer:** Deep Learning uses neural networks with multiple layers to learn complex patterns from large datasets.

**Question:** What is the capital of Japan?

**Expected answer:** If this information is absent from the retrieved document context, the application should return its configured fallback message.

*These are illustrative examples based on the sample document. Actual responses depend on the retrieved context.*

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/priyanka-b-aiml/Datheon_Python_Generative_AI_LangChain_Internship.git
cd Datheon_Python_Generative_AI_LangChain_Internship
```

### 2. Install dependencies

```bash
pip install -r Task-2-RAG-Document-QA/requirements.txt
```

### 3. Configure the Gemini API key

Set the `GEMINI_API_KEY` environment variable securely, or configure the key using Kaggle Secrets when running in Kaggle.

Never hardcode or commit API keys to GitHub.

### 4. Run the notebook

Open `datheon-task2-rag-document-qa.ipynb` in Kaggle or a compatible Jupyter environment and execute the notebook cells in order.

## 📂 Project Structure

```text
Task-2-RAG-Document-QA/
├── README.md
├── datheon-task2-rag-document-qa.ipynb
├── ai_ml_notes.txt
└── requirements.txt
```

## 🎯 Learning Outcomes

- Understanding the fundamentals of Retrieval-Augmented Generation.
- Loading and processing PDF and TXT documents.
- Splitting documents using recursive text chunking.
- Generating embeddings with Sentence Transformers.
- Building a vector store with ChromaDB.
- Performing similarity-based document retrieval.
- Connecting a language model API to a RAG pipeline.
- Handling questions that cannot be answered from the available context.

## 🔐 Security & Limitations

- API credentials must remain private.
- Answers depend on the quality of document extraction and retrieval.
- The model is instructed to use retrieved context, but its responses should still be checked for accuracy.
- Scanned PDFs may require OCR if they do not contain extractable text.

## 👩‍💻 Author

**Priyanka Balamurugan**

🎓 B.Tech — Artificial Intelligence and Machine Learning

🔗 [GitHub Profile](https://github.com/priyanka-b-aiml)

💼 [LinkedIn Profile](https://www.linkedin.com/in/priyanka-balamurugan-471915382/)

## 🏆 Internship Project

**Datheon Academy — Python + Generative AI & LangChain Internship**

**Task 2:** RAG Document Q&A Assistant

---

<div align="center">

### 💡 Learning AI, One Project at a Time!

*Built as part of my hands-on learning journey in Generative AI and intelligent document systems.*

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,50:4338CA,100:0F172A&height=100&section=footer)

</div>
