# 📚 LearnMate

LearnMate is a PyQt6 desktop study assistant that lets you organize PDF study materials, extract and search text, generate flashcards and quizzes, and summarize or ask questions about your PDFs using the Groq API (`llama-3.3-70b-versatile`).

## Features

- **PDF Library Management**: Upload PDFs into a local `uploads/` library, browse them in the sidebar, and click any document to select it.
- **PDF Reader (Dashboard)**: Extracts and displays text from the active PDF using PyMuPDF (`fitz`), with detection for image-based PDFs.
- **Automatic Subject Categorization**: Groups uploaded PDFs into subjects (`DBMS`, `Operating Systems`, `Computer Networks`, `Java`, `Python`, or `General`) based on filename keywords (`dbms`, `os`, `cn`, `java`, `python`).
- **AI PDF Summarization**: Summarizes the active PDF into bullet points using Groq's `llama-3.3-70b-versatile` model.
- **AI Q&A**: Ask custom questions about the active PDF and get answers powered by Groq.
- **Keyword Search**: Case-insensitive search across lines of the active PDF, showing matching excerpts.
- **Flashcards & Quizzes**: Generates Q&A flashcards and fill-in-the-blank quiz questions directly from the PDF text.

## Tech Stack

- **GUI**: PyQt6
- **PDF Processing**: PyMuPDF (`fitz`)
- **AI / LLM**: Groq Python SDK (`llama-3.3-70b-versatile`)
- **Configuration**: `python-dotenv`

## Project Structure

```text
LearnMate/
├── main.py          # PyQt6 desktop application, UI, PDF tools, and Groq summarization
├── ai_helper.py     # Groq Q&A helper (ask_ai)
├── uploads/         # Uploaded PDF library
├── .gitignore       # Ignores .env, venv/, and __pycache__/
└── README.md
```

## Setup & Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/laasyalikhita970/LearnMate.git
   cd LearnMate
   ```

2. **Create and activate a virtual environment** (recommended)

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install PyQt6 PyMuPDF groq python-dotenv
   ```

4. **Configure environment variables**

   Create a `.env` file in the root directory and add your Groq API key:

   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

5. **Run the application**

   ```bash
   python main.py
   ```
