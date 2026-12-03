<div align="center">

# 📚 RAG Document Q&A with Groq

**A Streamlit app that answers questions about your own PDF research papers using Retrieval-Augmented Generation: local embeddings with Ollama, a FAISS vector store, and a Groq-hosted LLM.**

<br>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" alt="FAISS" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />

</div>

---

## 📖 About

Put PDF research papers in a folder, build a vector database from them with one click, and ask questions in plain English. The app retrieves the most relevant passages and an LLM answers **using only that context**. You can also open the retrieved passages to check where each answer came from.

## ✨ Features

- Loads every PDF in the `research_papers/` folder
- Splits documents into 1000-character chunks with 200 characters of overlap
- Creates embeddings locally with Ollama (`nomic-embed-text`) and stores them in **FAISS**
- Answers with a Groq-hosted LLM (`openai/gpt-oss-20b`) through a LangChain retrieval chain
- Prompt tells the model to answer from the provided context only
- **Document similarity search** panel shows the exact chunks used for each answer

## ⚙️ How It Works

```
PDFs -> split into chunks -> Ollama embeddings -> FAISS vector store
                                                        |
Question -> retriever (top matching chunks) -> prompt -> Groq LLM -> answer
```

1. Click **Document Embedding** to load the PDFs, split them, embed them and build the FAISS index
2. Type a question about the papers
3. The retriever finds the closest chunks, which are placed into the prompt as context
4. The Groq LLM writes the answer, and the chunks are shown in an expander

## 🛠️ Tech Stack

- **Language:** Python
- **Framework:** LangChain (`langchain-classic`, `langchain-core`, `langchain-community`, `langchain-text-splitters`)
- **LLM:** Groq (`langchain-groq`, model `openai/gpt-oss-20b`)
- **Embeddings:** Ollama (`nomic-embed-text`)
- **Vector store:** FAISS
- **PDF loading:** PyPDF
- **UI:** Streamlit

## 📁 Project Structure

```
├── app.py               # Streamlit app and RAG pipeline
├── requirements.txt     # Python dependencies
├── research_papers/     # Put your PDF files here
├── .env                 # Your Groq key (not committed)
└── README.md
```

## 💻 Run Locally

**1. Install Ollama** from [ollama.com](https://ollama.com), then download the embedding model:

```bash
ollama pull nomic-embed-text
```

**2. Clone the repo and install dependencies:**

```bash
git clone https://github.com/Namanvats24/RAG-Document-QA-Groq.git
cd RAG-Document-QA-Groq
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**3. Add your Groq API key** (free at [console.groq.com](https://console.groq.com)) in a `.env` file:

```
GROQ_API_KEY=your_key_here
```

**4. Add PDFs** to the `research_papers/` folder, make sure Ollama is running, and start the app:

```bash
streamlit run app.py
```

Click **Document Embedding** once, then ask your questions.

## ⚠️ Notes and Limitations

- Embeddings come from a local Ollama server, so the app runs on your machine and isn't hosted online.
- Only the first 50 loaded documents (PDF pages) are indexed, to keep embedding time short.
- Each question is answered independently, with no chat memory yet.
- Answers are limited to what is in your PDFs. If the answer isn't there, the model should say so.

## 🗺️ Next Steps

- [ ] Let users upload PDFs in the app
- [ ] Add chat history
- [ ] Show source file names and page numbers
- [ ] Switch to hosted embeddings so the app can be deployed online

## 👤 Author

**Naman Vats**

[![GitHub](https://img.shields.io/badge/GitHub-Namanvats24-bd93f9?style=flat-square&logo=github&logoColor=white&labelColor=282a36)](https://github.com/Namanvats24)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Naman_Vats-ff79c6?style=flat-square&logo=linkedin&logoColor=white&labelColor=282a36)](https://www.linkedin.com/in/naman-vats-191954340)

---

<p align="center">⭐ If you like this project, give it a star! ⭐</p>
