# 📚 LearnMate

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-41CD52?logo=qt&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PDF-PyMuPDF-blue)
![Groq](https://img.shields.io/badge/AI-Groq%20Llama%203.3%2070B-orange)

A dark-themed PyQt6 desktop study assistant for organizing local PDF notes, searching extracted text, generating flashcards and quizzes, and running AI-powered summarization and document Q&A via the Groq API (`llama-3.3-70b-versatile`).

---

## Overview

- **Problem:** Students often store lecture notes and reference PDFs across scattered folders and switch between PDF viewers, search tools, and external web chatbots to summarize material, locate topics, and create revision aids.
- **Solution:** LearnMate consolidates PDF storage, text extraction, keyword search, and study-aid generation into a single desktop workspace. Offline tools (reading, search, subject grouping, flashcards, and quizzes) execute locally with PyMuPDF, while semantic tasks (summarization and Q&A) use Groq's hosted `llama-3.3-70b-versatile` model.

---

## Key Features

- **Local PDF Library:** Upload `.pdf` files via a native file dialog into a local `uploads/` directory, switch documents from the sidebar library, refresh the list, and automatically load the most recent file on startup.
- **PDF Reader (Dashboard):** Extracts text across all pages using PyMuPDF (`fitz`), displays up to 10,000 characters in the reading pane, and detects image-only PDFs that contain no extractable text.
- **Automatic Subject Categorization:** Groups library PDFs into `DBMS`, `Operating Systems`, `Computer Networks`, `Java`, `Python`, or `General` using filename keyword matching.
- **AI PDF Summarization:** Summarizes the active document into concise bullet points using Groq (`llama-3.3-70b-versatile`).
- **AI Document Q&A:** Answers user questions grounded in the active PDF's text via the `ask_ai` helper module.
- **Case-Insensitive Keyword Search:** Scans extracted lines for a search term, reports total matches, and displays up to the top 20 matching excerpts.
- **Offline Flashcards & Quiz Generator:** Generates up to 6 Q&A flashcards and up to 5 fill-in-the-blank quiz questions directly from document sentences without requiring API calls.

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3 | Core application logic and file management |
| **Desktop GUI** | PyQt6 | Dark-themed sidebar/content layout, dialogs, and event handling |
| **PDF Engine** | PyMuPDF (`fitz`) | Multi-page text extraction and image-PDF detection |
| **LLM Inference** | Groq Python SDK (`llama-3.3-70b-versatile`) | Bullet-point summarization and PDF-grounded Q&A |
| **Configuration** | `python-dotenv` | Loads `GROQ_API_KEY` from local `.env` |

---

## Project Structure

```text
LearnMate/
├── main.py          # PyQt6 GUI, PDF library/tools, heuristic study generators, and AI summarization
├── ai_helper.py     # Groq client wrapper (ask_ai) for PDF-grounded Q&A
├── uploads/         # Local storage directory for uploaded PDF files
├── .gitignore       # Excludes .env, venv/, and __pycache__/
└── README.md        # Project documentation
```

---

## Installation and Setup

### Prerequisites

- Python 3
- A [Groq API key](https://console.groq.com/)

### Setup Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/laasyalikhita970/LearnMate.git
   cd LearnMate
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv
   ```

   - **Windows:**
     ```bash
     venv\Scripts\activate
     ```
   - **macOS / Linux:**
     ```bash
     source venv/bin/activate
     ```

3. **Install dependencies**

   ```bash
   pip install PyQt6 PyMuPDF groq python-dotenv
   ```

4. **Configure environment variables**

   Create a `.env` file in the project root:

   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

---

## How to Run

Start the desktop application from the project root:

```bash
python main.py
```

1. Click **Upload PDF** to copy a PDF into `uploads/` (or select an existing file from the **Library** list).
2. Use **Dashboard** to view extracted text, **Subjects** to view categorized files, or **Search** to find matching lines.
3. Click **Flashcards** or **Generate Quiz** for instant offline study prompts, or use **Summarize PDF** and **Ask AI** for Groq-powered insights.

---

## Architecture & Workflow

```mermaid
flowchart LR
    UI["PyQt6 Desktop UI (main.py)"] --> Lib["Local PDF Library (uploads/)"]
    Lib --> Extractor["PyMuPDF Text Extraction (fitz)"]
    Extractor --> Local["Offline Tools: Reader, Keyword Search, Subjects, Flashcards & Quiz"]
    Extractor --> Slice["Context Bounding (2.5k–3k chars)"]
    Slice --> Helper["Groq Integration (main.py / ai_helper.py)"]
    Helper --> API["Groq API (llama-3.3-70b-versatile)"]
    Local --> View["Content Pane (QTextEdit)"]
    API --> View
```

---

## Technical Highlights

- **Hybrid Local + Cloud Execution:** Text extraction, line-level search, subject classification, flashcards, and fill-in-the-blank quizzes run locally with zero API latency or token usage, reserving Groq API calls strictly for summarization and Q&A.
- **Bounded Prompt & Render Payloads:** Document text is sliced before rendering (`10,000` chars in the Dashboard) and before LLM inference (`3,000` chars for summarization, `2,500` chars at the Q&A call site with a `12,000`-char guard in `ai_helper.py`) to keep payloads predictable and fast.
- **Defensive Error & Input Handling:** Validates active PDF selection and non-empty search/question inputs, detects scanned PDFs with empty extractable text, and catches extraction or API exceptions so errors render cleanly in the UI.
- **Separation of Q&A Prompt Logic:** Isolates the Groq Q&A prompt template and completion call inside `ai_helper.py` (`ask_ai`), keeping the UI class in `main.py` cleaner.

---

## Future Enhancements

- **Retrieval-Augmented Generation (RAG):** Chunk and embed full PDFs so Q&A and summarization scale beyond the initial character slice for long textbooks.
- **Non-Blocking AI Requests:** Move Groq API calls onto `QThread` workers to keep the PyQt6 UI responsive during inference.
- **OCR for Scanned PDFs:** Add OCR fallback (such as Tesseract) for image-based PDFs that currently lack extractable text.
- **Interactive Study Mode & Packaging:** Support flip-card state, quiz scoring, and a pinned `requirements.txt` file for single-command installation.
