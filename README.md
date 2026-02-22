# 🎙️ Voice-Enabled AI Assistant for RBI Policies & Union Budget

A **free, voice-enabled AI assistant** that explains **RBI policies and Indian Union Budget decisions** in simple language using **Retrieval-Augmented Generation (RAG)** and **low-latency LLM inference**.

> ⚠️ This project is for **educational and informational purposes only** and does not provide financial advice.

---

## 🚀 Features

- 🎤 Voice-based interaction (speech in, speech out)
- 📚 Answers grounded in **official RBI & Budget documents**
- 🧠 RAG-based architecture (no hallucinations)
- ⚡ Low-latency responses using Groq
- 🆓 Designed to remain **free forever**
- 🏦 Policy-year and source-aware answers

---

## 🧠 System Architecture


Browser (Client)
├─ Speech-to-Text (Client-side)
├─ Text-to-Speech (Client-side)
│
└─ Text Query
↓
Backend (Node.js)
├─ FAISS Vector Search
├─ LangChain RAG
├─ Groq LLM Inference
└─ MongoDB Logs


---

## 🛠️ Tech Stack

### Core
- Node.js, Express
- Python (preprocessing & embeddings)
- LangChain
- FAISS
- MongoDB Atlas (free tier)

### AI
- LLaMA 3 (via Groq)
- Sentence Transformers (local embeddings)

### Voice
- Browser Speech Recognition
- Browser Text-to-Speech

### Deployment
- Backend: Render / Railway
- Frontend: Vercel / Netlify

---

## 📚 Data Sources

- RBI Monetary Policy Statements
- RBI Circulars & FAQs
- Union Budget Speeches
- Budget Highlights PDFs

All data is sourced from **public government websites**.

---

## 🔄 How It Works

1. User asks a question via voice
2. Speech is converted to text in the browser
3. Relevant RBI/Budget documents are retrieved
4. LLM generates a grounded response
5. Answer is converted back to speech
6. User hears the response

---

## 🧠 Why RAG Instead of Fine-Tuning?

- RBI & Budget data changes yearly
- RAG ensures up-to-date answers
- Avoids hallucination
- No expensive training required

---

## 💸 Cost Strategy (Free Forever)

- Client-side ASR & TTS
- Local embeddings
- Free-tier Groq inference
- Response caching
- Rate limiting

No paid APIs required for core functionality.

---

## 📊 Example Questions

- "Why did RBI increase the repo rate in 2022?"
- "Explain CRR and SLR in simple terms"
- "How did Budget 2024 affect income tax slabs?"
- "What are RBI KYC norms for banks?"

---

## 🧪 Future Enhancements

- Multi-language support
- Visual policy timelines
- Confidence scoring
- Phone-call interface (IVR)

---

## 🧑‍💻 Author

**Anurag Ghosh**  
Final-year student | AI & ML Enthusiast  

---

## 📜 License

MIT License