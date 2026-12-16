# RAG Similarity Threshold and Fallback API

A document-based Retrieval-Augmented Generation (RAG) application built using Python, FastAPI, Sentence Transformers, ChromaDB, and Ollama.

This project retrieves relevant information from uploaded e-commerce product documentation and generates answers using a local Large Language Model (LLM). It applies a similarity threshold to reject irrelevant questions and prevent unnecessary answer generation.

## Project Objective

To develop a document-based question-answering API that:

- Accepts product documentation in PDF format.
- Extracts and splits PDF content into smaller chunks.
- Generates semantic embeddings.
- Stores embeddings in ChromaDB.
- Retrieves the top 5 relevant document chunks.
- Applies a similarity threshold to filter irrelevant results.
- Generates grounded answers using Ollama.
- Returns a fallback response when no relevant information is found.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Semantic embedding model |
| ChromaDB | Vector database |
| Ollama | Local LLM integration |
| Llama 3.2 | Answer generation |
| Postman | API testing |

## System Architecture

1. Upload PDF documentation.
2. Extract text using PyPDF.
3. Split the extracted text into chunks.
4. Generate embeddings using all-MiniLM-L6-v2.
5. Store document chunks and embeddings in ChromaDB.
6. Accept a user's question through FastAPI.
7. Generate an embedding for the question.
8. Retrieve the top 5 matching chunks.
9. Calculate similarity scores and compare them against the threshold.
10. If relevant context is found, generate an answer using Ollama.
11. Otherwise, return a fallback response.

## Similarity Threshold Logic

The project initially uses a similarity threshold of **0.50**.

For ChromaDB configured with cosine distance:

`Similarity = 1 - Cosine Distance`

- Similarity greater than or equal to 0.50: Accept the retrieved context.
- Similarity below 0.50: Reject the question and return the fallback response.

The threshold is an experimental starting value and should be tuned using relevant and irrelevant test questions.

## API Endpoints

### 1. Upload PDF

**Method:** POST

**Endpoint:** `/upload`

**Request:** Multipart form-data with the key `file`.

Uploads a PDF, extracts its text, generates embeddings, and stores the chunks in ChromaDB.

### 2. Similarity Search

**Method:** POST

**Endpoint:** `/similarity-search`

**Request body:**

```json
{
  "question": "How do I reset the product password?"
}
```

Retrieves relevant chunks, validates their similarity, and generates an answer when relevant context is available.

### 3. Home

**Method:** GET

**Endpoint:** `/`

Checks whether the API is running.

## Example Testing

### Relevant Question

**Input:**

```json
{
  "question": "How do I reset the product password?"
}
```

**Observed result:**

- Status: accepted
- Best similarity: 0.6622
- Threshold: 0.50
- Retrieved chunks: 1
- Relevant chunks: 1

The API generated a password-reset explanation using the uploaded documentation.

### Irrelevant Question

**Input:**

```json
{
  "question": "Explain the history of the Indian cricket team."
}
```

**Observed result:**

- Status: rejected
- Best similarity: 0.0698
- Threshold: 0.50

The API returned a fallback response instead of generating an unrelated answer.

*Similarity scores are from the tested sample document and may vary with different documents and embedding models.*

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/umahh06/RAG-Similarity-Threshold-Fallback.git
cd RAG-Similarity-Threshold-Fallback
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\Activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Ollama

Download Ollama from:

https://ollama.com/download

Download the model:

```bash
ollama pull llama3.2
```

### 5. Run the API

```bash
python -m uvicorn main:app --reload
```

### 6. Open Swagger documentation

http://127.0.0.1:8000/docs

## Postman Testing

Test the following endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/upload` | Upload product PDF |
| POST | `/similarity-search` | Ask questions |
| GET | `/` | Check API status |

For PDF upload, use Body → form-data and select the PDF file with key `file`.

For question answering, use Body → raw → JSON.

## Project Structure

```text
RAG-Similarity-Threshold-Fallback/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
└── sample_ecommerce_product_documentation.pdf
```

The `uploads/` and `chroma_db/` directories are created automatically when the application runs.

## Key Learning Outcomes

- Implemented a document-based RAG pipeline.
- Worked with semantic embeddings and vector databases.
- Integrated a local LLM using Ollama.
- Implemented similarity-based retrieval validation.
- Designed fallback handling for irrelevant questions.
- Developed and tested REST APIs using FastAPI and Postman.

## Future Enhancements

- Support multiple PDF uploads.
- Add hybrid search using BM25 and vector search.
- Implement source and page-level citations.
- Improve retrieval evaluation and answer validation.
- Add a user-friendly chatbot interface.

## Author

**Umamaheswari A.**

GitHub: https://github.com/umahh06
"# RAG-Similarity-Threshold-Fallback" 
