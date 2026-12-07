# 👋 Hi, I'm Vishal Kirtaniya

**AI Engineer (LLM applications)** with a software engineering and data science background. I build backend systems around language models: prompting, structured outputs, retrieval, context management, tool use, and multi-agent workflows, and I test each piece instead of trusting the demo.

I spent about 2 years shipping production software as a full-stack and backend developer, then moved into data, where I turned messy data into decisions with **Python, SQL, and machine learning**. Now I'm combining both: backend engineering discipline applied to LLM systems.

📍 India · 🔎 **Open to AI engineer / LLM application engineer roles**

---

## 🚀 Featured projects

**🤖 LLM Gateway: a backend that applies LLM engineering, stage by stage** — [Code](https://github.com/vishalkirtaniya/llm-gateway) *(in progress)*

- **Prompting and reasoning:** persona and guardrail prompts with XML-tagged sections, and selectable strategies: direct, chain-of-thought, and self-consistency (majority vote over sampled answers).
- **Structured outputs:** a two-step chain where the model reasons in free text, then returns JSON that is validated against a Pydantic schema, with a retry loop that feeds validation errors back to the model.
- **Retrieval:** chunking, embeddings, and cosine-similarity search over a small knowledge base, with a disk cache so the index is not re-embedded on every restart.
- **Context engineering (in progress):** token budgets per prompt component, lost-in-the-middle reordering, and conversation-history compression.
- **Tool use (in progress):** a tool registry with schema validation, an approval gate for tools that change state, and a turn limit on the loop.
- **Next:** wiring retrieval into the endpoint (RAG), function calling with a real model, an agent loop, plan-and-execute, memory, and failure-mode tests.

What building it taught me:
- Reasoning models spend hidden "thinking" tokens inside `max_tokens`, so a small limit returned empty answers.
- A flag meant to switch reasoning off did nothing on the model I tested. I found that by comparing token usage, not by trusting the documentation.
- Voting on free-text answers splits on wording, so structured fields are a better thing to compare.
- JSON mode guarantees valid syntax, not your schema, so every response is still validated.

`Python` `FastAPI` `Pydantic` `httpx` `NumPy` `OpenRouter` `uv`

**🎙️ AI Interviewer: multi-agent mock interviews** *(in progress, phase 1)*
A practice platform where candidates run realistic interviews at junior, mid, or senior level. Separate interviewer, evaluator, and feedback agents are coordinated by a supervisor. Answers are scored against a level-specific rubric, returned as validated structured output so scores stay consistent between sessions, and followed by feedback on what to improve.
`Python` `LLM APIs` `Multi-agent` `Structured outputs`

**📄 Resume Agent: ATS-friendly resumes tailored to each job description** — [Live (first version)](https://resume.vishalkirtaniya.in/) · [Code](https://github.com/vishalkirtaniya/custom-resume-backend) *(in progress)*
An agent that extracts what a job description asks for and rewrites a base resume to match, using only facts already in that resume, with a verification pass and human approval before the PDF is generated. It grew out of Resume Autobot, a spaCy pipeline that generates a tailored PDF in under 2 seconds.
`Python` `LLM APIs` `spaCy` `ReportLab`

**📈 Technical Analysis & Backtesting System** — [Case study](https://www.vishalkirtaniya.in/work/algo-trading) · [Code](https://github.com/vishalkirtaniya/technical-analysis)
Built FastAPI services for live market data ingestion and strategy backtesting (MACD, RSI, custom indicators) with a plugin-style architecture. Evaluated 100+ stocks on win rate, drawdown, and IRR.
`Python` `FastAPI` `NumPy` `PostgreSQL`

**📊 E-Commerce Sales & Revenue Analytics** — [Case study](https://www.vishalkirtaniya.in/work/ecom-data-analysis)
Analyzed 100K+ transactions across 8 relational tables and found that repeat buyers (just 3% of customers) drive 2x cumulative revenue, a retention gap hidden behind healthy-looking revenue. Built a Streamlit dashboard with 5+ interactive views.
`Python` `Pandas` `SQL` `Streamlit`

👉 More projects and case studies: **[vishalkirtaniya.in/work](https://www.vishalkirtaniya.in/work)**

---

## 🛠️ Toolkit

| | |
|---|---|
| **LLM Engineering** | Prompt patterns, few-shot and chain-of-thought, self-consistency, structured outputs (Pydantic validation and retries), embeddings and retrieval, chunking strategies, context management, caching and cost control |
| **Agents** | Tool and function calling, agent loops, plan-and-execute, memory (building from scratch in LLM Gateway); supervisor/worker and planner/critic/verifier patterns, human-in-the-loop, stateful graphs, observability with Langfuse, Phoenix, and Opik (studied, applying in AI Interviewer) |
| **Engineering** | FastAPI, async Python, httpx, REST APIs, Flask, Node.js, Git, Docker, Postman, Linux, uv |
| **Analysis** | Python (Pandas, NumPy), SQL, EDA, Data Cleaning, Statistical Analysis |
| **Machine Learning** | Model training, deep learning fundamentals, Scikit-learn, spaCy, PyTorch (learning) |
| **Visualization** | Streamlit, Matplotlib, Seaborn, Jupyter, Google Colab, Excel |
| **Databases** | PostgreSQL, MySQL, SQLite, MongoDB |

---

## 🌱 Currently working on
- Building **AI Interviewer** (phase 1) and **Resume Agent**, my two agent-based products
- Finishing the context-engineering and tool-interface stages of LLM Gateway, then wiring retrieval into the endpoint (RAG)
- Agent engineering from scratch, without frameworks: function calling, the agent loop, plan-and-execute, memory, and failure modes
- An evaluation harness to compare reasoning strategies on accuracy, latency, and cost
- Keeping evidence for every stage: the command, the output, and what changed

## 💞️ Open to collaborating on
- LLM applications: retrieval, structured extraction, and agents
- Backend systems where reliability, testing, and clean architecture matter
- Finance, trading, and analytics-based systems

---

## 📫 Get in touch
- 📧 [vishalkirtaniyaofficial@gmail.com](mailto:vishalkirtaniyaofficial@gmail.com)
- 🌐 [Portfolio](https://www.vishalkirtaniya.in)
- 💼 [LinkedIn](https://www.linkedin.com/in/vishalkirtaniya)
