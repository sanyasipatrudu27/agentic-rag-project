# 🤖 Agentic RAG Project — FREE Stack

A production-ready **Telegram Bot** that ingests PDFs and answers questions using **Agentic RAG** (Retrieval-Augmented Generation) powered by entirely **FREE services**.

## 🌟 What It Does

**PDF Ingestion:**
- Send a PDF file to the Telegram bot
- Automatically chunks, embeds, and stores in Qdrant vector database
- Supports any size knowledge base (within free tier limits)

**Agentic RAG Chat:**
- Send a text question to the bot
- Bot searches your PDF knowledge base using semantic search
- Groq Llama 3 generates grounded answers based on document content
- Conversation memory maintains context across messages

## 🆓 100% FREE Stack

| Service | Purpose | Cost | Why Free |
|---------|---------|------|----------|
| **Telegram** | User Interface | FREE | Official Telegram Bot API |
| **HuggingFace** | Text Embeddings | FREE | Inference API free tier |
| **Qdrant** | Vector Database | FREE | 1 GB free cluster on cloud |
| **Groq** | LLM (Llama 3) | FREE | Groq's free tier API |
| **n8n** | Workflow Automation | FREE/Paid | Open source or cloud |

**Zero monthly costs** (unless you choose paid n8n hosting)

---

## 🚀 Quick Start

### Prerequisites
- GitHub account (for this repo)
- Telegram account (for bot)
- n8n instance (self-hosted or cloud)

### Step 1: Create Telegram Bot (2 minutes)

1. Open Telegram and search for **@BotFather**
2. Send `/newbot`
3. Choose a name (e.g., "My RAG Bot")
4. Choose a username ending in `bot` (e.g., `myragbot_bot`)
5. **Copy the Bot Token** (format: `123456:ABCdef...`)

**In n8n:**
- Go to **Settings → Credentials → Add**
- Search for `Telegram`
- Paste your Bot Token
- Name it: `Telegram Bot RAG`
- Save

---

### Step 2: Get HuggingFace API Key (2 minutes)

1. Sign up at [huggingface.co](https://huggingface.co) (free)
2. Go to **Settings → Access Tokens**
3. Click **New Token** → Type: `Read` → Create
4. **Copy the token** (starts with `hf_`)

**In n8n:**
- Settings → Credentials → Add
- Search for `Hugging Face Token API`
- Paste your token
- Name it: `HuggingFace RAG`
- Save

---

### Step 3: Create Qdrant Cloud Cluster (3 minutes)

1. Sign up at [cloud.qdrant.io](https://cloud.qdrant.io) (free)
2. Click **Create Cluster** → select free tier
3. Wait for cluster to be ready (~2 min)
4. Go to **API Keys** → generate an API key
5. Copy your **Cluster URL** (e.g., `https://xyz.qdrant.io`)

**Create a Collection:**
- Open your cluster → **Collections**
- Click **Create Collection**
- Name: `rag_documents`
- Vector size: **384** (must match HuggingFace model)
- Distance: **Cosine**
- Click Create

**In n8n:**
- Settings → Credentials → Add
- Search for `Qdrant`
- Paste Cluster URL + API Key
- Name it: `Qdrant RAG`
- Save

---

### Step 4: Get Groq API Key (2 minutes)

1. Sign up at [console.groq.com](https://console.groq.com) (free)
2. Go to **API Keys → Create API Key**
3. **Copy the key** (starts with `gsk_`)

**In n8n:**
- Settings → Credentials → Add
- Search for `Groq`
- Paste your API Key
- Name it: `Groq RAG`
- Save

---

### Step 5: Import Workflow to n8n (1 minute)

1. Open your n8n instance
2. Click **+ → New** → **Import Workflow**
3. Select `agentic-rag-project.json` from this repo
4. Click **Open** → **Import**

---

### Step 6: Update Bot Token in Workflow (1 minute)

1. In n8n, open the imported workflow
2. Click the **⚙️ Bot Config** node
3. Look for the parameter that starts with `https://api.telegram.org/file/bot`
4. Replace the token part (after `bot`) with YOUR Telegram Bot Token
5. Click **Save**

---

### Step 7: Activate & Test (1 minute)

1. Click **Activate** (top right)
2. Open Telegram and find your bot
3. Send `/start` to test
4. Send a PDF file to test ingestion
5. Send a text question to test RAG

---

## 📁 Repository Structure

```
agentic-rag-project/
├── README.md                      # This file
├── agentic-rag-project.json       # n8n workflow export
├── docs/
│   ├── SETUP_GUIDE.md            # Detailed setup instructions
│   ├── TROUBLESHOOTING.md        # Common issues & fixes
│   ├── ARCHITECTURE.md            # System design & flow
│   └── API_REFERENCE.md           # n8n node reference
├── examples/
│   ├── sample-query.txt           # Example user interaction
│   └── deployment-checklist.md    # Step-by-step checklist
└── .env.example                   # Environment variables template
```

---

## 🔧 Configuration

### Environment Variables

Copy `.env.example` to `.env` and fill in your credentials:

```bash
TELEGRAM_BOT_TOKEN=YOUR_TOKEN_HERE
HUGGINGFACE_API_KEY=hf_...
QDRANT_URL=https://xyz.qdrant.io
QDRANT_API_KEY=YOUR_KEY_HERE
GROQ_API_KEY=gsk_...
```

### Workflow Parameters

You can customize in n8n:

| Node | Parameter | Default | Adjustable |
|------|-----------|---------|-----------|
| `Chunk PDF Text` | Chunk Size | 500 chars | Yes |
| `Chunk PDF Text` | Chunk Overlap | 50 chars | Yes |
| `Qdrant Retrieval Tool` | topK | 5 | Yes (1-10) |
| `RAG Agent` | Max Iterations | 5 | Yes |
| `Groq LLM` | Temperature | 0.2 | Yes (0-1) |
| `Groq LLM` | Model | llama-3.3-70b | Yes |

---

## 📊 Workflow Architecture

### PDF Ingestion Flow

```
Telegram User
    ↓ (sends PDF)
Telegram Trigger
    ↓
Has Document? (if yes)
    ↓
Get File Info
    ↓
Load PDF Document
    ↓
HF Embeddings (Ingest)
    ↓
Store in Qdrant
    ↓
Send Upload Confirmation
```

### Chat/RAG Flow

```
Telegram User
    ↓ (sends text question)
Telegram Trigger
    ↓
Has Document? (if no)
    ↓
RAG Agent (Groq Llama 3)
    ↓ (searches knowledge base)
Qdrant Retrieval Tool
    ↓ (via HF Embeddings Query)
HF Embeddings (Query)
    ↓
Return top-5 relevant chunks
    ↓
Groq generates answer
    ↓
Conversation Memory (per Chat ID)
    ↓
Send Reply to Telegram
```

---

## 🎯 Features

✅ **Agentic RAG** - LLM agent that decides when to search knowledge base  
✅ **Semantic Search** - HuggingFace embeddings for accurate retrieval  
✅ **Conversation Memory** - Context awareness per user  
✅ **PDF Auto-Chunking** - Intelligent 500-char chunks with overlap  
✅ **Telegram Integration** - Easy user interface  
✅ **Production Ready** - Error handling, logging, state management  
✅ **Zero Infrastructure Costs** - No database, servers, or API bills  

---

## 💡 Usage Examples

### Upload a PDF

```
User: [Sends sample-document.pdf]
Bot: ✅ PDF Processed Successfully!
     Your document has been chunked and stored in the knowledge base.
     📚 You can now ask me questions about it!
```

### Ask a Question

```
User: What is the main topic of this document?
Bot: Based on your document, the main topic is...
     [Generates grounded answer from PDF content]
```

### Memory in Action

```
User: Tell me about chapter 3
Bot: Chapter 3 discusses... [searches and answers]

User: Can you summarize it?
Bot: Based on what we just discussed (remembers chapter 3)...
     [Uses conversation memory]
```

---

## 🐛 Troubleshooting

### PDF Not Processing

1. Ensure `Load PDF Document` node has loader set to `pdfLoader`
2. Check that HuggingFace credentials are correct
3. Verify Qdrant collection exists with vector size 384

### Bot Not Responding

1. Verify Telegram Bot Token is correct in **⚙️ Bot Config**
2. Check workflow is **Activated**
3. Ensure all credentials are saved
4. Check execution logs in n8n (Executions tab)

### Low Quality Answers

1. Increase `topK` in `Qdrant Retrieval Tool` (try 7-10)
2. Adjust LLM `temperature` (0.1-0.5 for factual, 0.7-1.0 for creative)
3. Try different Groq models:
   - `llama-3.3-70b-versatile` (current - balanced)
   - `mixtral-8x7b-32768` (32K context)
   - `gemma2-9b-it` (smaller, faster)

See [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for more help.

---

## 📚 Documentation

- **[SETUP_GUIDE.md](docs/SETUP_GUIDE.md)** - Detailed step-by-step setup
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - System design deep dive
- **[TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** - Common issues & fixes
- **[API_REFERENCE.md](docs/API_REFERENCE.md)** - n8n nodes used

---

## 🚀 Deployment Options

### Option 1: n8n Cloud (Easiest)

1. Copy `agentic-rag-project.json`
2. Import into n8n Cloud workspace
3. Add credentials
4. Activate

### Option 2: Self-Hosted n8n

1. Install n8n locally: `npm install -g n8n`
2. Run: `n8n start`
3. Access at `localhost:5678`
4. Import workflow
5. Add credentials and activate

### Option 3: Docker (Recommended)

```bash
docker run -d \
  -p 5678:5678 \
  -e DB_TYPE=postgresql \
  -e DB_POSTGRE_HOST=db \
  n8nio/n8n:latest
```

---

## 📦 Scaling

### For More Documents

1. Upgrade Qdrant cluster (from free 1 GB to paid tier)
2. No code changes needed - same workflow works

### For More Users

1. Keep using same Telegram bot (handles unlimited users)
2. Memory is per Chat ID - auto-isolated per user
3. n8n scales with your plan

### For Better Performance

1. Switch to larger Groq model: `llama-3.3-70b-versatile`
2. Use `mixtral-8x7b-32768` for 32K context
3. Adjust chunk size down (300 chars) for more precise retrieval

---

## 🔐 Security Notes

⚠️ **NEVER commit API keys to GitHub**

Use `.env` files (gitignored) or n8n's credential encryption:
- n8n automatically encrypts all credentials
- Stored in encrypted database
- Not exposed in workflow export

```bash
# .gitignore
.env
.env.local
*.key
credentials.json
```

---

## 📄 License

MIT License - See LICENSE file

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 💬 Support

- **Issues**: Open a GitHub issue for bugs
- **Discussions**: Use GitHub Discussions for questions
- **Docs**: Check [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) first

---

## 🎓 What You'll Learn

By using this project, you'll understand:

- ✅ Agentic RAG architecture & LLM agents
- ✅ Vector databases (Qdrant)
- ✅ Semantic search with embeddings
- ✅ Telegram bot integration
- ✅ Conversation memory & state management
- ✅ n8n workflow automation
- ✅ Free AI/ML stack assembly

---

## 🌐 Next Steps

1. **Try it**: Follow the Quick Start above
2. **Customize**: Modify prompts, chunk sizes, LLM models
3. **Extend**: Add more data sources (Web URLs, Notion, etc.)
4. **Share**: Deploy and share with your community
5. **Scale**: Upgrade services as needed

---

**Happy Building! 🚀**

Made with ❤️ for the open-source AI community
