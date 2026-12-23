<!-- Generated from data/*.yaml. Do not edit directly. -->

# Platforms

| Resource | Released | Tasks | Status | Description |
| --- | --- | --- | --- | --- |
| [xtra-ocr](https://xtraocr.com/) | 2026-12 | document-parsing, text-recognition | candidate | Hosted API that converts PDFs, scans and images to Markdown, with text and word positions, for LLM and RAG pipelines. Self-serve API key, free tier of 200 pages per month, then 1 USD per 1,000 pages. Documents are not stored after processing. |
| [Google Lens OCR](https://apify.com/getascraper/google-lens-ocr) | unknown | text-recognition | candidate | Hosted OCR Actor on Apify that reads text from images and scanned PDFs through Google Lens. It returns one row per image or PDF page with the text, detected language, and word, line and paragraph boxes, and can translate the text. Input is an image link, an uploaded file, a PDF link, or the dataset of another Actor. It runs as a batch job or as a live REST endpoint (Standby). Pay-per-event; the Apify free plan comes with monthly credit that covers trial runs. |
| [Doc2X](https://doc2x.noedgeai.com/) | unknown | document-parsing, document-layout-analysis, text-recognition, table-recognition, formula-recognition | candidate | NoEdgeAI cloud document parsing service for PDFs, scans and images, including formula/table recognition and export to Word, Markdown and LaTeX. Web service offers a trial and some free tools alongside membership/credits; API requires a user API key and is billed by usage. The separate MIT-licensed MCP source does not make API usage free. |
| [AssetFeed OCR](https://assetfeed.com/models/ocr) | unknown | text-recognition | candidate | Hosted OCR model served through an OpenAI-style chat completions API. Images are sent as http(s) URLs or base64 data URLs (up to 8 images, 15 MB each; png, jpeg, webp, gif) and the response contains the text found in them. Non-streaming. Requires an API key; free accounts get 100 credits a month. |
