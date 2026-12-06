# NVIDIA-NIM-RAG-Document-QA
An AI-powered document question-answering application built using NVIDIA NIM, LangChain, FAISS, and Streamlit. Upload and process PDF documents, generate vector embeddings, and retrieve accurate answers to questions using NVIDIA's LLMs with Retrieval-Augmented Generation (RAG).
# NVIDIA NIM – Document Question Answering (RAG)

An AI-powered document question-answering application built using **NVIDIA NIM, LangChain, FAISS, and Streamlit**. This project uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from PDF documents and generate context-based answers using NVIDIA's language models.

## 🚀 Features

- **PDF Document Loading:** Load and process PDF documents using LangChain's PyPDFDirectoryLoader.
- **Text Splitting:** Split documents into smaller chunks using RecursiveCharacterTextSplitter.
- **NVIDIA Embeddings:** Generate vector embeddings using NVIDIA NIM.
- **FAISS Vector Database:** Store and retrieve document embeddings efficiently.
- **Retrieval-Augmented Generation:** Retrieve relevant document chunks to answer user questions.
- **NVIDIA LLM Integration:** Generate answers using the Llama 3 70B Instruct model through NVIDIA NIM.
- **Streamlit Interface:** Simple interactive interface for asking questions and viewing retrieved context.

## 🛠️ Tech Stack

- Python
- Streamlit
- NVIDIA NIM
- NVIDIA AI Endpoints
- LangChain
- FAISS
- PyPDF
- Ollama (imported in the project)

## ⚙️ Project Workflow

1. Load PDF documents from the `us_census` directory.
2. Split documents into manageable text chunks.
3. Generate embeddings using NVIDIA Embeddings.
4. Store document vectors in a FAISS vector database.
5. Retrieve relevant document chunks based on the user's question.
6. Pass the retrieved context to the NVIDIA LLM.
7. Display the generated answer and relevant document excerpts.

## 📁 Project Structure

```text
NVIDIA-NIM-RAG-Document-QA/
│
├── app.py
├── us_census/
│   └── PDF documents
├── .env
├── requirements.txt
└── README.md
```

## 🔑 Environment Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/NVIDIA-NIM-RAG-Document-QA.git
cd NVIDIA-NIM-RAG-Document-QA
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure NVIDIA API Key

Create a `.env` file in the project root:

```env
NVIDIA_API_KEY=your_nvidia_api_key
```

Get your API key from [NVIDIA Build](https://build.nvidia.com/).

### 5. Add PDF Documents

Place your PDF files inside the `us_census` directory.

### 6. Run the application

```bash
streamlit run app.py
```

## 💡 How to Use

1. Start the Streamlit application.
2. Click **Documents Embedding** to load and process the PDFs.
3. Wait for the FAISS vector database to be created.
4. Enter a question related to the documents.
5. View the generated answer.
6. Expand **Document Similarity Search** to inspect the retrieved document chunks.

## 🧠 Concepts Explored

- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- Semantic Search
- Vector Databases
- Document Retrieval
- Prompt Engineering
- LLM Integration
- LangChain Chains

## 👨‍💻 Author

**Sharique Sabeeh**

B.Tech – Computer Science and Engineering

## ⭐ Acknowledgements

Built as a hands-on project to explore NVIDIA NIM, LangChain, vector databases, and practical RAG applications.
