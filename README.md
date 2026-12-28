# Simple RAG with FastAPI

A small Retrieval-Augmented Generation (RAG) API built with FastAPI and LangChain. The application loads the PDF at `data/sample.pdf`, splits it into text chunks, creates an in-memory vector store with Hugging Face embeddings, and uses Google Generative AI to answer questions from the retrieved context.

## Features

- Loads and indexes a PDF when the application starts
- Splits PDF text into 500-character chunks with 50-character overlap
- Retrieves the three most relevant chunks for each question
- Generates context-grounded answers through a FastAPI endpoint
- Provides automatic interactive API documentation with Swagger UI

## Project Structure

```text
.
|-- main.py
|-- requirements.txt
|-- data/
|   `-- sample.pdf
`-- README.md
```

## Prerequisites

- Python 3.10 or newer
- A Google API key with access to Google Generative AI
- Internet access for downloading the embedding model and calling the Google model

## Installation

From the project directory, create and activate a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks the activation script, enable it for the current process and retry:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

Install the dependencies:

```powershell
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the project root:

```dotenv
GOOGLE_API_KEY=your_google_api_key
```

You can alternatively set the environment variable in PowerShell:

```powershell
$env:GOOGLE_API_KEY="your_google_api_key"
```

Do not commit `.env` or your API key to source control.

## Run the API

Start the FastAPI server with Uvicorn:

```powershell
uvicorn main:app --reload
```

The server starts at `http://127.0.0.1:8000` by default.

## API Usage

### Ask a Question

**Endpoint:** `POST /ask`

Request body:

```json
{
  "question": "What is discussed in the document?"
}
```

PowerShell example:

```powershell
Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/ask" `
  -ContentType "application/json" `
  -Body '{"question":"What is discussed in the document?"}'
```

curl example:

```bash
curl -X POST "http://127.0.0.1:8000/ask" \
  -H "Content-Type: application/json" \
  -d "{\"question\":\"What is discussed in the document?\"}"
```

Example response:

```json
{
  "status": "sucess 200",
  "result": "Answer generated from the retrieved PDF context."
}
```

## Interactive Documentation

- Swagger UI: `http://127.0.0.1:8000/docs`
- OpenAPI JSON: `http://127.0.0.1:8000/openapi.json`

## How It Works

1. `PyPDFLoader` reads `data/sample.pdf`.
2. `RecursiveCharacterTextSplitter` divides the PDF text into smaller chunks.
3. `HuggingFaceEmbeddings` converts the chunks and questions into vector embeddings.
4. `InMemoryVectorStore` indexes the chunks and retrieves the top three matches.
5. The retrieved context is combined with the question in a prompt.
6. `ChatGoogleGenerativeAI` generates an answer using the supplied context.
