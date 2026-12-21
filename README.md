<img width="1774" height="887" alt="PDF RAG banner" src="https://github.com/user-attachments/assets/6e52ae59-b1c5-4f55-a728-8e2d4675757e" />

# PDF RAG Chatbot

**Drop PDFs into a folder and get a chat widget for your website that answers from them, using FAISS search and Google Gemini.**

![Chat widget open on the sample landing page](docs/widget.png)

*The company in the demo, Acme Training Institute, is fictional.*

## Features

- **Website widget** in plain JavaScript (one script tag, no dependencies) or as a React component
- **Local embeddings.** Documents are embedded on your machine with `all-MiniLM-L6-v2`, so indexing needs no paid API
- **Saved index.** The FAISS index is stored on disk and reused until the list of files in `data/` changes
- **Streamed replies** over Server-Sent Events, with starter questions for new visitors
- **Rate limit** of 15 requests per minute for each IP address
- **Health endpoint** that returns 503 until the service has a key and documents

## How it works

```mermaid
flowchart TD
    A[PDFs in data/] --> B[Chunks: 512 tokens, 50 overlap]
    B --> C[MiniLM embeddings, 384 values]
    C --> D[(FAISS index in storage/)]
    Q[Question from the widget] --> E[Question embedding]
    E --> D
    D -->|Top 3 chunks| P[Prompt]
    Q --> P
    P --> G[Gemini]
    G --> W[Reply shown word by word]
```

## Tech stack

Python, FastAPI, LlamaIndex, FAISS, Sentence Transformers, Google Gemini (`gemini-3.1-flash-lite`), SlowAPI, JavaScript, React

## How to run

You need Python 3.10 or newer and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/Shy4n7/PDF-RAG.git
cd PDF-RAG
pip install -r requirements.txt
cp .env.example .env    # then add your key
uvicorn app:app --port 8000
```

Open `http://localhost:8000/widget/demo.html`. The first question takes longer because it downloads the embedding model and builds the index.

### Use your own documents

1. Replace the PDF in `data/`.
2. Change the company name and contact email in `core/config.py`, and the greeting in the widget file.
3. Delete `storage/` and restart the server.

### Add the widget to a page

```html
<link rel="stylesheet" href="http://localhost:8000/widget/chat-widget.css">
<script src="http://localhost:8000/widget/chat-widget.js" data-api-url="http://localhost:8000"></script>
```

Or in React:

```jsx
import ChatWidget from './components/ChatWidget';

<ChatWidget apiUrl="http://localhost:8000" />
```

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Status, index state and number of documents |
| POST | `/api/chat` | `{"question": "..."}` returns `{"answer": "..."}` |
| POST | `/api/chat/stream` | Same request, reply sent as Server-Sent Events |

Interactive docs are at `/docs`.

## Project structure

```text
core/config.py          settings and prompt
core/rag.py             index building, retrieval and answers
api/routes.py           endpoints and rate limits
widget/chat-widget.js   plain JavaScript widget
widget/chat-widget.css  widget styles
widget/ChatWidget.jsx   React version
widget/demo.html        sample landing page
data/                   your PDFs (a fictional sample is included)
storage/                index built on first start, not in git
app.py                  FastAPI app
```

## Results

Answer quality and response time have not been measured. A small set of questions with known answers would be the next step.

## Limitations

- **Streaming is only visual.** The full answer is generated first, then sent word by word, so the wait for the first word is the full generation time.
- **Edits to a PDF are not noticed.** Only file names are compared. If you change a file but keep its name, delete `storage/`.
- **Each question stands alone.** Chat history is not sent to the model.
- `CORS_ORIGINS` allows every site by default. Set it to your own domain before you deploy.
- It uses the older `llama-index-llms-gemini` package. `llama-index-llms-google-genai` is its replacement.

## What I learned

- Chunk size and overlap decide what the model gets to see, so retrieval settings matter as much as the prompt.
- Saving the index makes restarts fast, but it needs a reliable way to notice changed documents.
- A widget that runs on someone else's page needs its own class names, CORS settings and rate limits.

## License

[MIT](LICENSE)
