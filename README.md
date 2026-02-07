✍️🤖 AI Blog Writing Agent (LangGraph + Gemini + Tavily)

An intelligent, end-to-end blog writing system powered by LangGraph, Google Gemini, and Tavily Search, with a Streamlit UI for interactive use.

This project automatically:

🧠 Plans a blog

🔍 Researches the web (when needed)

✍️ Writes high-quality sections

🖼️ Generates diagrams/images

📄 Outputs a clean Markdown blog

🌐 Shows everything in a live UI

🚀 Live Capabilities

✅ Topic understanding
✅ Smart research routing (no unnecessary web calls)
✅ Evidence-based writing
✅ Multi-agent workflow
✅ Image generation + placement
✅ Markdown + image export
✅ Interactive Streamlit frontend

🧩 System Architecture (High Level)
User (Streamlit UI)
        │
        ▼
🧭 Router Agent (LangGraph)
        │
        ├── Closed Book → ✍️ Writer
        └── Needs Research → 🔍 Tavily Search
                                │
                                ▼
                          📚 Evidence Synthesizer
                                │
                                ▼
                        🧠 Blog Planner (Outline)
                                │
                                ▼
                        ✍️ Section Writers (Fan-out)
                                │
                                ▼
                      🖼️ Image Planner & Generator
                                │
                                ▼
                          📄 Final Markdown Blog

🛠️ Tech Stack
🔹 Backend

Python

LangGraph – multi-agent orchestration

LangChain

Google Gemini (2.5 Flash) – text + image generation

Tavily Search API – real-time web research

Pydantic v2 – structured outputs

🔹 Frontend

Streamlit – interactive UI

Pandas – tables & data display

🧠 Why LangGraph?

LangGraph allows you to:

Build stateful AI agents

Control execution flow

Fan-out tasks in parallel

Merge results safely

Avoid hallucinations with structure

👉 This project is a real-world LangGraph use case, not a demo.

🔍 What is Tavily (and Why It Matters)

Tavily is a search engine built for AI agents, not humans.

Tavily is used when:

Topic is recent

Topic needs facts or citations

Topic includes “latest”, “this week”, “new models”, etc.

Tavily gives:

Clean JSON results

URLs for citations

Less noise than Google/Bing

Perfect for RAG systems

🧠 This makes the blog fact-aware, not guess-based.

🎨 Image Generation

The system:

Decides if images are needed

Inserts placeholders like [[IMAGE_1]]

Generates images using Gemini Image Models

Automatically places them into Markdown

Images are saved in:

images/

📁 Project Structure
Blog_Writing_Agent/
│
├── venv/                         # Python virtual environment
├── Blog_Writing_Agent_Backend.py # LangGraph backend
├── Frontend.py                   # Streamlit UI
├── images/                       # Generated images
├── *.md                          # Generated blogs
├── requirements.txt
└── README.md
