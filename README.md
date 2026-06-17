# Personal AI Chatbot

Conversational assistant about Samiur Rahman, extracted from [samiur.dev](https://github.com/Samiurr10/samiur.dev).

This repo contains the portfolio chatbot as a standalone project: a React chat widget, a Vercel-compatible `/api/search` endpoint, precomputed retrieval data, and the Python RAG ingestion/retrieval tooling used to refresh the knowledge base.

## What It Does

- Answers questions about Samiur's internships, projects, education, skills, career goals, and contact info.
- Uses OpenAI embeddings plus retrieved resume/profile context when `OPENAI_API_KEY` is available.
- Falls back to a curated keyword router when no API key is configured, so the chatbot still responds in demos.
- Includes a reusable React `<Chat />` component and matching CSS.

## Project Structure

```text
api/
  search.js          Vercel serverless chatbot endpoint
  vectorstore.json   Precomputed embedded chunks for runtime retrieval
  test-chatbot.js    API smoke test suite
RAG/
  ingestion_pipeline.py
  retrieval_pipeline.py
  profile.md
  requirements.txt
  tests/
src/
  components/Chat.js
  site.js
  chat.css
public/
  Samiur_Rahman_Resume.pdf
```

## Run The API

The endpoint is designed for Vercel serverless functions. Deploying the repo on Vercel exposes:

```text
POST /api/search
```

Request body:

```json
{
  "query": "What did Samiur do at Tesla?"
}
```

Optional environment variable:

```text
OPENAI_API_KEY=...
```

Without `OPENAI_API_KEY`, the API returns curated fallback answers.

## Reuse The React Widget

Import the component and styles into a React app:

```jsx
import { Chat } from "./src/components/Chat";
import "./src/chat.css";

export default function App() {
  return <Chat />;
}
```

By default the widget posts to `/api/search`. Override it with:

```text
REACT_APP_API_SEARCH_URL=https://your-domain.com/api/search
REACT_APP_CONTACT_EMAIL=srahman96@gatech.edu
```

## Refresh The Knowledge Base

Install the Python dependencies:

```bash
python -m pip install -r RAG/requirements.txt
```

Set `OPENAI_API_KEY`, then rebuild the vector store:

```bash
python RAG/ingestion_pipeline.py
```

That regenerates `api/vectorstore.json`, which the Node.js serverless endpoint loads at runtime.

## Test

Against a local or deployed endpoint:

```bash
node api/test-chatbot.js http://localhost:3000
node api/test-chatbot.js https://www.samiur.dev
```
