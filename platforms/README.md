<!-- Generated from data/*.yaml. Do not edit directly. -->

# Platforms

| Resource | Released | Tasks | Status | Description |
| --- | --- | --- | --- | --- |
| [xtra-ocr](https://xtraocr.com/) | 2026-12 | document-parsing, text-recognition | candidate | Hosted API that converts PDFs, scans and images to Markdown, with text and word positions, for LLM and RAG pipelines. Self-serve API key, free tier of 200 pages per month, then 1 USD per 1,000 pages. Documents are not stored after processing. |
| [Juntak Parse](https://juntaklabs.com/en/developers) | 2026-12 | document-parsing, document-layout-analysis, text-recognition, table-recognition | candidate | In-house document parsing and OCR API for PDFs, scans, faxes, DOCX, and HWPX returning Markdown, multi-sheet Excel tables, and exact cell and callout bounding-box coordinates (source_bbox), plus contract revision diff and PDF fake-redaction leak audit. Self-serve API key with a 200 req/month free sandbox; MIT-licensed MCP server and n8n templates in the linked repository. |
| [Doc2X](https://doc2x.noedgeai.com/) | unknown | document-parsing, document-layout-analysis, text-recognition, table-recognition, formula-recognition | candidate | NoEdgeAI cloud document parsing service for PDFs, scans and images, including formula/table recognition and export to Word, Markdown and LaTeX. Web service offers a trial and some free tools alongside membership/credits; API requires a user API key and is billed by usage. The separate MIT-licensed MCP source does not make API usage free. |
| [AssetFeed OCR](https://assetfeed.com/models/ocr) | unknown | text-recognition | candidate | Hosted OCR model served through an OpenAI-style chat completions API. Images are sent as http(s) URLs or base64 data URLs (up to 8 images, 15 MB each; png, jpeg, webp, gif) and the response contains the text found in them. Non-streaming. Requires an API key; free accounts get 100 credits a month. |
