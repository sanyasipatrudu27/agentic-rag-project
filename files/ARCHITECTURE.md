# 🏗️ Architecture & Technical Design

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                      Telegram Users                             │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    (Messages + PDFs)
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      n8n Workflow                               │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │          Telegram Trigger (Webhook)                     │  │
│  └──────────────────┬───────────────────────────────────────┘  │
│                     │                                           │
│                     ▼                                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │    ⚙️ Bot Config (Build File URL)                       │  │
│  └──────────────────┬───────────────────────────────────────┘  │
│                     │                                           │
│                     ▼                                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │   Has Document? (Decision Node)                         │  │
│  │   ├─ YES → PDF Ingestion Branch                         │  │
│  │   └─ NO  → Chat/RAG Branch                              │  │
│  └──────┬────────────────────────────────┬───────────────────┘  │
│         │                                │                     │
│    [BRANCH 1]                      [BRANCH 2]                   │
│         ▼                                ▼                     │
│  ┌────────────────┐          ┌──────────────────────┐           │
│  │ PDF Ingestion  │          │  Chat / RAG Agent    │           │
│  └────────────────┘          └──────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
         │                                │
    [FLOW CHART BELOW]            [FLOW CHART BELOW]
```

---

## Branch 1: PDF Ingestion Flow

### Data Flow Diagram

```
PDF File (from Telegram)
    │
    ▼
Get File Info (Telegram Node)
    │ (Retrieves file_id metadata)
    ▼
Load PDF Document (LangChain Loader)
    │ (Reads PDF binary → Text Documents)
    ▼
Document Objects (array)
    │
    ├──────────────────────────┬─────────────────────────┐
    │                          │                         │
    ▼                          ▼                         │
HF Embeddings           (in parallel)             (in parallel)
(Ingest Mode)                                          │
    │                                                   │
    │ (Generates 384-dim vectors)                       │
    │                                                   │
    ├──────────────────────────┬─────────────────────────┤
    │                          │                         │
    ▼                          ▼                         ▼
Vector Embeddings + Original Text + Metadata
    │
    ▼
Store in Qdrant (Insert Mode)
    │ (Stores in 'rag_documents' collection)
    ▼
Vector DB (Qdrant)
    │
    ▼
Send Upload Confirmation (Telegram Reply)
    │
    ▼
User Notified ✅
```

### Key Parameters

| Component | Parameter | Value | Notes |
|-----------|-----------|-------|-------|
| **Loader** | Type | PDF | pdfLoader |
| **Chunking** | Chunk Size | 500 chars | Semantic chunks |
| | Overlap | 50 chars | Context preservation |
| **Embeddings** | Model | all-MiniLM-L6-v2 | HuggingFace model |
| | Dimensions | 384 | Vector DB compatible |
| **Vector DB** | Database | Qdrant | Cloud instance |
| | Collection | rag_documents | Namespace |
| | Distance Metric | Cosine | Semantic similarity |
| | Mode | Insert | Add new vectors |

### Error Handling

- Invalid PDF → Telegram reply: "PDF could not be processed"
- Embedding failure → Retry logic (built into n8n)
- Qdrant unreachable → Workflow pauses, can retry

---

## Branch 2: Chat / RAG Agent Flow

### Data Flow Diagram

```
User Text Question (Telegram)
    │
    ▼
RAG Agent (Groq LLM - Agentic Loop)
    │
    ├─ Step 1: Receive question
    │           "What is X in the document?"
    │
    ├─ Step 2: Agent analyzes intent
    │           "I need to search the knowledge base"
    │
    ├─ Step 3: Call Search Knowledge Base Tool
    │           ▼
    │      Qdrant Retrieval Tool
    │      │
    │      ├─ User question
    │      │   │
    │      │   ▼
    │      │ HF Embeddings (Query Mode)
    │      │   │ (Converts question to 384-dim vector)
    │      │   │
    │      │   ▼
    │      │ Vector Search in Qdrant
    │      │   │ (Finds top-5 most similar chunks)
    │      │   │
    │      │   ▼
    │      │ Retrieved Documents (top-5)
    │      │   "Here are the relevant sections..."
    │      │
    │      └─ Return to Agent
    │
    ├─ Step 4: Agent generates answer
    │           "Based on the documents, X is..."
    │
    ├─ Step 5: Conversation Memory
    │           └─ Store Q&A (per Chat ID)
    │
    └─ Step 6: Send Reply to Telegram
                └─ User gets answer ✅
```

### Agentic Loop Details

```
┌─────────────────────────────────────────────────────┐
│         Agent Thinking Loop (Max 5 iterations)     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Input: User Question + Retrieved Context         │
│                                                     │
│  ┌──────────────────────────────────────────────┐ │
│  │ LLM Decides: Use tool or respond?            │ │
│  └──────────────────────────────────────────────┘ │
│         │                    │                     │
│    USE TOOL             NO TOOL NEEDED             │
│         │                    │                     │
│         ▼                    ▼                     │
│  ┌──────────────────┐  ┌───────────────┐         │
│  │ Execute Tool:    │  │ Generate      │         │
│  │ Search Knowledge │  │ Response      │         │
│  │ Base             │  └───────────────┘         │
│  └──────────────────┘                            │
│         │                                         │
│         ▼                                         │
│  ┌──────────────────────────────────────────────┐ │
│  │ Get Retrieved Documents (top-5 chunks)      │ │
│  └──────────────────────────────────────────────┘ │
│         │                                         │
│         ▼                                         │
│  ┌──────────────────────────────────────────────┐ │
│  │ Add to Context and Think Again              │ │
│  └──────────────────────────────────────────────┘ │
│         │                                         │
│         ▼                                         │
│  ┌──────────────────────────────────────────────┐ │
│  │ Generate Final Answer                        │ │
│  │ "Based on the documents you provided..."    │ │
│  └──────────────────────────────────────────────┘ │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Key Parameters

| Component | Parameter | Value | Rationale |
|-----------|-----------|-------|-----------|
| **Agent** | Model | Groq Llama 3.3-70b | Fast, accurate, free |
| | Max Iterations | 5 | Safety limit, prevents infinite loops |
| | System Message | Custom prompt | "Answer based on documents only" |
| | Temperature | 0.2 | Factual (lower = more deterministic) |
| **Retrieval** | Top K | 5 | Balance: enough context, not too much |
| | Distance Metric | Cosine | Semantic similarity in 384-dim space |
| **Memory** | Type | BufferWindow | Sliding window last N messages |
| | Session Key | Chat ID | Per-user isolation |
| | Max Messages | Implicit (unlimited) | n8n default |

---

## Component Architecture

### 1. Telegram Interface Layer

```
Telegram Bot ←→ n8n Webhook
    │
    ├─ PDF Upload → Binary Data
    ├─ Text Message → String Data
    └─ Chat ID → Session Identification
```

**Why Telegram:**
- Free, instant setup
- 300+ million users
- No hosting needed
- Built-in file handling

---

### 2. Embedding Layer

**HuggingFace (Sentence Transformers)**

```
Input: Text (question or document chunk)
    │
    ▼
Tokenization (wordpiece)
    │
    ▼
BERT Encoding (transformer layers)
    │
    ▼
Pooling (mean of all tokens)
    │
    ▼
Output: 384-dimensional vector
    │
    ▼
Example: "What is RAG?" → [0.23, -0.15, 0.89, ..., 0.42]
```

**Model: `sentence-transformers/all-MiniLM-L6-v2`**
- 22M parameters (small = fast)
- 384 dimensions
- Trained on similarity tasks
- Free via HuggingFace Inference API
- Latency: ~100ms per request

**Why this model:**
- Semantic understanding (not just keyword matching)
- Fast inference (critical for conversational AI)
- Small size (free tier limits)
- Proven in production systems

---

### 3. Vector Database Layer

**Qdrant (Vector Database)**

```
PDF Content
    │
    ├─ Chunk 1 → Vector 1 → ┐
    ├─ Chunk 2 → Vector 2 → │
    ├─ Chunk 3 → Vector 3 → ├─ Qdrant Index
    └─ Chunk N → Vector N → ┘
    
Query: "What is X?"
    │
    ▼
Vector Q
    │
    ▼
Cosine Similarity Search
    │
    ▼
Top-5 Most Similar Vectors
    │
    ▼
Return Original Chunks
```

**Collection: `rag_documents`**
- Vector Size: 384 (matches HuggingFace)
- Distance: Cosine (best for semantic search)
- Storage: 1 GB free (supports ~1M vectors)

**Indexing Strategy:**
- HNSW (Hierarchical Navigable Small World)
- Approximate nearest neighbor search
- O(log N) search complexity

---

### 4. LLM Layer

**Groq Inference Engine**

```
User Question + Retrieved Context
    │
    ▼
Groq API (llama-3.3-70b-versatile)
    │
    ├─ Tokenization
    ├─ Forward Pass (LLM inference)
    └─ Temperature sampling (0.2)
    │
    ▼
Generated Answer
    │
    ▼
Stream to Telegram
```

**Model: `llama-3.3-70b-versatile`**
- 70 billion parameters
- 8K context window
- Free via Groq (backed by their inference hardware)
- Latency: 50-200ms (depends on response length)

**Why Groq:**
- Fastest open-source LLM inference
- Free tier available
- No rate limiting for reasonable usage
- Better than OpenAI for this use case (cost)

---

### 5. Conversation Memory Layer

**BufferWindow Memory**

```
Conversation History (Per Chat ID)
├─ Message 1: User question
├─ Message 2: Bot answer
├─ Message 3: User follow-up
├─ Message 4: Bot answer
└─ Message 5: User question
    │
    └─ Last 5 messages kept in memory
       (Older ones discarded)
    │
    └─ Used for context in next response
```

**Why BufferWindow:**
- Simple (no embeddings)
- Maintains conversation flow
- Prevents context explosion
- Per-user session (Chat ID key)

---

## Data Flow Example

### Scenario: User Uploads PDF About Machine Learning

```
1. User sends PDF "ML_Guide.pdf" to bot
   │
2. Telegram Trigger captures file
   │
3. Get File Info → Retrieve download URL
   │
4. Load PDF → Extract text:
   "Chapter 1: What is Machine Learning?
    ML is a subset of AI..."
   │
5. Chunking (500 char chunks):
   - Chunk 1: "Chapter 1: What is Machine Learning? ML is a subset of AI..."
   - Chunk 2: "ML algorithms learn patterns from data..."
   - Chunk 3: "Types of ML: Supervised, Unsupervised, Reinforcement..."
   - ...
   │
6. Generate embeddings (HuggingFace):
   - Chunk 1 → Vector [0.12, 0.45, ..., 0.89]
   - Chunk 2 → Vector [0.23, 0.34, ..., 0.56]
   - Chunk 3 → Vector [0.78, 0.90, ..., 0.12]
   │
7. Store in Qdrant:
   {
     "id": "chunk_1",
     "vector": [0.12, 0.45, ..., 0.89],
     "payload": {
       "text": "Chapter 1: What is Machine Learning?...",
       "source": "ML_Guide.pdf",
       "chunk_index": 0
     }
   }
   │
8. Send confirmation: "✅ PDF Processed Successfully!"
```

### Scenario: User Asks Question

```
1. User sends: "Explain supervised learning"
   │
2. Telegram Trigger captures message
   │
3. RAG Agent receives: "Explain supervised learning"
   │
4. Agent decides: "I need to search knowledge base"
   │
5. Search Knowledge Base Tool:
   a) Convert question to vector (HF Embeddings):
      "Explain supervised learning" → [0.34, 0.56, ..., 0.78]
   
   b) Search Qdrant for similar vectors:
      - Top match: Chunk 3 (Types of ML: Supervised...)
      - Cosine similarity: 0.87
      - Chunk text: "Types of ML: Supervised learning is..."
   
   c) Return to Agent: "Based on your knowledge base,
      supervised learning is defined as..."
   │
6. Agent generates answer using LLM:
   "Based on the document you uploaded:
   
   Supervised learning is a type of machine learning where
   models are trained on labeled data. The algorithm learns
   to map inputs to outputs based on example pairs..."
   │
7. Store in Conversation Memory (this chat):
   - User: "Explain supervised learning"
   - Bot: "Based on the document..."
   │
8. Send reply to Telegram user ✅
```

---

## Performance Characteristics

### Latency

| Operation | Time | Note |
|-----------|------|------|
| Receive Telegram message | ~1 sec | API latency |
| Extract PDF → Chunks | 2-5 sec | Depends on PDF size |
| Generate embeddings | 3-10 sec | 1-3 chunks/sec HF rate |
| Store in Qdrant | 1-2 sec | Batch insert |
| **Total PDF: 6-17 sec** | | |
| | | |
| User sends question | ~1 sec | API latency |
| Embed question | 1-2 sec | Single vector |
| Search Qdrant | <1 sec | HNSW search |
| LLM inference | 2-5 sec | Depends on answer length |
| Send Telegram reply | ~1 sec | API latency |
| **Total Chat: 5-10 sec** | | |

### Scalability

**Documents:** 
- Free tier: 1 GB Qdrant = ~1M vectors
- At 5K vectors per PDF = ~200 PDFs
- Upgrade Qdrant for unlimited

**Users:**
- Telegram: Unlimited (no limit)
- n8n free tier: ~100 executions/day
- n8n paid: Unlimited executions

**Throughput:**
- Sequential responses: 1 request per 5-10 sec per user
- Concurrent users: n8n handles 100+ simultaneous

---

## Security Considerations

### Data Encryption

✅ **In Transit:**
- All API calls use HTTPS
- Telegram → n8n: Encrypted webhook
- n8n → External APIs: HTTPS

✅ **At Rest:**
- HuggingFace: Credentials encrypted by n8n
- Qdrant: API key protected
- Groq: API key encrypted
- Telegram: Managed by Telegram (end-to-end for messages)

✅ **No Persistence:**
- PDFs not stored (only vectors stored in Qdrant)
- Conversation memory: In-memory (lost on restart)
- Never logs sensitive data

### Privacy

- Each user has isolated conversation memory (per Chat ID)
- No user data shared between conversations
- Qdrant collections are isolated per user/project
- No external logging of document content

---

## Limitations & Boundaries

### Current Constraints

| Limit | Value | Impact |
|-------|-------|--------|
| Chunk Size | 500 chars | Can split sentences |
| Chunk Overlap | 50 chars | Limited context carryover |
| Top K Retrieval | 5 chunks | May miss relevant info in large docs |
| Agent Iterations | 5 max | Prevents infinite loops |
| HF Inference API | ~1000/month free | Rate limited |
| Qdrant Free Cluster | 1 GB | ~200 PDFs max |
| PDF Size | ~50 MB practical limit | n8n memory limits |

### Mitigations

- **More chunks:** Reduce chunk size (300 chars)
- **Better retrieval:** Increase topK to 7-10
- **Rate limits:** Implement user-level throttling
- **Scale:** Upgrade Qdrant to paid tier
- **Large PDFs:** Split manually or use batch processing

---

## Future Enhancements

### Planned Features

1. **Multi-source ingestion:**
   - Web URLs → Web scraper
   - Notion → Notion API
   - Google Drive → Drive integration

2. **Advanced RAG:**
   - Hybrid search (BM25 + Vector)
   - Re-ranking (CrossEncoder)
   - Query expansion (multi-query)

3. **Monitoring:**
   - Question/answer metrics
   - Document usage analytics
   - User engagement tracking

4. **Customization:**
   - Custom system prompts
   - Configurable chunk strategy
   - Model switching (frontend)

---

## Troubleshooting Architecture

### Flow Issues

**Problem:** PDF not ingesting
- Check: Load PDF Document node (loader type)
- Check: HF Embeddings credentials
- Check: Qdrant collection exists with size 384

**Problem:** Low retrieval quality
- Check: topK value (try 7-10)
- Check: Chunk size (try 300 chars)
- Check: Question clarity

**Problem:** Slow responses
- Check: HF API rate limits
- Check: Groq queue status
- Check: Qdrant cluster performance

---

**Architecture designed for reliability, cost-efficiency, and simplicity.** 🚀
