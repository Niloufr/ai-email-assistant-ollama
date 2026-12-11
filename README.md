# 📧 AI Executive Assistant for Emails (Ollama Agent)

An agentic AI application built with the **Ollama** framework. The agent reads an inbox of `.eml` email files and, using tools it calls by itself:

- **classifies** each email (school, work, finance, personal, newsletter, phishing, other) with a priority,
- **extracts deadlines** into a structured to-do list,
- **drafts replies** in the right tone (drafts are never sent automatically: human in the loop).

## How it works

```
.eml files → parser → AGENT (LLM + tool-calling loop) ⇄ 8 tools → memory (JSON) → labels / to-dos / drafts
```

The LLM reads, understands and decides which tool to call; Python executes the tool, validates the input and returns the result. This repeats until the task is done (max 12 steps per email, every call wrapped in error handling so the agent does not crash).

## Tools

| Tool | Purpose |
|---|---|
| `get_email` | Read a parsed email (sender, Reply-To, date, body, links, attachments) |
| `list_inbox` | Overview of all emails and their labels |
| `lookup_contact` | Knowledge base: who the sender is and which tone to use |
| `resolve_date` | Turn phrases like "next Friday" into exact dates (deterministic, no LLM math) |
| `classify_email` | Store category + priority (validated, errors are fed back so the model self-corrects) |
| `add_todo` | Add a task with a deadline to the to-do list |
| `save_draft` | Save a draft reply (never sent) |
| `list_todos` | Return the to-do list sorted by deadline |

## Context, knowledge and memory

- **Short-term memory:** a fresh message context per email; the chat keeps its history for follow-up questions.
- **Long-term memory:** labels, to-dos and drafts saved to `assistant_memory.json`.
- **Knowledge:** contact list that sets priority and reply tone.
- **Security:** phishing detection on headers (Reply-To mismatch, lookalike domains, deceptive links, dangerous attachments). The agent has no send/forward tool (least privilege), which limits the impact of prompt injection.

## Model comparison (Colab T4 GPU, 6 test emails)

| Model | Accuracy | Sec / email |
|---|---|---|
| **qwen2.5:7b** (chosen) | 6/6 | 13.2 |
| gemma4:e4b | 6/6 | 21.1 |
| llama3.2:3b | 0/6 (did not use the tools) | 3.0 |

## How to run

1. Open `AI_Email_Assistant_Ollama.ipynb` in [Google Colab](https://colab.research.google.com).
2. `Runtime → Change runtime type → T4 GPU`.
3. `Runtime → Run all`.
4. Part 10: upload your own `.eml` file (examples in `demo_emails/`).

All emails are fictional demo data; no real mailbox is accessed.
