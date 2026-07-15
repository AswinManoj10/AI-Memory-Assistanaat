# 🧠 AI Memory Assistant

An AI-powered Question Answering web application built using a **Retrieval-Augmented Generation (RAG)** architecture. It combines semantic search with a **locally hosted Large Language Model** to generate accurate, context-aware answers — entirely offline, with no external cloud APIs required.

You "teach" the assistant facts (memories), and it retrieves the most relevant ones and uses a local LLM to answer your questions based only on what you've stored.

---

## ✨ Features

- 💾 **Store memories** — save any piece of text as a "memory" for the assistant to recall later
- 🔍 **Semantic search** — finds the most relevant memories for a question, not just keyword matches
- 🤖 **Local LLM answers** — uses [Ollama](https://ollama.com/) running the `mistral` model to generate natural-language responses
- 🔐 **Login / Register pages** — basic user-facing auth pages included
- 🌐 **Simple web UI** — HTML/CSS/JS frontend served by Flask
- 🖥️ **Runs fully locally** — no OpenAI/Anthropic/cloud API keys needed

---

## 🏗️ How It Works

1. You submit a piece of text via the `/save` endpoint — it's converted into a vector embedding using `SentenceTransformers` and stored in a local **FAISS** vector index (`faiss_index.bin`) alongside the raw text (`memories.pkl`).
2. When you ask a question via `/ask`, your question is also embedded, and FAISS performs a similarity search to find the top matching stored memories.
3. Those memories are inserted into a prompt template and sent to a **local Mistral model served by Ollama** (`http://127.0.0.1:11434`).
4. Ollama generates a context-aware answer based only on the retrieved memories, which is returned as JSON and displayed in the browser.

**Tech stack:**

| Layer | Technology |
|---|---|
| Backend | Flask (Python) |
| Embeddings | `sentence-transformers` (`all-MiniLM-L6-v2`) |
| Vector search | FAISS (`faiss-cpu`) |
| LLM | Ollama running `mistral` |
| Frontend | HTML, CSS, JavaScript |

---

## 📸 Screenshots

See the screenshots included in this repository for a look at the login, register, and Q&A interface.

---

## ✅ Prerequisites

Before you begin, make sure you have the following installed on your machine:

1. **Python 3.9+**
   Check your version:
   ```bash
   python --version
   ```
   Download from [python.org](https://www.python.org/downloads/) if needed.

2. **pip** (comes with Python)

3. **Git**
   Download from [git-scm.com](https://git-scm.com/downloads)

4. **Ollama** — this runs the local LLM (`mistral`) that powers the assistant
   - Download and install Ollama for your OS from [ollama.com/download](https://ollama.com/download)
   - Verify the install:
     ```bash
     ollama --version
     ```

> 💡 You do **not** need a GPU to run this project, but responses will be faster with one. `mistral` runs fine on CPU on most modern laptops, just a bit slower.

---

## 🚀 Getting Started (Step-by-Step)

### 1. Clone the repository

```bash
git clone https://github.com/AswinManoj10/AI-Memory-Assistant.git
cd AI-Memory-Assistant
```

### 2. Create and activate a virtual environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You'll know it worked when you see `(venv)` at the start of your terminal prompt.

### 3. Install Python dependencies

Create a file named `requirements.txt` in the project root (if it isn't already present) with the following content:

```
flask
faiss-cpu
numpy
requests
sentence-transformers
```

Then install everything with:

```bash
pip install -r requirements.txt
```

> ⏳ `sentence-transformers` will download the `all-MiniLM-L6-v2` embedding model (~90MB) the first time you run the app — this requires an internet connection once, and is then cached locally.

### 4. Pull the Mistral model in Ollama

With Ollama installed, download the `mistral` model that `app.py` calls:

```bash
ollama pull mistral
```

### 5. Start the Ollama server

In most installs, Ollama runs automatically as a background service after installation. If it isn't already running, start it manually in a terminal:

```bash
ollama serve
```

Leave this terminal running — it hosts the local API at `http://127.0.0.1:11434` that `app.py` sends requests to.

> ✅ Quick check: open a new terminal and run `ollama list` — you should see `mistral` in the list of installed models.

### 6. Fix the templates folder (important)

Flask's `render_template()` expects HTML files inside a `templates/` folder by default. This repo currently has `index.html`, `login.html`, and `register.html` at the project root, which will cause a `TemplateNotFound` error when you run the app.

Create a `templates` folder and move the HTML files into it:

**Windows:**
```bash
mkdir templates
move index.html templates\
move login.html templates\
move register.html templates\
```

**macOS / Linux:**
```bash
mkdir templates
mv index.html login.html register.html templates/
```

### 7. Run the application

With your virtual environment still active and Ollama running in another terminal:

```bash
python app.py
```

You should see Flask start up, typically on:

```
http://127.0.0.1:5000
```

Open that URL in your browser.

### 8. Use the app

- Go to the home page and use the interface to **save a memory** (any fact or note you want the assistant to remember).
- Then **ask a question** related to what you saved — the assistant will retrieve relevant memories and generate an answer using Mistral via Ollama.

---

## 📁 Project Structure

After following the setup steps above, your project should look like this:

```
AI-Memory-Assistant/
├── app.py                # Flask backend (routes, embedding, FAISS, Ollama integration)
├── templates/
│   ├── index.html        # Main Q&A interface
│   ├── login.html        # Login page
│   └── register.html     # Register page
├── requirements.txt       # Python dependencies
├── faiss_index.bin        # Generated automatically once you save your first memory
├── memories.pkl           # Generated automatically once you save your first memory
└── README.md
```

---

## 🛠️ Troubleshooting

| Issue | Fix |
|---|---|
| `Connection Error: ...` when asking a question | Ollama isn't running. Run `ollama serve` in a separate terminal. |
| `jinja2.exceptions.TemplateNotFound: index.html` | Move `index.html`, `login.html`, `register.html` into a `templates/` folder (see step 6 above). |
| `ModuleNotFoundError` for `faiss`, `flask`, etc. | Make sure your virtual environment is activated, then re-run `pip install -r requirements.txt`. |
| Ollama responds very slowly | This is expected on CPU-only machines. Try a smaller model, or be patient — first responses are slower while the model loads into memory. |
| App can't find `mistral` model | Run `ollama pull mistral` before starting the app. |
| Port `5000` already in use | Stop whatever else is using that port, or run Flask on a different port: `app.run(debug=True, port=5001)`. |

---

## 🔒 Notes on Data & Privacy

All memories, embeddings, and LLM inference happen **locally on your machine**. Nothing is sent to an external server — `faiss_index.bin` and `memories.pkl` are stored locally in your project folder. Delete these files if you want to reset the assistant's memory.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to open a pull request or an issue on this repository.

---

## 📄 License

This project currently has no license file. Consider adding one (e.g. MIT License) if you plan to accept contributions or want to clarify usage terms for others.
