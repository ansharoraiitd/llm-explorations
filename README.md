# LLM Explorations

Hands-on experiments building with LLM APIs — from first API call to
a fully-featured CLI chatbot. Foundation week of a production agentic
AI roadmap.

## What this demonstrates
- How LLMs actually work — stateless, context-window-based
- System prompt engineering — the most underrated skill in AI
- Conversation memory — why it's a list you manage, not the model
- Structured outputs with Pydantic — making LLM outputs reliable
- Prompt patterns — chain-of-thought, few-shot, self-consistency
- A complete CLI chatbot bringing all concepts together

---

## Main Project — CLI Chatbot

A fully-featured command-line chatbot with production-grade features.

```bash
python chatbot.py
```

**Features:**
- Streaming — tokens appear word by word as the model generates
- Persistent conversation history across turns
- Automatic history compression when context gets too long
- Save and load sessions to JSON
- Built-in commands: `/save` `/stats` `/history` `/clear` `/quit`

---

## Files

| File | What it covers |
|------|---------------|
| `llm.py` | Reusable Gemini helper — `chat()` and `chat_stream()` |
| `01_first_call.py` | First API calls, parameters, streaming experiments |
| `02_system_prompts.py` | 5 system prompt experiments — personas, formats, JSON |
| `03_conversation.py` | Multi-turn memory, stateless proof, history growth |
| `04_context_limits.py` | Token counting, context limits, summarisation strategy |
| `05_structured_output.py` | Pydantic structured outputs, safe JSON parsing |
| `06_prompt_patterns.py` | Chain-of-thought, few-shot, self-consistency |
| `chatbot.py` | Complete CLI chatbot — the week's main deliverable |

---

## Key Concepts

**LLMs are stateless** — the model has no memory between calls. Every
time you call the API, you send the entire conversation history as a
list. The model reads it all and responds. Memory is something you
manage in your code, not something the model does.

**System prompts control behaviour** — more than the question does. A
system prompt that says "respond only in JSON" forces JSON output. A
system prompt that says "you are a pirate" makes every response
pirate-themed. System prompts are the primary lever for controlling
LLM behaviour in production.

**Structured outputs with Pydantic** — LLMs return text. But
applications need structured data. Pydantic models define the exact
shape of the output. If the model returns something that doesn't
match, it's caught and handled. This is what makes agents reliable.

**Chain-of-thought prompting** — adding "think step by step" to a
prompt forces the model to reason through the problem before
answering. Dramatically improves accuracy on complex tasks.

---

## Tech Stack

Python · Google Gemini API · Pydantic · google-genai SDK

---

## Setup

```bash
git clone https://github.com/ansharoraiitd/llm-explorations
cd llm-explorations
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Add your GEMINI_API_KEY to .env
python chatbot.py
```