# ⚡ QuickAnswer AI-Agent

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-6B46C1?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" />
</p>

**QuickAnswer** is an intelligent conversational AI assistant built with Python, Streamlit, LangChain, LangGraph, Groq, and Google Serper.

Ask questions, search the web, and receive fast, streaming responses through a clean chat interface.

---

## ✨ Features

- 💬 Interactive Streamlit chat interface
- ⚡ Real-time AI response streaming
- 🌐 Live web search powered by Google Serper
- 🧠 Conversation memory with LangGraph
- 🔄 LangChain agent tool integration
- 🚀 Simple setup and lightweight architecture

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web interface |
| LangChain | Agent and tool orchestration |
| LangGraph | Conversation memory |
| Groq | High-speed LLM inference |
| Google Serper | Google web search |
| python-dotenv | Environment variable management |

---

## 📁 Project Structure

```text
AI-Agent/
├── streamlit_app.py
├── requirements.txt
├── .gitignore
└── .env
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/kedarsutar-git/AI-Agent.git
cd AI-Agent
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**macOS/Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
SERPER_API_KEY=your_serper_api_key
```

> Never commit API keys or your `.env` file to GitHub.

### 5. Run the Application

```bash
streamlit run streamlit_app.py
```

Open the URL displayed in your terminal.

---

## 💡 How It Works

1. The user submits a question through Streamlit.
2. LangChain sends the request to the Groq-hosted GPT OSS model.
3. The agent decides whether web search is needed.
4. Google Serper retrieves relevant search results when required.
5. The response is streamed back to the interface.
6. LangGraph stores conversation context in memory.

---

## 🔮 Future Improvements

- [ ] Chat history persistence
- [ ] Multiple AI model support
- [ ] Source citations
- [ ] Document and PDF analysis
- [ ] Voice input and text-to-speech
- [ ] Custom conversation profiles
- [ ] Docker deployment support
- [ ] Cloud deployment with authentication

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

---

## 📄 License

This project is currently not licensed. Add a license file before publishing it for public reuse.

---

<p align="center">Built with Python and Streamlit</p>
