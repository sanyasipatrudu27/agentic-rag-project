# 📋 Complete Setup Guide — Agentic RAG Project

This guide walks you through every step to get your Agentic RAG bot running.

**Total Setup Time: ~15 minutes**

---

## Table of Contents

1. [Create Telegram Bot](#1-create-telegram-bot)
2. [Get HuggingFace API Key](#2-get-huggingface-api-key)
3. [Setup Qdrant Cloud](#3-setup-qdrant-cloud)
4. [Get Groq API Key](#4-get-groq-api-key)
5. [n8n Configuration](#5-n8n-configuration)
6. [Import & Activate Workflow](#6-import--activate-workflow)
7. [Test & Verify](#7-test--verify)

---

## 1️⃣ Create Telegram Bot

### Step 1.1: Open Telegram & Find BotFather

1. Open Telegram (App or Web: [web.telegram.org](https://web.telegram.org))
2. Search for **@BotFather** in the search bar
3. Click on the official BotFather (verified checkmark)

### Step 1.2: Create a New Bot

1. Send the message: `/newbot`
2. BotFather will ask: **"Alright, a new bot. How are we going to call it?"**
3. Type your bot name (e.g., `My RAG Bot`, `DocumentGPT`, `PDFHelper`)
   - Can contain spaces and special characters
   - This is shown to users when they view your bot

### Step 1.3: Choose a Username

1. BotFather asks: **"Good. Now let's choose a username for your bot."**
2. Type a username (e.g., `myragbot_bot`, `documentgpt_bot`)
   - **MUST end with `_bot`**
   - Only alphanumeric characters and underscores
   - Must be unique on Telegram

### Step 1.4: Save Your Bot Token

BotFather sends a message like:

```
Done! Congratulations on your new bot. You'll find it at t.me/myragbot_bot.
You can now add a description, about section and start message to your bot, see /help for a list of commands.

Use this token to access the HTTP API:
5837291847:AAErSfweHXufFtiysGj_4DxCieg4VZtBxEk

Keep your token secure and store it safely!
```

**⚠️ IMPORTANT:** Copy the **entire token** (the long string after "Use this token")

### Step 1.5: Add to n8n

1. Open your n8n instance
2. Click **Settings** (gear icon) → **Credentials**
3. Click **New** or **+ Add**
4. Search for and select **Telegram**
5. In the "Bot Token" field, paste your token
6. Name it: `Telegram Bot RAG`
7. Click **Save**

✅ **Telegram Bot is ready!**

---

## 2️⃣ Get HuggingFace API Key

### Step 2.1: Sign Up / Login

1. Go to [huggingface.co](https://huggingface.co)
2. Click **Sign In** (or create account if needed)
3. Complete signup with email

### Step 2.2: Generate Access Token

1. After logging in, click your **profile picture** (top right)
2. Select **Settings** from dropdown
3. Click **Access Tokens** (left sidebar)
4. Click **New token** button
5. Give it a name: `n8n RAG Project`
6. Set Type to: **Read**
7. Click **Create token**

You'll see your token:
```
hf_abcdefghijklmnopqrstuvwxyz1234567890
```

**⚠️ Copy this immediately** - You won't see it again!

### Step 2.3: Add to n8n

1. Open n8n
2. **Settings** → **Credentials** → **New**
3. Search for and select **Hugging Face Token API**
4. Paste your token in the "API Token" field
5. Name it: `HuggingFace RAG`
6. Click **Save**

✅ **HuggingFace is ready!**

---

## 3️⃣ Setup Qdrant Cloud

### Step 3.1: Create Qdrant Account

1. Go to [cloud.qdrant.io](https://cloud.qdrant.io)
2. Click **Sign Up**
3. Create account with email
4. Verify email

### Step 3.2: Create Free Cluster

1. After login, click **Create Cluster**
2. Choose:
   - **Name:** `rag-project` (or any name)
   - **Tier:** `Free` (1 GB storage)
   - **Region:** Choose closest to you
3. Click **Create**
4. Wait 1-2 minutes for cluster to be ready

### Step 3.3: Create Collection

1. Click on your cluster name to open it
2. On the left sidebar, click **Collections**
3. Click **Create Collection**
4. Fill in:
   - **Name:** `rag_documents`
   - **Vector Size:** `384` ⚠️ **IMPORTANT - must match HuggingFace model**
   - **Distance:** `Cosine` (default)
5. Click **Create**

Wait for collection to be created (usually instant).

### Step 3.4: Get API Credentials

1. In your cluster, click **API Keys** (left sidebar)
2. Click **Generate API Key**
3. Copy the API Key (starts with random characters)
4. Copy the **Cluster URL** from the cluster details page
   - Format: `https://xxxxxxx.qdrant.io`

### Step 3.5: Add to n8n

1. Open n8n
2. **Settings** → **Credentials** → **New**
3. Search for and select **Qdrant**
4. Fill in:
   - **Cluster URL:** `https://xxxxxxx.qdrant.io`
   - **API Key:** [your API key]
5. Name it: `Qdrant RAG`
6. Click **Save**

✅ **Qdrant is ready!**

---

## 4️⃣ Get Groq API Key

### Step 4.1: Sign Up / Login

1. Go to [console.groq.com](https://console.groq.com)
2. Click **Sign In** or create account
3. Verify email

### Step 4.2: Generate API Key

1. After login, click **API Keys** (left sidebar)
2. Click **Create API Key**
3. Give it a name: `n8n RAG`
4. Copy the key (starts with `gsk_`)

**⚠️ Copy this immediately** - You won't see it again!

### Step 4.3: Add to n8n

1. Open n8n
2. **Settings** → **Credentials** → **New**
3. Search for and select **Groq**
4. Paste your key in the "API Key" field
5. Name it: `Groq RAG`
6. Click **Save**

✅ **Groq is ready!**

---

## 5️⃣ n8n Configuration

All credentials are now in n8n. The workflow will automatically use them when assigned to nodes.

### Verify Credentials Are Saved

1. Open **Settings** → **Credentials**
2. You should see:
   - ✅ Telegram Bot RAG
   - ✅ HuggingFace RAG
   - ✅ Qdrant RAG
   - ✅ Groq RAG

If any are missing, go back to that service and add them.

---

## 6️⃣ Import & Activate Workflow

### Step 6.1: Import Workflow

1. Open n8n dashboard
2. Click **New** or **+ Add Workflow**
3. Select **Import from File** or **Import Workflow**
4. Choose `agentic-rag-project.json` from this repo
5. Click **Import**

The workflow will load with all nodes.

### Step 6.2: Assign Credentials to Nodes

Some nodes may need credentials assigned:

**Telegram Trigger node:**
- Click the node
- Look for "Telegram" or "Credentials" field
- Select `Telegram Bot RAG`

**Groq LLM node:**
- Click the node
- Select `Groq RAG` in credentials

The embedding and Qdrant nodes should auto-connect if you named credentials correctly.

### Step 6.3: Update Bot Token in Bot Config

⚠️ **CRITICAL STEP**

1. Find the **⚙️ Bot Config** node in the workflow
2. Click to open it
3. Look for the parameter that contains: `https://api.telegram.org/file/bot`
4. The token part after `bot` needs to be YOUR Telegram Bot Token
5. Replace the old token with your actual token
6. Click **Save**

### Step 6.4: Activate Workflow

1. Click the **Activate** button (top right)
2. You should see: "Workflow activated"
3. The workflow is now LIVE and listening for Telegram messages

✅ **Workflow is active!**

---

## 7️⃣ Test & Verify

### Test 1: Verify Bot Connection

1. Open Telegram
2. Search for your bot (by username you created earlier)
3. Click **Start** or send `/start`
4. You should see a welcome message (if you configured one)

If nothing happens:
- Check that workflow is **Activated**
- Check execution logs in n8n

### Test 2: Test PDF Ingestion

1. In Telegram, send a **PDF file** to your bot
2. You should see: `✅ PDF Processed Successfully!`
3. Check in Qdrant Cloud:
   - Open your cluster
   - Click on `rag_documents` collection
   - Points should now show > 0

If PDF is not processed:
- Check PDF is valid (not corrupted)
- Check HuggingFace and Qdrant credentials
- Check n8n execution logs

### Test 3: Test RAG Chat

1. In Telegram, send a **text question** about your PDF
   - Example: "What is this document about?"
   - Example: "Summarize the main points"
2. Bot should respond with an answer from the PDF
3. Send another question to test conversation memory

If no response:
- Check workflow is activated
- Check Groq credentials
- Check n8n execution logs

### Debug: Check Execution Logs

1. In n8n, go to **Executions** (left sidebar)
2. Click on the latest execution
3. Look for errors or issues
4. Click on individual nodes to see inputs/outputs

---

## 🎉 Setup Complete!

Your Agentic RAG bot is now running!

### Next Steps

1. **Upload more PDFs** - Build your knowledge base
2. **Customize prompts** - Edit system message in RAG Agent node
3. **Tune parameters** - Adjust chunk size, temperature, topK
4. **Share your bot** - Invite users to your Telegram bot

---

## ⚠️ Common Issues During Setup

### "Invalid Bot Token"
- **Cause:** Token is incorrect or expired
- **Fix:** Go back to @BotFather, get fresh token, update in n8n

### "Authentication Failed - HuggingFace"
- **Cause:** Token is incorrect or revoked
- **Fix:** Generate new token at huggingface.co/settings/tokens

### "Connection Error - Qdrant"
- **Cause:** URL or API Key wrong, or cluster down
- **Fix:** Check cluster status at cloud.qdrant.io

### "Bot Not Responding in Telegram"
- **Cause:** Workflow not activated, or credentials missing
- **Fix:** 
  1. Verify workflow shows "Active" 
  2. Check all credentials exist
  3. Check execution logs

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for more help!

---

**Congratulations on your Agentic RAG bot! 🎉**
