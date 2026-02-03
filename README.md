# PDF Ingestion & Manifest Generator

## 📌 Overview
This project provides a robust utility for pre-processing PDF documents for **AI Knowledge Bases** and **RAG (Retrieval-Augmented Generation)** pipelines. It automates the extraction of raw text, performs intelligent semantic chunking, and generates a structured **JSON Manifest** using Pydantic for data validation.

[Image of RAG architecture flow showing document loading, chunking, and embedding]

## ❓ Why This Is Needed
When building Large Language Model (LLM) applications, simply feeding a raw 50-page PDF into a model is inefficient and costly. This tool solves three core problems:

1.  **Context Window Management**: LLMs have limits. This tool uses `RecursiveCharacterTextSplitter` to break long documents into manageable, overlapping bites that fit perfectly into model context windows.
2.  **Data Integrity (The Manifest)**: By generating a `manifest.json`, developers can track exactly how many chunks were created for a specific file. This is crucial for debugging retrieval issues and auditing vector database storage.
3.  **Semantic Preservation**: Unlike simple splitting, this script uses **overlap (200 characters)** to ensure that a sentence cut in half at the end of a chunk is preserved at the start of the next, preventing loss of context.

[Image of text chunking with sliding window overlap visualization]

## 🛠️ Technical Stack
* **Python 3.10+**
* **PyPDF2**: High-performance PDF text extraction.
* **LangChain (Text Splitters)**: Industrial-grade recursive splitting logic.
* **Pydantic**: Data validation and schema enforcement via Python type hints.

## 🚀 How It Works
1.  **Extraction**: Reads the PDF and converts binary pages into raw strings.
2.  **Recursive Splitting**: Splits text based on double newlines, single newlines, and spaces to keep paragraphs and sentences intact.
3.  **Validation**: A Pydantic `Manifest` class ensures the output data (filename and chunk count) is strictly typed and schema-compliant.
4.  **Output**: Saves a machine-readable JSON file for downstream integration into Vector Databases like ChromaDB.

## 📂 Installation & Usage

1. **Install dependencies:**
   ```bash
    pip3 install -r requirements.txt
