# 📄 Chat with PDF using RAG

A **Chat with PDF** application built using **Retrieval-Augmented Generation (RAG)** that allows users to upload a PDF document and interact with it through natural-language questions. Instead of relying only on the LLM's existing knowledge, the system retrieves relevant information from the uploaded document and uses it to generate accurate, context-aware answers.

## 🚀 Features

* 📤 Upload PDF documents
* 💬 Chat with your PDF using natural language
* 🔎 Semantic search over document content
* 🧠 Retrieval-Augmented Generation (RAG)
* 📚 Automatic document text extraction
* ✂️ Text chunking for efficient retrieval
* 🔢 Vector embeddings for document search
* 🎯 Retrieve the most relevant document chunks
* 🤖 Generate answers using an LLM
* 📌 Reduce hallucinations by grounding answers in the PDF
* ⚡ Fast and interactive question answering

## 🏗️ How RAG Works

The application follows this pipeline:

```text
             ┌──────────────┐
             │   PDF Upload │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │ Text Extract │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │ Text Chunking│
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │  Embeddings  │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │ Vector Store │
             └──────┬───────┘
                    ↓
          ┌─────────────────────┐
          │ User asks a question│
          └──────────┬──────────┘
                     ↓
             ┌──────────────┐
             │   Retrieval  │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │ Relevant Docs│
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │     LLM      │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │    Answer    │
             └──────────────┘
```

## 🛠️ Tech Stack

| Technology      | Purpose                                |
| --------------- | -------------------------------------- |
| Python          | Core programming language              |
| LangChain       | RAG and LLM application framework      |
| LLM             | Answer generation                      |
| PDF Loader      | Extract text from PDF                  |
| Embeddings      | Convert text into vectors              |
| Vector Database | Store and retrieve document embeddings |
| Streamlit       | User interface                         |

## 📂 Project Structure

```text
Chat-with-PDF-RAG/
│
├── app.py
├── requirements.txt
├── README.md
├── .env
│
├── data/
│   └── uploaded_pdfs/
│
└── src/
    ├── document_loader.py
    ├── embeddings.py
    ├── vector_store.py
    ├── retriever.py
    └── llm.py
```

> The exact structure may vary depending on the implementation.

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

On Linux/macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file:

```env
LLM_API_KEY=your_api_key_here
```

**Never commit your `.env` file or API keys to GitHub.**

Add it to `.gitignore`:

```text
.env
venv/
__pycache__/
```

## ▶️ Run the Application

If the project uses Streamlit:

```bash
streamlit run app.py
```

Then open the local URL displayed in your terminal.

## 💡 Example Usage

1. Upload a PDF.
2. Wait for the document to be processed.
3. Ask a question about the document.

Example:

```text
User:
What are the main objectives discussed in the document?

AI:
The main objectives are ...
```

You can also ask follow-up questions based on the document's content.

## 🔍 RAG Pipeline

The project consists of several important stages:

### 1. Document Loading

The uploaded PDF is processed and its text is extracted.

### 2. Text Splitting

Large documents are divided into smaller chunks so that relevant information can be efficiently retrieved.

### 3. Embedding Generation

Each text chunk is converted into a numerical vector representation.

### 4. Vector Storage

The embeddings are stored in a vector database, allowing semantic similarity searches.

### 5. Retrieval

When the user asks a question, the system searches for the most relevant chunks from the PDF.

### 6. Generation

The retrieved context is passed to the LLM along with the user's question. The LLM generates an answer based on the retrieved information.

## 🎯 Use Cases

* 📚 Study and educational PDFs
* 📑 Research papers
* 📖 Books and documentation
* 📝 Class notes
* 💼 Business reports
* 📜 Legal documents
* 📊 Technical documentation
* 🧾 Company reports

## 🔮 Future Improvements

* [ ] Support multiple PDFs
* [ ] Conversational memory
* [ ] Source/page citations
* [ ] Chat history
* [ ] Streaming responses
* [ ] Support DOCX and TXT files
* [ ] Better document chunking
* [ ] Hybrid keyword + semantic search
* [ ] Re-ranking retrieved documents
* [ ] Authentication and user accounts
* [ ] Cloud deployment

## 🧠 What I Learned

Through this project, I explored:

* Retrieval-Augmented Generation (RAG)
* LLM application development
* Vector embeddings
* Semantic search
* Document processing
* Vector databases
* LangChain
* Prompt engineering
* PDF question answering
* Building AI applications with Python

## ⭐ Project Goal

The main goal of this project is to understand how **RAG systems connect external knowledge with Large Language Models** and how document-based AI assistants can provide more relevant and grounded responses.

---

## 👨‍💻 Author

**Ronit Raj**

Computer Science Student | AI & Web Development Enthusiast

* GitHub: [Ronit049](https://github.com/Ronit049)
* Portfolio: [Portfolio](https://rsr-portfolio.vercel.app/)

---

⭐ **If you found this project useful, consider giving the repository a star!**
