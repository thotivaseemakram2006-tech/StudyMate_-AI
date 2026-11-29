# StudyMate AI — Vercel starter

A small study assistant: select a text-based PDF, ask a question, and receive an answer based on selected pages. The PDF stays in the browser; selected text and the question are sent through your Vercel function to OpenAI.

## Deploy step by step

1. Create a GitHub account and a new repository. Upload the CONTENTS of this folder to that repository (package.json must be at the root).
2. Go to https://vercel.com/new, sign in, and import the repository.
3. Use the default project settings. Add `OPENAI_API_KEY` under Environment Variables. Create your key in your AI provider account; never put it in code, GitHub, or chat. An API account with available billing/credits and access to the model is required. The API is charged separately from ChatGPT subscriptions.
4. Optionally add `OPENAI_MODEL`, default `gpt-4.1-mini`. Deploy. If you add or change environment variables later, redeploy.
5. Open the deployment, upload a text-based PDF, and ask a question. PDFs are processed on the device, avoiding file uploads to Vercel.

## Current scope and limitations

- This is an MVP, not a complete multi-user production service. There are no accounts, persistent PostgreSQL storage, saved chat history, OCR, document upload storage, admin dashboard, or automatic evaluation.
- Keyword matching selects up to six pages, and only the first 5,000 characters of each selected page are sent. Retrieval can miss relevant passages, particularly on long pages; verify answers and page numbers. A scanned/image-only PDF needs OCR, which is not included.
- AI responses may be inaccurate. The pages supplied to the model are not verified citations; manually check source references. No automated answer evaluation is included.
- The application has no authentication or durable rate limits. Anyone with the URL can call the endpoint and use your API credits. Keep the deployment private or add authentication, per-user rate limits, budget alerts, and abuse protection before sharing.
- PDF.js is loaded from a public CDN. Internet access is required. PDFs up to 20 MB and 300 pages are supported, depending on browser memory. Closing the tab removes the PDF and chat; selected document text and questions are transmitted to the AI provider.
- Max output tokens and fixed excerpt limits reduce per-request usage; costs also depend on model and provider pricing. Usage is returned by the endpoint but not saved or displayed.

## Project structure

- `public/`: interface and browser PDF processing
- `api/ask.js`: Vercel function; the API key stays on the server
- `vercel.json`: function settings

This starter does not deploy itself. Importing it into Vercel and adding your own credentials is required.
