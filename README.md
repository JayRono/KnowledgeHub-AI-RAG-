# KnowledgeHub-AI-RAG

A practical **Retrieval-Augmented Generation (RAG) system for answering questions from National Grid energy and electricity-network documents.

The project demonstrates an end-to-end RAG workflow using **PDF document ingestion, text chunking, sentence-transformer embeddings, Pinecone vector search, and Gemini for answer generation**.

## Project Overview

KnowledgeHub-AI-RAG allows users to ask questions about a collection of National Grid energy documents.

Instead of relying only on the language model's existing knowledge, the system:

1. Loads source documents
2. Extracts text from PDFs
3. Splits the text into smaller chunks
4. Converts chunks into vector embeddings
5. Stores the embeddings in Pinecone
6. Retrieves the most relevant chunks for a user question
7. Passes the retrieved context to Gemini
8. Generates an answer grounded in the retrieved documents
9. Evaluates retrieval performance using test questions

### Architecture

```text
National Grid PDFs
       │
       ▼
   PDF Extraction
       │
       ▼
    Chunking
       │
       ▼
 Sentence Embeddings
       │
       ▼
     Pinecone
   Vector Database
       │
       │
User Question
       │
       ▼
Query Embedding
       │
       ▼
Semantic Retrieval
       │
       ▼
Relevant Context
       │
       ▼
     Gemini
       │
       ▼
Grounded Answer
```

## Technologies

- **Python**
- **Google Colab**
- **PyMuPDF** — PDF text extraction
- **Sentence Transformers** — text embeddings
- **Pinecone** — vector database and semantic search
- **Google Gemini** — answer generation
- **NumPy**
- **tqdm**

## Embedding Model

The project uses:

```text
sentence-transformers/all-MiniLM-L6-v2
```

The model produces **384-dimensional embeddings**.

## Vector Database

Pinecone is used to store and retrieve document embeddings.

Configuration:

```text
Index: knowledgehub-ai
Metric: cosine
Vector dimension: 384
```

## Dataset

The initial corpus consists of six publicly available National Grid documents covering areas such as:

- Future energy scenarios
- Electricity network development
- Energy demand
- Heat pumps and electrification
- Generation connections
- Community energy connections
- Operational data

The documents were processed into:

```text
201 pages
617 text chunks
384-dimensional embeddings
```

The original PDF files are not included in this repository.

## RAG Pipeline

### 1. Document ingestion

PDF files are loaded using PyMuPDF and processed page by page.

Each extracted page retains its document name and page number so that retrieved information can be traced back to its source.

### 2. Text chunking

The extracted text is divided into overlapping chunks.

Current configuration:

```text
Chunk size: 800 characters
Overlap: 100 characters
```

This produced **617 chunks** from the initial document collection.

### 3. Embeddings

Each chunk is converted into a numerical vector using:

```text
all-MiniLM-L6-v2
```

The resulting embeddings have 384 dimensions.

### 4. Vector storage

The embeddings and associated metadata are uploaded to Pinecone.

Metadata includes:

```text
document
page
text
chunk_id
```

### 5. Retrieval

When a user submits a question, the question is embedded using the same embedding model.

Pinecone performs semantic similarity search and returns the most relevant document chunks.

The current prototype retrieves the top 5 results.

### 6. Generation

The retrieved context is provided to Gemini with instructions to:

- Answer using only the retrieved context
- Avoid inventing information
- State when the available context is insufficient
- Provide document and page references for factual claims

## Example Questions

The system has been tested with questions including:

> What role do heat pumps play in the electricity system?

> What are the challenges of connecting new generation to the electricity network?

> What information is required when connecting a new generation project?

> How does energy efficiency affect domestic energy demand?

> What factors influence future energy scenarios?

## Example Output

For example, when asked:

**What role do heat pumps play in the electricity system?**

The system retrieved National Grid material describing heat pumps as demand technologies that consume electricity from the grid and information about preparing domestic connections for increased electrification.

The generated answer included document and page references to help trace the response back to the source material.

## Evaluation

A small evaluation set of five domain-specific questions was created to test the retrieval pipeline.

The evaluation checks whether at least one relevant document appears within the top-k retrieved results.

The project currently uses:

```text
Hit Rate@5
```

This provides a simple baseline for measuring retrieval quality.

## Notebook Structure

The main implementation is contained in:

```text
RAG_Miniproject.ipynb
```

The notebook follows this workflow:

```text
01. Setup
02. Load PDFs
03. Extract Text
04. Chunk Documents
05. Create Embeddings
06. Create Pinecone Index
07. Upload Vectors
08. Retrieval
09. LLM Generation
10. RAG Pipeline
11. Evaluation
```

## Security

API keys are not hard-coded into the notebook.

Credentials are accessed through secure environment/Colab secrets, for example:

```python
PINECONE_API_KEY = userdata.get("PINECONE_API_KEY")
```

Sensitive credentials should never be committed to GitHub.

## Current Limitations

This is a working RAG prototype rather than a production system.

Current limitations include:

- Small document corpus
- Basic character-based chunking
- Top-k vector retrieval without reranking
- Small evaluation dataset
- No automated answer-quality evaluation
- No production API
- No authentication layer
- No monitoring or cost tracking

These provide opportunities for future improvements.

## Future Improvements

Planned improvements include:

- Improved semantic/document-aware chunking
- Metadata filtering
- Retrieval reranking
- Larger evaluation dataset
- Retrieval metrics such as Precision@K and Recall@K
- LLM-based answer evaluation
- FastAPI backend
- Automated testing
- Dockerisation
- CI/CD
- Authentication and access control
- Monitoring and logging
- Cost and latency tracking
- Production deployment

## Repository

GitHub:

[KnowledgeHub-AI-RAG](https://github.com/JayRono/KnowledgeHub-AI-RAG-)

## Author

**Jairus Kiptoo**

MSc Artificial Intelligence and Machine Learning (Merit)  
BEng Electrical & Electronic Engineering (2:1)

This project was developed as a practical demonstration of building an end-to-end Retrieval-Augmented Generation system using modern AI and data engineering technologies.
