# DocuMind AI

**Understand every document.** A privacy-first document research workspace. Upload PDFs, Word documents, or text files, ask questions, and inspect the source passages behind each result.

## Features
- PDF, DOCX, TXT and Markdown ingestion.
- Browser-side parsing and local keyword retrieval.
- Evidence passages include source document and page number.
- Optional Gemini 2.5 Flash answers grounded in retrieved excerpts.
- No-key mode works for local evidence retrieval.
- Responsive document library and chat workspace.

## Run locally
Requires Node.js 18+.

    git clone https://github.com/raghvendradubey01/documind-ai.git
    cd documind-ai
    npm install
    npm run dev

Create a production build with npm run build.

## Gemini AI mode
Open the key icon, paste a Gemini API key from Google AI Studio, and choose AI mode. The key stays in React memory for the current tab and is sent directly to Google's API. It is not stored in this repository or sent to a DocuMind backend. Do not use a personal high-privilege key on shared devices.

## Privacy and limitations
- Files are parsed in browser memory; there is no DocuMind upload endpoint.
- Refreshing the tab clears the in-memory library and conversation.
- Scanned/image-only PDFs need OCR, which is not included yet.
- Retrieval is lexical keyword ranking, not embedding-based semantic search.
- Gemini receives only the top retrieved excerpts when AI mode is enabled.
- AI output can be incorrect; verify important claims against source passages.

## Stack
React, Vite, PDF.js, Mammoth, Lucide React, responsive CSS and optional Gemini API.

Built by **Raghvendra Dubey** as an independent hackathon project.