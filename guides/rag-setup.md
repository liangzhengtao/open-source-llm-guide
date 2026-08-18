# Building RAG with Local LLMs

> **RAG (Retrieval-Augmented Generation)** combines local LLMs with a knowledge base to answer questions about your data — without fine-tuning. This guide builds a complete RAG pipeline from scratch.

---

## Table of Contents

- [What is RAG?](#what-is-rag)
- [RAG Architecture](#rag-architecture)
- [Hardware Requirements](#hardware-requirements)
- [Quick Start with LangChain](#quick-start-with-langchain)
- [Document Loading](#document-loading)
- [Text Splitting Strategies](#text-splitting-strategies)
- [Embedding Models](#embedding-models)
- [Vector Databases](#vector-databases)
- [Retrieval Strategies](#retrieval-strategies)
- [Building the Pipeline](#building-the-pipeline)
- [Advanced RAG Techniques](#advanced-rag-techniques)
- [Web UI with Open WebUI](#web-ui-with-open-webui)
- [Performance Optimization](#performance-optimization)
- [Evaluation](#evaluation)
- [Troubleshooting](#troubleshooting)
- [中文版本](#中文版本)

---

## What is RAG?

RAG augments an LLM with external knowledge by:
1. **Retrieving** relevant documents from a knowledge base
2. **Augmenting** the prompt with retrieved context
3. **Generating** a response grounded in actual data

**Why RAG over fine-tuning?**
- No training required — works immediately
- Knowledge can be updated by adding/removing documents
- No risk of catastrophic forgetting
- Lower resource requirements
- Traceable answers (can cite sources)

**RAG vs. Fine-tuning vs. Long Context:**

| Approach | Knowledge Update | Resource Cost | Source Citations | Hallucination Risk |
|----------|-----------------|---------------|------------------|--------------------|
| RAG | Easy (add docs) | Low | Yes | Low |
| Fine-tuning | Retrain needed | High | No | Medium |
| Long Context | Edit prompt | Medium | Possible | Higher |

---

## RAG Architecture

```
┌─────────────┐     ┌──────────────┐     ┌────────────────┐     ┌──────────────┐
│  Documents   │────▶│ Text Splitter │────▶│ Embedding Model │────▶│ Vector Store │
│ (PDF, HTML)  │     │ (chunks)      │     │ (local model)   │     │ (ChromaDB)   │
└─────────────┘     └──────────────┘     └────────────────┘     └──────┬───────┘
                                                                        │
┌─────────────┐     ┌──────────────┐     ┌────────────────┐            │
│    User      │────▶│   Retriever   │◀───│  Similarity    │◀───────────┘
│   Query      │     │  (top-k docs) │     │   Search       │
└─────────────┘     └──────┬───────┘     └────────────────┘
                           │
                    ┌──────▼───────┐     ┌────────────────┐
                    │  LLM (local) │────▶│   Response      │
                    │  + context   │     │  (with sources) │
                    └──────────────┘     └────────────────┘
```

---

## Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **RAM** | 16 GB | 32+ GB |
| **GPU VRAM** | 6 GB (for 7B model) | 12+ GB |
| **Storage** | 20 GB | 100+ GB SSD |
| **Embedding model** | ~500 MB | ~1 GB |

**What runs where:**
- **LLM:** GPU (via Ollama/vLLM) or CPU
- **Embedding model:** GPU or CPU (small model, fast on either)
- **Vector database:** Disk-based (ChromaDB, Qdrant)
- **Document processing:** CPU

---

## Quick Start with LangChain

### Installation

```bash
pip install langchain langchain-community langchain-ollama \
    chromadb sentence-transformers \
    pypdf docx2txt unstructured
```

### Minimal RAG Example

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_ollama import OllamaEmbeddings, OllamaLLM
from langchain.chains import RetrievalQA

# 1. Load documents
loader = PyPDFLoader("my-document.pdf")
documents = loader.load()

# 2. Split into chunks
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = splitter.split_documents(documents)

# 3. Create embeddings and vector store
embeddings = OllamaEmbeddings(model="nomic-embed-text")
vectorstore = Chroma.from_documents(chunks, embeddings, persist_directory="./chroma_db")

# 4. Create the RAG chain
llm = OllamaLLM(model="llama3.2", temperature=0.3)
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever(search_kwargs={"k": 5}),
    return_source_documents=True,
)

# 5. Ask questions
result = qa_chain.invoke({"query": "What is the main topic of this document?"})
print("Answer:", result["result"])
print("\nSources:")
for doc in result["source_documents"]:
    print(f"  - Page {doc.metadata.get('page', '?')}: {doc.page_content[:100]}...")
```

### Minimal RAG with LlamaIndex

```bash
pip install llama-index llama-index-llms-ollama llama-index-embeddings-ollama
```

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader
from llama_index.llms.ollama import Ollama
from llama_index.embeddings.ollama import OllamaEmbedding

# Load documents
documents = SimpleDirectoryReader("./data").load_data()

# Configure models
llm = Ollama(model="llama3.2", temperature=0.3)
embed_model = OllamaEmbedding(model_name="nomic-embed-text")

# Build index
index = VectorStoreIndex.from_documents(
    documents,
    embed_model=embed_model,
)

# Query
query_engine = index.as_query_engine(llm=llm)
response = query_engine.query("What is this document about?")
print(response)
```

---

## Document Loading

### Supported Formats

```python
# PDF
from langchain_community.document_loaders import PyPDFLoader
loader = PyPDFLoader("document.pdf")

# Multiple PDFs
from langchain_community.document_loaders import DirectoryLoader
loader = DirectoryLoader("./docs/", glob="**/*.pdf", loader_cls=PyPDFLoader)

# Word documents
from langchain_community.document_loaders import Docx2txtLoader
loader = Docx2txtLoader("document.docx")

# Markdown
from langchain_community.document_loaders import UnstructuredMarkdownLoader
loader = UnstructuredMarkdownLoader("README.md")

# CSV
from langchain_community.document_loaders import CSVLoader
loader = CSVLoader("data.csv")

# Web pages
from langchain_community.document_loaders import WebBaseLoader
loader = WebBaseLoader("https://example.com/article")

# Multiple URLs
urls = ["https://example.com/page1", "https://example.com/page2"]
loader = WebBaseLoader(urls)

# JSON
from langchain_community.document_loaders import JSONLoader
loader = JSONLoader("data.json", jq_schema=".content", text_content=False)

# Code files
from langchain_community.document_loaders import TextLoader
loader = TextLoader("script.py")
```

### Loading a Directory of Mixed Files

```python
from langchain_community.document_loaders import DirectoryLoader
from langchain_community.document_loaders import PyPDFLoader, TextLoader, Docx2txtLoader
import os

def load_documents(directory):
    all_docs = []

    # PDFs
    pdf_loader = DirectoryLoader(directory, glob="**/*.pdf", loader_cls=PyPDFLoader)
    all_docs.extend(pdf_loader.load())

    # Text files
    txt_loader = DirectoryLoader(directory, glob="**/*.txt", loader_cls=TextLoader)
    all_docs.extend(txt_loader.load())

    # Word docs
    docx_loader = DirectoryLoader(directory, glob="**/*.docx", loader_cls=Docx2txtLoader)
    all_docs.extend(docx_loader.load())

    print(f"Loaded {len(all_docs)} document pages")
    return all_docs

documents = load_documents("./knowledge-base/")
```

---

## Text Splitting Strategies

### Recursive Character Text Splitter (Most Common)

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,        # Characters per chunk
    chunk_overlap=200,      # Overlap between chunks
    length_function=len,
    separators=["\n\n", "\n", " ", ""],  # Priority order for splitting
)

chunks = splitter.split_documents(documents)
print(f"Created {len(chunks)} chunks")
```

### Choosing Chunk Size

| Chunk Size | Use Case | Trade-off |
|------------|----------|-----------|
| 256-512 | Short Q&A, precise retrieval | More chunks, less context |
| 1000-1500 | **General purpose** | Good balance |
| 2000-4000 | Complex documents, summarization | Fewer chunks, more context |

### Semantic Chunking

```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_ollama import OllamaEmbeddings

embeddings = OllamaEmbeddings(model="nomic-embed-text")

semantic_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile",
    breakpoint_threshold_amount=95,
)

chunks = semantic_splitter.split_documents(documents)
```

### Code Splitting

```python
from langchain.text_splitter import (
    RecursiveCharacterTextSplitter,
    Language,
)

# Python-aware splitting
python_splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.PYTHON,
    chunk_size=2000,
    chunk_overlap=200,
)

chunks = python_splitter.split_documents(code_documents)
```

---

## Embedding Models

### Local Embedding Models (Recommended)

| Model | Dims | Size | Quality | Speed |
|-------|------|------|---------|-------|
| **nomic-embed-text** | 768 | 274 MB | Great | Fast |
| **all-MiniLM-L6-v2** | 384 | 80 MB | Good | Very Fast |
| **bge-small-en-v1.5** | 384 | 130 MB | Good | Very Fast |
| **bge-large-en-v1.5** | 1024 | 1.3 GB | Excellent | Medium |
| **mxbai-embed-large** | 1024 | 670 MB | Excellent | Medium |
| **snowflake-arctic-embed-m** | 768 | 400 MB | Great | Fast |

### Using Ollama Embeddings

```bash
# Pull the embedding model
ollama pull nomic-embed-text
```

```python
from langchain_ollama import OllamaEmbeddings

embeddings = OllamaEmbeddings(model="nomic-embed-text")

# Embed a query
vector = embeddings.embed_query("What is machine learning?")
print(f"Dimensions: {len(vector)}")  # 768

# Embed multiple documents
vectors = embeddings.embed_documents(["doc1 text", "doc2 text"])
```

### Using Sentence Transformers

```python
from langchain_community.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="BAAI/bge-large-en-v1.5",
    model_kwargs={"device": "cuda"},
    encode_kwargs={"normalize_embeddings": True},
)
```

---

## Vector Databases

### ChromaDB (Recommended for Getting Started)

```bash
pip install chromadb
```

```python
from langchain_community.vectorstores import Chroma

# Create from documents
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db",
    collection_name="my_docs",
)

# Load existing
vectorstore = Chroma(
    persist_directory="./chroma_db",
    embedding_function=embeddings,
    collection_name="my_docs",
)

# Search
results = vectorstore.similarity_search("query", k=5)
for doc in results:
    print(doc.page_content[:200])
```

### Qdrant (Production)

```bash
pip install qdrant-client

# Run Qdrant locally
docker run -p 6333:6333 -v qdrant_data:/qdrant/storage qdrant/qdrant
```

```python
from langchain_community.vectorstores import Qdrant

vectorstore = Qdrant.from_documents(
    chunks,
    embeddings,
    url="http://localhost:6333",
    collection_name="my_docs",
)
```

### FAISS (Fast, In-Memory)

```bash
pip install faiss-cpu  # or faiss-gpu
```

```python
from langchain_community.vectorstores import FAISS

vectorstore = FAISS.from_documents(chunks, embeddings)

# Save
vectorstore.save_local("./faiss_index")

# Load
vectorstore = FAISS.load_local("./faiss_index", embeddings)
```

### Milvus (Scalable)

```bash
pip install pymilvus

# Run Milvus Lite (no Docker needed)
# Works with pymilvus directly
```

```python
from langchain_community.vectorstores import Milvus

vectorstore = Milvus.from_documents(
    chunks,
    embeddings,
    connection_args={"host": "localhost", "port": "19530"},
    collection_name="my_docs",
)
```

### Database Comparison

| Database | Type | Best For | Scalability |
|----------|------|----------|-------------|
| **ChromaDB** | Embedded | Getting started, prototyping | Single machine |
| **FAISS** | In-memory | Speed, research | Single machine |
| **Qdrant** | Server | Production, filtering | Distributed |
| **Milvus** | Server | Large scale, enterprise | Distributed |
| **Pinecone** | Cloud | Managed service | Cloud-managed |
| **Weaviate** | Server | Hybrid search | Distributed |

---

## Retrieval Strategies

### Basic Similarity Search

```python
# Top-k retrieval
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})
docs = retriever.invoke("What is the revenue for Q3?")
```

### MMR (Maximum Marginal Relevance)

MMR balances relevance and diversity — avoids returning nearly identical chunks.

```python
retriever = vectorstore.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 5, "fetch_k": 20, "lambda_mult": 0.7}
)
```

### Score Threshold

Only return documents above a relevance threshold:

```python
retriever = vectorstore.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={"score_threshold": 0.5, "k": 5}
)
```

### Multi-Query Retrieval

Generate multiple query variations to improve recall:

```python
from langchain.retrievers import MultiQueryRetriever

retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(),
    llm=OllamaLLM(model="llama3.2"),
)
```

---

## Building the Pipeline

### Complete RAG Application

```python
from langchain_community.document_loaders import DirectoryLoader, PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_ollama import OllamaEmbeddings, ChatOllama
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate
import os

class RAGPipeline:
    def __init__(self, docs_dir="./docs", db_dir="./chroma_db", model="llama3.2"):
        self.docs_dir = docs_dir
        self.db_dir = db_dir
        self.model = model
        self.embeddings = OllamaEmbeddings(model="nomic-embed-text")
        self.llm = ChatOllama(model=model, temperature=0.3)
        self.vectorstore = None
        self.chain = None

    def ingest(self):
        """Load, split, and index documents."""
        # Load
        loader = DirectoryLoader(self.docs_dir, glob="**/*.pdf", loader_cls=PyPDFLoader)
        documents = loader.load()
        print(f"Loaded {len(documents)} pages")

        # Split
        splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
        chunks = splitter.split_documents(documents)
        print(f"Created {len(chunks)} chunks")

        # Index
        self.vectorstore = Chroma.from_documents(
            chunks,
            self.embeddings,
            persist_directory=self.db_dir,
        )
        print(f"Indexed {len(chunks)} chunks into ChromaDB")

    def load(self):
        """Load existing vector store."""
        self.vectorstore = Chroma(
            persist_directory=self.db_dir,
            embedding_function=self.embeddings,
        )

    def setup_chain(self):
        """Create the RAG chain."""
        prompt = ChatPromptTemplate.from_template("""
        Answer the question based on the following context.
        If you don't know the answer, say "I don't have enough information."

        Context:
        {context}

        Question: {input}

        Answer:""")

        document_chain = create_stuff_documents_chain(self.llm, prompt)
        retriever = self.vectorstore.as_retriever(search_kwargs={"k": 5})
        self.chain = create_retrieval_chain(retriever, document_chain)

    def query(self, question):
        """Ask a question."""
        result = self.chain.invoke({"input": question})
        return {
            "answer": result["answer"],
            "sources": [
                {
                    "content": doc.page_content[:200],
                    "page": doc.metadata.get("page", "?"),
                    "source": doc.metadata.get("source", "?")
                }
                for doc in result["context"]
            ]
        }

# Usage
rag = RAGPipeline(docs_dir="./knowledge-base/")
rag.ingest()  # First time only
# rag.load()  # After first run
rag.setup_chain()

result = rag.query("What are the main conclusions?")
print("Answer:", result["answer"])
print("\nSources:")
for s in result["sources"]:
    print(f"  [{s['source']} p.{s['page']}] {s['content']}")
```

---

## Advanced RAG Techniques

### 1. Hybrid Search (BM25 + Vector)

```python
from langchain.retrievers import EnsembleRetriever
from langchain_community.retrievers import BM25Retriever

# BM25 (keyword-based)
bm25_retriever = BM25Retriever.from_documents(chunks)
bm25_retriever.k = 5

# Vector (semantic)
vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# Combine
hybrid_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_retriever],
    weights=[0.3, 0.7],  # 30% BM25, 70% vector
)
```

### 2. Re-ranking

```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain_cohere import CohereRerank

# Use a cross-encoder for re-ranking
# Or use a local re-ranker:
from sentence_transformers import CrossEncoder

reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

class LocalReranker:
    def compress_documents(self, documents, query):
        pairs = [(query, doc.page_content) for doc in documents]
        scores = reranker.predict(pairs)
        ranked = sorted(zip(documents, scores), key=lambda x: x[1], reverse=True)
        return [doc for doc, score in ranked[:5]]

retriever = ContextualCompressionRetriever(
    base_compressor=LocalReranker(),
    base_retriever=vectorstore.as_retriever(search_kwargs={"k": 20}),
)
```

### 3. Query Decomposition

```python
from langchain_ollama import ChatOllama
from langchain_core.prompts import ChatPromptTemplate

llm = ChatOllama(model="llama3.2")

decompose_prompt = ChatPromptTemplate.from_template("""
Given the following question, break it down into 2-4 simpler sub-questions
that would help answer the original question.

Question: {question}

Sub-questions (one per line):""")

def decompose_and_retrieve(question):
    # Decompose
    chain = decompose_prompt | llm
    result = chain.invoke({"question": question})
    sub_questions = [q.strip() for q in result.content.strip().split("\n") if q.strip()]

    # Retrieve for each sub-question
    all_docs = []
    for sq in sub_questions:
        docs = vectorstore.similarity_search(sq, k=3)
        all_docs.extend(docs)

    # Deduplicate
    seen = set()
    unique_docs = []
    for doc in all_docs:
        if doc.page_content not in seen:
            seen.add(doc.page_content)
            unique_docs.append(doc)

    return unique_docs[:10]
```

### 4. Self-RAG (Reflection)

```python
reflection_prompt = ChatPromptTemplate.from_template("""
You are an AI assistant answering questions based on retrieved context.

Context documents:
{context}

Question: {question}

Instructions:
1. Evaluate if the context is relevant to the question (Yes/No)
2. If relevant, answer the question based ONLY on the context
3. If not relevant, say "The retrieved documents don't contain enough information"
4. Cite which document(s) support your answer

Response:""")
```

---

## Web UI with Open WebUI

### Setup with Docker Compose

```yaml
version: '3.8'
services:
  ollama:
    image: ollama/ollama:latest
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    volumes:
      - open_webui_data:/app/backend/data
    depends_on:
      - ollama
    restart: unless-stopped

volumes:
  ollama_data:
  open_webui_data:
```

```bash
docker compose up -d
# Open http://localhost:3000
# Upload documents in the Knowledge section
# Chat with your documents
```

---

## Performance Optimization

### Embedding Speed

```python
# Batch embedding (faster)
embeddings.embed_documents(texts)  # Batch of 100+ texts

# Use GPU for embedding
embeddings = HuggingFaceEmbeddings(
    model_kwargs={"device": "cuda"},
)
```

### Retrieval Speed

```python
# Use FAISS for fastest retrieval
vectorstore = FAISS.from_documents(chunks, embeddings)

# Add HNSW index to Chroma
vectorstore = Chroma.from_documents(
    chunks, embeddings,
    collection_metadata={"hnsw:space": "cosine", "hnsw:M": 16}
)
```

### Context Window Management

```python
# Limit context to fit in model's context window
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# Use map-reduce for many documents
from langchain.chains import MapReduceDocumentsChain
```

### Streaming Responses

```python
from langchain.callbacks.streaming_stdout import StreamingStdOutCallbackHandler

llm = ChatOllama(
    model="llama3.2",
    callbacks=[StreamingStdOutCallbackHandler()],
    temperature=0.3,
)
```

---

## Evaluation

### RAG Evaluation Metrics

| Metric | Measures | How |
|--------|----------|-----|
| **Context Relevance** | Retrieved docs relevance | Compare retrieval to query |
| **Faithfulness** | Answer grounded in context | LLM-as-judge |
| **Answer Relevance** | Answer addresses question | LLM-as-judge |
| **Answer Correctness** | Answer is correct | Ground truth comparison |

### Quick Evaluation Script

```python
# Test questions with expected answers
test_cases = [
    {
        "question": "What is the company's revenue?",
        "expected_keywords": ["revenue", "million", "billion"],
    },
    {
        "question": "Who is the CEO?",
        "expected_keywords": ["CEO", "chief executive"],
    },
]

results = []
for tc in test_cases:
    result = rag.query(tc["question"])
    answer = result["answer"].lower()
    found = any(kw.lower() in answer for kw in tc["expected_keywords"])
    results.append({
        "question": tc["question"],
        "answer": result["answer"][:200],
        "expected_found": found,
        "num_sources": len(result["sources"]),
    })

for r in results:
    status = "PASS" if r["expected_found"] else "FAIL"
    print(f"[{status}] {r['question']}")
    print(f"  Answer: {r['answer'][:100]}...")
    print(f"  Sources: {r['num_sources']}")
```

---

## Troubleshooting

### Common Issues

**1. Poor retrieval quality**
- Increase `chunk_overlap` (200-300 chars)
- Try different `chunk_size` (500-2000)
- Use a better embedding model (bge-large-en-v1.5)
- Add more diverse documents

**2. LLM ignores retrieved context**
- Improve the prompt template to emphasize context
- Reduce `temperature` (0.1-0.3)
- Ensure context fits within the model's context window
- Try a larger model

**3. Slow embedding / indexing**
```python
# Use batch embedding
embeddings.embed_documents(texts[:100])  # Batch of 100

# Use GPU
embeddings = HuggingFaceEmbeddings(model_kwargs={"device": "cuda"})

# Use smaller embedding model
# all-MiniLM-L6-v2 is very fast
```

**4. "No relevant documents found"**
- Lower the `score_threshold` if using threshold retrieval
- Increase `k` to retrieve more documents
- Check that documents were indexed correctly
- Verify the query is in the same language as the documents

**5. Memory issues with large document sets**
- Use streaming ingestion
- Use a proper database (Qdrant, Milvus) instead of in-memory FAISS
- Process documents in batches

---

## 中文版本

### 简介

RAG（检索增强生成）通过将外部知识库与本地 LLM 结合，无需微调即可回答关于你的数据的问题。

### 快速开始

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_ollama import OllamaEmbeddings, OllamaLLM
from langchain.chains import RetrievalQA

# 加载文档
loader = PyPDFLoader("我的文档.pdf")
documents = loader.load()

# 分块
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = splitter.split_documents(documents)

# 创建向量数据库
embeddings = OllamaEmbeddings(model="nomic-embed-text")
vectorstore = Chroma.from_documents(chunks, embeddings)

# RAG 查询
llm = OllamaLLM(model="qwen2.5:7b")
qa = RetrievalQA.from_chain_type(llm=llm, retriever=vectorstore.as_retriever())
result = qa.invoke({"query": "这个文档的主要内容是什么？"})
print(result["result"])
```

### 推荐配置

| 组件 | 推荐 | 说明 |
|------|------|------|
| LLM | Qwen2.5 7B | 中文效果好 |
| Embedding | nomic-embed-text | 支持多语言 |
| 向量数据库 | ChromaDB | 简单易用 |
| 分块大小 | 1000 字符 | 平衡精确性和上下文 |

### 常见问题

| 问题 | 解决方案 |
|------|---------|
| 检索质量差 | 调整分块大小和 overlap，使用更好的 embedding 模型 |
| 回答不基于上下文 | 降低温度，改进提示词模板 |
| 速度慢 | 使用 GPU 加速 embedding，使用 FAISS |
| 内存不足 | 使用数据库而非内存，分批处理 |

---

*Last updated: 2025-01 | [LangChain Docs](https://python.langchain.com) | [ChromaDB](https://www.trychroma.com) | [LlamaIndex](https://docs.llamaindex.ai)*
