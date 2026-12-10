# Hi, I'm Shamoon Abbas 👋

**AI Engineer** building LLM agents, RAG systems and generative media pipelines, and taking them all the way to production. I care about the part after the demo: latency, cost, evaluation, and what happens when the model is wrong.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-shamoon--abbas-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shamoon-abbas)

- 💼 AI Engineer at **Funsol Technologies**: generative video, agentic pipelines and GPU inference
- 🏆 **Best Final Year Project Award 2026** for [NeoCall](https://github.com/Maher-Shamoon/NeoCall), a real-time AI voice agent
- 🎓 B.S. Software Engineering, COMSATS University Islamabad (2022–2026)
- 📍 Islamabad, Pakistan

## What I work on

- **LLM agents:** LangGraph workflows with tool calling, conditional routing and memory
- **RAG:** chunking, embeddings, vector search, relevance thresholds and per-tenant isolation
- **Real-time voice AI:** streaming speech-to-text, LLM and text-to-speech over live phone calls, with interruption handling
- **Generative media:** text-to-video and image-to-video with ComfyUI and open-weight models
- **Inference:** quantization, VRAM offloading and serverless GPUs. At Funsol, this work cut generation latency by 40% and GPU costs by 60%
- **Full-stack delivery:** FastAPI and TypeScript backends, React frontends, PostgreSQL, Docker and CI

## Featured projects

### 📞 [NeoCall](https://github.com/Maher-Shamoon/NeoCall): AI voice agents for real phone calls
Multi-tenant platform that answers and places calls for businesses. It streams audio through speech recognition, a LangGraph agent and speech synthesis, with barge-in, voice cloning, and database and RAG lookups running in parallel to keep pauses short.

`LangGraph` `FastAPI` `Twilio` `Deepgram` `ElevenLabs` `FAISS` `MongoDB`

### 📐 [Planora](https://planora-web-beta.vercel.app/): AI pre-checks for building plans
Reads Los Angeles ADU drawings with a text parser and a vision model, then checks them against a rule library. The AI extracts facts and deterministic code makes the decision. Low-confidence findings go to a person. Live, in pre-beta with sample rules.

`Vision LLMs` `Structured outputs` `Human in the loop` `TypeScript` `Hono` `PostgreSQL`

### 💸 [Venn](https://venn-web-beta.vercel.app/): evidence-backed accounts receivable
Reconciles invoices, payments and customer emails into case files with a full evidence trail. An LLM explains cases and reads PDFs, and code drops any sentence or row it can't trace back to the source. A person approves everything that matters. [Try the demo](https://venn-web-beta.vercel.app/demo).

`Grounded LLM outputs` `React` `TypeScript` `FastAPI` `PostgreSQL` `Supabase`

### 🚚 [AI Logistics OS](https://github.com/Maher-Shamoon/NUST_Logistics): auditable agentic control tower
Scores delivery risk, reroutes vehicles and issues refunds on a simulated fleet. An LLM writes the messages, while a rule engine makes every decision, with spending caps, a circuit breaker and a full audit log.

`TypeScript` `React` `Node.js` `Prisma` `Socket.IO`

## How I build AI systems

1. **Let models read and write, and let code decide.** Anything that moves money or affects compliance goes through tested, deterministic logic.
2. **Treat model output as untrusted input.** Validate it against a schema and drop what doesn't fit.
3. **Make uncertainty visible.** Score confidence, send doubtful cases to a person, and say "could not check" instead of guessing.
4. **Design for latency and cost early.** Run work in parallel, stream where possible, and use the smallest model that does the job.

## More AI projects

- **[Agentic Blog Generator](https://github.com/Maher-Shamoon/End-to-End-Blog-Generation-Agentic-AI-App)**: topic to full blog post through a LangGraph workflow, with translation
- **[AI News Summarizer](https://github.com/Maher-Shamoon/AI-News-Summarizer-End-to-End-)**: daily, weekly and monthly AI news digests with sources
- **[Agentic Chatbot with Web Search](https://github.com/Maher-Shamoon/End-to-End-Agentic-Chatbot-with-Web-Search)**: an agent that decides when to search the web
- **[MCP + LangGraph](https://github.com/Maher-Shamoon/MCP-LangGraph)**: one agent using tools from multiple MCP servers
- **ML foundations**: BERT fine-tuned to 92% accuracy on news classification, tuned ML pipelines, RAG and prompt evaluation ([Part 1](https://github.com/Maher-Shamoon/DevelopersHub-AI-ML-Internship_one), [Part 2](https://github.com/Maher-Shamoon/DevelopersHub-AI-ML-Internship_two))

## Tech stack

| Area | Tools |
|---|---|
| **LLMs and agents** | LangChain, LangGraph, LangSmith, CrewAI, MCP, OpenAI and Anthropic APIs, Hugging Face, Ollama |
| **Voice AI** | Deepgram, ElevenLabs, LMNT, Twilio Media Streams |
| **Generative media** | ComfyUI, Wan2GP, ControlNet, LoRA, FP8/GGUF quantization |
| **RAG and data** | FAISS, ChromaDB, MongoDB Atlas, hybrid search |
| **Backend** | Python, FastAPI, Pydantic, SQLAlchemy, Node.js, PostgreSQL, Supabase |
| **Frontend** | TypeScript, React, Next.js, Tailwind CSS |
| **Infrastructure** | Docker, RunPod, CUDA, Linux, CI/CD, Vercel |

## Get in touch

Building something with LLMs, agents or generative media? Message me on [LinkedIn](https://www.linkedin.com/in/shamoon-abbas).
