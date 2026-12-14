# DocuMind AI — Architecture

## Principle
Document ingestion and retrieval run in the user's browser. The optional language model receives selected text excerpts only after the user explicitly enables Gemini mode.

## Data flow
1. User selects PDF, DOCX, TXT or Markdown files.
2. PDF.js extracts text page by page; Mammoth extracts DOCX text; browser File API reads text files.
3. Text is split into overlapping passages with document and page metadata.
4. A lexical ranker scores passages against the user's question.
5. Local mode displays matching evidence directly.
6. Gemini mode sends the question and top passages to Gemini 2.5 Flash.
7. UI displays the answer and source metadata.

## Trust boundaries
- Files are processed in browser memory and are not posted to a DocuMind backend.
- Gemini mode sends selected excerpts and the prompt to Google's API.
- API keys are held in React state only; they are not persisted or committed.
- No authentication, cloud persistence, OCR or server-side document processing is included.

## Future work
OCR for scanned documents; semantic and hybrid retrieval; encrypted persistent workspaces; click-to-open PDF citations; retrieval and grounded-answer evaluation.