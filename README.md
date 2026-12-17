
# 🏨 Hotel Information Assistant using FastAPI, Ollama & RAG

## 📌 Project Overview

The Hotel Information Assistant is an AI-powered application that allows users to upload multiple hotel information PDF documents and ask questions about hotel services, room facilities, restaurant timings, booking policies, transportation, and other hotel-related information.

The application uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from multiple PDF documents using semantic search and generate context-based answers with Ollama.

## 🚀 Key Features

- Upload multiple hotel PDF documents simultaneously.
- Extract PDF content using PyPDF.
- Clean and split extracted text into smaller chunks.
- Generate embeddings using Nomic Embed Text.
- Store document chunks, embeddings, and metadata in ChromaDB.
- Retrieve relevant information using semantic search.
- Integrate an Ollama agent with a hotel document search tool.
- Generate answers using Llama 3.2.
- Identify source documents for retrieved information.
- Provide REST API endpoints using FastAPI.
- Build an interactive interface using Gradio.
- Test API endpoints using Postman.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| FastAPI | REST API Development |
| Gradio | User Interface |
| Ollama | Local LLM and Embeddings |
| Nomic Embed Text | Embedding Generation |
| Llama 3.2 | Answer Generation |
| ChromaDB | Vector Database |
| PyPDF | PDF Text Extraction |
| LangChain Text Splitters | Text Chunking |
| Postman | API Testing |

## 🏗️ Project Architecture

1. Upload multiple hotel PDF documents through Gradio or FastAPI.
2. Extract text from PDF files using PyPDF.
3. Split the extracted text into smaller chunks with overlap.
4. Generate vector embeddings using Nomic Embed Text.
5. Store embeddings, text chunks, and source metadata in ChromaDB.
6. Accept hotel-related questions through the application.
7. The Ollama agent selects the document retrieval tool.
8. Retrieve relevant chunks using semantic search.
9. Pass retrieved context to Llama 3.2.
10. Generate and return context-based answers.

## 📂 Project Structure

```text
Hotel_Assistant/
│
├── main.py
├── requirements.txt
│
├── uploads/
│
└── chroma_db/
```

## 📄 Sample PDF Documents

The application supports multiple hotel information documents, including:

- Rooms and Facilities
- Restaurant and Dining
- Booking, Payment and Cancellation
- Hotel Amenities and Guest Services
- Guest Rules and Safety
- Hotel Overview and Contact
- Transport, Events and Special Services

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Folder

```bash
cd Hotel_Assistant
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download Ollama Models

Install Ollama from:

https://ollama.com/

Pull the required models:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2
```

### 5. Run the Application

```bash
uvicorn main:app --reload
```

## 🌐 Application URLs

| Application | URL |
|---|---|
| Gradio Interface | http://127.0.0.1:8000/gradio |
| FastAPI | http://127.0.0.1:8000 |
| Swagger Documentation | http://127.0.0.1:8000/docs |
| Health Check | http://127.0.0.1:8000/health |

## 🔗 API Endpoints

### 1. Upload Hotel Documents

**Endpoint:** `POST /upload-hotel-doc`

Uploads multiple hotel PDF documents, extracts their content, generates embeddings, and stores the document chunks in ChromaDB.

**Request Type:** `multipart/form-data`

| Key | Type |
|---|---|
| files | Multiple PDF Files |

### 2. Ask Hotel Assistant

**Endpoint:** `POST /ask-hotel`

Accepts a hotel-related question, retrieves relevant document chunks from ChromaDB, and generates an answer using Ollama.

**Request Body:**

```json
{
    "question": "What are the check-in and check-out timings?"
}
```

**Sample Response:**

```json
{
    "question": "What are the check-in and check-out timings?",
    "answer": "Check-in starts at 12 PM and check-out is at 11 AM."
}
```

### 3. Health Check

**Endpoint:** `GET /health`

Returns the application status and the number of stored document chunks.

## 🧪 API Testing Using Postman

The following API operations can be tested using Postman:

- Upload multiple PDF documents using `POST /upload-hotel-doc`.
- Ask hotel-related questions using `POST /ask-hotel`.
- Check application status using `GET /health`.

## 💬 Sample Questions

- What room types are available in the hotel?
- What are the restaurant timings?
- What is the cancellation policy?
- Does the hotel provide airport pickup?
- How much does the meeting room cost?
- What facilities are available in the Deluxe Room?
- What are the guest safety rules?
- Does the hotel provide laundry services?
- What is included in the birthday decoration package?
- How can I report a lost item?

## 🧠 Concepts Implemented

- Retrieval-Augmented Generation (RAG)
- Multi-PDF Document Processing
- Semantic Search
- Text Chunking and Overlap
- Vector Embeddings
- Vector Database
- AI Agents and Tool Calling
- Large Language Model Integration
- REST API Development
- PDF Information Retrieval

## 🎯 Project Objective

The objective of this project is to develop an AI-powered hotel information assistant that can process multiple PDF documents, retrieve relevant information through semantic search, and generate accurate responses using Large Language Models.

## 🔮 Future Enhancements

- Add document-level metadata filtering.
- Implement hybrid search using BM25 and vector search.
- Add chat history and conversation memory.
- Support hotel-specific document filtering.
- Implement document deletion and update functionality.
- Improve retrieval accuracy using reranking.

## 👩‍💻 Author

**Madhu Shree Manoharan**

GitHub: https://github.com/madhushree088

---

⭐ If you find this project useful, consider giving the repository a star!
