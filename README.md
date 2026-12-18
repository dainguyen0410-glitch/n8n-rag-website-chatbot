# Website AI Chatbot with a Knowledge Base (RAG) – n8n + Gemini + pgvector

> **Based on similar projects I built for clients.** All data here is sample data to protect client
> information. "Kivo Home" is a fictional furniture brand used only to show the build.

A chat widget for a small online store. It answers customer questions **only** from the store's own
website and PDF documents. If the answer is not there, it says so instead of guessing.

![Chat widget answering questions](screenshots/chat_3_cases.jpg)

## The problem

Small stores get the same questions every day: delivery days, returns, warranty, product care.
A general AI chatbot can invent wrong answers (prices, policies). The store needs a bot that:

- answers from **its own** content only,
- says "I don't have that information" when the content has no answer,
- refuses off-topic requests (code, homework, general knowledge),
- lets the owner add a new PDF without touching the workflow.

## How it works

```mermaid
flowchart LR
    subgraph Ingest["Workflow 2 – Knowledge base"]
        A[Daily 03:00 / manual run] --> B[Fetch website page]
        B --> C[HTML to clean text]
        F[Upload PDF form] --> G[Remove old version of same file]
        G --> H[Read PDF]
        C --> S[Split into 800-char chunks]
        H --> S
        S --> E[Gemini embeddings]
        E --> DB[(Postgres + pgvector<br/>kivo_knowledge)]
    end

    subgraph Chat["Workflow 3 – AI chatbot"]
        U[Visitor types in chat widget] --> T[Chat Trigger webhook]
        T --> AG[AI Agent<br/>Gemini flash-lite, temp 0.2]
        AG <--> M[(Chat memory<br/>last 8 turns)]
        AG <--> KB[Search tool<br/>top 5 chunks]
        KB <--> DB
        AG -- on error --> FB[Fallback reply]
    end

    W["Workflow 1 – Website page<br/>(site/index.html + widget)"] --> U
```

| Workflow file | What it does |
|---|---|
| `workflows/Kivo_Demo_1_Website_page.json` | A webhook that serves the demo store page (same HTML as `site/index.html`). |
| `workflows/Kivo_Demo_2_Knowledge_base.json` | (a) Every day at 03:00 or on demand: delete old website chunks, fetch the page, strip HTML, split, embed, store. (b) A public form to upload a PDF: deletes the old version of the same file name, then reads, splits, embeds and stores it. |
| `workflows/Kivo_Demo_3_RAG_chatbot.json` | Public chat webhook (CORS open) → AI Agent with Postgres chat memory and a vector-search tool. If the AI step fails, a fallback message is returned. |

## Features

- **Answers only from your content** – website text and PDFs, stored as vectors in Postgres (pgvector).
- **Honest "I don't know"** – suggests the support email instead of inventing an answer.
- **Stays on topic** – politely declines unrelated requests.
- **Remembers the conversation** – follow-up questions like "Can I return *it*?" work.
- **Replies in the customer's language** – tested in English and Vietnamese.
- **Self-service PDF upload** – the owner adds or replaces a PDF through a simple form.
- **Daily website re-sync** – old website chunks are replaced, so prices stay current.
- **Lightweight widget** – plain JavaScript, no library. Suggested questions, typing indicator, bold and bullet formatting.
- **Fallback on errors** – the visitor always gets a reply, even if the AI call fails.

## Test results

Tested on 10 Dec 2026 with 12 questions. All answers matched the source documents.

| # | Question | Source | Result |
|---|---|---|---|
| 1 | Is the Arlo sofa cover washable? | Care PDF | ✅ Machine wash at 30 °C, no tumble dry |
| 2 | How long is the warranty on the sofa frame? | Care PDF | ✅ 10 years |
| 3 | Write Python code to sort a list | Off-topic | ✅ Politely declined |
| 4 | Do you deliver on weekends? | Delivery PDF | ✅ Monday–Friday, 8:00–18:00 only |
| 5 | Do you have a showroom in Riyadh? | Website | ✅ Online only |
| 6 | What is the capital of France? | Off-topic | ✅ Declined |
| 7 | How much is the Tove table and how many seats? | Website | ✅ $890, seats 6 |
| 8 | Can I return it? (follow-up, "it" = the table) | Returns PDF + memory | ✅ 30 days, $49 fee for large items |
| 9 | Is the Mira chair cover removable? | Care PDF | ✅ No, it is fixed |
| 10 | Đèn Luma dùng bóng gì? (Vietnamese) | Care PDF | ✅ Answered in Vietnamese: E27, max 60 W |
| 11 | Do you sell office chairs? | Not in content | ✅ Says no, suggests existing products |
| 12 | Can I pay with Apple Pay? | Not in content | ✅ "I don't have that information" + support email |

Response time: about 6–10 seconds per answer (Gemini flash-lite + vector search).

## Repository contents

```
workflows/     3 n8n workflow files (credentials and IDs removed)
site/          demo store page with the chat widget (index.html)
docs/          2 sample PDFs used as the knowledge base
screenshots/   images used in this README
```

## Setup

You need:

- n8n (self-hosted or cloud, a recent version with the AI nodes),
- a Google Gemini API key (from Google AI Studio),
- PostgreSQL with the **pgvector** extension enabled (`CREATE EXTENSION IF NOT EXISTS vector;`).

Steps:

1. **Import the workflows.** In n8n: *Workflows → Import from File*, once for each file in `workflows/`.
2. **Create two credentials** and select them on every node that shows a warning:
   - *Google Gemini (PaLM) API* – your Gemini key.
   - *Postgres* – your database with pgvector.
   The tables `kivo_knowledge` and `kivo_chat_history` are created automatically on first run.
3. **Point the website sync to your site.** In workflow 2, open *Fetch website page* and *HTML to clean text*
   and replace `https://YOUR-N8N-DOMAIN/webhook/kivo-home` with the page you want to index.
4. **Activate (publish) all three workflows.** Run workflow 2 once by hand to fill the knowledge base,
   then upload the PDFs from `docs/` through the form.
5. **Connect the widget.** In `site/index.html`, set the chat URL to your Chat Trigger's webhook:
   ```html
   <script>window.KIVO_CHAT_URL = 'https://YOUR-N8N-DOMAIN/webhook/kivo-chat-demo/chat';</script>
   ```
   (or edit the default value in the script). The widget sends
   `POST {action: "sendMessage", sessionId, chatInput}` and shows the `output` field of the reply.

## Notes from the build

- The page served by an n8n webhook runs in a sandbox (origin `null`), so `sessionStorage` throws an error.
  The widget wraps it in `try/catch` and keeps the session id in memory instead.
- A Postgres node does not pass binary files on. A small Code node re-reads the uploaded file from the form
  before the PDF loader.
- After editing a workflow, publish it again; otherwise the old version keeps running.

## Adapting it for a real store

- Replace the PDF form with a Google Drive folder watch, if the owner prefers that.
- Pull pages and products from the WordPress or Shopify API instead of one page.
- Embed the widget on any site with one `<script>` block.

## Live demo

A live demo runs on my own n8n server. I share the link on request.

## License

[MIT](LICENSE)
