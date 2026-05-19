<div align="center">

# 🚀 RAG PDFBot V3 — Production-Ready AI PDF Chatbot

### FastAPI + Streamlit Based Retrieval-Augmented Generation (RAG) System

An intelligent PDF chatbot powered by modern LLMs, vector databases, and scalable API-driven architecture.

---

![Demo GIF](/assets/rag-bot-fastapi.gif)

---

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge\&logo=python)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green?style=for-the-badge\&logo=fastapi)]()
[![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-red?style=for-the-badge\&logo=streamlit)]()
[![RAG](https://img.shields.io/badge/Architecture-RAG-orange?style=for-the-badge)]()

</div>

---

# 📌 Overview

RAG PDFBot V3 is a production-ready Retrieval-Augmented Generation (RAG) chatbot designed for intelligent PDF interaction using Large Language Models and vector-based semantic retrieval.

This version introduces a modular architecture with a clear separation between frontend and backend systems using Streamlit and FastAPI, enabling scalability, maintainability, and real-world deployment readiness.

The application allows users to upload multiple PDF documents and perform context-aware conversational querying with support for multiple LLM providers such as Groq and Gemini.

---

# ✨ Core Features

* 📄 Upload & Chat with Multiple PDFs
* 🧠 Retrieval-Augmented Generation (RAG)
* ⚡ FastAPI Backend with Streamlit Frontend
* 🔎 Vector Database Query Inspector
* 🔗 Groq & Gemini LLM Integration
* 📚 ChromaDB Vector Storage
* 💬 Downloadable Chat History
* 🧩 Token-Based Smart Chunking
* 🔄 Session Reset & Chat Management Tools
* 🌐 Fully API-Driven Architecture

---

# 🏗️ System Architecture

![Architecture](/assets/rag-bot-fastapi-architecture.png)

---

# 🛠️ Tech Stack

| Category                 | Technologies              |
| ------------------------ | ------------------------- |
| **Programming Language** | Python                    |
| **Frontend**             | Streamlit                 |
| **Backend**              | FastAPI                   |
| **LLMs**                 | Groq, Google Gemini       |
| **Embeddings**           | HuggingFace, Google GenAI |
| **Vector Database**      | ChromaDB                  |
| **Framework**            | LangChain                 |
| **PDF Parsing**          | PyPDF                     |
| **Chunking Strategy**    | TokenTextSplitter         |

---

# 📂 Project Structure

```bash id="d6t4pm"
rag-bot-v3/
├── client/                         # Streamlit frontend
│   ├── app.py
│   ├── components/
│   ├── state/
│   └── utils/
│
├── server/                         # FastAPI backend
│   ├── api/
│   ├── core/
│   ├── config/
│   ├── utils/
│   └── main.py
│
├── assets/
├── README.md
└── .gitignore
```

---

# 🚀 Key Improvements in V3

| Feature             | Previous Version     | V3 Architecture            |
| ------------------- | -------------------- | -------------------------- |
| Application Design  | Single Streamlit App | Modular Client + Server    |
| PDF Processing      | UI-Based             | Async FastAPI APIs         |
| Vector DB Handling  | Frontend Controlled  | Backend Managed            |
| Model Configuration | Static               | Dynamic Provider Selection |
| UX/UI               | Basic                | Responsive & Scalable      |
| Extensibility       | Limited              | Easily Expandable          |

---

# ⚙️ Installation & Setup

## 1️⃣ Clone the Repository

```bash id="yw8b7x"
git clone https://github.com/Sujald06/rag-bot-fastapi.git
cd rag-bot-fastapi
```

---

## 2️⃣ Create Virtual Environment

```bash id="4fwqqx"
python3 -m venv venv
```

### Activate Environment

#### Windows

```bash id="r4zv7k"
venv\Scripts\activate
```

#### macOS / Linux

```bash id="3ih9tz"
source venv/bin/activate
```

---

## 3️⃣ Install Frontend Dependencies

```bash id="kpznkm"
cd client
pip install -r requirements.txt
```

---

## 4️⃣ Install Backend Dependencies

```bash id="w3gt5m"
cd ../server
pip install -r requirements.txt
```

---

# 🔐 Environment Variables

Create a `.env` file and configure your API keys:

```env id="z7a7cf"
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
```

---

# ▶️ Running the Application

## Start FastAPI Backend

```bash id="o44fj4"
cd server
uvicorn main:app --reload
```

---

## Start Streamlit Frontend

```bash id="v0l70y"
cd client
streamlit run app.py
```

---

# 🔍 Application Views

## 💬 Chat Interface

* Conversational PDF interaction
* Chat history management
* Downloadable conversations

---

## 🔬 Vector Inspector

* Inspect vector database retrievals
* Analyze semantic search responses
* Debug retrieval quality

---

# 📦 Chat History Export

Export conversation history in CSV format including:

| Question   | Answer      | Provider    | Model      | PDF File      | Timestamp |
| ---------- | ----------- | ----------- | ---------- | ------------- | --------- |
| User Query | AI Response | Groq/Gemini | Model Name | Uploaded PDFs | Timestamp |

---

# 💡 Real-World Applications

* AI Research Assistants
* Enterprise Knowledge Systems
* Legal & Financial Document Analysis
* Educational AI Tools
* Internal Organizational Search Systems
* Secure PDF-Based AI Assistants

---

# 📈 Future Improvements

* ✅ Authentication & User Accounts
* ✅ Cloud Deployment Support
* ✅ Multi-User Collaboration
* ✅ Voice-Based Querying
* ✅ Advanced RAG Monitoring
* ✅ Streaming AI Responses

---

# 👨‍💻 Maintained By

## Sujal Deshmukh

AI/ML Enthusiast focused on building scalable AI systems, intelligent automation tools, and production-ready AI applications.

### 🌐 Portfolio

[Portfolio Website](https://sujaldeshmukh.vercel.app/?utm_source=chatgpt.com)

### 🐙 GitHub

[Sujald06 GitHub](https://github.com/Sujald06?utm_source=chatgpt.com)

### 💼 LinkedIn

[Sujal Deshmukh LinkedIn](https://www.linkedin.com/in/sujal-deshmukh-a93060349/?utm_source=chatgpt.com)

### 📧 Email

[sujaldeshmukhwork@gmail.com](mailto:sujaldeshmukhwork@gmail.com)

---

# 🤝 Contribution

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

# 📜 License

This project is licensed under the MIT License.

---

 
