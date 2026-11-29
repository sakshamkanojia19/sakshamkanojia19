# Saksham Kanojia

**AI Engineer · Production GenAI: RAG, AI agents and real-time voice AI**

[Portfolio](https://saksham-kanojia.vercel.app) · [LinkedIn](https://www.linkedin.com/in/saksham-kanojia-7895b7217) · Delhi, India

---

I'm an AI Automation Engineer at Digital Web Solutions, where I build AI systems that people use every day: an in-house enterprise management system (ERP) used by 500 employees, daily LLM audits that turn client emails, chats and call transcripts into weekly health scores for 250+ clients, and AI voice agents (in progress) for lead-generation and HR-screening calls in Hinglish and English.

The part I care about is what happens after the demo: retrieval that can cite its sources, evaluations that catch regressions before users do, and latency budgets that hold on real hardware. Most of my day-job code is private; the projects below are the public part.

## Projects

**[Nexus](https://github.com/sakshamkanojia19/nexus-voice-rag)**: a self-hosted, real-time voice RAG assistant. Silero VAD in the browser, faster-whisper and streaming TTS: about 0.6 s from speech to transcript and about 1 s to the first token on a 4 GB laptop GPU. The endpointer listens to words and pitch (English and Hindi), so a pause mid-sentence doesn't trigger a reply. Supports barge-in, with echo suppression.

**[AI Visibility Index](https://github.com/sakshamkanojia19/AI-Visibility-Index)**: measures how often, how early and how favourably consumer brands show up in an AI model's buying advice (smartphones and motorcycles in India). The methodology was frozen before data collection and every raw answer is stored untouched. Each score can be traced back to the exact prompt and answer.

**[CollabDocs](https://github.com/sakshamkanojia19/collabdocs-v1)**: an AI decision and knowledge workspace. Permission-aware RAG (access rules are applied inside the database query, before ranking), cited answers, and a decision log attached to each document. [Live](https://collabdocs-v1.vercel.app)

**[AI Lead Intelligence Agent](https://github.com/sakshamkanojia19/AI-lead-Intelligence-Agent-1)**: takes a company name and a target persona and returns a structured lead profile and a ready-to-send outreach draft.

**[Portfolio](https://github.com/sakshamkanojia19/Portfolio-saksham)**: Next.js and Supabase, with short posts, articles, RSS, structured data and llms.txt. [Live](https://saksham-kanojia.vercel.app)

## Stack

Python, TypeScript · FastAPI, Next.js, React · LangChain, Pinecone, Qdrant, n8n, MCP · Pipecat, Whisper, Sarvam, Cartesia · OpenAI, Claude, Groq · AWS, GCP, Supabase
