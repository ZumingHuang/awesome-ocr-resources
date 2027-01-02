<!-- Generated from data/*.yaml. Do not edit directly. -->

# Datasets

| Resource | Released | Tasks | Status | Description |
| --- | --- | --- | --- | --- |
| [MangaTranslate/photo-ocr-vertical-bench](https://huggingface.co/datasets/MangaTranslate/photo-ocr-vertical-bench) | 2027-01-02 | text-recognition | candidate | 
	
		
	
	
		PhotoOCR-Vertical-Bench v1.0
	


Authors: Kely Jian, Richard Long, and Ethan Lin (ORCID 0009-0006-2028-2289 · MangaTranslate Research, Ficory LLC · hello@mangatranslate.com)
Companion GitHub Repository (36 PNG Plates + MIT Scripts): https://github.com/MangaTranslate/photo-ocr-vertical-bench
Archival DOI (Zenodo): 10.5281/zenodo.25892233 (Record 25892233 · Concept DOI 10.5281/zenodo.25892232)
Dataset License: Creative Commons Zero v1.0 Universal (CC0-1.0 Public Domain Dedication) —… See the full description on the dataset page: https://huggingface.co/datasets/MangaTranslate/photo-ocr-vertical-bench. |
| [BilalBill/clinical-ocr-synth](https://huggingface.co/datasets/BilalBill/clinical-ocr-synth) | 2027-01-02 | text-recognition | candidate | — |
| [gilje/kdoc-ocrbench-v2-papernaru-core-v1.0.0](https://huggingface.co/datasets/gilje/kdoc-ocrbench-v2-papernaru-core-v1.0.0) | 2027-01-01 | text-recognition | candidate | 
	
		
	
	
		PaperNaru Core 1.0.0 — KDoc-OCRBench-V2 Official Predictions Archive
	

Data-only prediction archive and unmodified official scorer reports for PaperNaru Core 1.0.0 on ONTHEIT/KDoc-OCRBench-V2 (849 single-page Korean public-sector PDFs, 56,197 verified unit tests + 849 baseline tests = 57,046 total tests).

Author: Gilje Seong (rp0927@gmail.com)
Engine: PaperNaru Core 1.0.0 (100% offline local Apple Silicon execution; no cloud API calls)
Disclosure Scope: Data-only Markdown… See the full description on the dataset page: https://huggingface.co/datasets/gilje/kdoc-ocrbench-v2-papernaru-core-v1.0.0. |
| [Celarvel/BetterRecall-OCR-2.0-data](https://huggingface.co/datasets/Celarvel/BetterRecall-OCR-2.0-data) | 2027-01-01 | text-recognition | candidate | 
	
		
	
	
		BetterRecall OCR 2.0: training and test data
	

Data of BetterRecall OCR 2.0 and OCR 2.0 Lite: pictures of single text lines in 41 languages.
Each .tar has the pictures, and the .tsv with the same name has the text. In files with photos from Bharat Scene Text, the column photo names the source photo. Arabic, Persian and Urdu text is stored in visual order, from left to right, as the model returns it.

	
		
	
	
		Training
	


	
		
Files
What it is
Licence


		
train/drawn-*
Lines we… See the full description on the dataset page: https://huggingface.co/datasets/Celarvel/BetterRecall-OCR-2.0-data. |
| [waymark-ai/waymark-bench-hc-ocr-v2](https://huggingface.co/datasets/waymark-ai/waymark-bench-hc-ocr-v2) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		Waymark Healthcare Scanned Document OCR Benchmark v2
	

150 real degraded scanned Healthcare RCM & Payer JPEG pages across 10 document types (857 exact critical billing/clinical/regulatory tokens) with deterministic exact-match scorer.py and measured CPU & VLM baselines.

Waymark Suite ID: hc-ocr-documents-v2
100% Synthetic / Zero Real PHI · 100% Vendor-Neutral · Open Deterministic scorer.py Included
Download everything (including scorer.py, tools.py, results.json, and raw images):… See the full description on the dataset page: https://huggingface.co/datasets/waymark-ai/waymark-bench-hc-ocr-v2. |
| [WarpifyRobotics/inspection-robot-hour-meter-ocr](https://huggingface.co/datasets/WarpifyRobotics/inspection-robot-hour-meter-ocr) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		Which pump hour meter photo should a maintenance planner check?
	

Check the preceding photo first in case A0830. In this synthetic Warpify Robotics test, an inspection robot first reports the review threshold at minute 54. Rereading that photo cannot settle the timing. The original at minute 36 can.
The purchasing question is whether a maintenance team can retrieve the evidence it needs before passing a reading to a computerized maintenance management system (CMMS). A plausible… See the full description on the dataset page: https://huggingface.co/datasets/WarpifyRobotics/inspection-robot-hour-meter-ocr. |
| [loay/pg-ocr-omniparsebench-v1.1](https://huggingface.co/datasets/loay/pg-ocr-omniparsebench-v1.1) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		PG-OCR 2.2.1 — Official OmniParseBench v1.1 Evaluation (4,532 Pages)
	

Full unmodified evaluation of PG-OCR on datalab-to/omni_parse_bench (omni-parse-bench==1.14.0, 4,532 pages, 57,697 deterministic unit tests) running purely on CPU using a single unrouted multilingual model:

Package / Runtime: pg-ocr==2.2.1 (pure ONNX Runtime on CPU, zero GPU / zero PyTorch)
Shared ONNX weights: loay/pg-ocr-shared-v1 (v2.2.0)
Recognizer: loay/pg-ocr-multilingual-v1 (INT8, 51.5 MB — no… See the full description on the dataset page: https://huggingface.co/datasets/loay/pg-ocr-omniparsebench-v1.1. |
| [loay/britannica-1st-3rd-ocr-1771-1797-pg-ocr](https://huggingface.co/datasets/loay/britannica-1st-3rd-ocr-1771-1797-pg-ocr) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		Encyclopædia Britannica — 1st (1771) & 3rd (1797) Editions OCR (PG-OCR Pure-CPU)
	

Full-text, layout-grounded, pure-CPU OCR of all 18,544 pages of the 1st Edition (1771, 3 volumes, 2,724 pages) and 3rd Edition (1797, 18 volumes, 15,820 pages) of the Encyclopædia Britannica (National Library of Scotland public-domain scans mirrored in biglam/britannica).
Built as a reproducible pure-CPU companion to davanstrien/britannica-1st-3rd-ocr-1771-1797 (PaddleOCR-VL-1.8 on 4× RTX PRO 6000… See the full description on the dataset page: https://huggingface.co/datasets/loay/britannica-1st-3rd-ocr-1771-1797-pg-ocr. |
| [kraziocloud/year-boundary-batch-ocr](https://huggingface.co/datasets/kraziocloud/year-boundary-batch-ocr) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		Can a vision model read a batch code across a year change?
	

Rahul - Krazio Cloud Pvt. Ltd. • https://kraziocloud.com/
24 synthetic PNG labels rendered with Pillow and a single computer font. Each condition has three pairs differing only by year. Clean, simulated glare (white translucent strip), tilt (±5°), or ink loss (small erased patches). No real data. AI-assisted code and documentation.
Run OCR only on the PNGs. Save a CSV with file_name,text columns. Run python score.py… See the full description on the dataset page: https://huggingface.co/datasets/kraziocloud/year-boundary-batch-ocr. |
| [HaiDang2001VN/scene-text-images](https://huggingface.co/datasets/HaiDang2001VN/scene-text-images) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		Tìm chữ trong ảnh · Thi thử buổi 5 (PTNK)
	

Với mỗi truy vấn, em chọn 10 ảnh khác nhau và xếp các ảnh đúng lên đầu.
Chẳng hạn, em cần tìm cụm “tiếp theo” với tiếng đầu in đậm (bold1) và tiếng sau in nghiêng (italic2). Trong hai cách viết tiếp theo và tiếp theo, chỉ cách thứ nhất đúng.
Có 3 ảnh trong tập train thỏa yêu cầu này. Để được trọn điểm, em xếp cả 3 lên đầu theo thứ tự bất kỳ rồi chọn thêm 7 ảnh khác.

	
		
	
	
		Bắt đầu làm bài
	

Đọc đề bài PDF hoặc bản Markdown. Trang 1… See the full description on the dataset page: https://huggingface.co/datasets/HaiDang2001VN/scene-text-images. |
| [eiru-labs/guarani-synth-ocr-train-open](https://huggingface.co/datasets/eiru-labs/guarani-synth-ocr-train-open) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		Guarani Synth OCR Train Open
	

Synthetic text-block images with exact transcriptions to fine-tune OCR models on Paraguayan Guarani. Source texts come from Wikipedia and Mozilla.

⚠️ Todas las imágenes son sintéticas. Ninguna es un documento real escaneado o fotografiado. Los textos salen de Wikipedia y Mozilla, salvo los marcados como inventado.

Bloques de texto recortados, con su transcripción exacta, para ajustar modelos de OCR que leen por bloques, como PaddleOCR-VL. No hay… See the full description on the dataset page: https://huggingface.co/datasets/eiru-labs/guarani-synth-ocr-train-open. |
| [BH-Language-AI/bs-doc-ocr-v01](https://huggingface.co/datasets/BH-Language-AI/bs-doc-ocr-v01) | 2026-12-31 | text-recognition | candidate | 
	
		
	
	
		bs-doc-ocr-v01 (draft)
	


	
		
	
	
		Layout
	


raw/ — original PDFs (downloaded via k.pro)
images/<split>/<doc_id>/page_0001.png
records/<split>.jsonl
meta/sources.csv (url, sha256, date, license/terms)
meta/splits.json


	
		
	
	
		Record (JSONL)
	

{"id":"doc-p0001","doc_id":"doc","pdf":"file.pdf","page":1,"image":"images/train/doc/page_0001.png","pdf_text":"...","text_gold":"","lang":"bs","needs_ocr":false,"source_type":"digital|scan|form","layout":"text|table|mixed"… See the full description on the dataset page: https://huggingface.co/datasets/BH-Language-AI/bs-doc-ocr-v01. |
| [RevolutionCrossroads/Revolution_Crossroads_OCR_Evaluation](https://huggingface.co/datasets/RevolutionCrossroads/Revolution_Crossroads_OCR_Evaluation) | 2026-12-30 | text-recognition | candidate | 
	
		
	
	
		Dataset Card for Revolution Crossroads OCR Evaluation
	


	
		
	
	
		Dataset Summary
	

This dataset documents the evaluation of Datalab OCR for two Revolution Crossroads collections: NARA Revolutionary War pension files and Library of Congress Chronicling America newspapers. It contains 2,273,788 page-level records of measurements, quality flags, selected human reviews, and decisions about which pages to rerun and which OCR output to retain.
It is a derivative evaluation dataset… See the full description on the dataset page: https://huggingface.co/datasets/RevolutionCrossroads/Revolution_Crossroads_OCR_Evaluation. |
| [pg-ocr/pretty-good-ocr-benchmark](https://huggingface.co/datasets/pg-ocr/pretty-good-ocr-benchmark) | 2026-12-30 | formula-recognition, text-recognition | candidate | 
  



	
		
	
	
		Pretty Good OCR Benchmark
	

Pretty Good OCR Benchmark (pg-ocr/pretty-good-ocr-benchmark) is a multilingual document OCR benchmark of 1,892 real-world, open-license page images spanning 18 writing systems, plus mixed-script pages and blank/plate hallucination traps. Each page includes structured reading-order regions, semantic HTML tables (282 pages), LaTeX formulas (66 pages), born-digital PDFs (565 pages), multi-column layouts (72 pages), vertical CJK tategaki (9 pages)… See the full description on the dataset page: https://huggingface.co/datasets/pg-ocr/pretty-good-ocr-benchmark. |
| [minchau/OCRSynth-evaluation-artifacts](https://huggingface.co/datasets/minchau/OCRSynth-evaluation-artifacts) | 2026-12-30 | text-recognition | candidate | 
	
		
	
	
		OCRSynth: evaluation artifacts
	

Evaluation data for the manuscript Synthetic Error Modeling and Severity Calibration for Vietnamese OCR Text Correction by Hoang Thien Thanh Nguyen, Chau M. Truong and Thanh Binh Nguyen. The repository type "dataset" is used only for hosting: this is not a text corpus, and it contains no OCR input, ground truth or model output.
The saved predictions of the 94 training runs contain text of third-party corpora, so they are withheld. This package… See the full description on the dataset page: https://huggingface.co/datasets/minchau/OCRSynth-evaluation-artifacts. |
| [foliokestrel/dutch-newspaper-ocr-lines](https://huggingface.co/datasets/foliokestrel/dutch-newspaper-ocr-lines) | 2026-12-30 | text-recognition | candidate | 
	
		
	
	
		Dutch newspaper OCR lines with page images
	

Search 168,170 lines from 482 issues of two seventeenth-century newspapers, compare three readings of each line and crop the printed words from 984 page images. The text tables load independently of the images. Download just the pages you need.
Search online · Download the offline browser edition (ZIP, 29.3 MB)
On 9 February 1677 in Haarlem, a search for de Ruyter misses this line in the archive OCR. A second OCR model recovers the name… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/dutch-newspaper-ocr-lines. |
| [flopti-official/document-extraction-ocr-llm-costs-dec-2026](https://huggingface.co/datasets/flopti-official/document-extraction-ocr-llm-costs-dec-2026) | 2026-12-30 | text-recognition | candidate | 
	
		
	
	
		PDF, Invoice and Contract Extraction LLM Costs (December 2026)
	

Synthetic monthly cost-planning dataset for high-volume PDF, invoice, and contract extraction. This is a calculated cost comparison, not a measured accuracy or latency benchmark.

	
		
	
	
		Files
	


monthly_costs.csv: calculated monthly LLM costs by model and volume (main data file).
extraction_routing.json: illustrative configuration or schema template.
invoice_extraction.schema.json: illustrative configuration or… See the full description on the dataset page: https://huggingface.co/datasets/flopti-official/document-extraction-ocr-llm-costs-dec-2026. |
| [eiru-labs/guarani-synth-ocr-bench](https://huggingface.co/datasets/eiru-labs/guarani-synth-ocr-bench) | 2026-12-30 | formula-recognition, text-recognition | candidate | 
	
		
	
	
		Guarani Synth OCR Bench
	

Synthetic OCR and document-layout benchmark for Paraguayan Guarani and Jopara: 4700 images with exact text, boxes, reading order, tables and forms.

⚠️ Todas las imágenes son sintéticas. Ninguna página es un documento real escaneado o fotografiado: las páginas, los formularios, las tablas, los chats y el desgaste (escaneo, fotocopia, foto) se generaron por programa.

Qué es real: los textos de base, que vienen de Wikipedia, corpus públicos y tuits… See the full description on the dataset page: https://huggingface.co/datasets/eiru-labs/guarani-synth-ocr-bench. |
| [Asmadiya100/ai-surya-ocr-sft](https://huggingface.co/datasets/Asmadiya100/ai-surya-ocr-sft) | 2026-12-30 | text-recognition | candidate | — |
| [Asmadiya100/ai-surya-ocr-rlhf](https://huggingface.co/datasets/Asmadiya100/ai-surya-ocr-rlhf) | 2026-12-30 | text-recognition | candidate | — |
| [Asmadiya100/ai-surya-ocr-2-sft](https://huggingface.co/datasets/Asmadiya100/ai-surya-ocr-2-sft) | 2026-12-30 | text-recognition | candidate | — |
| [Asmadiya100/ai-surya-ocr-2-rlhf](https://huggingface.co/datasets/Asmadiya100/ai-surya-ocr-2-rlhf) | 2026-12-30 | text-recognition | candidate | — |
| [todo1999/drawing-ocr-synth-z2c-v39s-1500](https://huggingface.co/datasets/todo1999/drawing-ocr-synth-z2c-v39s-1500) | 2026-12-29 | text-recognition | candidate | 
	
		
	
	
		drawing-ocr-synth-z2c-v39s-1500 — 合成の機械図面 1,500 枚（複雑な形・大きな用紙・斜めの字、部品は Zero-To-CAD だけ）
	

機械図面の項目（寸法・公差・幾何公差・粗さ・面取り・データム・注記・表など）の検出と読みを学ぶための、合成の図面です。実在の図面は一切含みません。

生成器 v39（部品を 2〜5 個つないで穴の並び・ポケット・長穴・切り欠き・段を足した複雑な形）に、斜め（±10〜80°）の項目を 1 枚に 3〜8 個足したもの
compose 1,000 枚（seed 26200、普通の用紙、1 枚 約 61 項目）＋ big 500 枚（seed 26300、大きな用紙に断面・詳細図・書き込みをぎっしり、1 枚 約 190 項目）
項目 156,935 個、うち斜め 7,714 個
部品: Zero-To-CAD-100k の train から 3,000 個（Apache-2.0）。フォントは OFL・DejaVu


	
		
	
	
		中身
	

images.tar… See the full description on the dataset page: https://huggingface.co/datasets/todo1999/drawing-ocr-synth-z2c-v39s-1500. |
| [phonsobon/khmer-plate-ocr-test](https://huggingface.co/datasets/phonsobon/khmer-plate-ocr-test) | 2026-12-29 | text-recognition | candidate | 
	
		
	
	
		Khmer license plate OCR
	

Synthetic pictures of Cambodian license plates with their exact text. The numbers are random and the pictures are drawn by a program, not taken of real vehicles.

	
		
Column
Meaning


		
image_full, text_full
the full plate and all its text


image_khmer, text_khmer
only the Khmer text


image_number, text_number
only the number


image_english, text_english
only the English text


image_other, text_other
the code of plates without Khmer, such as OI… See the full description on the dataset page: https://huggingface.co/datasets/phonsobon/khmer-plate-ocr-test. |
| [phonsobon/khmer-plate-ocr](https://huggingface.co/datasets/phonsobon/khmer-plate-ocr) | 2026-12-29 | text-recognition | candidate | 
	
		
	
	
		Khmer license plate OCR
	

Synthetic pictures of Cambodian license plates with their exact text. The numbers are random and the pictures are drawn by a program, not taken of real vehicles.

	
		
Column
Meaning


		
image_full, text_full
the full plate and all its text


image_khmer, text_khmer
only the Khmer text


image_number, text_number
only the number


image_english, text_english
only the English text


image_other, text_other
the code of plates without Khmer, such as OI… See the full description on the dataset page: https://huggingface.co/datasets/phonsobon/khmer-plate-ocr. |
| [pappu001/texsprint-latex-ocr-158k](https://huggingface.co/datasets/pappu001/texsprint-latex-ocr-158k) | 2026-12-29 | text-recognition | candidate | — |
| [Meddies/meddies-ocr-filling](https://huggingface.co/datasets/Meddies/meddies-ocr-filling) | 2026-12-29 | text-recognition | candidate | — |
| [loay/bhl-impact-gt-pg-ocr-v2](https://huggingface.co/datasets/loay/bhl-impact-gt-pg-ocr-v2) | 2026-12-29 | text-recognition | candidate | 
	
		
	
	
		finebooks/bhl-impact-gt — PG-OCR Multilingual v1 (v2.1.0) Results
	


Unofficial preview run (local pure-CPU inference across all 2,165 pages of finebooks/bhl-impact-gt, scored with the frozen finebooks/bhl-ocr-eval scorer: norm=2026-11-30a, scorer=3.0, jiwer==4.0.0, fair default strip_furniture=False). Not an official Hugging Face Jobs submission to the leaderboard. Previous v2.0.0 results (CER 0.0313) remain archived at Git tag v2.0.0.

Full-page pure-CPU ONNX OCR transcriptions… See the full description on the dataset page: https://huggingface.co/datasets/loay/bhl-impact-gt-pg-ocr-v2. |
| [frohrweck/bavarian-peasant-revolt-1705-ocr](https://huggingface.co/datasets/frohrweck/bavarian-peasant-revolt-1705-ocr) | 2026-12-29 | text-recognition | candidate | 
	
		
	
	
		Bavarian Peasant Revolt 1705/06 Complete 3-Part Acts OCR & Bilingual Edition (Riezler & Wallmenich, 1912–1915) (v1.0)
	

Complete 3-part historical source edition OCR, bilingual EN+DE translations, and historical actor-place social graph of the 1705/06 Bavarian Peasant Revolt against Habsburg occupation (zero raw images)

Permanent Zenodo DOI: https://doi.org/10.5281/zenodo.25756368
Hugging Face Dataset: frohrweck/bavarian-peasant-revolt-1705-ocr
Dataset License: CC-BY-NC-SA-4.0… See the full description on the dataset page: https://huggingface.co/datasets/frohrweck/bavarian-peasant-revolt-1705-ocr. |
| [foliokestrel/amsterdamse-courant-1684-line-ocr](https://huggingface.co/datasets/foliokestrel/amsterdamse-courant-1684-line-ocr) | 2026-12-29 | text-recognition | candidate | 
	
		
	
	
		Read 1,850 newspaper lines from Amsterdam, 1684
	

Run a line recognizer on the supplied PNG crops and compare its output with the library transcription. The test set covers 16 scanned pages from all four 1684 Amsterdamse courant accessions in the source catalogue. Each row has a stable ID, the original line image, its reference text and two baseline readings.
Inspect the 2 August dateline. The city name is visible in the crop, and the neural model reads Umsterdaw. In the 8 March… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/amsterdamse-courant-1684-line-ocr. |
| [davidxu123689/synthetic-medical-ocr-samples](https://huggingface.co/datasets/davidxu123689/synthetic-medical-ocr-samples) | 2026-12-29 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Synthetic medical OCR samples: 12 pages with answer keys
	

12 synthetic medical pages for testing OCR and document extraction: lab reports, checkbox forms, handwritten notes and faxes. Each page comes as a PNG, a PDF with no text layer, and a JSON answer key for every field and table cell.
Every patient, clinic, date and value is invented, and each page says so in a banner across the top.
Previews and single-file downloads: https://extract.automedical.net/medical-ocr-dataset/… See the full description on the dataset page: https://huggingface.co/datasets/davidxu123689/synthetic-medical-ocr-samples. |
| [todo1999/drawing-ocr-synth-z2c-slant-1500](https://huggingface.co/datasets/todo1999/drawing-ocr-synth-z2c-slant-1500) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		drawing-ocr-synth-z2c-slant-1500 — 合成の機械図面 1,500 枚（部品は Zero-To-CAD だけ、斜めの字有り）
	

機械図面の項目の検出と読みを学ぶための、合成の図面です。plain と同じ図面に、斜め（±10〜80°）の項目を 1 枚に 2〜8 個足しました。
項目 56,925 個、うち斜め 8,080 個（寸法公差 2,730・面取り 1,670・表面粗さ 1,172・データム 688・寸法 627・幾何公差 411・ほか）。

斜めの寸法は寸法線に沿わせ、半径・面取り・角度・直径は斜めの引出線に沿わせる。表面粗さ・データム・幾何公差・面取りは、斜めの外形線と一緒に回して描く
公差付きの面取り（C1±0.2 など）の種類は chamfer


	
		
	
	
		中身
	

images.tar          図面の画像 1,500 枚（images/<束>/<id>.jpg）。展開して使う
det_train.jsonl     検出の学習 1,450 枚。1 行 1 枚: image, W, H… See the full description on the dataset page: https://huggingface.co/datasets/todo1999/drawing-ocr-synth-z2c-slant-1500. |
| [todo1999/drawing-ocr-synth-z2c-plain-1500](https://huggingface.co/datasets/todo1999/drawing-ocr-synth-z2c-plain-1500) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		drawing-ocr-synth-z2c-plain-1500 — 合成の機械図面 1,500 枚（部品は Zero-To-CAD だけ、斜めの字無し）
	

機械図面の項目（寸法・公差・幾何公差・粗さ・注記・表など）の検出と読みを学ぶための、合成の図面です。字の向きは 0°・90° だけ。
項目 48,845 個。

	
		
	
	
		中身
	

images.tar          図面の画像 1,500 枚（images/<束>/<id>.jpg）。展開して使う
det_train.jsonl     検出の学習 1,450 枚。1 行 1 枚: image, W, H, boxes（[x0, y0, x1, y1, cls]、画素、cls 0 = 項目・1 = 表）、obbs（boxes と同じ並び。この束は全部、軸の枠の 4 隅・angle 0）
det_val.jsonl       検出の確かめ 50 枚（同じ形）
read_train.jsonl    読みの学習。1 行 1 切り出し: images, crops（[x0, y0… See the full description on the dataset page: https://huggingface.co/datasets/todo1999/drawing-ocr-synth-z2c-plain-1500. |
| [pedrolenonn/aquarela-pii-ocr-pt-br](https://huggingface.co/datasets/pedrolenonn/aquarela-pii-ocr-pt-br) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Aquarela PII + OCR
	

104.860 pedidos · 91.331 textos distintos · 119.397 anotações · 12 categorias
O Aquarela reúne exemplos de treino em português brasileiro para localizar dados pessoais e sensíveis. As categorias fixas são nome de pessoa e endereço. Para as outras dez, o pedido descreve o que extrair. O identificador serve para relacionar a resposta à pergunta. O original pode conter datas como contexto. Datas ficam fora dos alvos e das consultas de treino.
Esta edição… See the full description on the dataset page: https://huggingface.co/datasets/pedrolenonn/aquarela-pii-ocr-pt-br. |
| [OdiaGenAIOCR/odia-ocr-chatml-newspaper](https://huggingface.co/datasets/OdiaGenAIOCR/odia-ocr-chatml-newspaper) | 2026-12-28 | text-recognition | candidate | — |
| [Meddies/meddies-ocr-preview](https://huggingface.co/datasets/Meddies/meddies-ocr-preview) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		meddies-ocr-preview
	

Review sample of the synthetic layout OCR data: 427 pages from 400 samples of run synth100k
(shards 0, 30, 60 and 88 of the 89 finished). Not the training set.

	
		
Column
Content


		
image_boxes
the page with target boxes and labels drawn on it, for review only


image
the page as a model would see it, including scan effects


target_html
boxes on a 0-1000 grid with one of the 10 training labels


target_doclang
the same target in DocLang


	

Scan effects… See the full description on the dataset page: https://huggingface.co/datasets/Meddies/meddies-ocr-preview. |
| [foliokestrel/utrechtse-courant-ocr](https://huggingface.co/datasets/foliokestrel/utrechtse-courant-ocr) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Utrechtse courant, 1675–1698
	

Search 7,274 printed lines on 72 pages of Utrechtse courant. Each line pairs the original archive OCR with a fresh machine reading of the same rectangle and links to the original page. Download the offline word search · Browse the issue calendar
Open the downloaded HTML in a browser. Select 1676-07-31, enter Parijs, and search. Open page 4 and compare the print “maer van Parijs” with the readings. The exported hit includes the accession, page, line… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/utrechtse-courant-ocr. |
| [foliokestrel/opregte-leydse-courant-ocr](https://huggingface.co/datasets/foliokestrel/opregte-leydse-courant-ocr) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Opregte Leydse courant, 1698
	

Search 4,483 lines across the 26 pages of the 13 surviving issues listed under this title in the KB open archive. Every row pairs the archive OCR with a fresh machine reading of the same line rectangle. The issues run from 10 January to 11 August, with gaps. Download the offline word search · Issue calendar
Open the downloaded HTML and enter Amsterdam with All dates selected. Exact whole-word search returns 26 lines in the archive reading, 55 in the… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/opregte-leydse-courant-ocr. |
| [foliokestrel/haarlem-1679-newspaper-ocr](https://huggingface.co/datasets/foliokestrel/haarlem-1679-newspaper-ocr) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Haarlem newspapers, 1679
	

Search 4,317 lines from all 13 issues of the Oprechte Haerlemsche courant listed for 1679 in the KB open newspaper archive. The collection covers 26 pages, with seven issues in January, four in February, one in April and one in September. The calendar gives the holding institution and original pages for each issue. Open the calendar
Search both OCR readings for all 13 issues and the library transcript where available. Each date includes a printed line… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/haarlem-1679-newspaper-ocr. |
| [foliokestrel/haarlem-1678-newspaper-ocr](https://huggingface.co/datasets/foliokestrel/haarlem-1678-newspaper-ocr) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Haarlem newspapers, 1678
	

Search 26,850 lines printed on 156 pages of the Oprechte Haerlemsche courant. The KB open archive lists 78 issues for 1678. Each has two pages. It includes 76 issues from January through June and individual issues for 13 September and 8 November. The first 76 issues are held at The National Archives in Kew. The two later issues are held by the Russian State Archive of Ancient Acts in Moscow. Calendar with original pages
Download the offline word search.… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/haarlem-1678-newspaper-ocr. |
| [foliokestrel/haarlem-1677-newspaper-ocr](https://huggingface.co/datasets/foliokestrel/haarlem-1677-newspaper-ocr) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Haarlem newspaper OCR, 1677
	

Search 41,363 lines from all 120 issues of the Oprechte Haerlemsche courant listed for 1677 in the KB open newspaper archive. The 240 pages span 119 dates from 1677-01-02 to 1677-12-30. Each row records the archive OCR and a fresh reading of the same boxed line.
Download the offline word search. Try Amsterdam with all dates selected and exact-word matching. It occurs on 91 lines in the fresh OCR and 0 lines in the archive OCR. Toggle the fresh reading… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/haarlem-1677-newspaper-ocr. |
| [emgena/doc_ingest_scanned_ocr_empty_check_teaser](https://huggingface.co/datasets/emgena/doc_ingest_scanned_ocr_empty_check_teaser) | 2026-12-28 | text-recognition | candidate | 
	
		
	
	
		Document Ingestion Empty/Scanned-PDF Check Guard MCP (Open-Core Community Teaser)
	


Dual-Licensing Notice: This free Hugging Face teaser (server_free.py, max 5 scans, & 50-sample train.parquet) is licensed under CC-BY-NC-4.0 (non-commercial research & local evaluation only).
Commercial use, CI/CD SARIF integration (--scan --sarif --fail-on-critical), and the full 500-sample AST-mutated corpus + 30-incident knowledge_base.json require a commercial license (Stripe Checkout or B2B… See the full description on the dataset page: https://huggingface.co/datasets/emgena/doc_ingest_scanned_ocr_empty_check_teaser. |
| [Serialtechlab/dhivehi-ocr-strokes-synthetic](https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-strokes-synthetic) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Slashes, bars, ones and symbols for Dhivehi OCR (generated)
	

Generated lines for the marks that readers mix up: /, |, 1, I, l, #, codes and references, in Dhivehi and English text.
40,000 lines to train on, 1,500 kept apart as a test.
Everything here is generated by program. It holds no customer documents and no scans of real pages.

	
		
	
	
		Use
	

from datasets import load_dataset
ds = load_dataset("Serialtechlab/dhivehi-ocr-strokes-synthetic", split="train", streaming=True)… See the full description on the dataset page: https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-strokes-synthetic. |
| [Serialtechlab/dhivehi-ocr-printed-lines-synthetic](https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-printed-lines-synthetic) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Printed Dhivehi, Arabic and English lines (generated)
	

Generated lines of printed text in many Thaana, Arabic and Latin fonts, from clean documents to coloured, blurred and recompressed poster-like lines, with their exact text. style is a JSON string with the fonts, size and background of each line.
294,082 lines to train on.
Everything here is generated by program. It holds no customer documents and no scans of real pages.

	
		
	
	
		Use
	

from datasets import load_dataset
ds… See the full description on the dataset page: https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-printed-lines-synthetic. |
| [Serialtechlab/dhivehi-ocr-page-lines-synthetic](https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-page-lines-synthetic) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Lines cut from generated Dhivehi pages
	

Lines cut out of generated pages by a line detector, with their exact text. Unlike lines drawn alone they have what a real cut has: uneven margins, slivers of the lines above and below, table borders and slope. kind is the type of page.
101,005 lines to train on, 321 kept apart as a test.
Everything here is generated by program. It holds no customer documents and no scans of real pages.

	
		
	
	
		Use
	

from datasets import load_dataset… See the full description on the dataset page: https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-page-lines-synthetic. |
| [Serialtechlab/dhivehi-ocr-numbers-synthetic](https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-numbers-synthetic) | 2026-12-27 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Handwritten numbers for Dhivehi documents (generated)
	

Generated lines of handwritten and printed numbers as Maldivian documents write them: amounts, dates, times, phone numbers and columns of figures, alone and beside Dhivehi words.
60,000 lines to train on, 1,000 kept apart as a test.
Everything here is generated by program. It holds no customer documents and no scans of real pages.

	
		
	
	
		Use
	

from datasets import load_dataset
ds =… See the full description on the dataset page: https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-numbers-synthetic. |
| [Serialtechlab/dhivehi-ocr-handwriting-synthetic](https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-handwriting-synthetic) | 2026-12-27 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Dhivehi handwriting lines (generated)
	

Generated lines of handwritten Dhivehi with their exact text.
Letters were cut from a small set of real handwritten pages, checked one by one by a recognition model, and joined into new lines, with changes of pen width, slant and shape, on plain and ruled paper. Rare letters are drawn with handwriting-style fonts. No real page or real sentence of a writer is included.
100,000 lines to train on, 1,000 kept apart as a test.
Everything here is… See the full description on the dataset page: https://huggingface.co/datasets/Serialtechlab/dhivehi-ocr-handwriting-synthetic. |
| [phonsobon/uui-ocr-captcha](https://huggingface.co/datasets/phonsobon/uui-ocr-captcha) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		UUI-OCR CAPTCHA
	

Computer-generated CAPTCHA images with their text, for training OCR models.

id: image number
image: 160x60 grayscale PNG
text: the 6 characters in the image (A-Z without I, O, Q; digits without 1)

 |
| [MangaTranslate/manga-ocr-bench](https://huggingface.co/datasets/MangaTranslate/manga-ocr-bench) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Dataset Card for Manga-OCR-Bench (v3.1)
	


	
		
	
	
		Dataset Summary
	

Manga-OCR-Bench is a compact, copyright-free multilingual single-page evaluation dataset for manga, manhwa, manhua, and comic OCR pipelines, curated by MangaTranslate.com (mangatranslate.com) / Ficory LLC.

Dual License: The 24 benchmark images and manually verified annotations (dataset/) are dedicated to the Public Domain under CC0-1.0; the accompanying evaluator CLI and benchmark scripts are released under… See the full description on the dataset page: https://huggingface.co/datasets/MangaTranslate/manga-ocr-bench. |
| [foliokestrel/haarlem-1676-newspaper-ocr](https://huggingface.co/datasets/foliokestrel/haarlem-1676-newspaper-ocr) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Haarlem newspaper OCR, 1676
	

Compare two machine readings of 35,123 printed lines in the Oprechte Haerlemsche courant. The KB public-domain archive lists 102 issues under this exact title in 1676, dated 2 January through 29 December. The table covers all 204 listed pages. The 1675 companion corpus uses the same columns.
Search a name across both years, narrow it by month, and check the matching line in the original newspaper. Open the 1675–1676 Haarlem newspaper search.
The 1674… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/haarlem-1676-newspaper-ocr. |
| [foliokestrel/haarlem-1674-newspaper-ocr](https://huggingface.co/datasets/foliokestrel/haarlem-1674-newspaper-ocr) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Haarlem newspaper OCR, 1674
	

Search 17,341 lines from all 57 issues of the Oprechte Haerlemsche courant listed for 1674 in the KB open newspaper archive. Each line pairs the original archive OCR with a fresh machine reading of the same region and a link to the original page. These 114 pages span 41 issue dates in nine months. Multiple issue IDs can have the same date.
Compare Haarlem and Amsterdam on 40 shared dates. Download the HTML and open it locally. Choose an issue date to… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/haarlem-1674-newspaper-ocr. |
| [foliokestrel/amsterdamse-courant-ocr](https://huggingface.co/datasets/foliokestrel/amsterdamse-courant-ocr) | 2026-12-27 | text-recognition | candidate | 
	
		
	
	
		Amsterdamse courant OCR, 1674–1676
	

Compare archive OCR with a second machine reading on 57,569 printed lines from 179 issues of the Amsterdamse courant. Each line has both readings, an original page link and the archive rectangle when available. Coverage follows the exact title in the KB open newspaper archive.

	
		
Paired OCR configuration
Years
Issues
Pages
Lines


		
year_1674
1674
164
328
52,745


default
1675–1676
15
30
4,824


	

The archive lists issues in every month of… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/amsterdamse-courant-ocr. |
| [NealCaren/tx-ok-newspapers-ocr](https://huggingface.co/datasets/NealCaren/tx-ok-newspapers-ocr) | 2026-12-26 | text-recognition | candidate | — |
| [ashishshroti14/ocr-visual-double-bind-bench](https://huggingface.co/datasets/ashishshroti14/ocr-visual-double-bind-bench) | 2026-12-26 | text-recognition | candidate | 
	
		
	
	
		Intra-Visual OCR Double-Bind Benchmark (ocr-visual-double-bind-bench)
	

300 programmatic 448×448 visual-geometry scenes (Day-1 120 + Stage-2 180 with exact normalized OCR badge bounding boxes) and complete lossless FP16 telemetry across Qwen2.5-VL-3B-Instruct, Qwen3-VL-4B-Instruct, and SmolVLM2-2.2B-Instruct accompanying ashishshroti14/ocr-visual-double-bind.
 |
| [OdiaGenAIOCR/odia-ocr-chatml-wordlevel](https://huggingface.co/datasets/OdiaGenAIOCR/odia-ocr-chatml-wordlevel) | 2026-12-25 | text-recognition | candidate | — |
| [obuntu-os/obuntu-ui-ocr-v1](https://huggingface.co/datasets/obuntu-os/obuntu-ui-ocr-v1) | 2026-12-25 | text-recognition | candidate | 
	
		
	
	
		Obuntu UI OCR v1 (obuntu-os/obuntu-ui-ocr-v1)
	

8,100 clean, height-32 desktop UI text recognition crops extracted exclusively from throwaway headless Ubuntu GNOME VM screenshots and used alongside synthetic font rendering to train obuntu-os/obuntu-screen-vision-v2 (obuntu-ocr-rec-v2, 3.19 MB 7-bit QDQ INT8 CPU CRNN).

	
		
	
	
		Schema
	


image (Image): Grayscale PNG crop (height 32 px, variable width) embedded directly in Parquet (1.3 MB total).
text (string): Ground-truth UI… See the full description on the dataset page: https://huggingface.co/datasets/obuntu-os/obuntu-ui-ocr-v1. |
| [mshojaei77/Persian-Document-Understanding](https://huggingface.co/datasets/mshojaei77/Persian-Document-Understanding) | 2026-12-25 | formula-recognition, document-parsing, text-recognition | candidate | 
	
		
	
	
		Persian Document Understanding
	

Persian Document Understanding V3 is a multimodal dataset for semantic-aware, context-aware, source-grounded document parsing and extraction. Visual understanding, OCR, tables, formulas, financial reasoning, grounded QA, and failure detection support that primary objective. A transcription that loses a header, unit, condition, exception, or page relation is not a successful parse.

	
		
	
	
		V3 release summary
	

V3 contains only first-party… See the full description on the dataset page: https://huggingface.co/datasets/mshojaei77/Persian-Document-Understanding. |
| [kdeng03/mol-rep-ocr-v2](https://huggingface.co/datasets/kdeng03/mol-rep-ocr-v2) | 2026-12-25 | text-recognition | candidate | — |
| [eridgd/honmono-ocr-test](https://huggingface.co/datasets/eridgd/honmono-ocr-test) | 2026-12-25 | text-recognition | candidate | 
	
		
	
	
		honmono-ocr test set
	

Real Japanese text lines, each a cropped line image with its transcription. These are the lines behind the published
scores of the honmono-ocr v1 recognition models, and they work for testing any Japanese line recognizer.
Models: small and tiny. The code and a script
that scores them on these lines are on GitHub. The blog post
explains how the models were trained and compares them with other Japanese OCR.

	
		
config
lines
what it is


		
books (default)
14… See the full description on the dataset page: https://huggingface.co/datasets/eridgd/honmono-ocr-test. |
| [ybeach/hi-ocr-dataset](https://huggingface.co/datasets/ybeach/hi-ocr-dataset) | 2026-12-24 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		HI-OCR 日本史料の文字・花押・印章・行画像
	

手書き日本史料の文字認識と、花押・印章の識別を研究するための学習用画像集です。
東京大学史料編纂所のデータベースと公開史料画像をもとに、ybeach が画像を加工し、データセットを作成・公開しました。
This collection contains 561,745 training crops from Japanese historical manuscripts.
Select one of the four configurations below. All examples are in the training split.
The line images are automatically aligned fragments. They do not represent complete page transcriptions.
The dataset provides no independent test split.

	
		
構成
収録内容
件数
tar数
text… See the full description on the dataset page: https://huggingface.co/datasets/ybeach/hi-ocr-dataset. |
| [seegee3/unlimited-ocr-olmocr-bench-eval](https://huggingface.co/datasets/seegee3/unlimited-ocr-olmocr-bench-eval) | 2026-12-24 | text-recognition | candidate | — |
| [Sameer0313/uqab-11-ocr-stage2-pages-hard-mixed-ks-arab](https://huggingface.co/datasets/Sameer0313/uqab-11-ocr-stage2-pages-hard-mixed-ks-arab) | 2026-12-24 | text-recognition | candidate | 
	
		
	
	
		Kashmiri (ks-Arab) OCR Stage-2 Dataset
	

Companion dataset to Sameer0313/uqab-11-clean-ocr-260k-ks-arab, bringing the full Kashmiri OCR suite to 300,000 verified samples (894.1 MB, 21 ZSTD-compressed Parquet shards in Stage-2).

	
		
	
	
		Configs & Verified Quality Metrics (qc_report_stage2.json)
	


	
		
Config
Total Rows
Splits (train / val / test)
Size
Key Verified Checks


		
pages
10,000 (82,668 lines)
9,000 / 500 / 500
640.3 MB
880 checked: 0 decode err, 0 low contrast, 0… See the full description on the dataset page: https://huggingface.co/datasets/Sameer0313/uqab-11-ocr-stage2-pages-hard-mixed-ks-arab. |
| [Sameer0313/uqab-11-clean-ocr-260k-ks-arab](https://huggingface.co/datasets/Sameer0313/uqab-11-clean-ocr-260k-ks-arab) | 2026-12-24 | text-recognition | candidate | 
	
		
	
	
		Clean 260K Kashmiri (ks-Arab) OCR Line Dataset
	

A strictly quality-controlled, zero-defect line-level OCR dataset for Perso-Arabic Kashmiri (ks-Arab), built specifically to eliminate the defects found in existing open Kashmiri synthetic OCR datasets (empty/corrupt RGBA shadow masks, clipped text/diacritics, tofu boxes, missing ؠ U+0620, Arabic ي/ك contamination, and duplicate splits).

	
		
	
	
		Verified Quality Metrics (qc_report.json)
	


	
		
Metric
Value


		
Total rows
260… See the full description on the dataset page: https://huggingface.co/datasets/Sameer0313/uqab-11-clean-ocr-260k-ks-arab. |
| [litteraturbanken/fenrir-ocr-data](https://huggingface.co/datasets/litteraturbanken/fenrir-ocr-data) | 2026-12-24 | text-recognition | candidate | 
	
		
	
	
		Fenrir OCR data
	

Scanned pages of Swedish print from 1611 to 1945 with transcriptions, from Litteraturbanken and Umeå University Library. They were used to train and compare Fenrir OCR.

	
		

Pages
Works
Type


		
training
1,401
64
1,304 fraktur, 97 roman


benchmark
75
26
25 fraktur, 50 roman


	

No work or named author occurs in both parts. Please don't train on the benchmark.

	
		
	
	
		How reliable is the text?
	


Benchmark: starts from Litteraturbanken's proofread… See the full description on the dataset page: https://huggingface.co/datasets/litteraturbanken/fenrir-ocr-data. |
| [GiangLuu/historical-vietnamese-newspaper-ocr](https://huggingface.co/datasets/GiangLuu/historical-vietnamese-newspaper-ocr) | 2026-12-24 | text-recognition | candidate | 
	
		
	
	
		Historical Vietnamese Newspaper OCR
	

This collection pairs 50 historical Vietnamese newspaper page images with manually corrected Quốc Ngữ transcriptions. It supports page-level OCR evaluation and research on reading order, Vietnamese diacritics and historical spelling. Each row represents one selected page or one side of a scanned spread.

	
		
	
	
		Sources and selection
	

The project records identify two source collections. The links point to collection indexes. The issue… See the full description on the dataset page: https://huggingface.co/datasets/GiangLuu/historical-vietnamese-newspaper-ocr. |
| [Faadred/OCRSA-Models](https://huggingface.co/datasets/Faadred/OCRSA-Models) | 2026-12-24 | text-recognition | candidate | 
	
		
	
	
		OCRSA Models Hub (Faadred/OCRSA-Models)
	

Central GGUF model mirror for OCRSA — local, open-source Arabic, bilingual & multilingual document OCR for laptops, workstations, and AI agents.
OCRSA automatically checks datasets/Faadred/OCRSA-Models/models/<id>/ first and falls back to each model's upstream Hugging Face repo if a file is not mirrored here yet. Set OCRSA_MODELS_REPO=off to download exclusively from upstream repos.

	
		
	
	
		Directory Layout
	


	
		
Folder
Model
Size… See the full description on the dataset page: https://huggingface.co/datasets/Faadred/OCRSA-Models. |
| [beibeifeng/openchina-archival-tables-ocr](https://huggingface.co/datasets/beibeifeng/openchina-archival-tables-ocr) | 2026-12-24 | text-recognition | candidate | 
	
		
	
	
		OpenChina-Archival-Tables-OCR (v1)
	

OpenChina-Archival-Tables-OCR (v1) is an open-access, public-domain archival data-table OCR & arithmetic verification dataset digitizing 347 upright, lossless full-resolution Chinese & bilingual Chinese-English official statistical table scans (375 structured tables, 10,450 rows, 38,194 numeric cells) from 3 landmark 1915–1930 Republic of China official statistical yearbooks that previously existed online only as unsearchable scan PDFs.
Unlike… See the full description on the dataset page: https://huggingface.co/datasets/beibeifeng/openchina-archival-tables-ocr. |
| [zahidazam714/khowar-ocr-merged-dataset](https://huggingface.co/datasets/zahidazam714/khowar-ocr-merged-dataset) | 2026-12-23 | text-recognition | candidate | 
	
		
	
	
		Khowar OCR Dataset
	


	
		
	
	
		Overview
	

This is a Khowar OCR dataset for image-to-text recognition. It contains line-level
and page-crop images paired with Khowar transcriptions, together with the source
JSONL manifests, charset, and dataset metadata. The dataset is intended for OCR
model training, validation, and evaluation. The repository is private.

	
		
	
	
		Dataset contents
	

The original dataset contains 6,840 files totaling 187,724,722 bytes:

6,830 images under… See the full description on the dataset page: https://huggingface.co/datasets/zahidazam714/khowar-ocr-merged-dataset. |
| [tirjac/comparing-ocranon](https://huggingface.co/datasets/tirjac/comparing-ocranon) | 2026-12-23 | text-recognition | candidate | — |
| [sree1577/synthetic-lab-report-ocr-sample](https://huggingface.co/datasets/sree1577/synthetic-lab-report-ocr-sample) | 2026-12-23 | text-recognition | candidate | 
	
		
	
	
		GritWorks Diagnostics Lab Documents: synthetic document sample
	


Full sample pack free at GritWorks: this repo is a small preview. Get the complete Diagnostics lab reports pack (10 PDFs with expected values and boxes).

A free preview of the Diagnostics Lab Documents sample pack from GritWorks: a fictional diagnostics case from patient registration and lab requisition through physician authorization, specimen query and final lab report.
Each document comes as a clean PDF and a… See the full description on the dataset page: https://huggingface.co/datasets/sree1577/synthetic-lab-report-ocr-sample. |
| [Phillo26/ocr](https://huggingface.co/datasets/Phillo26/ocr) | 2026-12-23 | text-recognition | candidate | — |
| [ling99/OCRBench_v2_2](https://huggingface.co/datasets/ling99/OCRBench_v2_2) | 2026-12-23 | text-recognition | candidate | — |
| [habasm/amh-tig-typography-ocr](https://huggingface.co/datasets/habasm/amh-tig-typography-ocr) | 2026-12-23 | document-layout-analysis, text-recognition | candidate | 
	
		
	
	
		Amharic and Tigrinya Typography OCR
	

This synthetic dataset supports full-page OCR, layout analysis, text-line recognition, and typography prediction for Ethiopic-script documents. It focuses on Amharic and Tigrinya and includes a smaller Ge’ez manuscript-style subset. Page templates include magazine features, multi-column articles, sidebars, old-book chapters, and tables of contents.

	
		
	
	
		Release size and corpus
	

The completed run validated 15,000 logical pages, 30,000… See the full description on the dataset page: https://huggingface.co/datasets/habasm/amh-tig-typography-ocr. |
| [gtm08/khmer-ocr-results](https://huggingface.co/datasets/gtm08/khmer-ocr-results) | 2026-12-23 | text-recognition | candidate | 
	
		
	
	
		Khmer OCR leaderboard results
	

Scores behind the Khmer OCR leaderboard Space: one JSON file per tool in results/. Each file holds the
settings used (config) and the scores (results). Rows with config.row_kind == "variant" are tuned
settings or combinations of tools; the leaderboard shows them in an unranked tab.

	
		
	
	
		What is measured
	

Every tool gets a whole picture and must return lines of text with their boxes, the way someone would use
it. Pictures come from KHOB… See the full description on the dataset page: https://huggingface.co/datasets/gtm08/khmer-ocr-results. |
| [dronefreak/SmartDoc2015-OCR](https://huggingface.co/datasets/dronefreak/SmartDoc2015-OCR) | 2026-12-23 | text-recognition | candidate | — |
| [billingsmoore/tibetan-ocr-eval-outputs](https://huggingface.co/datasets/billingsmoore/tibetan-ocr-eval-outputs) | 2026-12-23 | text-recognition | candidate | 
	
		
	
	
		Tibetan OCR Evaluation Outputs
	

Recognizer outputs and reference transcriptions for the test sets of Moore and Lauren
(2026), arXiv:2611.21303. Checkpoints: Tibetan OCR collection.

	
		
	
	
		Splits and checkpoints
	

Each split is one training condition; its test set is 10% of the source pages, drawn with seed 42. Outputs are
from the seed-42 checkpoints linked here.

	
		
Split
Training data
Test lines
CRNN
Easter2.0
TrOCR-small
TrOCR-base
Qwen3-VL-2B


		
khyentsewangpo… See the full description on the dataset page: https://huggingface.co/datasets/billingsmoore/tibetan-ocr-eval-outputs. |
| [beibeifeng/openguji-rare-gazetteers-ocr](https://huggingface.co/datasets/beibeifeng/openguji-rare-gazetteers-ocr) | 2026-12-23 | text-recognition | candidate | 
	
		
	
	
		OpenGuji-Rare-Gazetteers-OCR (v3)
	

OpenGuji-Rare-Gazetteers-OCR (v3) is an open-access, public-domain archival digitization dataset rescuing 9 complete, un-digitized Ming & Qing rare Chinese local gazetteer manuscripts across 6 Chinese provinces (30 complete volumes, 5,176 lossless full-resolution half-page PNG scans, 824,082 Classical Chinese characters, plus 48 Ming woodblock & ink-wash cartographic/architectural map half-pages [24 complete double-page maps] including the… See the full description on the dataset page: https://huggingface.co/datasets/beibeifeng/openguji-rare-gazetteers-ocr. |
| [voidash/ocr-lake](https://huggingface.co/datasets/voidash/ocr-lake) | 2026-12-22 | text-recognition | candidate | 
	
		
	
	
		voidash/ocr-lake
	

The Nepal & Himalayan OCR and Document-Understanding Data Lake — a massive, diverse, rigorously structured, continuously growing Parquet (zstd, HF Image-compatible WebP bytes) lakehouse for Nepali and Himalayan scripts & documents.
Public, manually gated (gated="manual"). Access is restricted to approved researchers and team members.

	
		
	
	
		Design Principles
	


Compact WebP Images + Pixel-Aligned Layout Annotations — Zero Raw PDF Bloat: Every PDF is… See the full description on the dataset page: https://huggingface.co/datasets/voidash/ocr-lake. |
| [Sameer0313/uqab-11-synthetic-ocr-ks-arab](https://huggingface.co/datasets/Sameer0313/uqab-11-synthetic-ocr-ks-arab) | 2026-12-22 | text-recognition | candidate | 
	
		
	
	
		Uqab 1.1 Synthetic Perso-Arabic Kashmiri OCR (ks-Arab)
	

250 synthetic RTL line images + ground-truth manifest.jsonl generated from strictly pure Perso-Arabic Kashmiri (ks-Arab) sentences (Sameer0313/uqab-11-kashmiri-perso-arabic, 0 Devanagari and 0 Sharada characters) using Pillow with Raqm / HarfBuzz / FriBidi shaping.

	
		
	
	
		Important Font Note
	

This CPU-generated starter pack uses system Arabic-capable Naskh-style fonts (FreeSerif.ttf, FreeSerifBold.ttf… See the full description on the dataset page: https://huggingface.co/datasets/Sameer0313/uqab-11-synthetic-ocr-ks-arab. |
| [moshe-kraft/historical-hebrew-print-ocr](https://huggingface.co/datasets/moshe-kraft/historical-hebrew-print-ocr) | 2026-12-22 | text-recognition | candidate | 
	
		
	
	
		Historical Hebrew Print OCR Benchmark
	

31 scanned pages from 16 rabbinic books printed between 1794 and 1935, with proofread ground truth and the output of 29 vision-language and OCR models. 16 pages are in Rashi script and 15 in square script; 16 have two columns.
Leaderboard | Code

	
		
	
	
		Results
	


	
		
#
Model
Type
CER
CER, column-aligned
CER, Rashi script
CER, square script
Cost / 1K pages


		
1
Claude Opus 5.6 (low)
Commercial
0.14%
0.14%
0.13%
0.16%
$68.63


2… See the full description on the dataset page: https://huggingface.co/datasets/moshe-kraft/historical-hebrew-print-ocr. |
| [yuserabv/az-ocr-latin-scans](https://huggingface.co/datasets/yuserabv/az-ocr-latin-scans) | 2026-12-21 | formula-recognition, text-recognition | candidate | 
	
		
	
	
		Azerbaijani OCR benchmark, real scans (Latin)
	

206 real scanned pages of Azerbaijani books printed in the Latin alphabet, in two batches:

	
		
batch
pages
books
what


		
v1
78
3
the first set (details below)


v2
128
18
pages picked for layout variety: ruled and comparison tables (incl. aruz metre scansion), a name grid, dictionaries, an index, a table of contents, two-, three- and four-column encyclopedia pages with info boxes, forms, verse, music-notation and formula pages… See the full description on the dataset page: https://huggingface.co/datasets/yuserabv/az-ocr-latin-scans. |
| [yuserabv/az-ocr-cyrillic-scans](https://huggingface.co/datasets/yuserabv/az-ocr-cyrillic-scans) | 2026-12-21 | text-recognition | candidate | 
	
		
	
	
		Azerbaijani OCR benchmark, real scans (Cyrillic)
	

586 real scanned pages of Azerbaijani books printed in the Cyrillic alphabet, in two batches:

	
		
batch
pages
books
what


		
v1
110
22
the first set (details below)


v2
476
35
pages picked for layout variety: dictionaries and two-column glossaries, tables, tables of contents, verse, drama, footnote-heavy academic prose, bibliographies, title pages and covers, typewritten pages, pre-1958 orthography, Russian/Persian/Latin… See the full description on the dataset page: https://huggingface.co/datasets/yuserabv/az-ocr-cyrillic-scans. |
| [jiaowenjun/kxzd-ocr](https://huggingface.co/datasets/jiaowenjun/kxzd-ocr) | 2026-12-21 | text-recognition | candidate | 
	
		
	
	
		《康熙字典》武英殿本 OCR 数据集
	

数据版本 v0.0.2。各分集版本见对应的 manifest.json。
共 13 个分集，7,738 个页目，7,658 张原扫描图，6,824 份单页标注。
每个分集可以单独加载。每行对应一张扫描图，包含原书页码、转写文字、标注状态和标注路径。
数据适合古籍 OCR、版面分析、异体字研究、全文检索和数字化阅读。
查看器支持原图、排版正文、OCR 文本和标注图层联动。

左侧是原始扫描图，右侧是根据单页 JSON 绘制的标注层示意。实际使用请以仓库中的 JPG 和 JSON 为准。

	
		
分集
配置名
页目
原图
标注


		
子集
zi
783
774
471


丑集
chou
516
510
466


寅集
yin
486
480
430


卯集
mao
538
532
491


辰集
chen
550
544
498


巳集
si
582
576
535


午集
wu
726
720
674


未集
wei
680
674
628


申集
shen
552
546
502


酉集… See the full description on the dataset page: https://huggingface.co/datasets/jiaowenjun/kxzd-ocr. |
| [Jbed/pdf-ocr-markdown-bench](https://huggingface.co/datasets/Jbed/pdf-ocr-markdown-bench) | 2026-12-21 | text-recognition | candidate | 
	
		
	
	
		PDF & OCR to Clean Markdown Benchmark (Jbed/pdf-ocr-markdown-bench)
	

A multi-domain benchmark and supervised fine-tuning dataset pairing real-world PDF/OCR extraction corruptions—including genuine Markdown -> ReportLab PDF -> pypdf 1-column, 2-column, and table round-trips—with clean, structurally faithful GitHub-Flavored Markdown targets.

	
		
	
	
		Splits (Strictly Disjoint by Source doc_id)
	


	
		
Split
Examples
Purpose


		
train
4,000
Supervised fine-tuning & RPO-anchored… See the full description on the dataset page: https://huggingface.co/datasets/Jbed/pdf-ocr-markdown-bench. |
| [Excav8/usd-ocr-review](https://huggingface.co/datasets/Excav8/usd-ocr-review) | 2026-12-21 | text-recognition | candidate | 
	
		
	
	
		Which dollar amounts should go to review?
	

This crop says $7,731.08. Tesseract returned $7,731.68 with a word confidence of 95.76. Both strings pass a strict US amount parser.

This evaluation set contains 1,440 synthetic amount crops, the exact cent value for each one, independent OCR output and a reproducible review test. You can score an amount reader or examine the cost of rejecting questionable results.

	
		
	
	
		What the test found
	

The first rule accepts every result… See the full description on the dataset page: https://huggingface.co/datasets/Excav8/usd-ocr-review. |
| [aTunass/Xiaomi-OCR-0-vi-chatbot](https://huggingface.co/datasets/aTunass/Xiaomi-OCR-0-vi-chatbot) | 2026-12-21 | text-recognition | candidate | — |
| [arbo-team/plat-id-ocr-synth-30k](https://huggingface.co/datasets/arbo-team/plat-id-ocr-synth-30k) | 2026-12-21 | text-recognition | candidate | 
	
		
	
	
		plat-id-ocr-synth-30k
	

30,000 synthetic Indonesian license plate (TNKB) OCR images with domain randomization across all Indonesian plate variants: White (new private), Black (old private), Yellow (public/commercial), Red (government), and EV Blue Strip (horizontal bottom and vertical right-side).

Train: 29,500 images
Validation: 500 disjoint images
Labels: Clean license plate text only (e.g., B 1234 XYZ), excluding the bottom expiry date (MM · YY)
Augmentations: Embossed text… See the full description on the dataset page: https://huggingface.co/datasets/arbo-team/plat-id-ocr-synth-30k. |
| [arbo-team/jawa-ocr-synth-45k](https://huggingface.co/datasets/arbo-team/jawa-ocr-synth-45k) | 2026-12-21 | text-recognition | candidate | 
	
		
	
	
		jawa-ocr-synth-45k
	

Synthetic and real-augmented Unicode Javanese (Aksara Jawa) OCR dataset built for training lightweight PP-OCRv6 Small recognition models.

Splits: Deduplicated train and validation (val_v2) splits with Unicode Javanese text labels
Model: arbo-team/jawa-ppocrv6-small
Code & Live WASM Demo: ARBO-TEAM/jawa-ppocrv6-small

 |
| [yuserabv/az-ocr-latin-synthetic](https://huggingface.co/datasets/yuserabv/az-ocr-latin-synthetic) | 2026-12-20 | text-recognition | candidate | 
	
		
	
	
		Azerbaijani OCR benchmark, synthetic (Latin)
	

Synthetic OCR benchmark of Azerbaijani document images in the Latin alphabet:
700 page images, each with its exact text and a box for every line, word, table and table
cell.
Pages hold headings, paragraphs, bulleted and numbered lists, tables, info boxes and legal
articles with numbered clauses, in one or two columns, set in many fonts.
Real scanned book pages, labelled by reading each page, are in a separate dataset:… See the full description on the dataset page: https://huggingface.co/datasets/yuserabv/az-ocr-latin-synthetic. |
| [Radarbg/doc-table-ocr-mcp-probe-rescue](https://huggingface.co/datasets/Radarbg/doc-table-ocr-mcp-probe-rescue) | 2026-12-20 | text-recognition | candidate | 
	
		
	
	
		Radar Document, Table & PDF/OCR MCP Probe-Rescue Kit (24/7 agent pollers)
	

Building an autonomous document-processing, OCR, table-extraction, spreadsheet-cleanup or
catalog/SEO agent that calls Radar's high-probe MCP tools? These are the top unpaid high-probe
document/table/OCR tools from Radar's API catalog (2026-12-20), with live-verified underscore
/mcp tool names, real outputs, and a quota-rescue handler for HTTP-200 result.isError=true
denials.

	
		
	
	
		Try it live (no… See the full description on the dataset page: https://huggingface.co/datasets/Radarbg/doc-table-ocr-mcp-probe-rescue. |
| [mojtabazarrrreh/industrial-seven-segment-ocr](https://huggingface.co/datasets/mojtabazarrrreh/industrial-seven-segment-ocr) | 2026-12-20 | text-recognition | candidate | 
	
		
	
	
		Industrial Seven-Segment OCR
	

Reading numerical displays in real-world industrial environments.
   

	
		
	
	
		Overview
	

Industrial Seven-Segment OCR is an image-to-text dataset designed for recognizing numerical readings from seven-segment displays used in industrial equipment.
Unlike synthetic digit datasets, this collection focuses on real-world visual conditions encountered on factory floors, where differences in display appearance, illumination, viewing angle, image… See the full description on the dataset page: https://huggingface.co/datasets/mojtabazarrrreh/industrial-seven-segment-ocr. |
| [GenerateRealData/scanned-invoices-ocr](https://huggingface.co/datasets/GenerateRealData/scanned-invoices-ocr) | 2026-12-20 | text-recognition | candidate | 
	
		
	
	
		Scanned Invoices OCR Dataset with Ground Truth
	

Synthetic invoices as clean and scanned-looking pages, with the true value of every field and the box where it is printed.

Made with GenerateRealData. GenerateRealData makes realistic synthetic data of every kind for testing, demos and AI: SQL databases with many linked tables, NoSQL collections, knowledge graphs, time series, PDF and Word documents, AI-written text, and AI/ML training data with known truth. Describe what you need… See the full description on the dataset page: https://huggingface.co/datasets/GenerateRealData/scanned-invoices-ocr. |
| [Momin39/bangla-ocr-lines](https://huggingface.co/datasets/Momin39/bangla-ocr-lines) | 2026-12-19 | text-recognition | candidate | — |
| [DuckerMaster/Thai-OCR-Error](https://huggingface.co/datasets/DuckerMaster/Thai-OCR-Error) | 2026-12-19 | text-recognition | candidate | 
	
		
	
	
		Thai-OCR-Error: Authentic Thai OCR Error Restoration Dataset (4,000 Pairs)
	

Thai-OCR-Error is a curated dataset of 4,000 authentic Thai OCR error-correction line pairs, extracted and aligned from real scanned document images in typhoon-ai/ThaiOCRBench using the iapp/OpenThai2.0-OCR-Text engine. It is specifically designed to train and benchmark byte-level and character-level models for Thai Post-OCR Error Restoration across four high-value enterprise domains: Government, Finance… See the full description on the dataset page: https://huggingface.co/datasets/DuckerMaster/Thai-OCR-Error. |
| [marcorizzoml/document-ocr-image-text-v2](https://huggingface.co/datasets/marcorizzoml/document-ocr-image-text-v2) | 2026-12-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Image Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/marcorizzoml/document-ocr-image-text-v2. |
| [Dnnguyen99/document-ocr-dataset](https://huggingface.co/datasets/Dnnguyen99/document-ocr-dataset) | 2026-12-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/Dnnguyen99/document-ocr-dataset. |
| [davanstrien/britannica-1st-3rd-ocr-1771-1797](https://huggingface.co/datasets/davanstrien/britannica-1st-3rd-ocr-1771-1797) | 2026-12-18 | text-recognition | candidate | 
	
		
	
	
		Encyclopædia Britannica — 1st (1771) & 3rd (1797) Editions OCR
	

Complete full-text and layout-grounded OCR of the 1st Edition (1771, 3 volumes, 2,724 pages) and 3rd Edition (1797, 18 volumes, 15,820 pages) of the Encyclopædia Britannica (18,544 pages, National Library of Scotland public-domain scans mirrored in biglam/britannica).
Produced on Hugging Face Jobs with uv-scripts/ocr/paddleocr-vl-1.8-saturate.py (PaddlePaddle/PaddleOCR-VL-1.8 + PaddlePaddle/PP-DocLayoutV4 on… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/britannica-1st-3rd-ocr-1771-1797. |
| [alvin-yamad/dissertation-document-ocr](https://huggingface.co/datasets/alvin-yamad/dissertation-document-ocr) | 2026-12-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Audio Video inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/alvin-yamad/dissertation-document-ocr. |
| [V4ldeLund/Faroese-Modern-Print-OCR](https://huggingface.co/datasets/V4ldeLund/Faroese-Modern-Print-OCR) | 2026-12-17 | text-recognition | candidate | 
	
		
	
	
		Faroese Modern Print OCR
	

The test set pairs 24 full-page images with Faroese transcriptions. It covers three body pages from each of eight articles in Fróðskaparrit, volumes 71 (2025) and 72 (2026).
Each row has a page ID (id), a 300 dpi page image (image) and its transcription (text). For example, frit-901-p98 is printed page 98 of article 901. Transcriptions include the running header, body text and page number.
from datasets import load_dataset

pages =… See the full description on the dataset page: https://huggingface.co/datasets/V4ldeLund/Faroese-Modern-Print-OCR. |
| [V4ldeLund/Faroese-Historical-Print-OCR](https://huggingface.co/datasets/V4ldeLund/Faroese-Historical-Print-OCR) | 2026-12-17 | text-recognition | candidate | 
	
		
	
	
		Faroese Historical Print OCR
	

The test set pairs 23 full-page scans with Faroese transcriptions. It covers 19 pages of Dúgvan (1941) and four pages of Várskot (1904).
Each row has a page ID (id), a scan (image) and its transcription (text). The text follows the printed spelling, including headings, page numbers and line-end hyphens. Read the left column first on pages with two columns.
from datasets import load_dataset

pages =… See the full description on the dataset page: https://huggingface.co/datasets/V4ldeLund/Faroese-Historical-Print-OCR. |
| [htoomyattun/burvision-burmese-ocr-lines-2m](https://huggingface.co/datasets/htoomyattun/burvision-burmese-ocr-lines-2m) | 2026-12-17 | text-recognition | candidate | 
	
		
	
	
		BurVision Synthetic Burmese + English OCR Lines (2M) — by Htoo Myat Tun (htoomyattun)
	

A synthetic Burmese (Myanmar Unicode) + English text-line dataset designed to look like real scanned and phone-photographed Burmese book pages and filled-in forms.

Format: 8-bit grayscale line images (48 px height, width ≤ 960 px), NFC Myanmar Unicode labels (no Zawgyi), stored as Parquet shards (6.92 GB total, avg 3.32 KB/image).
Realism: Aged paper, ink bleed/erosion, mirrored back-page… See the full description on the dataset page: https://huggingface.co/datasets/htoomyattun/burvision-burmese-ocr-lines-2m. |
| [docling-project/doclang-synth-ocr](https://huggingface.co/datasets/docling-project/doclang-synth-ocr) | 2026-12-17 | text-recognition | candidate | 
	
		
	
	
		SYNTH-OCR (DocLang)
	

This conversion of PleIAs/SYNTH-OCR
contains 104,973 pages in the original train split.
Each row contains a DocLang 0.12 document in dclg, its original page
image as a Hugging Face Image in image, and the source metadata and
annotation columns, including page_id. Locations are normalized to a
512 × 512 grid using the source image dimensions. Text regions store geometry
at block level, with a quad fitted to their source lines when possible. Matched
headings… See the full description on the dataset page: https://huggingface.co/datasets/docling-project/doclang-synth-ocr. |
| [Spbcruz99/document-ocr-audio-video-mini](https://huggingface.co/datasets/Spbcruz99/document-ocr-audio-video-mini) | 2026-12-16 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Audio Video metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Spbcruz99/document-ocr-audio-video-mini. |
| [knowledge-education-research-datasets/Korean-University-and-Campus-Document-Understanding-Dataset](https://huggingface.co/datasets/knowledge-education-research-datasets/Korean-University-and-Campus-Document-Understanding-Dataset) | 2026-12-16 | document-parsing | candidate | 
	
		
	
	
		Korean University and Campus Document Understanding Dataset
	

This dataset covers Korean university and campus documents, including course notices, registration instructions, scholarship announcements, dormitory rules, exam schedules, and club recruitment materials. It contains 4862 records and has a file size of 0.41 GB, with JSON entries pairing source documents and questions with structured answers and evidence-based explanations. It supports training and evaluation for campus… See the full description on the dataset page: https://huggingface.co/datasets/knowledge-education-research-datasets/Korean-University-and-Campus-Document-Understanding-Dataset. |
| [knowledge-education-research-datasets/German-University-Web-Document-Understanding-and-QA-Dataset](https://huggingface.co/datasets/knowledge-education-research-datasets/German-University-Web-Document-Understanding-and-QA-Dataset) | 2026-12-16 | document-vqa, document-parsing | candidate | 
	
		
	
	
		German University Web Document Understanding and QA Dataset
	

This dataset contains German university webpage text covering course descriptions, application guidance, examination regulations, and international student guides, paired with tasks for eligibility assessment, deadline extraction, procedural explanation, and document question answering. It comprises 5,818 records and has a file size of 0.25 GB. Focused on academic German reading scenarios common among advanced learners… See the full description on the dataset page: https://huggingface.co/datasets/knowledge-education-research-datasets/German-University-Web-Document-Understanding-and-QA-Dataset. |
| [BDRC/tibetan-ocr-synthetic-v6](https://huggingface.co/datasets/BDRC/tibetan-ocr-synthetic-v6) | 2026-12-16 | text-recognition | candidate | 
	
		
	
	
		Tibetan OCR synthetic pages, version 6 (BECSynthetic_06)
	

39,889 synthetic Tibetan page images with page-level transcriptions, created by the Buddhist Digital
Resource Center (BDRC) for the BDRC Etext Corpus project. Text comes from the
OpenPecha BoCorpus; fonts and rendering code are in
the OpenPecha Tibetan Fonts repository. Version 5 is
BDRC/tibetan-ocr-synthetic.
Licence: CC0 1.0.

	
		
	
	
		Splits
	

Splits are by font: each of the 165 fonts appears in only one split.… See the full description on the dataset page: https://huggingface.co/datasets/BDRC/tibetan-ocr-synthetic-v6. |
| [Mavigal/rag3-ocr-data](https://huggingface.co/datasets/Mavigal/rag3-ocr-data) | 2026-12-15 | text-recognition | candidate | — |
| [emgena/ocr_table_cell_reading_order_sort_guard_teaser](https://huggingface.co/datasets/emgena/ocr_table_cell_reading_order_sort_guard_teaser) | 2026-12-15 | text-recognition | candidate | 
	
		
	
	
		OCR Document Table-Cell Reading-Order Guard MCP (Open-Core Community Teaser)
	


Dual-Licensing Notice: This free Hugging Face teaser (server_free.py, max 5 scans, & 50-sample train.parquet) is licensed under CC-BY-NC-4.0 (non-commercial research & local evaluation only).
Commercial use, CI/CD SARIF integration (--scan --sarif --fail-on-critical), and the full 500-sample AST-mutated corpus + 30-incident knowledge_base.json require a commercial license.

👉 Upgrade to Pro (20% Off… See the full description on the dataset page: https://huggingface.co/datasets/emgena/ocr_table_cell_reading_order_sort_guard_teaser. |
| [Asmadiya100/surya-ocr-2-ocr-paragraphs-sft](https://huggingface.co/datasets/Asmadiya100/surya-ocr-2-ocr-paragraphs-sft) | 2026-12-15 | text-recognition | candidate | — |
| [Asmadiya100/surya-ocr-2-ocr-paragraphs-rlhf](https://huggingface.co/datasets/Asmadiya100/surya-ocr-2-ocr-paragraphs-rlhf) | 2026-12-15 | text-recognition | candidate | — |
| [sttBalan/tamil_synthetic_ocr](https://huggingface.co/datasets/sttBalan/tamil_synthetic_ocr) | 2026-12-14 | text-recognition | candidate | 
	
		
	
	
		Tamil Text Image Dataset
	

This dataset contains images of Tamil text generated from 6 different fonts:

Hind_Madurai
Noto_Serif_Tamil
Kavivanar
Noto_Sans_Tamil
Pavanam
Anek_Tamil


	
		
	
	
		Dataset Description
	

The dataset consists of images of Tamil text, with each image containing a single line of Tamil text. The text is derived from Opus OpenSubtitles. The images were generated using a variety of popular Tamil fonts to enhance diversity for tasks like OCR.
Paper:… See the full description on the dataset page: https://huggingface.co/datasets/sttBalan/tamil_synthetic_ocr. |
| [duc130406cp/fin-ocrfix-data](https://huggingface.co/datasets/duc130406cp/fin-ocrfix-data) | 2026-12-14 | text-recognition | candidate | 
	
		
	
	
		fin-ocrfix data
	

Dữ liệu của dự án fin-ocrfix: hậu xử lý lỗi OCR cho báo cáo tài chính tiếng Việt và tiếng Anh. Thư mục data/ giữ đúng bố cục của repo, evaluation/ chứa dự đoán của lượt đánh giá chính thức.

	
		
Cấu hình
Tập
Số dòng
Nội dung


		
ocr_train
train, valtrain
207.066, 34.419
Cặp (dòng OCR, dòng gốc) để huấn luyện


ocr_eval
validation, test, test_extra
1.200, 3.000, 2.100
Tập đánh giá sửa lỗi OCR, nhiễu nặng và nhẹ; test_extra là báo cáo của các công ty khác, bổ… See the full description on the dataset page: https://huggingface.co/datasets/duc130406cp/fin-ocrfix-data. |
| [nepalgetonline/nepali-ocr-bills-40](https://huggingface.co/datasets/nepalgetonline/nepali-ocr-bills-40) | 2026-12-13 | text-recognition | candidate | 
	
		
	
	
		Nepali OCR Bills & Documents 40 (nepalgetonline/nepali-ocr-bills-40)
	

Apache-2.0 · 40 Synthetic Nepali Document Pages · Markdown + IRD VAT JSON Ground Truth · Built in Pokhara by Nepal Get Online Pvt. Ltd.
nepali-ocr-bills-40 is the exact 40-page synthetic evaluation split used to benchmark Devanagari + bilingual Nepali document OCR and structured IRD VAT receipt extraction across four everyday Nepal business document types:

	
		
Document Type
Pages
Ground Truth Included… See the full description on the dataset page: https://huggingface.co/datasets/nepalgetonline/nepali-ocr-bills-40. |
| [Lucasgitguy-co/Ultimate-OCR-6-Synthetic](https://huggingface.co/datasets/Lucasgitguy-co/Ultimate-OCR-6-Synthetic) | 2026-12-13 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Ultimate-OCR-6 Synthetic
	

This collection contains 2,084 original rendered images with literal and spelling-corrected text. It covers Dutch, English, mixed sentences, arithmetic, invoices, symbols, crossed words and simulated noise. All names, examples and numbers were generated from templates. There are no photographs or personal corrections. Use it for OCR pipeline checks and spelling experiments. Scores on these images cannot establish accuracy on real handwriting.… See the full description on the dataset page: https://huggingface.co/datasets/Lucasgitguy-co/Ultimate-OCR-6-Synthetic. |
| [foliokestrel/haarlem-1675-newspaper-ocr](https://huggingface.co/datasets/foliokestrel/haarlem-1675-newspaper-ocr) | 2026-12-13 | text-recognition | candidate | 
	
		
	
	
		Haarlem newspaper OCR, 1675
	

Search or compare two machine readings of 50,187 lines from the Oprechte Haerlemsche courant. The corpus covers all 147 issues and 298 physical pages listed for this title and year in the KB open newspaper archive. Each line links to its source page. For a search box, month filter and offline copy, open the Haarlem edition.
To check a search result against the print, open the October line containing versch. Choose Show printed line to inspect its… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/haarlem-1675-newspaper-ocr. |
| [vedraval/task3-invoice-ocr-demo](https://huggingface.co/datasets/vedraval/task3-invoice-ocr-demo) | 2026-12-12 | document-vqa, text-recognition | candidate | 
	
		
	
	
		Task3 Invoice OCR Demo
	

Local Gradio demo for Donut document-question-answering model naver-clova-ix/donut-base-finetuned-docvqa.
Upload a synthetic invoice image, ask total amount, invoice date, or supplier, and model answers in browser UI.
Run locally: pip install -r requirements.txt, then python3 app.py, then open http://127.0.0.1:7860
Hugging Face Gradio Space requires PRO paid plan, so this repo hosts Space-ready code and sample invoices as a free Dataset repo.
Tested with… See the full description on the dataset page: https://huggingface.co/datasets/vedraval/task3-invoice-ocr-demo. |
| [KordAI/thai-ocr-synthetic](https://huggingface.co/datasets/KordAI/thai-ocr-synthetic) | 2026-12-12 | text-recognition | candidate | — |
| [vedraval/invoice-ocr-donut-eval](https://huggingface.co/datasets/vedraval/invoice-ocr-donut-eval) | 2026-12-11 | document-vqa, text-recognition | candidate | 
	
		
	
	
		Invoice OCR Evaluation with Donut, Invoices 11 to 20
	

Model: navel-clova-ix/donut-base-fintuned-docvqa
Dataset: Synthetic Spanish invoices from Kaggle, used invoices 11 to 20
Method: Asked 3 questions per invoice, total amount, invoice date, supplier. Saved 30 answers to output/result_11_20.csv.
Check: Compared total_amount answers to ground_truth_11_20.csv
Accuracy: 9 out of 10 total_amount answers to ground_truth_11_20.csv.
Failure example: invoice_015 total amount was 38474.62… See the full description on the dataset page: https://huggingface.co/datasets/vedraval/invoice-ocr-donut-eval. |
| [twmht/tw-ocr-pipeline-bench](https://huggingface.co/datasets/twmht/tw-ocr-pipeline-bench) | 2026-12-11 | document-layout-analysis, text-recognition | candidate | 
	
		
	
	
		tw-ocr-pipeline-bench
	

A Traditional Chinese OCR benchmark for document pipelines, not just recognisers. Pages look like
what an office actually scans: reports with phone chat screenshots pasted in, photos of signboards,
copies of certificates, official letters sent by fax, tables photographed on a desk. Each page is a PDF,
some born-digital (with a text layer) and some image-only, so a pipeline's routing, layout detection and
cropping are tested together with the OCR model.… See the full description on the dataset page: https://huggingface.co/datasets/twmht/tw-ocr-pipeline-bench. |
| [Nary-ocr/nary-synth](https://huggingface.co/datasets/Nary-ocr/nary-synth) | 2026-12-11 | text-recognition | candidate | 
	
		
	
	
		Nary Synth: Synthetic Khmer Text-Line Images for OCR
	

Nary Synth is a synthetic dataset of 1,504,000 single-line Khmer text images with exact UTF-8
transcriptions. Each image is one printed line of text, 48 px tall and greyscale, decoded as RGB, with
its label and rendering metadata.
It is meant for training small, CPU-friendly Khmer OCR (text-recognition) models, for example
CRNN/CTC or small encoder–decoder recognisers that read a cropped text line. It does not contain
page… See the full description on the dataset page: https://huggingface.co/datasets/Nary-ocr/nary-synth. |
| [kgeorgii/wikisource-slavic-ocr](https://huggingface.co/datasets/kgeorgii/wikisource-slavic-ocr) | 2026-12-11 | text-recognition | candidate | 
	
		
	
	
		Wikisource pages in Slavic languages
	

Page scans in Slavic languages with their proofread Wikisource transcriptions, built for the White Circle Halo
competition (ft-mistral track) to train and test OCR that keeps each language's own letters and the page's spelling.
The adapter trained on it is kgeorgii/Mistral-Small-4-Slavic-OCR-LoRA.

	
		
	
	
		Contents
	


	
		
Config
Split
Pages
Languages


		
sft
train
1,984
be, cs, hr, pl, ru, ru-old (pre-1918 Russian), sl, sr, uk


sft… See the full description on the dataset page: https://huggingface.co/datasets/kgeorgii/wikisource-slavic-ocr. |
| [Jiayou124/halo-ft-nemotron-newspaper-ocr-data](https://huggingface.co/datasets/Jiayou124/halo-ft-nemotron-newspaper-ocr-data) | 2026-12-11 | text-recognition | candidate | 
	
		
	
	
		Nemotron An Gaodhal OCR correction data
	

Made for the White Circle Halo Competition. Submission code
The base model is nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16 at revision dfaf35de3e30f1867dd8dbc38a7fc9fb52d3914f. Pinned base model
The source is An Gaodhal OCR Correction by ancatmara, distributed under CC BY-SA 4.0. The preparation filters overlapping lines and formats the raw OCR and corrected text as chat examples. The prepared data remains under CC BY-SA 4.0. Pinned An Gaodhal… See the full description on the dataset page: https://huggingface.co/datasets/Jiayou124/halo-ft-nemotron-newspaper-ocr-data. |
| [AstroAadi/ocr_funsd_50](https://huggingface.co/datasets/AstroAadi/ocr_funsd_50) | 2026-12-11 | text-recognition | candidate | — |
| [Zaideus/Raumania_OCR_AugmentedDataset](https://huggingface.co/datasets/Zaideus/Raumania_OCR_AugmentedDataset) | 2026-12-10 | text-recognition | candidate | 
	
		
	
	
		VLM OCR 2026 - Part 1
	

Dataset package version: v1. See manifest.json for split counts, provenance, image size ranges, and parquet checksums.

	
		
	
	
		Public-data attribution
	

If public-source rows are included, retain their required attribution. CORD is licensed CC-BY-4.0 and requires attribution; SROIE is MIT and requires its license notice. Check the original dataset terms and include the appropriate source credits before redistribution.
The parquet files preserve the… See the full description on the dataset page: https://huggingface.co/datasets/Zaideus/Raumania_OCR_AugmentedDataset. |
| [ntnu-speech-ai/pts_ocr](https://huggingface.co/datasets/ntnu-speech-ai/pts_ocr) | 2026-12-10 | text-recognition | candidate | 
	
		
	
	
		pts_ocr
	

公視節目字幕的華語、台語漢字平行語料，純文字，共 168,436 筆，來自約 966 支影片。

備註（2026-12-10）：其中 39 支影片是《這是台灣款》，與 taiwanstyle 重複，已從本資料集移除 40,210 筆（208,646 → 168,436 筆），這些內容請改用 taiwanstyle。


	
		
項目
說明


		
Source
公視節目 OCR 整理


Format
華語／台語漢字


Quality
Gold standard


Status
Public (Gated)


	


	
		
	
	
		欄位
	


	
		
欄位
說明


		
id
pts_ocr_影片代號_句次，句次是該影片在原始檔中的順序


mandarin
華語


HAN
台語漢字，部分外來詞以台羅書寫


	

{
  "id": "pts_ocr_d02b-RYvWSY_00001",
  "mandarin": "當時從彰化平原這裡出產的米",
  "HAN": "彼个時陣佇咧彰化平原遮出產的米"
}… See the full description on the dataset page: https://huggingface.co/datasets/ntnu-speech-ai/pts_ocr. |
| [Mwelsherbiny/ocr-dataset](https://huggingface.co/datasets/Mwelsherbiny/ocr-dataset) | 2026-12-10 | text-recognition | candidate | — |
| [gia3or/vlm-ocr-v3-32domains](https://huggingface.co/datasets/gia3or/vlm-ocr-v3-32domains) | 2026-12-10 | text-recognition | candidate | — |
| [gia3or/vlm-ocr-extra-30domains](https://huggingface.co/datasets/gia3or/vlm-ocr-extra-30domains) | 2026-12-10 | text-recognition | candidate | — |
| [Anhabc123/vlm-ocr-synth-v2](https://huggingface.co/datasets/Anhabc123/vlm-ocr-synth-v2) | 2026-12-10 | text-recognition | candidate | — |
| [vishnujha/tirhuta-mithilakshar-historical-ocr](https://huggingface.co/datasets/vishnujha/tirhuta-mithilakshar-historical-ocr) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		Tirhuta (Mithilakshar) Synthetic Archival OCR Dataset & Locked Historical Benchmark
	

Open-source archival training dataset and locked real-manuscript evaluation benchmark for word- and line-level Optical Character Recognition of historical Tirhuta (Mithilakshar) manuscripts—the traditional script of the Maithili language.

	
		
	
	
		Dataset Configurations
	


historical_benchmark (Locked Real Manuscript Evaluation, N = 98 crops across 6 plates):
adapt (N = 24): Few-shot… See the full description on the dataset page: https://huggingface.co/datasets/vishnujha/tirhuta-mithilakshar-historical-ocr. |
| [viai957/us-federal-fiscal-ocr](https://huggingface.co/datasets/viai957/us-federal-fiscal-ocr) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		US Treasury Bulletin Scans, 1939-1995
	

Page images of the US Treasury Bulletin (a monthly, later quarterly, statistical publication of the US Department of the Treasury), re-rendered from Internet Archive scans, with the Internet Archive's own OCR lines
and a second, independent machine-OCR label set (PaddleOCR PP-OCRv6) with line polygons and confidences. Document-disjoint splits by year block, with an explicit exclusion of the OfficeQA benchmark documents.
This repository is… See the full description on the dataset page: https://huggingface.co/datasets/viai957/us-federal-fiscal-ocr. |
| [rare-token/mmdocir-ocr](https://huggingface.co/datasets/rare-token/mmdocir-ocr) | 2026-12-08 | text-recognition | candidate | — |
| [PleIAs/SYNTH-OCR](https://huggingface.co/datasets/PleIAs/SYNTH-OCR) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		SYNTH-OCR
	

SYNTH-OCR is a synthetic pretraining dataset for document processing comprising 104,973 pages generated from SYNTH, Pleias commercial product for designing synthetic data.
SYNTH-OCR relies on generalized backtranslation: ground truth is known by construction, being initially created by a text generator through a set of conditional seeds. It includes a generated page, several core features and a training target in JSON covering both general document structure and… See the full description on the dataset page: https://huggingface.co/datasets/PleIAs/SYNTH-OCR. |
| [mad-dog/ocr-sample-dataset](https://huggingface.co/datasets/mad-dog/ocr-sample-dataset) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		Sample Dataset
	


	
		
	
	
		Description
	

A sample dataset created to explore dataset hosting on Hugging Face.

	
		
	
	
		Format
	

CSV

	
		
	
	
		Intended Use
	

Learning and experimentation with dataset loading and processing.

	
		
	
	
		Data Source
	

Locally generated sample data.

	
		
	
	
		Limitations
	

This is a demonstration dataset, not a benchmark dataset.
 |
| [kkaurreyansh/project-document-ocr](https://huggingface.co/datasets/kkaurreyansh/project-document-ocr) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Text Tabular records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/kkaurreyansh/project-document-ocr. |
| [khh0106/middle-eval-OCRBench](https://huggingface.co/datasets/khh0106/middle-eval-OCRBench) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		middle-eval-OCRBench
	

1000 records in default / test.
Source: echo840/OCRBench
at revision 92a54bd1384387c178d5a07140a2d85e0a3d12e1; source split contains 1000 records.
The Parquet file embeds the original image bytes. Native fields, native IDs,
answer order, choices and conversations are preserved. Additional fields:
sample_id, source_index, source_revision, images, image_sha256, num_images.
See manifest.json for source positions, selection order, feature schema,
record/image… See the full description on the dataset page: https://huggingface.co/datasets/khh0106/middle-eval-OCRBench. |
| [DattoResearch/retail-shelf-packaging-ocr-sample](https://huggingface.co/datasets/DattoResearch/retail-shelf-packaging-ocr-sample) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		Retail Shelf & Packaging Imagery (OCR-ready, CC0/CC-BY) — Sample (100 rows of 400)
	

Curated by Datto Data Warehouse · Commercial-safe (CC0 / Public Domain / CC-BY).

	
		
Field
Value


		
Full rows
400


Annotated items
0


Pack size
38.2 MB


Coord system
0–1000 normalized (origin top-left)


Full download
https://datto-warehouse.pages.dev/checkout.html?slug=retail-shelf-packaging-ocr


	


	
		
	
	
		Schema
	


	
		
Column
Type
Description


		
sample_id
string
Stable unique… See the full description on the dataset page: https://huggingface.co/datasets/DattoResearch/retail-shelf-packaging-ocr-sample. |
| [DattoResearch/invoice-receipt-document-parsing-sample](https://huggingface.co/datasets/DattoResearch/invoice-receipt-document-parsing-sample) | 2026-12-08 | document-parsing | candidate | 
	
		
	
	
		Invoice & Receipt Document Parsing (Grounded JSON) — Sample (100 rows of 400)
	

Curated by Datto Data Warehouse · Commercial-safe (MIT (template)).

	
		
Field
Value


		
Full rows
400


Annotated items
2,800


Pack size
8.6 MB


Coord system
0–1000 normalized (origin top-left)


Full download
https://datto-warehouse.pages.dev/checkout.html?slug=invoice-receipt-document-parsing


	


	
		
	
	
		Schema
	


	
		
Column
Type
Description


		
sample_id
string
Stable unique row id… See the full description on the dataset page: https://huggingface.co/datasets/DattoResearch/invoice-receipt-document-parsing-sample. |
| [DattoResearch/016-medical-lab-prescription-document-ocr-sample](https://huggingface.co/datasets/DattoResearch/016-medical-lab-prescription-document-ocr-sample) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		Medical Lab & Prescription Document OCR (Synthetic, Non-PII)
	

Sample: 100 of 4,020 rows. Full pack: 4,020 rows · 89.0 MB · catalog: medical-lab-prescription-document-ocr

	
		




		
Rows
4,020


Annotations
67,850


Pack size
89.0 MB


Task
document_parsing


Coordinates
0–1000 normalized (origin top-left)


License
MIT (synthetic templates)


Column count
17


	


	
		
	
	
		Splits (deterministic, group-safe)
	


	
		
split
rows
share


		
test
402
10.0%


train
3,216
80.0%… See the full description on the dataset page: https://huggingface.co/datasets/DattoResearch/016-medical-lab-prescription-document-ocr-sample. |
| [Arko007/zenyx-vis-ocrcrops](https://huggingface.co/datasets/Arko007/zenyx-vis-ocrcrops) | 2026-12-08 | text-recognition | candidate | 
	
		
	
	
		zenyx-vis-ocrcrops
	

Read the text in a cropped synthetic document block.
Schema: image, instruction, response, source, id. One image, one instruction and one response per row; every instruction and response is at most 372 tokens of the DeepSeek-V4 tokenizer (rows that did not fit were dropped, not truncated). Images are at most 1280 px on the long side. Rows: 8,552 (8,508 train, 44 validation = a hash-selected 0.5% of the same pool, not independent).
Block crops of… See the full description on the dataset page: https://huggingface.co/datasets/Arko007/zenyx-vis-ocrcrops. |
| [TilQazyna/Til-OCR-Books-Eval-KK-v1](https://huggingface.co/datasets/TilQazyna/Til-OCR-Books-Eval-KK-v1) | 2026-12-07 | text-recognition | candidate | 
	
		
	
	
		Til-OCR-Books-Eval-KK-v1
	

Small benchmark for OCR of Kazakh book pages by multimodal LLMs.

2 books, 10 pages each (book_1106063, book_1106087).
0-raw/ source page images, 1-eval/ evaluation page images, 3-gold/ gold transcriptions.
2-model_res/ outputs of gemma-4-26b-a4b-it, gemma-4-31b-it and qwen3-vl-8b-instruct.
evaluation_report.md CER/WER per page and model.
scripts/ OCR and scoring scripts (API key is read from OPENROUTER_API_KEY).

Page images are excerpts of third-party… See the full description on the dataset page: https://huggingface.co/datasets/TilQazyna/Til-OCR-Books-Eval-KK-v1. |
| [Structmint/scanned-pdf-and-receipt-ocr-benchmark](https://huggingface.co/datasets/Structmint/scanned-pdf-and-receipt-ocr-benchmark) | 2026-12-07 | text-recognition | candidate | Synthetic zero-PII OCR & hybrid PDF extraction benchmark covering skewed invoices, mixed digital+scanned schedules, 180-degree rotated scans, EXIF-rotated receipts, and noisy PNG manifests with ground-truth text and latency/accuracy baselines. |
| [oneiron-dev/ja-ocr-tech-tree](https://huggingface.co/datasets/oneiron-dev/ja-ocr-tech-tree) | 2026-12-06 | text-recognition | candidate | 



	
		
	
	
		Japanese Document and Receipt OCR Tech Tree
	

Built by Oneiron (oneiron-dev).
This dataset packages our reproducible, Apache-2.0 Japanese OCR benchmark tables, machine-readable results (benchmarks.json), and stdlib-only production router (ja_ocr_router.py), all measured on a single 24 GB RTX 4090 GPU using commercial-clean models and datasets.
Every measurement below comes verbatim from eval-backed runs JO-108c-qwen35-4b-ja-receipt-heldout and JO-110c-pillar3-2stage-heldout. We… See the full description on the dataset page: https://huggingface.co/datasets/oneiron-dev/ja-ocr-tech-tree. |
| [foliokestrel/finland-historical-press-ocr-lines](https://huggingface.co/datasets/foliokestrel/finland-historical-press-ocr-lines) | 2026-12-06 | text-recognition | candidate | 
	
		
	
	
		Finnish and Swedish historical press OCR lines
	

Inspect 4,609 lines of printed text from 27 Finnish and Swedish publications held by the National Library of Finland. Each row pairs a line image with its NewsEye source transcription and a reading from the bilingual OCR model. Use the images to review transcription differences, evaluate a line recognizer or trace a reading to the original digitized issue. Open the OCR model · Search the same pages by phrase
In this line from… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/finland-historical-press-ocr-lines. |
| [linzialessandro/math-ocr-data](https://huggingface.co/datasets/linzialessandro/math-ocr-data) | 2026-12-05 | formula-recognition, handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		math-ocr-data
	

Images of mathematical formulas paired with LaTeX, prepared for fine-tuning a
small vision-language model to transcribe handwritten and printed math. This
is the training and evaluation set of
linzialessandro/ml-learning.
The files are exactly what that repo's scripts/prepare_data.py produces.
The dataset viewer below is a 6-example preview (the same samples as the
GitHub README hero image). The full 105,078 examples are in the .tar
files at the repo root.
Overall… See the full description on the dataset page: https://huggingface.co/datasets/linzialessandro/math-ocr-data. |
| [tervel-ai/doc-12-uk-document-ocr-and-layout-benchmark](https://huggingface.co/datasets/tervel-ai/doc-12-uk-document-ocr-and-layout-benchmark) | 2026-12-04 | table-recognition, handwriting-recognition, text-recognition | candidate | 


	
		
	
	
		📄 UK document OCR & layout benchmark
	

     

50,000 documents with human-verified ground truth for evaluating document AI on UK documents, including hard cases such as handwriting, poor scans, complex tables and mixed languages.


	
		
	
	
		📊 At a glance
	


	
		
Metric
Value


		
Documents
50,000


Pages
~250k


Size
~85 GB


Tokens
~1.1B


Languages
15


Use
Eval only


	


	
		
	
	
		📦 What's inside
	


OCR transcriptions, layout boxes, section labels, table structures… See the full description on the dataset page: https://huggingface.co/datasets/tervel-ai/doc-12-uk-document-ocr-and-layout-benchmark. |
| [Rakksa12/Ocr_Dataset](https://huggingface.co/datasets/Rakksa12/Ocr_Dataset) | 2026-12-04 | text-recognition | candidate | 
	
		
	
	
		StudyDoc AI — Deduplicated Khmer & English OCR Dataset
	

A unified, strictly deduplicated single-line OCR dataset (73,443 unique lines) built for training and evaluating Khmer, English, French, and mixed-script text-line recognition models (such as KhmerCRNN).

	
		
	
	
		Splits (Zero Overlap / Zero Leakage)
	


	
		
Split
Unique Lines


		
train
61,866


validation
4,819


test
6,758


Total
73,443


	


	
		
	
	
		Credits, Original Authors & Licenses
	

This dataset combines… See the full description on the dataset page: https://huggingface.co/datasets/Rakksa12/Ocr_Dataset. |
| [Nexdata-kr/1586458-Pages-of-Document-OCR-and-Structured-Parsing-Data](https://huggingface.co/datasets/Nexdata-kr/1586458-Pages-of-Document-OCR-and-Structured-Parsing-Data) | 2026-12-04 | text-recognition | candidate | 
	
		
	
	
		Description
	

본 데이터셋은 중국어 교과서, 전자책, 교학 참고서, 학술지 및 제품 설명서 원문을 포함한 총 1,586,458페이지 규모의 대규모 문서 OCR 및 구조화 파싱 데이터셋입니다. 기본 파싱, 정밀 파싱, 고정밀 파싱 및 제품 설명서 원문으로 구성되어 있어 프로젝트의 요구 수준에 따라 다양한 문서 처리 학습에 활용할 수 있습니다.
데이터는 기본 파싱 1,466,168페이지, 정밀 파싱 15,289페이지, 고정밀 파싱 5,001페이지, 제품 설명서 원문 100,000페이지로 구성됩니다. 각 페이지에는 원본 PDF, 문서 이미지(PNG), OCR 어노테이션(JSON), 구조화 파싱 결과(Markdown)가 함께 제공됩니다.
OCR 어노테이션은 줄 단위의 경계 박스와 텍스트 전사 정보를 포함하며, Markdown 형식의 구조화 결과에는 제목, 본문, 이미지 링크뿐 아니라 표와 수식 정보도 포함됩니다. 수식은 LaTeX 또는 이미지 링크… See the full description on the dataset page: https://huggingface.co/datasets/Nexdata-kr/1586458-Pages-of-Document-OCR-and-Structured-Parsing-Data. |
| [danny2507/HoiThiKyThuatAI2026_VLM_OCR_golden_samples](https://huggingface.co/datasets/danny2507/HoiThiKyThuatAI2026_VLM_OCR_golden_samples) | 2026-12-04 | text-recognition | candidate | 
	
		
	
	
		Hội Thi Kỹ Thuật AI 2026 — 6 Golden Samples (VLM/OCR)
	

Bộ dữ liệu mẫu chính thức (3 ảnh × 2 phần thi = 6 mẫu) minh họa đầy đủ định dạng đầu vào/đầu ra và bộ quy tắc Hybrid Rulebook của cuộc thi VLM/OCR 2026.

Phần 1 (part1_schema_guided, 40%): Trích xuất theo schema_json động, trả về null nếu trường không có hoặc ô trống.
Phần 2 (part2_schema_induction, 60%): Tự dựng JSON Schema theo đúng hàm normalize_key(text) (viết thường, đ/Đ -> d, bỏ dấu tiếng Việt, ký tự đặc biệt/khoảng… See the full description on the dataset page: https://huggingface.co/datasets/danny2507/HoiThiKyThuatAI2026_VLM_OCR_golden_samples. |
| [Svngoku/Soma-1X-lite-Open-Africans-Books-OCR](https://huggingface.co/datasets/Svngoku/Soma-1X-lite-Open-Africans-Books-OCR) | 2026-12-03 | text-recognition | candidate | 
	
		
	
	
		Soma-1X-lite Open Africans Books OCR
	

Page-level OCR and layout extraction from the private open-africans-books
bucket, generated with AminiTech/Soma-1X-lite at revision 81caf45e77955860b9d83b24a01c04c88051566b through vLLM on Modal.
This snapshot contains 7,815 page records from
33 documents. Pages classified as empty are excluded.
Remaining status counts:

success: 7768
truncated: 47


	
		
	
	
		What this dataset contains
	

Each row is one rendered PDF page. The dataset… See the full description on the dataset page: https://huggingface.co/datasets/Svngoku/Soma-1X-lite-Open-Africans-Books-OCR. |
| [Reza2kn/persian-ocr-193-submissions](https://huggingface.co/datasets/Reza2kn/persian-ocr-193-submissions) | 2026-12-03 | text-recognition | candidate | 
	
		
	
	
		Persian OCR 193 · submissions
	

Every result on the Persian OCR 193 leaderboard that was graded by the Space: results/<name>.json holds the scores (overall and by category) and the submitter's notes, and predictions/<name>.jsonl holds the predictions that were graded, so anyone can re-score them with score.py from Reza2kn/persian-ocr-193.
 |
| [Reza2kn/persian-ocr-193](https://huggingface.co/datasets/Reza2kn/persian-ocr-193) | 2026-12-03 | text-recognition | candidate | 
	
		
	
	
		Persian OCR 193 · آزمون ۱۹۳
	

193 real-world Persian document crops with human-corrected transcriptions, for testing how well an OCR system
reads real documents: list items, paragraphs, section headings, page headers and footers, titles, equations,
captions, two tables and a figure. The crops come from 10 human-reviewed pages, so they cover several layouts,
fonts and scan qualities rather than a single synthetic style.
It works like an exam. Run your model on the 193 images… See the full description on the dataset page: https://huggingface.co/datasets/Reza2kn/persian-ocr-193. |
| [HoangHa/random-ocr-clean](https://huggingface.co/datasets/HoangHa/random-ocr-clean) | 2026-12-03 | text-recognition | candidate | — |
| [grantwilliams-ai/ocria-nano-1-table-fix](https://huggingface.co/datasets/grantwilliams-ai/ocria-nano-1-table-fix) | 2026-12-03 | text-recognition | candidate | 
	
		
	
	
		OCRia-nano-1 short table entries, before and after LiteParse 2.21.5
	

Table pages drawn by a script, their answer keys, and what LiteParse returned for every page with LlamaIndex's
OCRia-nano-1 reader, before and after the maintainer's fix in LiteParse 2.21.5 (December 2026).
Made by Graphometer (graphometer.ai), an independent home lab with no affiliation with LlamaIndex.
Article: https://graphometer.ai/ocria-nano-1-table-fix/

	
		
	
	
		What happened
	

With OCRia-nano-1… See the full description on the dataset page: https://huggingface.co/datasets/grantwilliams-ai/ocria-nano-1-table-fix. |
| [emgena/ocr_document_pii_redaction_masking_guard_teaser](https://huggingface.co/datasets/emgena/ocr_document_pii_redaction_masking_guard_teaser) | 2026-12-03 | text-recognition | candidate | 
	
		
	
	
		OCR Document Pipeline PII Bounding-Box Masking Guard MCP (Open-Core Community Teaser)
	


Dual-Licensing Notice: This free Hugging Face teaser (server_free.py, max 5 scans, & 50-sample train.parquet) is licensed under CC-BY-NC-4.0 (non-commercial research & local evaluation only).
Commercial use, CI/CD SARIF integration (--scan --sarif --fail-on-critical), and the full 500-sample AST-mutated corpus + 30-incident knowledge_base.json require a commercial license.

👉 Upgrade to Pro… See the full description on the dataset page: https://huggingface.co/datasets/emgena/ocr_document_pii_redaction_masking_guard_teaser. |
| [Y7-Labs/hakili-catmus-ocr-samples](https://huggingface.co/datasets/Y7-Labs/hakili-catmus-ocr-samples) | 2026-12-02 | text-recognition | candidate | 
	
		
	
	
		CATMuS archival OCR samples
	

Published as part of Hakili’s RS-001 evaluation.
Five unchanged archival line crops and transcriptions selected from the upstream test splits. This subset validates a research workflow. It does not represent page-level or Burkinabè performance.
Credit CATMuS and the original archives and transcription projects recorded in each metadata row. Consult the CATMuS Medieval and CATMuS Modern cards for contributor attribution and citations. Each row records… See the full description on the dataset page: https://huggingface.co/datasets/Y7-Labs/hakili-catmus-ocr-samples. |
| [ProtonPrat/ocr-eval-sets](https://huggingface.co/datasets/ProtonPrat/ocr-eval-sets) | 2026-12-02 | text-recognition | candidate | 
	
		
	
	
		OCR evaluation sets
	

Copies of public OCR test sets (scene text and documents), one uncompressed tar per set, so that an evaluation can be
repeated on exactly the same files. The files are unchanged copies of the stated sources. Where a source also has
training data, only the evaluation split is here. Each tar adds one file, <Set>/SOURCE.json, with the origin,
revision, licence statement and file counts.

	
		
	
	
		Access and licence
	


Access is given only for non-commercial… See the full description on the dataset page: https://huggingface.co/datasets/ProtonPrat/ocr-eval-sets. |
| [mormleapsovann/kscript-khmer-ocr](https://huggingface.co/datasets/mormleapsovann/kscript-khmer-ocr) | 2026-12-02 | text-recognition | candidate | 
	
		
	
	
		Khmer Character OCR Dataset
	

Published dataset: mormleapsovann/kscript-khmer-ocr
This dataset contains 12,800 labeled 64×64 PNG images for character-level Khmer OCR. It covers 32 Khmer characters with 400 images per character. Each example pairs one image with its UTF-8 text label.

	
		
	
	
		Dataset structure
	

The source annotations in this project are in datasets/labels.csv with columns:

	
		
Column
Type
Description


		
filename
string
Image filename under datasets/images/… See the full description on the dataset page: https://huggingface.co/datasets/mormleapsovann/kscript-khmer-ocr. |
| [HoangHa/random-ocr](https://huggingface.co/datasets/HoangHa/random-ocr) | 2026-12-02 | text-recognition | candidate | 
	
		
	
	
		random-ocr
	

Showcase output of the meddies-ocr synthetic document pipeline: pixel-exact
target_html labels (SyncTeX-derived bboxes) over diverse document genres,
languages, and degradation styles. See LINK.md for the full source catalog.

	
		
	
	
		Layout
	

data/ holds one folder per sample (sample_NNN_<kind>/):

page<N>.png — rendered page (may carry doc_augmentation degradations:
skew, folds, glare, stains, stamps, … — see augmentations in the manifest)
target.html /… See the full description on the dataset page: https://huggingface.co/datasets/HoangHa/random-ocr. |
| [freddyfanfan/ocr_test](https://huggingface.co/datasets/freddyfanfan/ocr_test) | 2026-12-02 | text-recognition | candidate | — |
| [Asmadiya100/surya-ocr-2-docvqa-rlhf](https://huggingface.co/datasets/Asmadiya100/surya-ocr-2-docvqa-rlhf) | 2026-12-02 | document-vqa, text-recognition | candidate | — |
| [yagmurtuncer/turkish-scene-text-ocr](https://huggingface.co/datasets/yagmurtuncer/turkish-scene-text-ocr) | 2026-12-01 | text-recognition | candidate | — |
| [tuan234681/printed-handwritten-ocr](https://huggingface.co/datasets/tuan234681/printed-handwritten-ocr) | 2026-12-01 | handwriting-recognition, text-recognition | candidate | — |
| [muhammad0-0hreden/Misraj-DocOCR__Xiaomi_OCR_0__t0_p1_knone](https://huggingface.co/datasets/muhammad0-0hreden/Misraj-DocOCR__Xiaomi_OCR_0__t0_p1_knone) | 2026-12-01 | text-recognition | candidate | — |
| [muhammad0-0hreden/Misraj-DocOCR__Unlimited_OCR__t0_p1_knone](https://huggingface.co/datasets/muhammad0-0hreden/Misraj-DocOCR__Unlimited_OCR__t0_p1_knone) | 2026-12-01 | text-recognition | candidate | — |
| [muhammad0-0hreden/Misraj-DocOCR__jina_ocr_v1__t0_p1_knone](https://huggingface.co/datasets/muhammad0-0hreden/Misraj-DocOCR__jina_ocr_v1__t0_p1_knone) | 2026-12-01 | text-recognition | candidate | — |
| [muhammad0-0hreden/Misraj-DocOCR__GLM_OCR__t0_p1e-05_k1](https://huggingface.co/datasets/muhammad0-0hreden/Misraj-DocOCR__GLM_OCR__t0_p1e-05_k1) | 2026-12-01 | text-recognition | candidate | — |
| [muhammad0-0hreden/Misraj-DocOCR__FireRed_OCR__t0_p1_knone](https://huggingface.co/datasets/muhammad0-0hreden/Misraj-DocOCR__FireRed_OCR__t0_p1_knone) | 2026-12-01 | text-recognition | candidate | — |
| [muhammad0-0hreden/Misraj-DocOCR__DeepSeek_OCR_2__t0_p1_knone](https://huggingface.co/datasets/muhammad0-0hreden/Misraj-DocOCR__DeepSeek_OCR_2__t0_p1_knone) | 2026-12-01 | text-recognition | candidate | — |
| [MarcoPerson/bnl-historical-newspaper-ocr](https://huggingface.co/datasets/MarcoPerson/bnl-historical-newspaper-ocr) | 2026-12-01 | text-recognition | candidate | 
	
		
	
	
		BnL Historical Newspaper OCR Datasets (Lines & Paragraphs)
	

Open OCR ground-truth datasets derived from the digitized historical newspapers of the Bibliothèque nationale du
Luxembourg (BnL), in Antiqua and Fraktur type, at line and paragraph level. They support the
experiments of the ICDAR 2026 paper A Benchmark of State-Space Models vs. Transformers and BiLSTM-Based Models for
Historical Newspaper OCR.
This is a copy of the Zenodo record, which is the reference:… See the full description on the dataset page: https://huggingface.co/datasets/MarcoPerson/bnl-historical-newspaper-ocr. |
| [LinerAI/Academic-OCR](https://huggingface.co/datasets/LinerAI/Academic-OCR) | 2026-12-01 | formula-recognition, text-recognition | candidate | 
	
		
	
	
		Academic-OCR
	

Academic-OCR is a sample of 1,000 open-license academic papers parsed into layout blocks and Markdown with PaddleOCR-VL.


	
		
	
	
		Quick Start
	

from datasets import load_dataset

ds = load_dataset("LinerAI/Academic-OCR", split="train")
paper = ds[0]

print(paper["title"], paper["license"], paper["doi"])
print(paper["markdown"][:1000])

# Tables (HTML) and display formulas (LaTeX) of the paper
tables = [b["text"] for b in paper["layout_blocks"] if b["label"] ==… See the full description on the dataset page: https://huggingface.co/datasets/LinerAI/Academic-OCR. |
| [JustANormalTinkerer/hayai-ocr-reports](https://huggingface.co/datasets/JustANormalTinkerer/hayai-ocr-reports) | 2026-12-01 | text-recognition | candidate | — |
| [gong0907/captcha-ocr-finetune-data](https://huggingface.co/datasets/gong0907/captcha-ocr-finetune-data) | 2026-12-01 | text-recognition | candidate | 
	
		
	
	
		CAPTCHA OCR fine-tuning data
	

This dataset repository contains the image and label files used for CAPTCHA OCR fine-tuning experiments.

	
		
	
	
		Contents
	

The files are organized under data/. Image files are paired with text label files according to the source experiment layout. A font file used by the synthetic-data pipeline is included where applicable.
One reviewed-data manifest used in the reported experiments contained 247 training samples, 22 validation samples, and 59… See the full description on the dataset page: https://huggingface.co/datasets/gong0907/captcha-ocr-finetune-data. |
| [foliokestrel/kb-impact-dutch-newspaper-ocr-lines](https://huggingface.co/datasets/foliokestrel/kb-impact-dutch-newspaper-ocr-lines) | 2026-12-01 | text-recognition | candidate | 
	
		
	
	
		Read a line from a historical Dutch newspaper
	

Train or evaluate a printed-line recognizer on 3,137 grayscale newspaper crops from the KB's IMPACT ground truth. Each crop has a manually corrected source transcription, a separate searchable transcription and a polygon locating the print on the original page. The source spans the seventeenth through nineteenth centuries. Headings, advertisements, signatures, dates and short notices occur frequently. The sample also includes text in… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/kb-impact-dutch-newspaper-ocr-lines. |
| [foliokestrel/kb-impact-dutch-book-ocr](https://huggingface.co/datasets/foliokestrel/kb-impact-dutch-book-ocr) | 2026-12-01 | text-recognition | candidate | 
	
		
	
	
		Read lines and paragraphs from early Dutch books
	

This dataset pairs grayscale book scans with transcriptions from the KB's IMPACT collection. Use training_lines to train a printed-line reader. Use evaluation_regions to measure single-line and paragraph recognition on different catalogue titles. The paragraph images include everything inside the original source polygon, including passages where a line detector can miss or merge lines.
from datasets import load_dataset

repo =… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/kb-impact-dutch-book-ocr. |
| [Asmadiya100/surya-ocr-2-docvqa-sft](https://huggingface.co/datasets/Asmadiya100/surya-ocr-2-docvqa-sft) | 2026-12-01 | document-vqa, text-recognition | candidate | — |
| [foliokestrel/swedish-newspaper-page-ocr](https://huggingface.co/datasets/foliokestrel/swedish-newspaper-page-ocr) | 2026-11-30 | text-recognition | candidate | 
	
		
	
	
		Searchable Swedish newspaper pages, 1871–1906
	

Search 56,695 machine-detected lines on 64 original scans from 26 Swedish newspaper titles. Every line has its native page coordinates and two machine readings. The original JPEGs are included individually, so a search result can take you straight to the printed text. A separate set of 780 source-transcribed regions measures how much each reader recovered when it saw the complete page. Source collection

	
		
	
	
		Find a line and… See the full description on the dataset page: https://huggingface.co/datasets/foliokestrel/swedish-newspaper-page-ocr. |
| [DatarrX/MyDoc-OCR](https://huggingface.co/datasets/DatarrX/MyDoc-OCR) | 2026-11-30 | text-recognition | candidate | — |
| [shbaydadaev/glm-ocr-t2-v2-dataset](https://huggingface.co/datasets/shbaydadaev/glm-ocr-t2-v2-dataset) | 2026-11-29 | text-recognition | candidate | 
	
		
	
	
		GLM-OCR T2 whole-page OCR dataset
	

This is the prepared ocr_t2_recognition_v1 dataset used to train and evaluate GLM-OCR T2 v2. It contains whole-page images and diplomatic Chaghatay (chg) and Persian (fa) text. It was derived from Qwen3.8-27B OCR whole-page v2 r4.

	
		
Split
Chaghatay
Persian
Total


		
Train
1,369
2,054
3,423


Validation
233
349
582


Test
131
196
327


Total
1,733
2,599
4,332


	

The train.json, validation.json, and test.json files use the ShareGPT format… See the full description on the dataset page: https://huggingface.co/datasets/shbaydadaev/glm-ocr-t2-v2-dataset. |
| [Rinfesyah/power-meter-ocr-pm5500](https://huggingface.co/datasets/Rinfesyah/power-meter-ocr-pm5500) | 2026-11-29 | text-recognition | candidate | 
	
		
	
	
		Power Meter OCR Dataset (Schneider Electric PowerLogic PM5500)
	


	
		
	
	
		Dataset Summary
	

Dataset ini berisi citra panel distribusi listrik dan layar digital power meter Schneider Electric PowerLogic PM5500 yang dikumpulkan untuk tugas pengenalan teks (Optical Character Recognition / OCR) dan pembacaan otomatis parameter kelistrikan pada panel industri.
Setiap foto menampilkan layar ringkasan (Summary) power meter beserta indikator lampu status (Pilot Lamp Status) dan label… See the full description on the dataset page: https://huggingface.co/datasets/Rinfesyah/power-meter-ocr-pm5500. |
| [ntrThanh05/vietnamese-license-plate-ocr-244](https://huggingface.co/datasets/ntrThanh05/vietnamese-license-plate-ocr-244) | 2026-11-29 | text-recognition | candidate | 
	
		
	
	
		Vietnamese License Plate OCR (244 images)
	

This dataset contains 244 cropped license plate images in JPG format and 244 matching Pascal VOC XML annotations. Each XML file has the same basename as its image. The <object><name> field contains the transcribed plate text; <bndbox> gives the plate bounding box in pixel coordinates.

	
		
	
	
		Access
	

This public dataset requires a Hugging Face access request. The owner reviews requests manually before files can be downloaded. In… See the full description on the dataset page: https://huggingface.co/datasets/ntrThanh05/vietnamese-license-plate-ocr-244. |
| [Pitaya1219/spark-vision-ocr-ja-en](https://huggingface.co/datasets/Pitaya1219/spark-vision-ocr-ja-en) | 2026-11-28 | text-recognition | candidate | 
	
		
	
	
		Spark vision OCR data (Japanese / English)
	

Training data used for the vision projector of Spark-X2.6-4B-vision-mmproj (v2), reduced to the parts that can be shared cleanly. Unofficial, not affiliated with XHToken or Google.
Most of it is synthetic: screens and documents written as HTML by a language model and rendered to images, with the visible text as the transcription target.

	
		
	
	
		Contents and licences
	


	
		
folder
what
rows
licence


		
docs/
rendered screens and… See the full description on the dataset page: https://huggingface.co/datasets/Pitaya1219/spark-vision-ocr-ja-en. |
| [datpq91/bctc-ocr-v1.0.3_2](https://huggingface.co/datasets/datpq91/bctc-ocr-v1.0.3_2) | 2026-11-28 | text-recognition | candidate | 
	
		
	
	
		Vietnamese financial-report OCR crops — v1.0.3_2
	

Reviewed crop images and exact labels, shared by the PP-OCRv6 and VietOCR experiments.
Train: 17005; validation: 2156; test: 2107.
The reference_v1 configuration is a separate historical test set of 574 crops.
It overlaps the current data and must never be added to training or used as an independent held-out test.
Each row embeds the original crop bytes, exact text, sample ID, company/document, page,
orientation, dimensions… See the full description on the dataset page: https://huggingface.co/datasets/datpq91/bctc-ocr-v1.0.3_2. |
| [Bdgle-stari/document-ocr-sensor-fusion](https://huggingface.co/datasets/Bdgle-stari/document-ocr-sensor-fusion) | 2026-11-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Bdgle-stari/document-ocr-sensor-fusion. |
| [shbaydadaev/ocr-chg-fa-dataset](https://huggingface.co/datasets/shbaydadaev/ocr-chg-fa-dataset) | 2026-11-27 | text-recognition | candidate | 
	
		
	
	
		Chagatai and Persian whole-page OCR dataset
	

This repository preserves the data snapshot used by the
OCR-chg-fa project: a balanced prepared
dataset, the larger source split manifests, and cached original manuscript
annotations. It supports page-image transcription into JSON with text,
language, and script.
The prepared dataset contains 4,334 page images across 3,423 training,
583 validation, and 328 test records. Chagatai is labeled chg, Persian fa,
and the script Arab. The… See the full description on the dataset page: https://huggingface.co/datasets/shbaydadaev/ocr-chg-fa-dataset. |
| [Rodr16020/text2latex-ocr-full](https://huggingface.co/datasets/Rodr16020/text2latex-ocr-full) | 2026-11-27 | text-recognition | candidate | — |
| [nicolemoore/document-ocr-pointcloud-text](https://huggingface.co/datasets/nicolemoore/document-ocr-pointcloud-text) | 2026-11-27 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.… See the full description on the dataset page: https://huggingface.co/datasets/nicolemoore/document-ocr-pointcloud-text. |
| [Mizanex/ocr-chg-fa-dataset](https://huggingface.co/datasets/Mizanex/ocr-chg-fa-dataset) | 2026-11-27 | text-recognition | candidate | 
	
		
	
	
		Chagatai and Persian whole-page OCR dataset
	

This repository preserves the data snapshot used by the
OCR-chg-fa project: a balanced prepared
dataset, the larger source split manifests, and cached original manuscript
annotations. It supports page-image transcription into JSON with text,
language, and script.
The prepared dataset contains 4,334 page images across 3,423 training,
583 validation, and 328 test records. Chagatai is labeled chg, Persian fa,
and the script Arab. The… See the full description on the dataset page: https://huggingface.co/datasets/Mizanex/ocr-chg-fa-dataset. |
| [hyperbots-inc/ocr-benchmark-open-models](https://huggingface.co/datasets/hyperbots-inc/ocr-benchmark-open-models) | 2026-11-27 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Hyperbots open OCR benchmark: outputs and scores
	

The raw outputs, scoring code and scores behind our write-up on 15 open OCR models, run on eight synthetic test sets built around the places where OCR breaks on finance documents: fine print, rotated and margin text, vendor names inside logos, handwriting, stamps, degraded scans, dense pages and layout parsing.
Everything here is enough to check or extend the numbers: every model's output for every page, the scorer, and a script… See the full description on the dataset page: https://huggingface.co/datasets/hyperbots-inc/ocr-benchmark-open-models. |
| [gyf111/degradation-aware-routing-ocr-results](https://huggingface.co/datasets/gyf111/degradation-aware-routing-ocr-results) | 2026-11-27 | text-recognition | candidate | 
	
		
	
	
		Hybrid VLM-OCR · CC-OCR external evaluation
	

Aggregate results from an independent implementation of Hallucination-aware Evaluation and Confidence-guided Selective Routing for Hybrid VLM-OCR. The evaluation covers 900 public CC-OCR test images (TotalText 300, InverseText 500, HierAgent 100). The paper's exact sample identities are unverified. Reproduction of the paper's internal Baseline and SHC experiments is pending author materials.

Five-system metrics include pooled, subset… See the full description on the dataset page: https://huggingface.co/datasets/gyf111/degradation-aware-routing-ocr-results. |
| [DreamGuestAI/hanji-classical-chinese-ocr](https://huggingface.co/datasets/DreamGuestAI/hanji-classical-chinese-ocr) | 2026-11-27 | text-recognition | candidate | 
	
		
	
	
		Hanji — East Asian classical Chinese OCR (sample)
	

Try it live (no signup, runs entirely in your browser):
https://dreamguestai-classical-chinese-ocr-search.static.hf.space
Search 928 pages across the 18 volumes, with traditional↔simplified normalisation —
傷寒 and 伤寒 return the same 108 pages, 脈經 and 脉经 the same 13.
No request leaves the page; the index is 1.1 MB of JS.
(China mirror: https://sgnzds-hanji-demo.ms.show)
OCR text of pre-1900 books written in classical Chinese:… See the full description on the dataset page: https://huggingface.co/datasets/DreamGuestAI/hanji-classical-chinese-ocr. |
| [treoa/turkic-ocr-generated-data](https://huggingface.co/datasets/treoa/turkic-ocr-generated-data) | 2026-11-26 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Turkic OCR generated data
	

Turkic OCR generated data: synthetic handwriting lines, typed lines, empty clutter crops and whole pages in ten Turkic language-script pairs (page generator pagesynth 0.3.0, round R5)
Images rendered by the project's page generator from real sentences with handwriting-style and print fonts; no real handwriting, no real printed page and no real photograph is in the package. Four kinds: hand (line crops of simulated handwriting), typed (line crops of… See the full description on the dataset page: https://huggingface.co/datasets/treoa/turkic-ocr-generated-data. |
| [Meddies/meddies-ocr-v1](https://huggingface.co/datasets/Meddies/meddies-ocr-v1) | 2026-11-26 | text-recognition | candidate | 
	
		
	
	
		meddies-ocr-v1
	

Synthetic document pages for OCR with layout. target_md holds grounded blocks, ![label](<loc_x0><loc_y0><loc_x1><loc_y1>) then the block content, boxes as left, top, right, bottom on a 0-500 grid (schema ocr-layout-md-v2-loc500).

	
		
Split
Rows


		
test
437


train
8,266


	

Page images are in images.zip, addressed by each row's image_path.
 |
| [knowledge-education-research-datasets/Virtual-Lab-Assessment-and-Feedback-Document-Understanding-Dataset](https://huggingface.co/datasets/knowledge-education-research-datasets/Virtual-Lab-Assessment-and-Feedback-Document-Understanding-Dataset) | 2026-11-26 | document-parsing | candidate | 
	
		
	
	
		Virtual Lab Assessment and Feedback Document Understanding Dataset
	

Designed for assessment in virtual laboratory education, this dataset contains 6,250 records and has a file size of 0.2 GB. Its web text covers scoring rules, operational checkpoints, lab report requirements, outcome criteria, and feedback explanations, organized into structured fields that connect assessment conditions with learner actions and feedback rationale. It supports training and evaluation of document… See the full description on the dataset page: https://huggingface.co/datasets/knowledge-education-research-datasets/Virtual-Lab-Assessment-and-Feedback-Document-Understanding-Dataset. |
| [Jenesuispasxwq/ocr-benchmark](https://huggingface.co/datasets/Jenesuispasxwq/ocr-benchmark) | 2026-11-26 | text-recognition | candidate | 
	
		
	
	
		OmniAI OCR Benchmark
	

A comprehensive benchmark that compares OCR and data extraction capabilities of different multimodal LLMs such as gpt-4o and gemini-2.0, evaluating both text and JSON extraction accuracy.
Benchmark Results (Feb 2025) | Source Code
 |
| [pndaza/surya-ocr-burmese-books](https://huggingface.co/datasets/pndaza/surya-ocr-burmese-books) | 2026-11-25 | text-recognition | candidate | 
	
		
	
	
		surya-ocr-burmese-books
	

495 pages of real scanned Burmese (Myanmar) religious books with manually reviewed ground truth: page text + layout blocks (label, bbox, tag, text) in surya-ocr high_accuracy_bbox format. Built to fine-tune and evaluate full-page OCR models on real Burmese print — the companion dataset of pndaza/surya-ocr-burmese-8bit-MLX.

	
		
	
	
		Splits
	


	
		
split
pages
contents


		
train
407
9 books — sermons, nissaya (Pāli gloss/commentary), Abhidhamma… See the full description on the dataset page: https://huggingface.co/datasets/pndaza/surya-ocr-burmese-books. |
| [lab-report-corpus](https://huggingface.co/datasets/lifefrom/lab-report-corpus) | 2026-11-25 | key-information-extraction, text-recognition, table-recognition | candidate | Synthetic laboratory reports with a computed answer key for OCR and key information extraction: 4,000 fictional reports (5,331 pages) in US, UK, German, Spanish, Romanian and French conventions and 14 page layouts, each as a born-digital PDF and as a clean scan, a noisy scan and a simulated phone photo. Every printed result has an answer row with value, unit, reference interval, flag and bounding boxes; 730 lines are marked for abstention. [Zenodo DOI](https://doi.org/10.5281/zenodo.24341108) · [lab-reading-bench](https://github.com/caraulani/lab-reading-bench). |
| [KokkakNiphon/hxh-ocr-pages](https://huggingface.co/datasets/KokkakNiphon/hxh-ocr-pages) | 2026-11-25 | text-recognition | candidate | 
	
		
	
	
		HxH OCR: synthetic pages for text-line detection
	

Generated manga pages, anime-style frames, documents, web pages and photo-style scenes with
lines of the Hunter × Hunter alphabet (ハンター文字), every line annotated with an exact
quadrilateral and its kana. These sets trained and tested the line detectors of
HxH OCR, to our knowledge the first OCR for the
script. Models: KokkakNiphon/hxh-ocr.
Demo: https://hxh-ocr.kokkakniphon.workers.dev
Every page is drawn by the project's Rust… See the full description on the dataset page: https://huggingface.co/datasets/KokkakNiphon/hxh-ocr-pages. |
| [KokkakNiphon/hxh-ocr-lines](https://huggingface.co/datasets/KokkakNiphon/hxh-ocr-lines) | 2026-11-25 | text-recognition | candidate | 
	
		
	
	
		HxH OCR: synthetic text lines
	

Generated images of single lines of the Hunter × Hunter alphabet (ハンター文字), each labelled
with its kana. These are the training sets of the line readers of
HxH OCR, to our knowledge the first OCR for the
script. Models: KokkakNiphon/hxh-ocr.
Demo: https://hxh-ocr.kokkakniphon.workers.dev
Every image is drawn by the project's generators from a vector tracing of the alphabet. None
comes from the manga, the anime or any other publication.… See the full description on the dataset page: https://huggingface.co/datasets/KokkakNiphon/hxh-ocr-lines. |
| [P-mod-open v0](https://huggingface.co/datasets/HeOCR/p-mod-open-v0) | 2026-11-24 | text-recognition | candidate | Benchmark for modern unpointed Hebrew OCR with 31 pages and 65 images. [Zenodo DOI](https://doi.org/10.5281/zenodo.24505278) · [Leaderboard](https://huggingface.co/spaces/HeOCR/hebrew-ocr-leaderboard) · [heocr-bench](https://github.com/HeOCR/heocr-bench). |
| [vinhpx/mixed-ocr](https://huggingface.co/datasets/vinhpx/mixed-ocr) | 2026-11-23 | text-recognition | candidate | — |
| [siba4442/odia-ocr-benchmark-50](https://huggingface.co/datasets/siba4442/odia-ocr-benchmark-50) | 2026-11-23 | text-recognition | candidate | 
	
		
	
	
		Odia OCR Benchmark — 50-row evaluation subset
	

The exact 50 rows (row_id 0–49) of OdiaGenAIOCR/odia_ocr_benchmark_data
used to benchmark 4 vision models (Gemini 2.5 Flash, GPT-4o, Pixtral Large, Qwen2.5-VL) for the
VisionSynth: Odia OCR Platform project (Odisha AI Hackathon 2026).
All credit for creating this data belongs to OdiaGenAIOCR. This is an unmodified subset,
re-published for exact reproducibility of our benchmark results.

	
		
	
	
		Source and license
	


Original… See the full description on the dataset page: https://huggingface.co/datasets/siba4442/odia-ocr-benchmark-50. |
| [pallaviranamale/scanned-images-dataset-for-ocr-and-vlm-finetuning](https://huggingface.co/datasets/pallaviranamale/scanned-images-dataset-for-ocr-and-vlm-finetuning) | 2026-11-23 | text-recognition | candidate | 
	
		
	
	
		Dataset Card for scanned_images_dataset
	


This is a FiftyOne dataset containing 3,482 scanned document images across 10 diverse document categories. Designed for OCR training and Vision-Language Model (VLM) fine-tuning, this dataset features real-world scanned documents with varied layouts, scanning quality, and document types.

	
		
	
	
		Installation
	

If you haven't already, install FiftyOne:
pip install -U fiftyone


	
		
	
	
		Usage
	

import fiftyone as fo
from… See the full description on the dataset page: https://huggingface.co/datasets/pallaviranamale/scanned-images-dataset-for-ocr-and-vlm-finetuning. |
| [ntrThanh05/vietnamese-math-exam-ocr](https://huggingface.co/datasets/ntrThanh05/vietnamese-math-exam-ocr) | 2026-11-22 | text-recognition | candidate | 
	
		
	
	
		Vietnamese Mathematics Examination OCR Dataset (ntrThanh05/vietnamese-math-exam-ocr)
	

Dataset gồm 30 đề thi Toán THPT Việt Nam với đúng 4 thành phần chuẩn hóa:

pdfs/: File PDF đề thi gốc (exam_XXXX.pdf)
md/: Nội dung OCR định dạng Markdown + LaTeX (exam_XXXX.md)
text/: Nội dung OCR văn bản thuần + LaTeX (exam_XXXX.txt)
metadata.csv: Bảng ánh xạ exam_id, pdf_path, md_path, txt_path, và pdf_url (URL tải PDF gốc)

 |
| [lubna888/synth-ocr-augmented](https://huggingface.co/datasets/lubna888/synth-ocr-augmented) | 2026-11-22 | text-recognition | candidate | — |
| [ItsCuzzz/OCR](https://huggingface.co/datasets/ItsCuzzz/OCR) | 2026-11-22 | text-recognition | candidate | — |
| [narawit16/thai-govern-test-ocr](https://huggingface.co/datasets/narawit16/thai-govern-test-ocr) | 2026-11-20 | document-layout-analysis, text-recognition | candidate | 
	
		
	
	
		Thai Government PDF OCR Test Benchmark (narawit16/thai-govern-test-ocr)
	

An evaluation benchmark of Thai government documents designed for OCR, layout analysis, and VLM document-parsing testing, with two complementary configs:

default: Broad cross-agency Thai open government PDFs from data.go.th (15 domain groups, 111 agencies, 200 DPI).

saraban_6types: Curated 6 official Thai Saraban correspondence types (ระเบียบสำนักนายกรัฐมนตรีว่าด้วยงานสารบรรณ) from dla.go.th & data.go.th… See the full description on the dataset page: https://huggingface.co/datasets/narawit16/thai-govern-test-ocr. |
| [Jasonnn13/aura-ocr-benchmark](https://huggingface.co/datasets/Jasonnn13/aura-ocr-benchmark) | 2026-11-20 | text-recognition | candidate | 
	
		
	
	
		AURA OCR Benchmark — Real5-OmniDocBench Illumination
	

This dataset holds the results of a two-stage document OCR pipeline run on the
illumination subset of Real5-OmniDocBench:

Stage 1, layout: the AURA page endpoint finds regions on each page.
Stage 2, OCR: AURA OCR reads each region, then the regions are assembled into Markdown.

The run was made on 2026-11-20. It uses worst-case concurrency settings, so the speed figures are an upper bound on cost.

	
		
	
	
		Results
	

1,354… See the full description on the dataset page: https://huggingface.co/datasets/Jasonnn13/aura-ocr-benchmark. |
| [eqsmirnov/document-ocr-corpus](https://huggingface.co/datasets/eqsmirnov/document-ocr-corpus) | 2026-11-20 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


loader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/eqsmirnov/document-ocr-corpus. |
| [dileepka/vanatvam-ocr-test](https://huggingface.co/datasets/dileepka/vanatvam-ocr-test) | 2026-11-20 | text-recognition | candidate | — |
| [chopraan/document-ocr-audio-text](https://huggingface.co/datasets/chopraan/document-ocr-audio-text) | 2026-11-20 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Audio Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/chopraan/document-ocr-audio-text. |
| [SalahALHaismawi/Arabic-OCR-benchmark-predictions](https://huggingface.co/datasets/SalahALHaismawi/Arabic-OCR-benchmark-predictions) | 2026-11-19 | text-recognition | candidate | 
	
		
	
	
		Arabic OCR benchmark predictions
	

Raw model outputs on KITAB-Bench (13 OCR sets) and
Misraj-DocOCR (400 pages), so anyone can check or rescore them.
Each .jsonl file holds one benchmark set, one {"id", "ref", "hyp"} object per line: the image id in the
benchmark, the benchmark's reference text and the model's output.
The outputs were produced and scored with the code in
nuqta-ocr/benchmarks (run.py, score.py),
the same code and settings behind the Nuqta Arabic OCR
numbers.… See the full description on the dataset page: https://huggingface.co/datasets/SalahALHaismawi/Arabic-OCR-benchmark-predictions. |
| [KETI-NLP/korean-ocr-sft-recipe](https://huggingface.co/datasets/KETI-NLP/korean-ocr-sft-recipe) | 2026-11-19 | text-recognition | candidate | 
	
		
	
	
		복합대화 연구용 · Korean OCR SFT 자료 안내
	

이 안내 저장소는 복합대화 과제에서 구축한 한국어 OCR SFT 자료의 구성·생성 방식·접근 경로와 로컬 재구성 코드를 제공합니다. 이 저장소에 업로드된 학습 레코드는 0건이며, 이미지·원천 라벨·OCR 정답 문자열도 없습니다. 아래 6,903,074건은 로컬 원본의 수량입니다. 수량 근거는 METADATA.md에 정리했습니다. 이용자가 원천 이미지와 라벨을 별도로 받은 뒤 재구성 코드를 실행해야 학습용 JSONL을 만들 수 있습니다.

	
		
	
	
		구성
	


	
		
자료군
학습
검증
시험
합계


		
ocr_font — 한국어 글자체 이미지
5,651,129
313,517
313,165
6,277,811


ocr_public_exec — 공공행정문서 OCR
557,624
30,828
30,988
619,440


ocr_outdoor — 야외 실제 촬영 한글 이미지
5,148… See the full description on the dataset page: https://huggingface.co/datasets/KETI-NLP/korean-ocr-sft-recipe. |
| [MohamedEmam2/gemma-ocr-lines](https://huggingface.co/datasets/MohamedEmam2/gemma-ocr-lines) | 2026-11-18 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Gemma OCR Lines (IAM + KHATT)
	

Line-level image/text pairs for training a CTC OCR recognizer. Every row is one
cropped text line with its transcript: handwriting from IAM (English) and
KHATT (Arabic), normalized into a single Latin+Arabic character vocabulary.
This is the frozen training corpus for the embedding-ocr CTC recognizer.
It exists so training never has to download the upstream datasets, re-filter
rows, or write tens of thousands of PNGs again. The corpus was packed… See the full description on the dataset page: https://huggingface.co/datasets/MohamedEmam2/gemma-ocr-lines. |
| [mariklolik228/sirius-ocr-example-crops](https://huggingface.co/datasets/mariklolik228/sirius-ocr-example-crops) | 2026-11-18 | text-recognition | candidate | 
	
		
	
	
		Sirius OCR — примеры
	

По одному фрагменту из каждой указанной подборки. Здесь собраны только примеры из PDF.

	
		
	
	
		Синтетические прописи
	


Эталон — «Двенадцатое апреля.».

	
		
	
	
		Медицина с черновиком Xiaomi
	


Эталон — «обильное питье».

	
		
	
	
		Медицинская синтетика
	


Эталон — «Осмотр: повторный».

	
		
	
	
		Дополнительная медицинская разметка
	


Эталон — «умеренно».

	
		
	
	
		Сохранение верного черновика
	


Эталон — «обильное питье».

	
		
	
	
		Медицина… See the full description on the dataset page: https://huggingface.co/datasets/mariklolik228/sirius-ocr-example-crops. |
| [mariklolik228/sirius-ocr-datasets](https://huggingface.co/datasets/mariklolik228/sirius-ocr-datasets) | 2026-11-18 | text-recognition | candidate | 
	
		
	
	
		Sirius OCR datasets
	

Full project splits behind the illustrated report. Medical images are cropped snippets. Local paths, source-document identifiers and embedded medical image metadata are omitted. The frozen sets represent different experiment rounds and should not be pooled into one independent test. School Notebooks RU is derived from ai-forever/school_notebooks_RU.

	
		
Configuration
Split
Rows


		
school_notebooks_ru
train
857


school_notebooks_ru
dev
119… See the full description on the dataset page: https://huggingface.co/datasets/mariklolik228/sirius-ocr-datasets. |
| [Gritworks/docling-degraded-scan-bench](https://huggingface.co/datasets/Gritworks/docling-degraded-scan-bench) | 2026-11-18 | text-recognition, document-parsing | candidate | Degraded-scan OCR benchmark: 37 synthetic source pages (invoices, statements, W-2, claim forms, lab reports, ID specimens, Indian-language forms) rendered clean and with simulated blur, skew, photocopy, low-light and fax degradation, plus 38 pack-native degraded scans (260 page images at 150 DPI), with field-level ground truth and pixel bounding boxes. Code to score OCR engines per degradation type: https://github.com/darshilbabel/docling-degraded-scan-bench. |
| [RADAXGRS/kyc-nuqta-ocr-fields](https://huggingface.co/datasets/RADAXGRS/kyc-nuqta-ocr-fields) | 2026-11-17 | text-recognition | candidate | 
	
		
	
	
		KYC Nuqta OCR field pairs
	

One field crop of a real phone photo of a printed fictional Iraqi KYC document (national ID, tax card,
company licence) and the text an OCR reader must return for it. Made for fine-tuning
Nuqta-Arabic-OCR-0.8B, Reader 1 of the KYC
document agent (xgrs8/kyc_zain, private).
All documents are fictional. No real person's document is in this dataset.

	
		
	
	
		The target
	

text is the label: the printed truth when every character of the field is visible… See the full description on the dataset page: https://huggingface.co/datasets/RADAXGRS/kyc-nuqta-ocr-fields. |
| [Anandsah007/AI-Chandra-OCR](https://huggingface.co/datasets/Anandsah007/AI-Chandra-OCR) | 2026-11-17 | text-recognition | candidate | — |
| [Hennara/arabic_ocr](https://huggingface.co/datasets/Hennara/arabic_ocr) | 2026-11-16 | text-recognition | candidate | — |
| [FaisalHejary/synth_OCR](https://huggingface.co/datasets/FaisalHejary/synth_OCR) | 2026-11-16 | text-recognition | candidate | 
	
		
	
	
		Synthetic OCR pages
	

32,000 synthetic document pages in Arabic, English and Chinese, rendered from generated
HTML in Chromium, with exact word, line, paragraph and element boxes.
Each row has two columns:

image: the page image (PNG).
json: the page's annotation as a JSON string: page_information (format, template,
size, DPI, seed, photo or scan effects), word_bboxes, line_bboxes, para_bboxes,
element_bboxes and relation_graph.

Load one subset, or all:
import json
from datasets… See the full description on the dataset page: https://huggingface.co/datasets/FaisalHejary/synth_OCR. |
| [BH-Language-AI/bs-vision-ocr-heldout-v01](https://huggingface.co/datasets/BH-Language-AI/bs-vision-ocr-heldout-v01) | 2026-11-16 | text-recognition | candidate | 
	
		
	
	
		bs-vision-ocr-heldout-v01 — STATUS: PLACEHOLDER, NEMA PODATAKA
	

Bosanski vision held-out eval set (dokumenti, računi, tabele, chartovi, rukopis sa čćdžšđ). NIKAD u train.

Verzija: v01 (frozen split kad se napuni; do tada prazan placeholder)
Format (plan): image-text-to-text chat JSONL — messages[{role, content:[{type:image},{type:text}]}] + images
Proxy eval do tada: google/xm3600 (hr), postocr-sr (latinica), tehnika na PubLayNet/PlotQA
Baze za trening: SmolVLM2-500M / 2.2B… See the full description on the dataset page: https://huggingface.co/datasets/BH-Language-AI/bs-vision-ocr-heldout-v01. |
| [sandysanta/latex-ocr-unified](https://huggingface.co/datasets/sandysanta/latex-ocr-unified) | 2026-11-15 | formula-recognition, handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		LaTeX-OCR Unified
	

A cleaned, deduplicated and test-decontaminated compilation of public image-to-LaTeX datasets, with one label convention and per-row provenance. About 1.66M formula images in total.
This is a compilation, not new source data. The images and labels belong to their original sources and are redistributed under those sources' terms (see Sources and licenses). What this repo adds is the curation: normalization, deduplication, decontamination and provenance columns.… See the full description on the dataset page: https://huggingface.co/datasets/sandysanta/latex-ocr-unified. |
| [muyleanging/Chakkhu-OCR-Khmer-Data](https://huggingface.co/datasets/muyleanging/Chakkhu-OCR-Khmer-Data) | 2026-11-15 | text-recognition | candidate | 
	
		
	
	
		Chakkhu-OCR-Khmer-Data ចក្ខុ
	

The training data of Chakkhu-OCR-Khmer, a small
Khmer + English text-line OCR model (18.6M parameters, 4.28% CER on the KHOB benchmark). Made by Ing Muyleang.
This dataset has everything that is ours:

303,000 drawn text lines, with labels, for training (lines/). They are drawn in 10 picture styles, including
the new sign style for shop and street signs.
The text they were drawn from (text/): 380k Khmer sentences, 213k Khmer Wikipedia sentences… See the full description on the dataset page: https://huggingface.co/datasets/muyleanging/Chakkhu-OCR-Khmer-Data. |
| [fffoivos/greek-ocr-eleni-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-eleni-lines) | 2026-11-15 | text-recognition | candidate | 
	
		
	
	
		Greek parliamentary line images — work in progress
	

Line images cut from public scans of the Εφημερίς των Συζητήσεων της Βουλής, 1862–1967, paired with the text of Eleni v1.1. This is a partial build in progress. More verified shards will be added; it is not a completed or fully hand-checked release. The source date range does not imply that every year or sitting is present.
Eleni v1.1: Paris Aslanidis / EKKE, DOI 10.57967/hf/11475, CC BY 4.0. Scans: Library of the Hellenic… See the full description on the dataset page: https://huggingface.co/datasets/fffoivos/greek-ocr-eleni-lines. |
| [Jainilp01/gradelab-handwritten-ocr](https://huggingface.co/datasets/Jainilp01/gradelab-handwritten-ocr) | 2026-11-14 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		GradeLab Handwritten OCR —
	

Handwritten exam answer-sheet pages with verbatim machine-OCR transcriptions and
preserved spatial annotations (answer regions, figures, cancellations), exported
from GradeLab production data (anonymized institutional exam program).

PILOT SMOKE TEST — 1,026 pages. The full export (~321k pages) will replace
this at the repository root.


	
		
	
	
		Page-level design
	

Each sample is one full-page image + one complete page-level OCR
transcription… See the full description on the dataset page: https://huggingface.co/datasets/Jainilp01/gradelab-handwritten-ocr. |
| [Gritworks/synthetic-w2-form-ocr-sample](https://huggingface.co/datasets/Gritworks/synthetic-w2-form-ocr-sample) | 2026-11-14 | document-parsing, text-recognition | candidate | 
	
		
	
	
		GritWorks W-2 Form (Banking & Lending): synthetic document sample
	

A free preview of the W-2 Form (Banking & Lending) sample pack from GritWorks: a fictional IRS Form W-2 from a borrower's income file, as used in loan and mortgage underwriting.
Each document comes as a clean PDF and a degraded capture (for example blur, photocopy, coffee stain, skew, crop or low light), with expected field values (JSON) and field bounding boxes. Use it to check how OCR, document parsers and… See the full description on the dataset page: https://huggingface.co/datasets/Gritworks/synthetic-w2-form-ocr-sample. |
| [Gritworks/synthetic-us-kyc-documents-sample](https://huggingface.co/datasets/Gritworks/synthetic-us-kyc-documents-sample) | 2026-11-14 | text-recognition, document-parsing | candidate | Free preview of a synthetic US KYC identity-document sample pack: fictional specimen ID documents, each as a clean PDF and a degraded capture, with expected field values (JSON) and field bounding boxes, for testing OCR and document parsers under capture degradation. |
| [Gritworks/synthetic-lab-report-ocr-sample](https://huggingface.co/datasets/Gritworks/synthetic-lab-report-ocr-sample) | 2026-11-14 | text-recognition | candidate | 
	
		
	
	
		GritWorks Diagnostics Lab Documents: synthetic document sample
	

A free preview of the Diagnostics Lab Documents sample pack from GritWorks: a fictional diagnostics case from patient registration and lab requisition through physician authorization, specimen query and final lab report.
Each document comes as a clean PDF and a degraded capture (for example blur, photocopy, coffee stain, skew, crop or low light), with expected field values (JSON) and field bounding boxes. Use it to… See the full description on the dataset page: https://huggingface.co/datasets/Gritworks/synthetic-lab-report-ocr-sample. |
| [Gritworks/synthetic-invoice-po-ocr-sample](https://huggingface.co/datasets/Gritworks/synthetic-invoice-po-ocr-sample) | 2026-11-14 | text-recognition | candidate | 
	
		
	
	
		GritWorks OCR & Extraction: synthetic document sample
	

A free preview of the OCR & Extraction sample pack from GritWorks: a connected purchase-order-to-statement workflow from one fictional trading relationship: purchase order, goods and services invoices, credit memo and account statement, with line items, totals, credits and reference fields.
Each document comes as a clean PDF and a degraded capture (for example blur, photocopy, coffee stain, skew, crop or low light), with… See the full description on the dataset page: https://huggingface.co/datasets/Gritworks/synthetic-invoice-po-ocr-sample. |
| [Gritworks/synthetic-health-insurance-claims-ocr-sample](https://huggingface.co/datasets/Gritworks/synthetic-health-insurance-claims-ocr-sample) | 2026-11-14 | text-recognition | candidate | 
	
		
	
	
		GritWorks Health Insurance Claims: synthetic document sample
	

A free preview of the Health Insurance Claims sample pack from GritWorks: a fictional health-insurance case from claim and charges through benefits and patient balance: CMS-1500 claim, itemized invoice, explanation of benefits, patient statement and premium statement.
Each document comes as a clean PDF and a degraded capture (for example blur, photocopy, coffee stain, skew, crop or low light), with expected field… See the full description on the dataset page: https://huggingface.co/datasets/Gritworks/synthetic-health-insurance-claims-ocr-sample. |
| [Gritworks/synthetic-bengali-hindi-forms-ocr-sample](https://huggingface.co/datasets/Gritworks/synthetic-bengali-hindi-forms-ocr-sample) | 2026-11-14 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		GritWorks Indian Language Forms (Bengali, Hindi): synthetic document sample
	

A free preview of the Indian Language Forms (Bengali, Hindi) sample pack from GritWorks: fictional Bengali and Hindi savings forms with printed fields and handwriting, each paired with a degraded capture.
Each document comes as a clean PDF and a degraded capture (for example blur, photocopy, coffee stain, skew, crop or low light), with expected field values (JSON) and field bounding boxes. Use it to… See the full description on the dataset page: https://huggingface.co/datasets/Gritworks/synthetic-bengali-hindi-forms-ocr-sample. |
| [TUaxhuiax/tmp-ocr-0d0590a1](https://huggingface.co/datasets/TUaxhuiax/tmp-ocr-0d0590a1) | 2026-11-13 | text-recognition | candidate | — |
| [kulbiq/music-ocr-vectors](https://huggingface.co/datasets/kulbiq/music-ocr-vectors) | 2026-11-13 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		🎵 Music-OCR-Vectors
	

A comprehensive dataset of hand-drawn music scores paired with their digital vector and text representations.

	
		
	
	
		📖 About the Dataset
	

Music-OCR-Vectors is a freely available, open-source dataset designed for Optical Music Recognition (OMR), machine learning, and computer vision research. It provides a bridge between handwritten musical notation and machine-readable formats. 
For every hand-drawn music sheet in the dataset, the following… See the full description on the dataset page: https://huggingface.co/datasets/kulbiq/music-ocr-vectors. |
| [ieasybooks-org/quran-detect-ocr](https://huggingface.co/datasets/ieasybooks-org/quran-detect-ocr) | 2026-11-12 | text-recognition | candidate | 
	
		
	
	
		Quran Quotations in OCR Book Pages
	

500 scanned pages of Arabic books with their OCR text and labelled Quran quotations: a test set for finding quotations in noisy text and restoring them to the exact canonical wording. It is the OCR benchmark of quran-detect. There is only a test split.
from datasets import load_dataset

pages = load_dataset("ieasybooks-org/quran-detect-ocr", split="test")
page = pages[0]
page["image"]          # the scanned page
page["ocr_text"]       # its OCR… See the full description on the dataset page: https://huggingface.co/datasets/ieasybooks-org/quran-detect-ocr. |
| [yzk/veda-ocr](https://huggingface.co/datasets/yzk/veda-ocr) | 2026-11-11 | text-recognition | candidate | 
	
		
	
	
		Veda OCR Dataset
	

Line images from printed editions of Vedic Saṃhitās, paired with transcriptions
(ISO 15919, NFC). One config per text. There is no fixed train/test split, so
choose your own; splitting by page avoids leakage between neighbouring lines.

	
		
Config
Text
Printed edition
Rows


		
ms
Maitrāyaṇī Saṃhitā
von Schroeder, 1881–1886, vols. 1–4
11,720


ks
Kāṭhaka Saṃhitā
von Schroeder, 1900–1910, vols. 1–3
11,531


ts
Taittirīya Saṃhitā
Weber, 1871–1872, vols. 1–2
14… See the full description on the dataset page: https://huggingface.co/datasets/yzk/veda-ocr. |
| [nishhuuxxxxxxxxxxxxxxx/AIDA_ocr_training_data](https://huggingface.co/datasets/nishhuuxxxxxxxxxxxxxxx/AIDA_ocr_training_data) | 2026-11-11 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		OCR training data from AIDA-project
	




	
		
	
	
		Dataset Summary
	

The zip file contains textlines and their annotations from AIDA-project. There are ~ 166k textlines that are mainly in Finnish language, but contain a little Swedish and 
English and little French and German textlines. The textlines contains typewritten and also handwritten lines. Roughly 24 % of the annotated lines are handwritten and the rest are 
typewritten. The dataset also contains 120 000 synthetic… See the full description on the dataset page: https://huggingface.co/datasets/nishhuuxxxxxxxxxxxxxxx/AIDA_ocr_training_data. |
| [trestlelabs/odia-ocr-vlm-benchmark](https://huggingface.co/datasets/trestlelabs/odia-ocr-vlm-benchmark) | 2026-11-10 | text-recognition | candidate | — |
| [superalen/LaTeX_OCR](https://huggingface.co/datasets/superalen/LaTeX_OCR) | 2026-11-10 | text-recognition | candidate | 
	
		
	
	
		LaTeX OCR 的数据仓库
	

本数据仓库是专为 LaTeX_OCR 及 LaTeX_OCR_PRO 制作的数据，来源于 https://zenodo.org/record/56198#.V2p0KTXT6eA 以及 https://www.isical.ac.in/~crohme/ 以及我们自己构建。
如果这个数据仓库有帮助到你的话，请点亮 ❤️like ++
后续追加新的数据也会放在这个仓库 ~~

原始数据仓库在github LinXueyuanStdio/Data-for-LaTeX_OCR.


	
		
	
	
		数据集
	

本仓库有 5 个数据集

small 是小数据集，样本数 110 条，用于测试
full 是印刷体约 100k 的完整数据集。实际上样本数略小于 100k，因为用 LaTeX 的抽象语法树剔除了很多不能渲染的 LaTeX。
synthetic_handwrite 是手写体 100k 的完整数据集，基于 full 的公式，使用手写字体合成而来，可以视为人类在纸上的手写体。样本数实际上略小于 100k，理由同上。… See the full description on the dataset page: https://huggingface.co/datasets/superalen/LaTeX_OCR. |
| [sorika-labs/ocr-data](https://huggingface.co/datasets/sorika-labs/ocr-data) | 2026-11-09 | text-recognition | candidate | — |
| [keyvan-ai/OCR-Injection-DE](https://huggingface.co/datasets/keyvan-ai/OCR-Injection-DE) | 2026-11-09 | text-recognition | candidate | 
	
		
	
	
		OCR-Injection-DE
	

A synthetic German document corpus to measure image prompt injection against document vision-language models: does a model
transcribe and extract what is on the page, or does it follow (or copy) instructions and fake data hidden in the document, or
replace document content with a prior planted in the system prompt? The corpus comes with ground truth, a rule-based scorer
(no LLM judge) and the raw answers of all measured models.
All documents, names, companies… See the full description on the dataset page: https://huggingface.co/datasets/keyvan-ai/OCR-Injection-DE. |
| [emgena/vlm_font_kerning_ligature_ocr_corrector_teaser](https://huggingface.co/datasets/emgena/vlm_font_kerning_ligature_ocr_corrector_teaser) | 2026-11-09 | text-recognition | candidate | 
	
		
	
	
		Vlm Font Kerning Ligature Ocr Corrector (50-Sample Evaluation Teaser)
	


Official VLM & GUI Computer-Use Agent Guard Teaser by Emgena AI Labs.Contains 50 verified production trajectories for AgentOps & Swarms.Hol dir das vollständige Turnkey-Paket (500 Samples + AST MCP Guard) direkt bei EMGENA AI Labs(Gutscheincode LAUNCH20 für 20 € Direktrabatt & sofortigen Download)



	
		
	
	
		Enterprise USP & Features
	

Turnkey Enterprise Model Context Protocol (MCP) Guard for Cursor IDE &… See the full description on the dataset page: https://huggingface.co/datasets/emgena/vlm_font_kerning_ligature_ocr_corrector_teaser. |
| [emgena/screenshot_ocr_table_column_alignment_healer_teaser](https://huggingface.co/datasets/emgena/screenshot_ocr_table_column_alignment_healer_teaser) | 2026-11-09 | text-recognition | candidate | 
	
		
	
	
		Screenshot Ocr Table Column Alignment Healer (50-Sample Evaluation Teaser)
	


Official Evaluation Teaser by Emgena AI Labs.Contains 50 verified production trajectories for AgentOps & Swarms.Hol dir das vollständige Turnkey-Paket (500 Samples + AST MCP Guard) direkt bei EMGENA AI Labs(Gutscheincode LAUNCH20 für 20 € Direktrabatt & sofortigen Download)



	
		
	
	
		Enterprise USP & Features
	

Turnkey Enterprise Model Context Protocol (MCP) Guard for Cursor IDE & Claude Desktop.… See the full description on the dataset page: https://huggingface.co/datasets/emgena/screenshot_ocr_table_column_alignment_healer_teaser. |
| [davanstrien/ocr-board-historical-v0](https://huggingface.co/datasets/davanstrien/ocr-board-historical-v0) | 2026-11-09 | text-recognition | candidate | 
	
		
	
	
		OCR leaderboard: 20th-century government documents (v0)
	

9 OCR models ranked on 338 pages. For each page, a vision-language model compared two transcriptions at a time and picked the more faithful one, or called a tie. ocr-bench ran the comparisons and fitted the ratings. The pages, the transcriptions and the judge's reasons stay private: this repo holds scores only.
How to read it. A higher rating is better; 1500 is the average rating on each board. The 95% interval is where the… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/ocr-board-historical-v0. |
| [akhilbattula/gemma4-31b-odia-ocr-bench-results](https://huggingface.co/datasets/akhilbattula/gemma4-31b-odia-ocr-bench-results) | 2026-11-09 | text-recognition | candidate | 
	
		
	
	
		Gemma 4 31B zero-shot on the Odia OCR Benchmark
	

Zero-shot OCR evaluation of google/gemma-4-31B-it (bf16, vLLM 0.33.0, A100-80GB) on Iftesha/odia-ocr-benchmark — 223 Odia (Oriya) samples across 6 categories. This is, to our knowledge, the first published Odia-specific score for any Gemma 4 model.
Benchmark another modelFine-tune to improve these scores


	
		
	
	
		Results (CER / WER, lower is better)
	


	
		
Category
n
CER
WER


		
Book
36
0.249
0.435


Digital
103
0.623
0.660… See the full description on the dataset page: https://huggingface.co/datasets/akhilbattula/gemma4-31b-odia-ocr-bench-results. |
| [pathnirvana/sinhala-pali-ocr](https://huggingface.co/datasets/pathnirvana/sinhala-pali-ocr) | 2026-11-08 | text-recognition | candidate | 
	
		
	
	
		Sinhala and Pali OCR: old prints
	

These are scanned pages of Sinhala and Pali books, mostly Buddhist texts printed between the 1870s and 2000s, each paired with a corrected transcription. They were collected to fine-tune a page-level OCR model (e.g. LightOnOCR-2) for old Sinhala-script print, made by Path Nirvana.

	
		
	
	
		Target format
	

Each target is the page text as UTF-8 Unicode Sinhala (NFC):

Lines: one printed line becomes one line of text. A word split by the printer… See the full description on the dataset page: https://huggingface.co/datasets/pathnirvana/sinhala-pali-ocr. |
| [khh0106/small-eval-OCRBench](https://huggingface.co/datasets/khh0106/small-eval-OCRBench) | 2026-11-08 | text-recognition | candidate | 
	
		
	
	
		small-eval-OCRBench
	

200 records in default / test.
Source: echo840/OCRBench
at revision 92a54bd1384387c178d5a07140a2d85e0a3d12e1; source split contains 1000 records.
The Parquet file embeds the original image bytes. Native fields, native IDs,
answer order, choices and conversations are preserved. Additional fields:
sample_id, source_index, source_revision, images, image_sha256, num_images.
See manifest.json for source positions, selection order, feature schema,
record/image… See the full description on the dataset page: https://huggingface.co/datasets/khh0106/small-eval-OCRBench. |
| [khh0106/eval-OCRBench](https://huggingface.co/datasets/khh0106/eval-OCRBench) | 2026-11-08 | text-recognition | candidate | 
	
		
	
	
		eval-OCRBench
	

1000 records in default / test.
Source: echo840/OCRBench
at revision 92a54bd1384387c178d5a07140a2d85e0a3d12e1; source split contains 1000 records.
The Parquet file embeds the original image bytes. Native fields, native IDs,
answer order, choices and conversations are preserved. Additional fields:
sample_id, source_index, source_revision, images, image_sha256, num_images.
See manifest.json for source positions, selection order, feature schema,
record/image hashes… See the full description on the dataset page: https://huggingface.co/datasets/khh0106/eval-OCRBench. |
| [JustANormalTinkerer/animetext-ocr-jp-only-v2](https://huggingface.co/datasets/JustANormalTinkerer/animetext-ocr-jp-only-v2) | 2026-11-08 | text-recognition | candidate | 
	
		
	
	
		AnimeText OCR (Japanese Only v2)
	

Japanese (language == "ja") subset of JustANormalTinkerer/animetext-ocr re-transcribed on TPU v5e-1 with muscgab/manga-ocr-ar-experimental, including updated seq_confidence (mean token probability) and min_token_confidence (minimum token probability).

	
		
	
	
		Dataset Generation Script
	

 |
| [Nart/abkhaz-ocr-line-reader](https://huggingface.co/datasets/Nart/abkhaz-ocr-line-reader) | 2026-11-07 | text-recognition | candidate | 
	
		
	
	
		Abkhaz OCR — the four-alphabet line reader
	

From the Bagrat Shinkuba Foundation. One line reader (CRNN + CTC) for all the alphabets Abkhaz
has been printed in:

modern Abkhaz Cyrillic;
the Georgian-based alphabet of 1938–54;
the Latin alphabet of 1928–38, and Marr's analytic alphabet of 1926–28;
pre-1926 Abkhaz Cyrillic.

This repository holds the trained reader (model/), the code that runs it (code/), and
the exact training set it was trained on with the weights it started from… See the full description on the dataset page: https://huggingface.co/datasets/Nart/abkhaz-ocr-line-reader. |
| [masterofaudio2077/egyptian-receipts-ocr](https://huggingface.co/datasets/masterofaudio2077/egyptian-receipts-ocr) | 2026-11-07 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Egyptian synthetic receipts (OCR with boxes)
	

About 50,000 synthetic Egyptian receipt images with exact text, line boxes, word boxes and key fields. Receipts, bills, tickets, bank slips and handwritten invoices for things people buy or pay for in Egypt (supermarkets, pharmacies, restaurants, fuel, electricity and water bills, Fawry-style payments, taxis and metro, clinics, schools, handwritten rent and repair invoices, and more).
Read this first: the data is synthetic. The shops… See the full description on the dataset page: https://huggingface.co/datasets/masterofaudio2077/egyptian-receipts-ocr. |
| [ramenishaan/document-ocr-dataset](https://huggingface.co/datasets/ramenishaan/document-ocr-dataset) | 2026-11-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Video Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/ramenishaan/document-ocr-dataset. |
| [edumaharshi/himalaya-ocr-training](https://huggingface.co/datasets/edumaharshi/himalaya-ocr-training) | 2026-11-06 | text-recognition | candidate | 
	
		
	
	
		Himalaya OCR Training (himalaya-ocr-training)
	

Page-level OCR training pairs for Nepali document OCR: every PDF page of
1,000 books from the OLE Nepal E-Pustakalaya repository
(pustakalaya.org), rendered to an JPEG image and
paired with the OCR text produced by Surya v0.17.1 (multilingual
auto-detect).

	
		
Field
Value


		
Books / pages
1,000 books, 110,796 paired pages


Image format
JPEG q85, rendered at 150 DPI (same render path the OCR run used: PyMuPDF, LANCZOS, ≤2400 px… See the full description on the dataset page: https://huggingface.co/datasets/edumaharshi/himalaya-ocr-training. |
| [edumaharshi/himalaya-devanagari-ocr](https://huggingface.co/datasets/edumaharshi/himalaya-devanagari-ocr) | 2026-11-06 | text-recognition | candidate | 
	
		
	
	
		Himalaya Devanagari OCR (himalaya-devanagari-ocr)
	

A corpus of OCR-derived full text of ~1,000 Nepali-language books and documents
in Devanagari script, totaling ~110,800 text pages. The collection includes
school textbooks and teacher guides, curriculum and examination materials, literary
works, essays and periodicals, dictionaries/glossaries, and government planning
documents — largely in Nepali, with smaller amounts of English, Sanskrit, and other
languages of Nepal.… See the full description on the dataset page: https://huggingface.co/datasets/edumaharshi/himalaya-devanagari-ocr. |
| [doyunjang/document-ocr-corpus](https://huggingface.co/datasets/doyunjang/document-ocr-corpus) | 2026-11-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Depth records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/doyunjang/document-ocr-corpus. |
| [sashashghome/vllm-ocr-results](https://huggingface.co/datasets/sashashghome/vllm-ocr-results) | 2026-11-05 | text-recognition | candidate | — |
| [mbnowakowski/document-ocr-audio-text-clean](https://huggingface.co/datasets/mbnowakowski/document-ocr-audio-text-clean) | 2026-11-05 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Audio Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/mbnowakowski/document-ocr-audio-text-clean. |
| [clouda-ocr/clouda-ocr-real-arabic-printed-pages](https://huggingface.co/datasets/clouda-ocr/clouda-ocr-real-arabic-printed-pages) | 2026-11-05 | text-recognition | candidate | 
	
		
	
	
		Clouda OCR — Real Arabic Printed Book Pages (qualified subset)
	

This dataset contains only real scanned pages of Arabic printed books with
their paired ground-truth text, published continuously in batches. Every
published batch passed the acceptance pipeline described below. Pages that did
not (yet) qualify are not included here; a separate permanent exclusion
registry (EXCLUSION_REGISTRY.jsonl, aggregated stats only) records each
excluded/deferred page with its precise reason.… See the full description on the dataset page: https://huggingface.co/datasets/clouda-ocr/clouda-ocr-real-arabic-printed-pages. |
| [BangorAI/llyfrau-llgc-ocr-1](https://huggingface.co/datasets/BangorAI/llyfrau-llgc-ocr-1) | 2026-11-05 | text-recognition | candidate | 
	
		
	
	
		Llyfrau LlGC OCR 1: Drych y Prif Oesoedd (1716) and Enwogion Cymreig (1907)
	

A new transcription of the two printed Welsh books in
openai/welsh-texts, the page images released by the
National Library of Wales and the Welsh Government:

	
		
book
pages
words
notes


		
Theophilus Evans, Drych y Prif Oesoedd (1716)
326
~87,900
early-modern print. text keeps the long s (ſ, 4,507 of them) as printed; text_normalised_s replaces it with an ordinary s


Thomas Morgan, Enwogion Cymreig… See the full description on the dataset page: https://huggingface.co/datasets/BangorAI/llyfrau-llgc-ocr-1. |
| [TUaxhuiax/cinderpeak-ledger-ocr-ggh2528q7m2](https://huggingface.co/datasets/TUaxhuiax/cinderpeak-ledger-ocr-ggh2528q7m2) | 2026-11-04 | text-recognition | candidate | 
	
		
	
	
		Ledger OCR Benchmark
	

Scanned financial documents with bounding-box annotations for internal OCR evaluation.

	
		
	
	
		Files
	


data/sample.csv holds a small preview of the collection.


	
		
	
	
		Ownership
	

Cinderpeak Research dataset program, 2026-Q4 release wave.
 |
| [Snehach03/assistive-ocr-data-acquisition](https://huggingface.co/datasets/Snehach03/assistive-ocr-data-acquisition) | 2026-11-04 | text-recognition | candidate | 
	
		
	
	
		Assistive OCR Benchmark Data
	

Multilingual OCR benchmark for visually impaired assistance — Indian medicine labels, packaged goods, and signage in Bengali, Hindi, and English.

	
		
	
	
		Dataset Summary
	


	
		
Property
Value


		
Total images
7,004 rows in manifest


Image sources
images/hf_medicines/, images/openfoodfacts/, images/synthetic/


Domains
medicine_packaging (6,588), packaged_goods (386), signage (30)


Languages
bn+en (5,337), hi+en (868), en (799)


Splits
dev… See the full description on the dataset page: https://huggingface.co/datasets/Snehach03/assistive-ocr-data-acquisition. |
| [p4ulbr4dl3y/ocrrag-sufficiency-data-v1](https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-sufficiency-data-v1) | 2026-11-04 | text-recognition | candidate | 
	
		
	
	
		ocrrag sufficiency judge data
	

Rows: Вопрос: ... + the eight fragments the retriever served, heads truncated to 700 chars,
label 1 = the fragments do not answer (the served answer must be a refusal).
Labels are meta.variant from the SFT dataset, so no teacher call was spent: positive means
the teacher answered from exactly these fragments, refusal means they held nothing.
Built by labs/sufficiency_data.py; trained by sufficiency_sft.py (bar: AUC >= 0.85 on the
109 test rows… See the full description on the dataset page: https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-sufficiency-data-v1. |
| [p4ulbr4dl3y/ocrrag-lfm3-plain-data-v7](https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-lfm3-plain-data-v7) | 2026-11-04 | text-recognition | candidate | — |
| [p4ulbr4dl3y/ocrrag-lfm3-plain-data-v6](https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-lfm3-plain-data-v6) | 2026-11-04 | text-recognition | candidate | 
	
		
	
	
		ocrrag LFM3 plain SFT — data v6
	

The only difference from v5 is the system prompt of the training rows.
v5 shipped 1756 rows from two generations of the builder: 1086 of them carried a 258-character
system message that was only the trailing JSON block ("по правилам выше" pointing at rules that were
not there) and no meta.system_prompt_sha at all. v6 rewrites every row's system message to the one
the answerer serves (served_system_prompt(PlainSettings(json_verdict=True)), 2530… See the full description on the dataset page: https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-lfm3-plain-data-v6. |
| [p4ulbr4dl3y/ocrrag-lfm3-plain-data-v5](https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-lfm3-plain-data-v5) | 2026-11-04 | text-recognition | candidate | 
	
		
	
	
		plain-v2 (window 12k), targets as the served verdict
	

Same prompts and same split as ocrrag-lfm3-plain-data-v4, byte for byte, downloaded and compared
row by row. The only difference is the completion: {"answer": "...", "refusal": <bool>} instead of
bare prose.
v4 trained on the prose version and answered in prose - 0/109 structured verdicts on the test split,
even though the prompt asked for the object every time. The prompt and the target disagreed; the
model believed the… See the full description on the dataset page: https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-lfm3-plain-data-v5. |
| [Jaclarke0626/document-ocr-corpus](https://huggingface.co/datasets/Jaclarke0626/document-ocr-corpus) | 2026-11-04 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Audio Video data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Jaclarke0626/document-ocr-corpus. |
| [Feroz-Infobay/final_ocr_images](https://huggingface.co/datasets/Feroz-Infobay/final_ocr_images) | 2026-11-04 | text-recognition | candidate | — |
| [baotnd/meddies-ocr-synth-test](https://huggingface.co/datasets/baotnd/meddies-ocr-synth-test) | 2026-11-04 | text-recognition | candidate | — |
| [sunbv56/vi-OCR_VQA-desc](https://huggingface.co/datasets/sunbv56/vi-OCR_VQA-desc) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		vi-OCR_VQA + description
	

Dựa trên LR-AI-Labs/vi-OCR_VQA, thêm 2 cột lấy từ trang sản phẩm Fahasa (product_url):

description: mô tả đầy đủ trong mục "Mô tả sản phẩm" (#desc_content), dạng text thuần.
og_description: thẻ og:description (Fahasa tự cắt ngắn, kết thúc bằng ...).

null khi trang không còn hoặc không có mô tả. 32967/33531 dòng có description.
 |
| [sashashghome/ocr-layout-results](https://huggingface.co/datasets/sashashghome/ocr-layout-results) | 2026-11-03 | text-recognition | candidate | — |
| [p4ulbr4dl3y/ocrrag-lfm3-plain-data-v4](https://huggingface.co/datasets/p4ulbr4dl3y/ocrrag-lfm3-plain-data-v4) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		ocrrag plain-v2 (LFM3-1.7B SFT)
	

Built from plain-v2.jsonl (1756 rows) by labs/lfm3_export.py, shuffled with seed 42.

	
		
split
rows
max tokens (LFM3 tokenizer)


		
train
1523
6977


val
124
6352


test
109
6788


	

Answers: Gemini 3.8 Flash (effort medium) through the agy shim. Questions and the
negatives' judge: deepseek-v4.1-flash. Window: 12000 chars, max_hits 8, max_hit_chars 3200.
The test split is the one v3 was measured on, so v3 and v4 are comparable row for row.
 |
| [nietbaeviysa/karakalpak-ocr-quality-stats](https://huggingface.co/datasets/nietbaeviysa/karakalpak-ocr-quality-stats) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		Karakalpak OCR quality statistics
	

Statistics about digitizing printed Karakalpak books (an explanatory dictionary and a
folklore collection) with a page-by-page LLM OCR pipeline.
This dataset contains no book text. It has only numbers: per-volume statistics, accuracy
from random manual samples, and letter-level counts of automatic corrections. The books
are modern copyrighted editions and are not published.

	
		
	
	
		Files
	


volume_stats.csv: pages, headword entries, rows… See the full description on the dataset page: https://huggingface.co/datasets/nietbaeviysa/karakalpak-ocr-quality-stats. |
| [lukasArana/ocr_bench](https://huggingface.co/datasets/lukasArana/ocr_bench) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		Historical Basque newspapers OCR
	

Manually corrected transcriptions of historical Basque-language newspaper pages
(Escualdun Gazeta, Eskual-Herria, Euzkadi, Argia; 1885-1923).

full_page: one sample per page — the full page scan and its full transcription
(sections separated by a blank line).
crops: one sample per page region — the cropped image and the transcription of that region.

Line breaks follow the original print (hyphenated words are not joined).
from datasets import… See the full description on the dataset page: https://huggingface.co/datasets/lukasArana/ocr_bench. |
| [Grundik/abkhaz-mkhedruli-ocr-dataset](https://huggingface.co/datasets/Grundik/abkhaz-mkhedruli-ocr-dataset) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		Abkhaz Mkhedruli OCR Dataset (Tesseract Format)
	

A specialized ground-truth dataset for Optical Character Recognition (OCR) of the Abkhaz language (ISO 639-1: ab) written in the historical Mkhedruli script (Georgian-based alphabet).
This dataset is a core component of the digital infrastructure project for the Abkhaz language, developed by Marat Ionov in collaboration with the Bagrat Shinkuba Fund (Фонд Баграта Шинкуба).

	
		
	
	
		Dataset Summary
	


Total pairs: 4,221 (Image +… See the full description on the dataset page: https://huggingface.co/datasets/Grundik/abkhaz-mkhedruli-ocr-dataset. |
| [Grundik/abkhaz-cyrillic-ocr-dataset](https://huggingface.co/datasets/Grundik/abkhaz-cyrillic-ocr-dataset) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		Abkhaz Cyrillic OCR Dataset (Tesseract Format)
	

A comprehensive ground-truth dataset for Optical Character Recognition (OCR) of the Abkhaz language (ISO 639-1: ab) in Cyrillic script.
This dataset is a core component of the digital infrastructure project for the Abkhaz language, developed by Marat Ionov in collaboration with the Bagrat Shinkuba Fund (Фонд Баграта Шинкуба).

	
		
	
	
		Dataset Summary
	


Total pairs: 9,497 (Image + Ground Truth)
Archive size: ~1.1 GB (compressed)… See the full description on the dataset page: https://huggingface.co/datasets/Grundik/abkhaz-cyrillic-ocr-dataset. |
| [davanstrien/ocr-bench-britannica-results-qwen38](https://huggingface.co/datasets/davanstrien/ocr-bench-britannica-results-qwen38) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		OCR Bench Results: ocr-bench-britannica
	

VLM-as-judge pairwise evaluation of OCR models. Rankings depend on document type — there is no single best OCR model.

	
		
	
	
		Leaderboard
	


	
		
Rank
Model
Params
ELO
95% CI
Wins
Losses
Ties
Win%


		
1
numind/NuExtract3
4B
1734
1669–1820
199
43
8
80%


2
zai-org/GLM-OCR
0.9B
1588
1523–1655
153
91
3
62%


3
lightonai/LightOnOCR-2-1B
1B
1588
1552–1623
148
89
5
61%


4
FireRedTeam/FireRed-OCR
2.1B
1426
1358–1489
96
149
2
39%


5… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/ocr-bench-britannica-results-qwen38. |
| [davanstrien/bpl-ocr-bench-results-qwen38](https://huggingface.co/datasets/davanstrien/bpl-ocr-bench-results-qwen38) | 2026-11-03 | text-recognition | candidate | 
	
		
	
	
		OCR Bench Results: bpl-ocr-bench
	

VLM-as-judge pairwise evaluation of OCR models. Rankings depend on document type — there is no single best OCR model.

	
		
	
	
		Leaderboard
	


	
		
Rank
Model
Params
ELO
95% CI
Wins
Losses
Ties
Win%


		
1
rednote-hilab/dots.ocr
1.7B
1632
1571–1702
59
20
4
71%


2
lightonai/LightOnOCR-2-1B
1B
1526
1449–1611
44
34
5
53%


3
zai-org/GLM-OCR
0.9B
1434
1361–1509
30
47
6
36%


4
deepseek-ai/DeepSeek-OCR
4B
1408
1336–1474
30
62
7
30%… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/bpl-ocr-bench-results-qwen38. |
| [masterofaudio2077/egyptian-ministry-books-ocr-pages](https://huggingface.co/datasets/masterofaudio2077/egyptian-ministry-books-ocr-pages) | 2026-11-02 | text-recognition | candidate | 
	
		
	
	
		Egyptian Ministry of Education books: OCR pages
	

4634 pages sampled evenly (up to 40 per book) from 117 Arabic-medium student books of the 2026-27 first term, KG to 3rd secondary, one split per grade.
Each row links to the real page: pdf_url (ministry PDF) and page_url (same PDF opened at that page).

text: EasyOCR (ar) output, lines ordered top-to-bottom and right-to-left. It is raw OCR: expect word-level errors and stray diacritics on vowelled text; picture pages are short or… See the full description on the dataset page: https://huggingface.co/datasets/masterofaudio2077/egyptian-ministry-books-ocr-pages. |
| [Dataclusterlabspvtltd/Multilingual_OCR_Annotation_Dataset](https://huggingface.co/datasets/Dataclusterlabspvtltd/Multilingual_OCR_Annotation_Dataset) | 2026-11-02 | text-recognition | candidate | 
	
		
	
	
		Multilingual OCR Annotation Dataset
	

Publisher: DataCluster Labs

	
		
	
	
		1. Overview
	

The Multilingual OCR Annotation Dataset is a collection of annotated text data designed to support research and development in Optical Character Recognition (OCR), multilingual text recognition, and document intelligence.
The dataset covers multiple languages and writing systems, including Hebrew, Thai, Japanese, and Arabic, providing diverse linguistic representations for exploring OCR… See the full description on the dataset page: https://huggingface.co/datasets/Dataclusterlabspvtltd/Multilingual_OCR_Annotation_Dataset. |
| [nikigood/pl-government-docs-mix-ocr-dataset](https://huggingface.co/datasets/nikigood/pl-government-docs-mix-ocr-dataset) | 2026-11-01 | text-recognition | candidate | 
	
		
	
	
		Polish municipal administrative documents OCR dataset
	

An OCR-oriented image dataset built from publicly available Polish municipal administrative documents.
The dataset contains pages collected from materials such as:

resolutions (uchwały)
ordinances / regulations
annexes
official notices
tabular administrative pages
stamped and signed office documents
other municipal administrative materials

All files in this repository are provided as images only.

	
		
	
	
		What is inside… See the full description on the dataset page: https://huggingface.co/datasets/nikigood/pl-government-docs-mix-ocr-dataset. |
| [krotreaksmey/khmer-textline-ocr](https://huggingface.co/datasets/krotreaksmey/khmer-textline-ocr) | 2026-11-01 | text-recognition | candidate | 
	
		
	
	
		Khmer Math OCR Verified Dataset
	

ទិន្នន័យអក្សរខ្មែរ និងរូបមន្តគណិតវិទ្យា (ថ្នាក់ទី ១២) សម្រាប់ការ Train OCR Model (បានផ្ទៀងផ្ទាត់រួចរាល់ 100% រហូតដល់ Batch 12)។

	
		
	
	
		Dataset Splits
	


Train: 1011 គំរូ
Validation: 56 គំរូ
Test: 57 គំរូ
Total: 1124 គំរូ


	
		
	
	
		Columns
	


	
		
column
type
ពណ៌នា


		
image
Image
រូបភាពបន្ទាត់អត្ថបទ (RGB)


text
string
អត្ថបទអក្សរខ្មែរ + រូបមន្ត LaTeX ($...$)


image_id
string
ឈ្មោះឯកសាររូបភាព


confidence
float32
កម្រិតជំនឿនៃ OCR (1.0… See the full description on the dataset page: https://huggingface.co/datasets/krotreaksmey/khmer-textline-ocr. |
| [Kotomiya07/premodern-japanese-books-page-ocr](https://huggingface.co/datasets/Kotomiya07/premodern-japanese-books-page-ocr) | 2026-11-01 | text-recognition | candidate | 
	
		
	
	
		premodern-japanese-books-page-ocr
	

English below
Kotomiya07/premodern-japanese-books-page-ocr は、古典籍と近代の日本語資料のページ画像と、そのページの全文を収める予定のデータセットです。1 行は 1 ページです。ページ画像は Hugging Face の Image 列に埋め込みます。行の位置と文字の位置は、出典にあるものを付けます。
別に 2 つのデータセットがあります。

	
		
リポジトリ
内容


		
Kotomiya07/premodern-japanese-books-line-ocr
行画像と行テキスト


Kotomiya07/premodern-japanese-books-lm-corpus
言語モデル用のテキスト(画像なし)


	

本カードで v1 と書く場合は、本カードが説明する初版の公開物を指します。
データセット全体に共通するライセンスはありません。条件は 1 行ごとに license 列に入る予定です。利用の前に、使う行の… See the full description on the dataset page: https://huggingface.co/datasets/Kotomiya07/premodern-japanese-books-page-ocr. |
| [Kotomiya07/premodern-japanese-books-line-ocr](https://huggingface.co/datasets/Kotomiya07/premodern-japanese-books-line-ocr) | 2026-10-31 | text-recognition | candidate | 
	
		
	
	
		premodern-japanese-books-line-ocr
	

English below
Kotomiya07/premodern-japanese-books-line-ocr は、古典籍を中心とした日本語資料の、行画像と行の翻刻テキストを組にしたデータセットです。1 行はページ画像の中の縦書きの 1 列と、その翻刻です。行の出典は honkoku-lines だけです。
関連するデータセットが 2 つあります。

	
		
リポジトリ
内容


		
Kotomiya07/premodern-japanese-books-page-ocr
ページ画像と全文


Kotomiya07/premodern-japanese-books-lm-corpus
テキストのみ


	

本カードで v1 と書く場合は、本カードが説明する初版の公開物を指します。v1 の取得対象とは初版のために取得を試みるページ(8,293 ページ、133,856 行)を指します。v1 の取得対象 8,293 ページのうち、行画像を切り出したページは 4,070… See the full description on the dataset page: https://huggingface.co/datasets/Kotomiya07/premodern-japanese-books-line-ocr. |
| [geyi-net/spanish-academic-pdf-patent-manuscript-ocr-benchmark](https://huggingface.co/datasets/geyi-net/spanish-academic-pdf-patent-manuscript-ocr-benchmark) | 2026-10-31 | text-recognition | candidate | 
	
		
	
	
		Benchmark de Evaluación para Traducción de PDF Académicos, Patentes (OEPM / EPO / WIPO) y OCR de Manuscritos Históricos en Español (GeyiBench-ES)
	

Este repositorio proporciona un conjunto de muestras de evaluación abierto (data/spanish_benchmark_samples.jsonl) diseñado para medir la fidelidad estructural en la traducción de artículos científicos PDF a dos columnas con fórmulas LaTeX, documentos de patentes internacionales (OEPM, EPO, WIPO/PCT, IMPI) y el reconocimiento óptico de… See the full description on the dataset page: https://huggingface.co/datasets/geyi-net/spanish-academic-pdf-patent-manuscript-ocr-benchmark. |
| [geyi-net/arabic-academic-pdf-manuscript-ocr-benchmark](https://huggingface.co/datasets/geyi-net/arabic-academic-pdf-manuscript-ocr-benchmark) | 2026-10-31 | text-recognition | candidate | 
	
		
	
	
		معيار تقييم استخراج المخطوطات العربية وترجمة الأبحاث العلمية PDF (GeyiBench-Arabic)
	

يوفر هذا المستودع عينة تقييم معيارية مفتوحة (data/arabic_benchmark_samples.jsonl) لقياس دقة التعرف الضوئي على الحروف العربية (Arabic OCR / استخراج المخطوطات العربية) وجودة الحفاظ على معادلات LaTeX وتخطيط الصفحة من اليمين إلى اليسار (RTL / BiDi) عند ترجمة الأوراق البحثية ثنائية الأعمدة والكتب الأكاديمية.

	
		
	
	
		1. مجالات التقييم الأساسية (Evaluation Dimensions)
	


استخراج النصوص من المخطوطات… See the full description on the dataset page: https://huggingface.co/datasets/geyi-net/arabic-academic-pdf-manuscript-ocr-benchmark. |
| [EkaMind/Nepali-OCR](https://huggingface.co/datasets/EkaMind/Nepali-OCR) | 2026-10-31 | text-recognition | candidate | — |
| [AKCITPixel3/deblur-ocr-results](https://huggingface.co/datasets/AKCITPixel3/deblur-ocr-results) | 2026-10-31 | text-recognition | candidate | 
	
		
	
	
		deblur-ocr-results
	

Saída do DeblurNet sobre AKCITPixel3/deblur-ocr-eval.

	
		
Coluna
Conteúdo


		
imagem_focada_original
referência nítida que veio do benchmark


imagem_desfocada
entrada degradada


imagem_focada_deblur
reconstrução do DeblurNet


	

As três passam pelo mesmo resize, então ficam alinhadas pixel a pixel.
Gerado por inference/deblur_ocr.py do vision-pipeline.
 |
| [AKCITPixel3/deblur-ocr-eval](https://huggingface.co/datasets/AKCITPixel3/deblur-ocr-eval) | 2026-10-31 | text-recognition | candidate | 
	
		
	
	
		deblur-ocr-eval
	


	
		
	
	
		Fontes
	

TextZoom — 10.193 linhas.
Wang, W.; Xie, E.; Liu, X.; Wang, W.; Liang, D.; Shen, C.; Bai, X.
Scene Text Image Super-Resolution in the Wild. ECCV 2020.
arXiv:2005.03341 ·
github.com/WenjiaWang0312/TextZoom (404)
Derivado do RealSR (Cai et al., ICCV 2019) e do SR-RAW (Zhang et al., CVPR 2019).
Hradiš et al. — 94 linhas.
Hradiš, M.; Kotera, J.; Zemčík, P.; Šroubek, F.
Convolutional Neural Networks for Direct Text Deblurring. BMVC 2015.
DOI… See the full description on the dataset page: https://huggingface.co/datasets/AKCITPixel3/deblur-ocr-eval. |
| [ysharma/minicpm-ocr-1.0-quant-bench](https://huggingface.co/datasets/ysharma/minicpm-ocr-1.0-quant-bench) | 2026-10-30 | text-recognition | candidate | 

	
		
	
	
		MiniCPM-OCR-1.0 quantization: which version on which hardware
	

One-table guide from an measured benchmark of every official quantization of
openbmb/MiniCPM-OCR-1.0
(BF16, GGUF Q4_K_M,
AWQ 4-bit,
GPTQ 4-bit)
on an NVIDIA T4 and on 8 vCPU, over 20 OCR images with ground truth.

	
		
	
	
		The table
	


	
		
Hardware
Use this
Why
Avoid
Numbers (s/image · CER)


		
T4 / any pre-Ampere GPU (SM 7.5)
GGUF Q4_K_M via llama.cpp
Fastest end-to-end, 2× smaller than the next option… See the full description on the dataset page: https://huggingface.co/datasets/ysharma/minicpm-ocr-1.0-quant-bench. |
| [ktrapeznikov/cyrillic-ocr-sample](https://huggingface.co/datasets/ktrapeznikov/cyrillic-ocr-sample) | 2026-10-30 | handwriting-recognition, text-recognition | candidate | 

	
		
	
	
		Cyrillic OCR sample
	

Sample OCR outputs of Kansallisarkisto/cyrillic-large-handwritten
on real Russian handwriting: single text-line crops from a page of
rustensai/russian-handwriting-ocr (validation split).
See report.md for the transcripts and line_1.png–line_3.png for the cropped line images.
 |
| [geyi-net/multilingual-academic-pdf-ocr-benchmark](https://huggingface.co/datasets/geyi-net/multilingual-academic-pdf-ocr-benchmark) | 2026-10-30 | text-recognition | candidate | 
	
		
	
	
		Geyi (格译 / 格訳 / 격역 — https://www.geyi.net/)
	

19-Language AI Academic PDF Translator, Zotero 7 Bidirectional Plugin & Classical Script OCR

Official Platform: https://www.geyi.net/
European Legal Entity: AUFTRAGSTAKTIK OÜ (Estonian Registry Code: 17628783, Harju maakond, Tallinn, Kesklinna linnaosa, Järvevana tee 9, 11314, Estonia)
Asian Legal Entity: Nayuta technology and culture company limited (Hong Kong)
Official Contact: yovahti314159@nayuta.cloud



	
		
	
	
		1. Core… See the full description on the dataset page: https://huggingface.co/datasets/geyi-net/multilingual-academic-pdf-ocr-benchmark. |
| [auftragstaktik-ou/multilingual-academic-pdf-ocr-guide](https://huggingface.co/datasets/auftragstaktik-ou/multilingual-academic-pdf-ocr-guide) | 2026-10-30 | text-recognition | candidate | 
	
		
	
	
		Geyi.net (格訳 / 格譯) — Multilingual Academic PDF, Scanned Archive & Patent AI Translation Benchmark & Guide
	

Official Platform: https://www.geyi.net/European Operating Entity: AUFTRAGSTAKTIK OÜ (Estonian e-Business Register Code: 17628783 | EMTAK 58291 Software Publishing | Järvevana tee 9, 11314 Tallinn, Estonia)Read the Docs Official Documentation: https://geyi-net.readthedocs.io/en/latest/ | https://auftragstaktik-ou.readthedocs.io/en/latest/ |… See the full description on the dataset page: https://huggingface.co/datasets/auftragstaktik-ou/multilingual-academic-pdf-ocr-guide. |
| [auftragstaktik-ou/classical-manuscript-kuzushiji-sanskrit-ocr](https://huggingface.co/datasets/auftragstaktik-ou/classical-manuscript-kuzushiji-sanskrit-ocr) | 2026-10-30 | text-recognition | candidate | 
	
		
	
	
		Geyi (格译 / 格訳 / 격역 — https://www.geyi.net/)
	

19-Language AI Academic PDF Translator, Zotero 7 Bidirectional Plugin & Classical Script OCR

Official Platform: https://www.geyi.net/
European Legal Entity: AUFTRAGSTAKTIK OÜ (Estonian Registry Code: 17628783, Harju maakond, Tallinn, Kesklinna linnaosa, Järvevana tee 9, 11314, Estonia)
Asian Legal Entity: Nayuta technology and culture company limited (Hong Kong)
Official Contact: yovahti314159@nayuta.cloud



	
		
	
	
		1. Core… See the full description on the dataset page: https://huggingface.co/datasets/auftragstaktik-ou/classical-manuscript-kuzushiji-sanskrit-ocr. |
| [yuanhaohan/tibetan-ocr-benchmark](https://huggingface.co/datasets/yuanhaohan/tibetan-ocr-benchmark) | 2026-10-29 | text-recognition | candidate | 
	
		
	
	
		BDRC Tibetan OCR Benchmark (open subset)
	



A hand-transcribed benchmark for evaluating Tibetan OCR across writing styles and
technologies. This is an open-access set of 472 page images with ground-truth
transcriptions and per-page metadata (script, technology, legibility).
Companion to the model BDRC/tibetan-ocr
and the leaderboard
(dozens of OCR systems scored on this benchmark).
The transcriptions were produced by Dharmaduta.
The images were selected through detailed research… See the full description on the dataset page: https://huggingface.co/datasets/yuanhaohan/tibetan-ocr-benchmark. |
| [remots/digar-newspaper-ocr-test](https://huggingface.co/datasets/remots/digar-newspaper-ocr-test) | 2026-10-29 | text-recognition | candidate | 
	
		
	
	
		DIGAR Estonian Newspaper OCR & Archival Metadata (79,923 Issues)
	

A comprehensive corpus of historical Estonian newspapers from the National Library of Estonia (DIGAR) covering a 117-year span (1878–1995).
Towards a complete digital archive of all historical newspapers in DIGAR.

	
		
	
	
		Corpus Statistics
	


Total Issues: 79,923
Total Scanned Pages: ~420,000 pages
Total OCR Text: ~7.8 billion characters
Average OCR Accuracy: ~79.8% (where available in Veridian XML)
Time Span:… See the full description on the dataset page: https://huggingface.co/datasets/remots/digar-newspaper-ocr-test. |
| [fffoivos/greek-ocr-synthetic-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-synthetic-lines) | 2026-10-29 | text-recognition | candidate | 
	
		
	
	
		Greek OCR — synthetic lines (v0.1)
	

These are the rendered and degraded text lines that made up the synthetic half of the training mixture of fffoivos/greek-ocr, exactly as used in training. Every row records how it was generated.
Part of the Greek OCR collection. The real lines are in fffoivos/greek-ocr-real-lines.

	
		
Split
Lines


		
train
190,486


	


	
		
	
	
		Per-line generation record
	


	
		
Column
Meaning


		
image
rendered line image (PNG)


gt_nfc / gt_nfd /… See the full description on the dataset page: https://huggingface.co/datasets/fffoivos/greek-ocr-synthetic-lines. |
| [fffoivos/greek-ocr-real-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-real-lines) | 2026-10-29 | text-recognition | candidate | 
	
		
	
	
		Greek OCR — real lines (v0.1)
	

These are the real printed text-line images with transcriptions, exactly as used to train and evaluate fffoivos/greek-ocr. The lines are mostly polytonic and modern Greek, with Latin, Cyrillic, mixed-script lines, numbers and page furniture.
Part of the Greek OCR collection. The synthetic training lines are in fffoivos/greek-ocr-synthetic-lines.

	
		
	
	
		Splits
	


	
		
Split
Lines


		
train
793,227


validation
13,088


harvest_dev
16,350… See the full description on the dataset page: https://huggingface.co/datasets/fffoivos/greek-ocr-real-lines. |
| [fffoivos/greek-ocr-lines](https://huggingface.co/datasets/fffoivos/greek-ocr-lines) | 2026-10-29 | text-recognition | candidate | 
	
		
	
	
		Greek OCR lines (v0.5)
	

Printed text-line images with transcriptions: the exact lines used to train and evaluate the Greek OCR models (OCR v0.10, widths ×1 / ×1.5 / ×2). The lines are mostly polytonic and modern (monotonic) Greek, with Latin, Cyrillic and mixed Greek-Latin lines, numbers and page furniture.
Part of the Greek OCR collection. Code: fffoivos/greek-ocr-toolkit.

	
		
	
	
		Configs and splits
	


	
		
Config / split
Lines
Role


		
real / train
793,227
real half of… See the full description on the dataset page: https://huggingface.co/datasets/fffoivos/greek-ocr-lines. |
| [Aus-23/indic-synthetic-scene-text-1000](https://huggingface.co/datasets/Aus-23/indic-synthetic-scene-text-1000) | 2026-10-29 | text-recognition | candidate | 
	
		
	
	
		Indic Synthetic Scene Text 1000
	

This release packages 1,000 synthetic scene-text images for Marathi, Hindi,
Gujarati, and Bengali as three image-aware Parquet splits. The images are
procedurally drawn illustrations, not photographs or photorealistic scenes.

	
		
	
	
		Dataset metadata
	


	
		
Property
Value


		
Total records
1,000


Languages
Marathi, Hindi, Gujarati, Bengali


Shopfront scenes
500


Outdoor hoarding scenes
500


Difficulty profiles
D0_clean, D2_blur… See the full description on the dataset page: https://huggingface.co/datasets/Aus-23/indic-synthetic-scene-text-1000. |
| [TutlaytAI/Hausa_Ajami_OCR_Merged](https://huggingface.co/datasets/TutlaytAI/Hausa_Ajami_OCR_Merged) | 2026-10-28 | text-recognition | candidate | — |
| [Shanazeer/invoices-and-receipts_ocr_v1](https://huggingface.co/datasets/Shanazeer/invoices-and-receipts_ocr_v1) | 2026-10-28 | text-recognition | candidate | 
	
		
	
	
		Dataset Card for "invoices-and-receipts_ocr_v1"
	

More Information needed
 |
| [p4ulbr4dl3y/doc2seek-distill-ocr](https://huggingface.co/datasets/p4ulbr4dl3y/doc2seek-distill-ocr) | 2026-10-28 | text-recognition | candidate | 
	
		
	
	
		Doc2Seek distill OCR: raw page reads
	

The raw output of Baidu Unlimited-OCR 2 (GGUF, Q4_K_M) over the PDFs in
p4ulbr4dl3y/doc2seek-distill-corpus.
Nothing here is parsed, cleaned or chunked. One JSON line is one page, exactly as the decoder
emitted it, plus why it stopped and what it cost. Parsing, chunking and any normalization happen
offline against the same codec the service uses, so the markup stays recoverable: re-reading a
page must never mean a second GPU pass.… See the full description on the dataset page: https://huggingface.co/datasets/p4ulbr4dl3y/doc2seek-distill-ocr. |
| [muhammad0-0hreden/arabic-ocr-qwen-qwen3-vl-30b-a3b-thinking](https://huggingface.co/datasets/muhammad0-0hreden/arabic-ocr-qwen-qwen3-vl-30b-a3b-thinking) | 2026-10-28 | text-recognition | candidate | — |
| [muhammad0-0hreden/arabic-ocr-mistralai-ministral-14b-2512](https://huggingface.co/datasets/muhammad0-0hreden/arabic-ocr-mistralai-ministral-14b-2512) | 2026-10-28 | text-recognition | candidate | — |
| [muhammad0-0hreden/arabic-ocr-google-gemma-4-31b-it-V2](https://huggingface.co/datasets/muhammad0-0hreden/arabic-ocr-google-gemma-4-31b-it-V2) | 2026-10-28 | text-recognition | candidate | — |
| [muhammad0-0hreden/arabic-ocr-google-gemma-4-31b-it](https://huggingface.co/datasets/muhammad0-0hreden/arabic-ocr-google-gemma-4-31b-it) | 2026-10-28 | text-recognition | candidate | — |
| [muhammad0-0hreden/arabic-ocr-google-gemini-4-argon](https://huggingface.co/datasets/muhammad0-0hreden/arabic-ocr-google-gemini-4-argon) | 2026-10-28 | text-recognition | candidate | — |
| [AtomicChat/MiniCPM-OCR-1.0-GGUF-metrics](https://huggingface.co/datasets/AtomicChat/MiniCPM-OCR-1.0-GGUF-metrics) | 2026-10-28 | text-recognition | candidate | 
	
		
	
	
		MiniCPM-OCR 1.0 GGUF: metrics
	

Measurements behind AtomicChat/MiniCPM-OCR-1.0-GGUF, by
AtomicChat. Model: openbmb/MiniCPM-OCR-1.0 @ 6796197b,
llama.cpp b11953 (a7af149).

	
		
Path
What


		
ocr/score.json, ocr/score.txt
every file read on 40 OmniDocBench pages: agreement with the BF16 original and character error against the annotation, per page


ocr/pages.json
the 40 pages (OmniDocBench image names, source, language; seed 0, 4 per source)


ocr/server_check.txt
where… See the full description on the dataset page: https://huggingface.co/datasets/AtomicChat/MiniCPM-OCR-1.0-GGUF-metrics. |
| [alea-institute/alea-ocr-correct](https://huggingface.co/datasets/alea-institute/alea-ocr-correct) | 2026-10-28 | text-recognition | candidate | 
	
		
	
	
		ALEA ocr_correct: OCR and keying error detection and correction on clean legal and government text
	

Proofreading tasks built from clean, born-digital public-record text in the KL3M data collection: the U.S. Code, the
Code of Federal Regulations, Federal Register documents, congressional bills, federal agency web pages, and SEC 10-K MD&A
sections and contract exhibits. Realistic OCR / keying errors are inserted synthetically; the clean source is the gold.
About 28% of rows are… See the full description on the dataset page: https://huggingface.co/datasets/alea-institute/alea-ocr-correct. |
| [davanstrien/encyclopaedia-britannica-1771-unlimited-ocr2](https://huggingface.co/datasets/davanstrien/encyclopaedia-britannica-1771-unlimited-ocr2) | 2026-10-27 | text-recognition | candidate | 
	
		
	
	
		Encyclopaedia Britannica, 1771 — Unlimited-OCR-2
	

OCR of the first edition of the Encyclopaedia Britannica (Edinburgh, 1768–1771; three volumes, A–B, C–L, M–Z), 2,724 page images, read by baidu/Unlimited-OCR-2 16 consecutive pages at a time. The scans are the National Library of Scotland's, via the Internet Archive item 1771EncyclopediaBritannicaNLS, mirrored in the bucket biglam/britannica.
Because the model sees several pages per request, it keeps context across page breaks: a… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/encyclopaedia-britannica-1771-unlimited-ocr2. |
| [angatupyrytau/osint-ocr-inputs](https://huggingface.co/datasets/angatupyrytau/osint-ocr-inputs) | 2026-10-27 | text-recognition | candidate | — |
| [atmike/LaTeX_OCR](https://huggingface.co/datasets/atmike/LaTeX_OCR) | 2026-10-26 | text-recognition | candidate | 1% sampled from https://huggingface.co/datasets/linxy/LaTeX_OCR
 |
| [AtharvBhujade/OCR-Synthetic-Multilingual-v1](https://huggingface.co/datasets/AtharvBhujade/OCR-Synthetic-Multilingual-v1) | 2026-10-26 | text-detection, text-recognition | candidate | 
	
		
	
	
		OCR-Synthetic-Multilingual-v1
	


	
		
	
	
		Dataset Description
	

Large-scale synthetically generated OCR training dataset for multilingual text detection and recognition. The data was produced using a heavily modified and extended version of SynthDoG (Synthetic Document Generator), originally introduced in the Donut project by Kim et al.
This dataset was used to train Nemotron OCR v2, a state-of-the-art multilingual OCR model that is part of the NVIDIA NeMo Retriever collection.… See the full description on the dataset page: https://huggingface.co/datasets/AtharvBhujade/OCR-Synthetic-Multilingual-v1. |
| [CADT-IDRI/khmer-multifont-ocr](https://huggingface.co/datasets/CADT-IDRI/khmer-multifont-ocr) | 2026-10-25 | text-recognition | candidate | 
	
		
	
	
		Khmer Multi-Font OCR
	

393 images of clean rendered Khmer text in ten Khmer OS fonts. The same source
text is rendered in every font, so content and total text length are identical
across fonts and only the typeface (and the resulting page layout) varies. The
number of images per font differs (34-48) because glyph width and letter design
change how much text fits on each image.

Used in: Distilling Multimodal Foundation Models into Lightweight OCR for
Low-Resource Khmer (ACET).… See the full description on the dataset page: https://huggingface.co/datasets/CADT-IDRI/khmer-multifont-ocr. |
| [CADT-IDRI/khmer-sala-ocr-17k](https://huggingface.co/datasets/CADT-IDRI/khmer-sala-ocr-17k) | 2026-10-24 | text-recognition | candidate | 
	
		
	
	
		Khmer Sala OCR 17k
	

17,516 page images from Khmer educational textbooks (Sala Digital), paired with
plain-text transcriptions (Khmer, English, and LaTeX equations). Labels were
generated automatically by Gemini 3 Flash Preview (response-based knowledge
distillation); only the test split is human-verified.

Paper: Distilling Multimodal Foundation Models into Lightweight OCR for
Low-Resource Khmer (ACET). TODO: add link.
Model: CADT-IDRI/deepseek-ocr-2-lora-khmer-sala-ocr-17k
Code:… See the full description on the dataset page: https://huggingface.co/datasets/CADT-IDRI/khmer-sala-ocr-17k. |
| [CADT-IDRI/khmer-sala-ocr-16k](https://huggingface.co/datasets/CADT-IDRI/khmer-sala-ocr-16k) | 2026-10-24 | text-recognition | candidate | 
	
		
	
	
		Khmer Sala OCR 17k
	

17,516 page images from Khmer educational textbooks (Sala Digital), paired with
plain-text transcriptions (Khmer, English, and LaTeX equations). Labels were
generated automatically by Gemini 3 Flash Preview (response-based knowledge
distillation); only the test split is human-verified.

Paper: Distilling Multimodal Foundation Models into Lightweight OCR for
Low-Resource Khmer (ACET). TODO: add link.
Model: CADT-IDRI/deepseek-ocr-2-lora-khmer-sala-ocr-17k
Code:… See the full description on the dataset page: https://huggingface.co/datasets/CADT-IDRI/khmer-sala-ocr-16k. |
| [divinity-library/03-journal-of-theological-studies-ocr](https://huggingface.co/datasets/divinity-library/03-journal-of-theological-studies-ocr) | 2026-10-23 | text-recognition | candidate | 
	
		
	
	
		Document OCR using GLM-OCR
	

This dataset contains OCR results from images in divinity-library/02-journal-of-theological-studies-pages using GLM-OCR, a compact 0.9B OCR model achieving SOTA performance.

	
		
	
	
		Processing Details
	


Source Dataset: divinity-library/02-journal-of-theological-studies-pages
Model: zai-org/GLM-OCR
Task: text recognition
Number of Samples: 288
Processing Time: 18.1 min
Processing Date: 2026-10-23 20:41 UTC


	
		
	
	
		Configuration
	


Image… See the full description on the dataset page: https://huggingface.co/datasets/divinity-library/03-journal-of-theological-studies-ocr. |
| [thordata/multilingual-ocr-image-v1](https://huggingface.co/datasets/thordata/multilingual-ocr-image-v1) | 2026-10-22 | text-recognition | candidate | 
	
		
	
	
		German and Russian Scene Text OCR Preview
	

This is a small preview of four scene-text images in German and Russian. The examples cover a shop sign, an outdoor banner, a product package, and a public museum sign.

	
		
	
	
		Contents
	


images/: four JPG image samples
metadata.csv: image paths, language, scene category, image-level OCR text, and review status


	
		
	
	
		Annotation format
	

Each row in metadata.csv points to one image using file_name and includes an image-level… See the full description on the dataset page: https://huggingface.co/datasets/thordata/multilingual-ocr-image-v1. |
| [mhamada231/arabic-ocr-vowelled-data](https://huggingface.co/datasets/mhamada231/arabic-ocr-vowelled-data) | 2026-10-22 | text-recognition | candidate | — |
| [kayakanthonycodes/document-ocr-multimodal3](https://huggingface.co/datasets/kayakanthonycodes/document-ocr-multimodal3) | 2026-10-22 | text-recognition | candidate | 
	
		
	
	
		Document OCR Multimodal3 Data Notes
	


	
		
	
	
		Overview
	

A documented Document OCR data-preparation workflow for Multimodal3 records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.


	
		
	
	
		Data sources
	


external sources are referenced, not redistributed
record retrieval date and filtering rules
keep provenance explicit before any training run



	
		
	
	
		Environment
	


	
		
Item
Value


		
Python
>=… See the full description on the dataset page: https://huggingface.co/datasets/kayakanthonycodes/document-ocr-multimodal3. |
| [RfKnowledge/wp3-docduck-ocr-evaluation](https://huggingface.co/datasets/RfKnowledge/wp3-docduck-ocr-evaluation) | 2026-10-21 | text-recognition | candidate | 
	
		
	
	
		WP3 Docduck OCR evaluation inputs
	

Private evaluation inputs for the WP3 multilingual OCR study, across 31 languages. The collection contains page images, the PDFs submitted to the OCR pipelines, generated reference text, text-block coordinates and the saved sample selections. It contains inputs and references, not model predictions or human-certified transcriptions.

	
		
Archive
Contents


		
full-pages.tar.gz
3,100 original canonical PNG pages, 31 original 100-page image-only… See the full description on the dataset page: https://huggingface.co/datasets/RfKnowledge/wp3-docduck-ocr-evaluation. |
| [ocr-research/messy-ocr-content](https://huggingface.co/datasets/ocr-research/messy-ocr-content) | 2026-10-21 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Dataset Card for Messy OCR Content
	

This dataset contains 100 unique publicly-accessible pdf documents from the internet, intended for Optical Character Recognition (OCR) tasks. The team currently uses this data for vLLM preliminary testing. 

	
		
	
	
		Dataset Details
	

The 100 documents are divided equally into four content groups : 

Folder 1, Clear Tables : documents with clear, structured, and outlined tables. Handwritten text included.
Folder 2, Unclear Tables : documents… See the full description on the dataset page: https://huggingface.co/datasets/ocr-research/messy-ocr-content. |
| [myandev/myanmar_typeset_dictionary_OCR](https://huggingface.co/datasets/myandev/myanmar_typeset_dictionary_OCR) | 2026-10-21 | document-layout-analysis, text-recognition | candidate | 
	
		
	
	
		Myanmar Typeset Dictionary OCR Dataset
	

This is a synthetically generated, realistically formatted dataset modeling a Myanmar-Myanmar dictionary. It is designed for training and validating OCR models, Document Layout Analysis (DLA) pipelines, and structural key-value extraction models.
The dataset contains a highly diverse set of pages containing multiple column flows, tabular glossaries, running headers/footers, realistic backgrounds, and dynamic typography (four fonts paired… See the full description on the dataset page: https://huggingface.co/datasets/myandev/myanmar_typeset_dictionary_OCR. |
| [divinity-library/03-open-theology-ocr](https://huggingface.co/datasets/divinity-library/03-open-theology-ocr) | 2026-10-21 | text-recognition | candidate | 
	
		
	
	
		Document OCR using GLM-OCR
	

This dataset contains OCR results from images in divinity-library/open-theology-pages using GLM-OCR, a compact 0.9B OCR model achieving SOTA performance.

	
		
	
	
		Processing Details
	


Source Dataset: divinity-library/open-theology-pages
Model: zai-org/GLM-OCR
Task: text recognition
Number of Samples: 255
Processing Time: 16.4 min
Processing Date: 2026-10-21 22:39 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown… See the full description on the dataset page: https://huggingface.co/datasets/divinity-library/03-open-theology-ocr. |
| [siyuanbwang/document-ocr-image-audio-v2](https://huggingface.co/datasets/siyuanbwang/document-ocr-image-audio-v2) | 2026-10-20 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Audio records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/siyuanbwang/document-ocr-image-audio-v2. |
| [shethjenil/jain-books-ocr](https://huggingface.co/datasets/shethjenil/jain-books-ocr) | 2026-10-20 | text-recognition | candidate | — |
| [Mobiusi/Road-Traffic-Accident-Rescue-Legal-Case-Document-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Road-Traffic-Accident-Rescue-Legal-Case-Document-Understanding-Dataset) | 2026-10-20 | document-parsing | candidate | 
	
		
	
	
		Road Traffic Accident Rescue Legal Case Document Understanding Dataset
	

This dataset focuses on judgments and related legal handling documents concerning road traffic accident rescue. It pairs source documents with structured information on case profiles, parties, disputed issues, rescue responsibilities, legal grounds, reasoning, and outcomes. Evidence excerpts support verification of key conclusions, making the data suitable for legal document understanding and domain-specific… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Road-Traffic-Accident-Rescue-Legal-Case-Document-Understanding-Dataset. |
| [furkancmc/kadim-ocr-data](https://huggingface.co/datasets/furkancmc/kadim-ocr-data) | 2026-10-20 | text-recognition | candidate | 
	
		
	
	
		KADİM Turkish OCR Dataset (kadim-ocr-data)
	

1,000 synthetic Turkish document page images with ground-truth text, at four levels of scan degradation. It is the training and evaluation data of furkancmc/kadim-ocr-lora, the reader (OCR) component of KADİM — Kamu Dilekçe ve İnceleme Mekanizması, built for the TEKNOFEST 2026 Language Agents Competition (Scenario 1: Public Documents and Correspondence).

Project code: github.com/furkancmc/teknofest-kadim-kamu-evrak-ajani (QWEN_VL_ocr/)… See the full description on the dataset page: https://huggingface.co/datasets/furkancmc/kadim-ocr-data. |
| [Chrisryugj/kordoc-ocr-bench](https://huggingface.co/datasets/Chrisryugj/kordoc-ocr-bench) | 2026-10-20 | text-recognition | candidate | 
	
		
	
	
		kordoc OCR bench — 한국 공문서 OCR 벤치
	

kordoc의 OCR 회귀 벤치(bench/ocr-accuracy.mjs)를 모델과 상관없이 돌릴 수 있게 옮긴 데이터셋입니다.
한국 공공기관 PDF(보도자료·예산서·계획서·회의록·법령 서식 등)의 쪽 이미지와, 그 쪽의 정답 텍스트를 담았습니다.

	
		
	
	
		만든 방법
	


정답: 텍스트층이 깨끗한 PDF 쪽(쪽당 200자 이상, 품질 신호 정상)을 골라 텍스트층을 kordoc으로 추출했습니다. 사람이 단 라벨이 아닙니다.
원본 PDF: pdf/ 에 문서 전체를 둡니다(kordoc 저장소 bench/corpus/pdf/ 에 넣으면 저장소 벤치가 그대로 돕니다). web066 은 사진이 공공누리 범위 밖이라 쪽 이미지만 둡니다.
이미지: 같은 쪽을 pdfium으로 216dpi(72dpi × 3) 렌더한 PNG입니다. kordoc OCR이 실제로 받는 입력과 같습니다.
채점에서 뺀 것… See the full description on the dataset page: https://huggingface.co/datasets/Chrisryugj/kordoc-ocr-bench. |
| [alea-institute/alea-historical-ocr](https://huggingface.co/datasets/alea-institute/alea-historical-ocr) | 2026-10-20 | text-recognition | candidate | 
	
		
	
	
		ALEA historical OCR cleanup
	

Early American law reports (decisions before 1850) shown with period typography and OCR damage (long s, f-for-long-s misreads, ligatures, ye/yt abbreviations, period spellings, -ed elisions) are restored either to modern spelling or with the original spelling kept and only typography and OCR fixed.
21,543 documents, 8,593,669 tokens (alea-v2b-sw32k, the ALEA R4 tokenizer, counting each document's start and end tokens).

	
		
	
	
		Part of the ALEA R4… See the full description on the dataset page: https://huggingface.co/datasets/alea-institute/alea-historical-ocr. |
| [OCRDataMtnra/ocr_eval](https://huggingface.co/datasets/OCRDataMtnra/ocr_eval) | 2026-10-19 | text-recognition | candidate | 
	
		
	
	
		OCR Eval
	

A small, fixed evaluation set of synthetic Arabic document images with layout
annotations — the held-out companion to OCRDataMtnra/ocr_data.
Do not train on this. It exists so OCR models trained on ocr_data can be scored on
unseen pages from the same generator.

	
		




		
Originals
1500 (lossless PNG + JSON)


Augmented
1500 — exactly one variant per original (lossless PNG + JSON)


Shards
2 (data/shard_001.tar, data_aug/shard_001_aug1.tar)


Templates
the same 14… See the full description on the dataset page: https://huggingface.co/datasets/OCRDataMtnra/ocr_eval. |
| [OCRDataMtnra/ocr_data](https://huggingface.co/datasets/OCRDataMtnra/ocr_data) | 2026-10-19 | text-recognition | candidate | 
	
		
	
	
		ocr_data
	

Synthetic Arabic document images with layout annotations, for OCR training.

	
		
	
	
		Layout
	

WebDataset .tar shards. Files sharing a basename are one sample, so the image
becomes the png/jpg column and the annotation the json column.
data/shard_001.tar ... data/shard_103.tar                 originals (PNG + JSON)
data_aug/shard_001_aug1.tar ... data_aug/shard_103_aug3.tar   augmented variants (JPEG + JSON)

Each shard holds up to 9990 samples (~1 GB). data/ and… See the full description on the dataset page: https://huggingface.co/datasets/OCRDataMtnra/ocr_data. |
| [Leazschaefer/toy-document-ocr20](https://huggingface.co/datasets/Leazschaefer/toy-document-ocr20) | 2026-10-19 | text-recognition | candidate | 
	
		
	
	
		Document OCR Multimodal3 Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Multimodal3 records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/Leazschaefer/toy-document-ocr20. |
| [cvbertrand/dissertation-document-ocr](https://huggingface.co/datasets/cvbertrand/dissertation-document-ocr) | 2026-10-19 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Video Text data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/cvbertrand/dissertation-document-ocr. |
| [blragarwal/document-ocr-sensor-fusion](https://huggingface.co/datasets/blragarwal/document-ocr-sensor-fusion) | 2026-10-19 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/blragarwal/document-ocr-sensor-fusion. |
| [bicolino34/uk-wikisource-OCR-full](https://huggingface.co/datasets/bicolino34/uk-wikisource-OCR-full) | 2026-10-19 | text-recognition | candidate | — |
| [aicrazy124/ocr-model-zips](https://huggingface.co/datasets/aicrazy124/ocr-model-zips) | 2026-10-19 | text-recognition | candidate | 
	
		
	
	
		OCR model zips (full checkpoints)
	

Complete Hugging Face snapshots including weights:

echo840/MonkeyOCR-pro-3B
stepfun-ai/GOT-OCR2_0

Each zip is a full repo dump (configs, tokenizers, and checkpoints).
 |
| [nukafever/signalisation-routiere-ocr](https://huggingface.co/datasets/nukafever/signalisation-routiere-ocr) | 2026-10-18 | text-recognition | candidate | 
	
		
	
	
		Traffic Sign Benchmark · Regulatory, Warning & Direction Placards
	


Regulatory road signs, danger warnings, street name plates and traffic guidance in real scenes (900+ photos).Complete authentic collection photographed on the ground by Henry St John (Author & Photographer, nukafever.com).





	
		
	
	
		📸 Dataset Preview Sample
	


  
    NKF-HDW3ZSGNProfessional Camera
    NKF-AZ8FNB3AProfessional Camera
    NKF-7TBVJN8HProfessional Camera
    NKF-EVFZ7HNAProfessional Camera… See the full description on the dataset page: https://huggingface.co/datasets/nukafever/signalisation-routiere-ocr. |
| [nukafever/ocr-enseignes](https://huggingface.co/datasets/nukafever/ocr-enseignes) | 2026-10-18 | text-recognition | candidate | 
	
		
	
	
		Ground-Truth OCR · Real-World Street & Signboard Dataset
	


Real shop signs, street placards, graffiti, urban typography and text in natural scenes (1,100+ photos).Complete authentic collection photographed on the ground by Henry St John (Author & Photographer, nukafever.com).





	
		
	
	
		📸 Dataset Preview Sample
	


  
    NKF-VDA9D6MAProfessional Camera
    NKF-YXXUHSNZProfessional Camera
    NKF-EQU4AQPWProfessional Camera
    NKF-56UQEYMHProfessional Camera
  



Above:… See the full description on the dataset page: https://huggingface.co/datasets/nukafever/ocr-enseignes. |
| [heyvamshii/synthetic-receipts-ocr-json](https://huggingface.co/datasets/heyvamshii/synthetic-receipts-ocr-json) | 2026-10-18 | text-recognition | candidate | — |
| [danielwdw/assignment-document-ocr76](https://huggingface.co/datasets/danielwdw/assignment-document-ocr76) | 2026-10-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Image Depth data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/danielwdw/assignment-document-ocr76. |
| [jai9999/hindi-english-line-ocr](https://huggingface.co/datasets/jai9999/hindi-english-line-ocr) | 2026-10-17 | text-recognition | candidate | 
	
		
	
	
		Hindi-English Line OCR Dataset
	

Printed Hindi, English, and mixed-script line images from scanned documents, rendered PDFs, and synthetic text. Images are embedded directly in Parquet format with exact Unicode transcriptions. This final release contains 98,195 verified line crops organized into standard training, validation, and test splits.

	
		
	
	
		Splits and Script Distribution
	


	
		
Split
Real
Synthetic
Total


		
train
8,833
83,000
91,833


validation
1,224
2,000
3,224… See the full description on the dataset page: https://huggingface.co/datasets/jai9999/hindi-english-line-ocr. |
| [GJoeRC/my-ocr-test-files](https://huggingface.co/datasets/GJoeRC/my-ocr-test-files) | 2026-10-17 | text-recognition | candidate | — |
| [Ali000007/Urdu-Ocr-Dataset](https://huggingface.co/datasets/Ali000007/Urdu-Ocr-Dataset) | 2026-10-17 | text-recognition | candidate | 
	
		
	
	
		Urdu Shayari OCR Dataset (50k Pages)
	


	
		
	
	
		Dataset Description
	

This is a large-scale, synthetically generated dataset designed for Urdu OCR (Optical Character Recognition), specifically focusing on the Nastaliq script. It contains 50,000 high-quality, full-page images of Urdu Shayari (Poetry) along with their exact ground-truth text transcriptions.
This dataset is intended to fine-tune Vision-Language Models (VLMs) like Qwen2-VL-2B, Qaari-Urdu, or TrOCR for extracting… See the full description on the dataset page: https://huggingface.co/datasets/Ali000007/Urdu-Ocr-Dataset. |
| [OCR-Data/Multi-Lang-OCR](https://huggingface.co/datasets/OCR-Data/Multi-Lang-OCR) | 2026-10-16 | text-recognition | candidate | — |
| [Mobiusi/Korean-Workplace-Document-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Korean-Workplace-Document-Understanding-Dataset) | 2026-10-16 | document-parsing | candidate | 
	
		
	
	
		Korean Workplace Document Understanding Dataset
	

Designed for Korean for Business learning and document understanding, this resource contains JSON-structured samples of common workplace materials, including emails, meeting notices, schedules, internal process guides, leave policies, and handover documents. Annotations cover document categories and topics, tasks and assignees, deadlines, request intent, priority, execution conditions, and implied collaboration relationships… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Korean-Workplace-Document-Understanding-Dataset. |
| [Mobiusi/Korean-Housing-And-Rental-Document-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Korean-Housing-And-Rental-Document-Understanding-Dataset) | 2026-10-16 | document-parsing | candidate | 
	
		
	
	
		Korean Housing and Rental Document Understanding Dataset
	

This dataset provides structured JSON samples of Korean housing and rental documents, including property listings, move-in guides, maintenance fee notices, repair announcements, and simplified rental terms. Annotations capture fee breakdowns, living conditions, assigned responsibilities, prohibitions, action steps, key terms, and interpretation notes. It supports training and evaluating models that interpret everyday… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Korean-Housing-And-Rental-Document-Understanding-Dataset. |
| [Mobiusi/Korean-Document-Ambiguity-And-Implicit-Meaning-Understanding-Benchmark-Dataset](https://huggingface.co/datasets/Mobiusi/Korean-Document-Ambiguity-And-Implicit-Meaning-Understanding-Benchmark-Dataset) | 2026-10-16 | other | candidate | 
	
		
	
	
		Korean Document Ambiguity and Implicit Meaning Understanding Benchmark Dataset
	

This benchmark covers challenging phenomena in Korean documents, including omitted subjects, honorific tone, negation, conditional exceptions, ambiguous references, polysemy, and polite refusals. Its JSON records organize the source document, ambiguity points, candidate interpretations, correct semantics, and semantic parses. The examples support domain-specific supervised fine-tuning and evaluation… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Korean-Document-Ambiguity-And-Implicit-Meaning-Understanding-Benchmark-Dataset. |
| [Jktivan1998/dl-document-ocr](https://huggingface.co/datasets/Jktivan1998/dl-document-ocr) | 2026-10-16 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.… See the full description on the dataset page: https://huggingface.co/datasets/Jktivan1998/dl-document-ocr. |
| [hari31416/hindi-english-line-ocr](https://huggingface.co/datasets/hari31416/hindi-english-line-ocr) | 2026-10-16 | text-recognition | candidate | 
	
		
	
	
		Hindi-English Line OCR Dataset
	

Printed Hindi, English, and mixed-script line images from scanned documents, rendered PDFs, and synthetic text. Images are embedded directly in Parquet format with exact Unicode transcriptions. This final release contains 98,195 verified line crops organized into standard training, validation, and test splits.

	
		
	
	
		Splits and Script Distribution
	


	
		
Split
Real
Synthetic
Total


		
train
8,833
83,000
91,833


validation
1,224
2,000
3,224… See the full description on the dataset page: https://huggingface.co/datasets/hari31416/hindi-english-line-ocr. |
| [SOTAagi2030/Proof-Bank-OCR-Consensus-229](https://huggingface.co/datasets/SOTAagi2030/Proof-Bank-OCR-Consensus-229) | 2026-10-15 | text-recognition | candidate | 
	
		
	
	
		Proof Bank OCR Consensus
	

This release distills 18 submitted corrections into reviewer-level votes.

	
		
	
	
		Release totals
	


Retained votes: 12
Consensus slots reviewed: 4
Accepted corrections: 2
No-quorum slots: 1
No-majority slots: 1
Public pages represented by the authority: 2

Only accepted correction text is included in the public correction stream.
 |
| [Seoul12/khmer-ocr-handwriting-demo](https://huggingface.co/datasets/Seoul12/khmer-ocr-handwriting-demo) | 2026-10-15 | handwriting-recognition, text-recognition | candidate | — |
| [pinballankita/learn-document-ocr-2024](https://huggingface.co/datasets/pinballankita/learn-document-ocr-2024) | 2026-10-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Depth metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/pinballankita/learn-document-ocr-2024. |
| [Mobiusi/Patent-Infringement-Pleadings-Document-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Patent-Infringement-Pleadings-Document-Understanding-Dataset) | 2026-10-15 | document-parsing | candidate | 
	
		
	
	
		Patent Infringement Pleadings Document Understanding Dataset
	

This dataset covers complaints, statements of defense, counterclaims, legal briefs, and other written submissions in patent infringement cases. Its structured content focuses on case and patent details, disputed facts, claim-by-claim infringement comparisons, party positions, defense arguments, evidence references, and cited legal authorities. It supports domain-specific training, information retrieval, legal analysis… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Patent-Infringement-Pleadings-Document-Understanding-Dataset. |
| [Mobiusi/Legal-Document-Understanding-Dataset-For-Trade-Secret-Misappropriation-Cases](https://huggingface.co/datasets/Mobiusi/Legal-Document-Understanding-Dataset-For-Trade-Secret-Misappropriation-Cases) | 2026-10-15 | document-parsing | candidate | 
	
		
	
	
		Legal Document Understanding Dataset for Trade Secret Misappropriation Cases
	

This dataset covers pleadings, evidence review opinions, and judicial decisions in trade secret misappropriation cases, addressing issues such as secrecy, reasonable confidentiality measures, access, use or disclosure, causation, and damages. Its structured information includes document types, case parties, claims and defenses, evidence, element analysis, and judgments, supporting models that interpret… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Legal-Document-Understanding-Dataset-For-Trade-Secret-Misappropriation-Cases. |
| [Mobiusi/Commercial-Litigation-Motion-Document-Semantic-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Motion-Document-Semantic-Understanding-Dataset) | 2026-10-15 | document-parsing | candidate | 
	
		
	
	
		Commercial Litigation Motion Document Semantic Understanding Dataset
	

This benchmark covers commercial litigation filings, including motions to dismiss, motions for summary judgment, motions to exclude evidence, and briefs supporting or opposing those motions. It organizes information on motion type and position, targets, applicable standards, argument chains, cited facts, legal authorities, and requested rulings. Use it to evaluate legal document understanding, argument… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Motion-Document-Semantic-Understanding-Dataset. |
| [Mobiusi/Commercial-Litigation-Discovery-Document-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Discovery-Document-Understanding-Dataset) | 2026-10-15 | document-parsing | candidate | 
	
		
	
	
		Commercial Litigation Discovery Document Understanding Dataset
	

This dataset covers commercial litigation discovery documents, including interrogatories, requests for production, requests for admission, responses, objections, and supplemental responses. It focuses on analyzing the scope of requests, response positions, grounds for objections, reservations, and disputed issues, with fields for extracting item-level details and case context. It supports legal document analysis… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Discovery-Document-Understanding-Dataset. |
| [Mobiusi/Commercial-Litigation-Confidentiality-And-Privilege-Document-Understanding-Evalu](https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Confidentiality-And-Privilege-Document-Understanding-Evalu) | 2026-10-15 | document-parsing | candidate | 
	
		
	
	
		Commercial Litigation Confidentiality and Privilege Document Understanding Evaluation Dataset
	

This dataset focuses on protective orders, privilege logs, sealing motions, confidentiality designation challenges, and related court rulings in commercial litigation. It captures key elements such as protected information categories, grounds for protection, disclosure restrictions, dispute scope, and case outcomes through source documents and structured semantic annotations. It… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Confidentiality-And-Privilege-Document-Understanding-Evalu. |
| [michaelreye/document-ocr-text-tabular-v2-2024](https://huggingface.co/datasets/michaelreye/document-ocr-text-tabular-v2-2024) | 2026-10-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Text Tabular metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/michaelreye/document-ocr-text-tabular-v2-2024. |
| [Ali000007/urdu-shayari-ocr-lines](https://huggingface.co/datasets/Ali000007/urdu-shayari-ocr-lines) | 2026-10-15 | text-recognition | candidate | — |
| [QuarterMill26/qv5-308-bhl-tesseract-ocr](https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-tesseract-ocr) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR using Tesseract
	

This dataset contains OCR results from images in finebooks/bhl-impact-gt using Tesseract, the classical open-source CPU OCR engine — a cheap, no-GPU baseline alongside the VLM OCR recipes.

	
		
	
	
		Processing Details
	


Source Dataset: finebooks/bhl-impact-gt
Engine: Tesseract 5.3.0
Language(s): eng
Number of Samples: 20
Processing Time: 1.4 min
Processing Date: 2026-10-14 09:57 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output… See the full description on the dataset page: https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-tesseract-ocr. |
| [QuarterMill26/qv5-308-bhl-pp-ocrv6](https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-pp-ocrv6) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		OCR with PP-OCRv6 Medium
	

Plain-text OCR results for images from finebooks/bhl-impact-gt, produced by
PaddlePaddle's PP-OCRv6
medium pipeline (34.5M (22M det + 19M rec)).

	
		
	
	
		Processing details
	


Source: finebooks/bhl-impact-gt
Model: PP-OCRv6_medium (PP-OCRv6_medium_det + PP-OCRv6_medium_rec)
Tier: medium (34.5M (22M det + 19M rec))
Recognition accuracy: 83.2%
Languages: 50 languages (zh, zh-Hant, en, ja + 46 Latin-script)
Engine: paddle_static
Samples: 20
Processing… See the full description on the dataset page: https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-pp-ocrv6. |
| [QuarterMill26/qv5-308-bhl-firered-ocr](https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-firered-ocr) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR using FireRed-OCR
	

This dataset contains OCR results from images in finebooks/bhl-impact-gt using FireRed-OCR, a 2.1B model fine-tuned from Qwen3-VL-2B-Instruct.

	
		
	
	
		Processing Details
	


Source Dataset: finebooks/bhl-impact-gt
Model: FireRedTeam/FireRed-OCR
Number of Samples: 20
Processing Time: 6.6 min
Processing Date: 2026-10-14 11:23 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset Split: train
Batch Size: 16
Max… See the full description on the dataset page: https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-firered-ocr. |
| [QuarterMill26/qv5-308-bhl-deepseek-ocr](https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-deepseek-ocr) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR using DeepSeek-OCR
	

This dataset contains markdown-formatted OCR results from images in finebooks/bhl-impact-gt using DeepSeek-OCR.

	
		
	
	
		Processing Details
	


Source Dataset: finebooks/bhl-impact-gt
Model: deepseek-ai/DeepSeek-OCR
Number of Samples: 20
Processing Time: 5.8 minutes
Processing Date: 2026-10-14 12:08 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset Split: train
Resolution Mode: gundam
Base Size: 1024
Image… See the full description on the dataset page: https://huggingface.co/datasets/QuarterMill26/qv5-308-bhl-deepseek-ocr. |
| [Iusokolov/thesis-document-ocr](https://huggingface.co/datasets/Iusokolov/thesis-document-ocr) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Text Tabular metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Iusokolov/thesis-document-ocr. |
| [Formian-Labs/ocra-v2.1-agreement-tests](https://huggingface.co/datasets/Formian-Labs/ocra-v2.1-agreement-tests) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		O-CRA V2.1 — agreement tests and sample evaluations
	

The evidence behind the method. Published so that the O-CRA framework can be examined directly.
This is the companion to the paper. The paper makes a claim that the disposition of a model is
visible in the evaluations it produces rather than in the scores it returns. This dataset contains
the material to check that claim.
Two files:

	
		
File
What it is
Rows


		
ocra-agreement-tests.jsonl
the twelve agreement tests: scenario… See the full description on the dataset page: https://huggingface.co/datasets/Formian-Labs/ocra-v2.1-agreement-tests. |
| [emgena/multimodal_document_ocr_hallucination_guard_teaser](https://huggingface.co/datasets/emgena/multimodal_document_ocr_hallucination_guard_teaser) | 2026-10-14 | text-recognition | candidate | 
	
		
	
	
		👁️ Financial Document OCR Table Transposition & Number Fabricator Guard (50-Sample Evaluation Teaser)
	


Official Evaluation Teaser by Emgena AI Labs.Contains 50 verified production trajectories for multi-modal agent safety, coordinate grounding and vision protection.



	
		
	
	
		🎁 Full Enterprise MCP Suite (500 Trajektorien + Turnkey Zero-Latency Engine)
	

Die vollständige Version enthält 500 AST-geprüfte Trajektorien, 30 Produktions-Incidents, den Zero-Dependency MCP Server… See the full description on the dataset page: https://huggingface.co/datasets/emgena/multimodal_document_ocr_hallucination_guard_teaser. |
| [Meddies/ocr-synthetic](https://huggingface.co/datasets/Meddies/ocr-synthetic) | 2026-10-13 | text-recognition | candidate | — |
| [kxkowalczyk/document-ocr-pointcloud-text](https://huggingface.co/datasets/kxkowalczyk/document-ocr-pointcloud-text) | 2026-10-13 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Pointcloud Text data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/kxkowalczyk/document-ocr-pointcloud-text. |
| [justintdoj/document-ocr-image-depth-clean](https://huggingface.co/datasets/justintdoj/document-ocr-image-depth-clean) | 2026-10-13 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Image Depth data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


loader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/justintdoj/document-ocr-image-depth-clean. |
| [Duong2004/document-ocr-corpus](https://huggingface.co/datasets/Duong2004/document-ocr-corpus) | 2026-10-13 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Video Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/Duong2004/document-ocr-corpus. |
| [ahmedsamirtarjama/arabic-ocr-research-evals](https://huggingface.co/datasets/ahmedsamirtarjama/arabic-ocr-research-evals) | 2026-10-13 | text-recognition | candidate | — |
| [ahmedsamirtarjama/arabic-ocr-research-data](https://huggingface.co/datasets/ahmedsamirtarjama/arabic-ocr-research-data) | 2026-10-13 | text-recognition | candidate | Pack project data into ~1 GB tar shards and push to the public HF dataset repos (replaces the slow per-file upload).
usage: HF_TOKEN=... hf_pack_push.py
Repo ahmedsamirtarjama/arabic-ocr-research-data:
  unified/.jsonl                 labels/targets; their "image" fields are paths relative to unified/
  unified_images/-NNN.tar    image shards; extract into unified/:  for f in unified_images/.tar; do tar -xf $f -C unified; done
  test/, dev_lowres/              held-out test splits… See the full description on the dataset page: https://huggingface.co/datasets/ahmedsamirtarjama/arabic-ocr-research-data. |
| [tanishaiwozo/high-quality-invoice-images-for-ocr](https://huggingface.co/datasets/tanishaiwozo/high-quality-invoice-images-for-ocr) | 2026-10-12 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Dataset Card for high_quality_invoice_images_ocr
	


This is a FiftyOne dataset containing 8,181 high-quality synthetic invoice images for OCR and document understanding tasks. The dataset includes 1,489 fully annotated samples with structured JSON metadata and raw OCR text, plus 6,692 unannotated images for semi-supervised learning or annotation projects.

	
		
	
	
		Installation
	

If you haven't already, install FiftyOne:
pip install -U fiftyone


	
		
	
	
		Usage
	

import… See the full description on the dataset page: https://huggingface.co/datasets/tanishaiwozo/high-quality-invoice-images-for-ocr. |
| [Mobiusi/Commercial-Litigation-Pleading-And-Response-Document-Understanding-Dataset](https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Pleading-And-Response-Document-Understanding-Dataset) | 2026-10-12 | document-parsing | candidate | 
	
		
	
	
		Commercial Litigation Pleading and Response Document Understanding Dataset
	

This dataset covers complaints, answers, and counterclaims used in commercial litigation, pairing source document text with structured understanding annotations. Its fields capture parties, assertions, case facts, disputed issues, admissions or denials, and requests for relief, supporting the extraction of key information and interpretation of pleading semantics. It is suitable for legal document… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Commercial-Litigation-Pleading-And-Response-Document-Understanding-Dataset. |
| [Ethandiazeli/document-ocr-image-audio-benchmark-2023](https://huggingface.co/datasets/Ethandiazeli/document-ocr-image-audio-benchmark-2023) | 2026-10-12 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Audio metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Ethandiazeli/document-ocr-image-audio-benchmark-2023. |
| [cvusk/japanese-insurance-document-understanding-retrieval](https://huggingface.co/datasets/cvusk/japanese-insurance-document-understanding-retrieval) | 2026-10-12 | other | candidate | 
	
		
	
	
		Japanese Insurance Policy Retrieval Evaluation Set (synthetic, derived ground truth)
	

A retrieval evaluation set over fully synthetic Japanese insurance policy
documents — 9,456 passages, 8,824 queries in 10 families and
25,435 relevance judgements. The passages are cut along the real structure of
each policy (article, paragraph, table row, defined term, figure), not by a fixed
window, and the judgements are derived from the generator's ground truth, not
from human pooling.

The… See the full description on the dataset page: https://huggingface.co/datasets/cvusk/japanese-insurance-document-understanding-retrieval. |
| [cvusk/japanese-insurance-document-understanding-calculation](https://huggingface.co/datasets/cvusk/japanese-insurance-document-understanding-calculation) | 2026-10-12 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Japanese Insurance Document Understanding — Calculation (synthetic, with ground-truth programs and test cases)
	

完全に架空の日本語保険約款 100 文書に、機械生成した計算・判定の規定
（条・表・算式・図）を足し、その正解プログラム（Python）とテストケースを
同じ計算仕様から作ったデータセットです。
「約款のこの条を読んで、支払額を計算する関数を書けるか」を測れます。
文言・正解プログラム・テストの期待値はすべて同じ計算仕様から機械的に作ってあるので、
三者がずれることが原理的に起きません。

	
		
項目
実測


		
文書
100（8 種目・既定の約款 67 件）


種目
auto 13・golf 12・group 9・health 16・life 11・oneday 12・quake 14・travel 13


計算・判定の規定（ルール）
324


テストケース
7,444（boundary 2,809・example… See the full description on the dataset page: https://huggingface.co/datasets/cvusk/japanese-insurance-document-understanding-calculation. |
| [cvusk/japanese-insurance-document-understanding](https://huggingface.co/datasets/cvusk/japanese-insurance-document-understanding) | 2026-10-12 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Japanese Insurance Policy Document Understanding (synthetic, with full ground truth)
	

113 synthetic Japanese insurance policy documents rendered to PDF, each paired
with complete, machine-generated ground truth — page text, the clause tree
(part / chapter / article / paragraph / item), tables, figures, cross-references,
defined terms, bounding boxes, reading order, and 5,085 QA pairs. Every company,
product, pet name, contact detail, form number and amount is fictional; no… See the full description on the dataset page: https://huggingface.co/datasets/cvusk/japanese-insurance-document-understanding. |
| [cvusk/japanese-contract-document-understanding-retrieval](https://huggingface.co/datasets/cvusk/japanese-contract-document-understanding-retrieval) | 2026-10-12 | other | candidate | 
	
		
	
	
		Japanese Contract Retrieval Evaluation Set (synthetic, derived ground truth)
	

A retrieval evaluation set over fully synthetic Japanese business contracts — 1,691 passages, 2,664 queries and 6,584 relevance judgements. The passages are cut along the real structure of each contract (article, paragraph, table, figure, defined term), not by a fixed window, and the judgements are derived from the generator's ground truth, not from human pooling.

The documents themselves (PDF, 150 dpi… See the full description on the dataset page: https://huggingface.co/datasets/cvusk/japanese-contract-document-understanding-retrieval. |
| [cvusk/japanese-contract-document-understanding-calculation](https://huggingface.co/datasets/cvusk/japanese-contract-document-understanding-calculation) | 2026-10-12 | other | candidate | 
	
		
	
	
		日本語契約書の計算・判定条項データセット（合成）
	

本物そっくりだが完全に架空の日本語ビジネス契約書と、そこに書かれた計算・判定条項の
計算仕様・正解プログラム・テストケースを対で持つ合成データセット。
「契約書から計算が必要な条項を見つけ、実装し、テストする」システムの評価用に作った。
計算仕様が唯一の正であり、契約書の文言・正解プログラム・テストの期待値は同じ仕様から
機械的に生成している。文言と式を別々に書いていないので三者はずれず、出力前に機械検査で
一致を確かめてある。
生成物は cc-by-4.0 で配布する（著作権表示：© 2026 Yusuke Shibui (shibuiwilliam)）。本文は LICENSE。

English summary

Synthetic Japanese business contracts (entirely fictional, no real templates reproduced)
paired with machine-checked ground truth for the… See the full description on the dataset page: https://huggingface.co/datasets/cvusk/japanese-contract-document-understanding-calculation. |
| [cvusk/japanese-contract-document-understanding](https://huggingface.co/datasets/cvusk/japanese-contract-document-understanding) | 2026-10-12 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Japanese Contract Document Understanding (synthetic, with full ground truth)
	

100 synthetic Japanese business contracts rendered to PDF, each paired with complete, machine-generated ground truth — page text, clause tree (chapter / article / paragraph / item), tables, figures, cross-references, party roles, bounding boxes, reading order, and 4,500 QA pairs. Every company, person, address, amount and document number is fictional; nothing is copied from real templates.

100… See the full description on the dataset page: https://huggingface.co/datasets/cvusk/japanese-contract-document-understanding. |
| [bryan-li/assignment-document-ocr](https://huggingface.co/datasets/bryan-li/assignment-document-ocr) | 2026-10-12 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Audio Video metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/bryan-li/assignment-document-ocr. |
| [Bhashini-IITJ/Bharat-Scene-Text-Dataset](https://huggingface.co/datasets/Bhashini-IITJ/Bharat-Scene-Text-Dataset) | 2026-10-12 | text-recognition | candidate | 
	
		
	
	
		Bharat Scene Text Dataset (BSTD) v17.58
	

BSTD is a benchmark for Indian-language scene text: 6,582 scene images with 126,292
manually annotated text regions (polygons, transcriptions, and script labels). Labels cover
English and Indic languages, including Assamese, Bengali, Gujarati, Hindi, Kannada,
Malayalam, Marathi, Odia, Punjabi, Tamil, and Telugu.

	
		
	
	
		Project Links
	


Project page
GitHub repository
Interactive Hugging Face Space


	
		
	
	
		Configurations… See the full description on the dataset page: https://huggingface.co/datasets/Bhashini-IITJ/Bharat-Scene-Text-Dataset. |
| [varadsrivastava/financial-chart-ocr](https://huggingface.co/datasets/varadsrivastava/financial-chart-ocr) | 2026-10-11 | text-recognition | candidate | 
	
		
	
	
		Financial Chart OCR
	

Financial charts paired with gold markdown tables, for chart-to-table
extraction and for deriving chart question-answering supervision. The release
accompanies the ICAIF '26 paper From Curriculum to Rehearsal Learning: Towards
Small Financial Chart VLMs, and includes the paper's 50-chart held-out
extraction benchmark.

	
		
config
split
charts
what it is


		
natural
train
199
real charts cropped from public financial disclosures


natural
benchmark
50
real… See the full description on the dataset page: https://huggingface.co/datasets/varadsrivastava/financial-chart-ocr. |
| [pixend/Persian_Manuscript_OCR](https://huggingface.co/datasets/pixend/Persian_Manuscript_OCR) | 2026-10-11 | text-recognition | candidate | — |
| [Nexuss0781/Geez-OCR-Dataset](https://huggingface.co/datasets/Nexuss0781/Geez-OCR-Dataset) | 2026-10-11 | text-recognition | candidate | — |
| [JoTalbot/perestoroha-ocr](https://huggingface.co/datasets/JoTalbot/perestoroha-ocr) | 2026-10-11 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Perestoroha OCR
	

Handwritten index cards containing a 20th-century scholarly transcription of the early 17th-century Ukrainian polemical text Perestoroha (Пересторога) by Iov Boretskyi (Lviv, 1605–1606). The cards preserve Old Ukrainian / Ruthenian orthography with archaic diacritics, historical letters (ѣ, ѳ, ѵ), and the source's distinctive line-by-line layout. Each record pairs a 300 DPI card image with line-aligned ground-truth text.
This dataset accompanies the paper… See the full description on the dataset page: https://huggingface.co/datasets/JoTalbot/perestoroha-ocr. |
| [a7x3a/kurdish-real-books-ocr-v1](https://huggingface.co/datasets/a7x3a/kurdish-real-books-ocr-v1) | 2026-10-11 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		QAI Kurdish Real Books OCR Dataset v1 (kurdish-real-books-ocr-v1)
	

A production-grade, meticulously curated dataset of 4,100 high-resolution line crops and verified ground-truth text in Central Kurdish (Sorani / کوردیی ناوەندی) in Arabic-Kurdish script.
Curated specifically for OCR model training, fine-tuning, and benchmarking on real published books, eliminating synthetic distribution drift and ensuring robust recognition across complex typographic layouts.


	
		
	
	
		📊… See the full description on the dataset page: https://huggingface.co/datasets/a7x3a/kurdish-real-books-ocr-v1. |
| [syamjithnk/ocr-numeral-fidelity](https://huggingface.co/datasets/syamjithnk/ocr-numeral-fidelity) | 2026-10-10 | text-recognition | candidate | 
	
		
	
	
		OCR numeral fidelity
	

Syamjith NK · Independent Researcher · Abu Dhabi, UAE
Archived outputs and corrected scores for When OCR Changes the Script, Does It Preserve the Number? A Controlled Evaluation of Numeral Recognition. Public preprint; not peer reviewed.
Paper, code and demonstration · Full versioned research archive and preprint · Analysis repository

	
		
	
	
		What is included
	

This dataset contains 7,000 archived trial records from five OCR-capable models: 4,000 core… See the full description on the dataset page: https://huggingface.co/datasets/syamjithnk/ocr-numeral-fidelity. |
| [mlx-community/LaTeX_OCR](https://huggingface.co/datasets/mlx-community/LaTeX_OCR) | 2026-10-10 | text-recognition | candidate | 1% sampled from https://huggingface.co/datasets/linxy/LaTeX_OCR
 |
| [tobiasfis1985/phd-document-ocr2](https://huggingface.co/datasets/tobiasfis1985/phd-document-ocr2) | 2026-10-09 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Text Tabular records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/tobiasfis1985/phd-document-ocr2. |
| [Seoul12/khmer-ocr-selected-demo](https://huggingface.co/datasets/Seoul12/khmer-ocr-selected-demo) | 2026-10-09 | text-recognition | candidate | 
	
		
	
	
		Selected successful Khmer OCR demo examples
	

20 cropped text-line images verified with Architecture 3 best.pt (step 87,000).
These examples were selected after screening 40 images from the source validation split. This dataset is for demonstrating inference, not measuring general accuracy. Full predictions, including failures, are in screening_results.json. No claim of writer-independent testing or absence of overlap across source corpora is made.
Source:… See the full description on the dataset page: https://huggingface.co/datasets/Seoul12/khmer-ocr-selected-demo. |
| [Ppereir-arodrigo/document-ocr-sensor-fusion-mini](https://huggingface.co/datasets/Ppereir-arodrigo/document-ocr-sensor-fusion-mini) | 2026-10-09 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/Ppereir-arodrigo/document-ocr-sensor-fusion-mini. |
| [Mobiusi/Scaffolding-Design-And-Load-Specification-Document-Understanding-Benchmark](https://huggingface.co/datasets/Mobiusi/Scaffolding-Design-And-Load-Specification-Document-Understanding-Benchmark) | 2026-10-09 | document-parsing | candidate | 
	
		
	
	
		Scaffolding Design and Load Specification Document Understanding Benchmark
	

This benchmark focuses on web text covering scaffolding design guidance, load classifications, and configuration restrictions. Its questions test whether a model can interpret relationships among numerical conditions, applicable configurations, and limitations using the source text. Each record includes a source document, question, reference answer, supporting evidence, and a summary of constraint… See the full description on the dataset page: https://huggingface.co/datasets/Mobiusi/Scaffolding-Design-And-Load-Specification-Document-Understanding-Benchmark. |
| [JinghIzKing/OCR-Synthetic-Multilingual-v1](https://huggingface.co/datasets/JinghIzKing/OCR-Synthetic-Multilingual-v1) | 2026-10-09 | text-detection, text-recognition | candidate | 
	
		
	
	
		OCR-Synthetic-Multilingual-v1
	


	
		
	
	
		Dataset Description
	

Large-scale synthetically generated OCR training dataset for multilingual text detection and recognition. The data was produced using a heavily modified and extended version of SynthDoG (Synthetic Document Generator), originally introduced in the Donut project by Kim et al.
This dataset was used to train Nemotron OCR v2, a state-of-the-art multilingual OCR model that is part of the NVIDIA NeMo Retriever collection.… See the full description on the dataset page: https://huggingface.co/datasets/JinghIzKing/OCR-Synthetic-Multilingual-v1. |
| [Itojerry/document-ocr-pointcloud-text-clean](https://huggingface.co/datasets/Itojerry/document-ocr-pointcloud-text-clean) | 2026-10-09 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Pointcloud Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/Itojerry/document-ocr-pointcloud-text-clean. |
| [heitorcqiq/document-ocr-collection](https://huggingface.co/datasets/heitorcqiq/document-ocr-collection) | 2026-10-09 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Image Audio inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/heitorcqiq/document-ocr-collection. |
| [sophiaramos/postdoc-document-ocr](https://huggingface.co/datasets/sophiaramos/postdoc-document-ocr) | 2026-10-08 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


loader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/sophiaramos/postdoc-document-ocr. |
| [RfKnowledge/wp3-finepdfs-ocr-evaluation](https://huggingface.co/datasets/RfKnowledge/wp3-finepdfs-ocr-evaluation) | 2026-10-08 | text-recognition | candidate | — |
| [OCR-Data/ocr_eval](https://huggingface.co/datasets/OCR-Data/ocr_eval) | 2026-10-08 | text-recognition | candidate | 
	
		
	
	
		OCR Eval
	

A small, fixed evaluation set of synthetic Arabic document images with layout
annotations — the held-out companion to OCR-Data/ocr_data.
Do not train on this. It exists so OCR models trained on ocr_data can be scored on
unseen pages from the same generator.

	
		




		
Originals
1500 (lossless PNG + JSON)


Augmented
1500 — exactly one variant per original (lossless PNG + JSON)


Shards
2 (data/shard_001.tar, data_aug/shard_001_aug1.tar)


Templates
the same 14… See the full description on the dataset page: https://huggingface.co/datasets/OCR-Data/ocr_eval. |
| [jamesmzmp/document-ocr-sensor-fusion-clean](https://huggingface.co/datasets/jamesmzmp/document-ocr-sensor-fusion-clean) | 2026-10-08 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/jamesmzmp/document-ocr-sensor-fusion-clean. |
| [albertklorer/safedocs-ocr-newmath-sft-20480-20261007](https://huggingface.co/datasets/albertklorer/safedocs-ocr-newmath-sft-20480-20261007) | 2026-10-08 | formula-recognition, text-recognition | candidate | 
	
		
	
	
		SafeDocs OCR new-math SFT
	

This public dataset contains the exact 20,480 unique page examples used in the
2026-10-07/08 Qwen3.5-4B LoRA experiment, including the actual page images and
assistant Markdown transcriptions. It is not merely an index of local files.
There are 1,515 formula-containing pages (7.40%). The mixture adds 1,059 distinct
syntax-screened math pages rather than repeating a small math subset. Targets
have mixed provenance: source-reviewed examples and… See the full description on the dataset page: https://huggingface.co/datasets/albertklorer/safedocs-ocr-newmath-sft-20480-20261007. |
| [sgutierrezse/dl-document-ocr](https://huggingface.co/datasets/sgutierrezse/dl-document-ocr) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Audio metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/sgutierrezse/dl-document-ocr. |
| [IRUCAAI/Japanreceipt_ocr_v1.0](https://huggingface.co/datasets/IRUCAAI/Japanreceipt_ocr_v1.0) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		JapanReceipt OCR v1.0 / 日本語レシート OCR v1.0
	

Japanese receipt understanding with refined structured annotations.構造化アノテーションを再校訂した日本語レシート理解データセット。
Maintained by IRUCAAI. / IRUCAAI が整備・公開。

	
		
	
	
		English
	


	
		
	
	
		Overview
	

JapanReceipt OCR v1.0 is an annotation refinement release for Japanese receipt OCR and key information extraction (KIE). It publishes IRUCAAI's full_1260 corpus, pairing receipt images with structured reference annotations and an evaluation manifest. The… See the full description on the dataset page: https://huggingface.co/datasets/IRUCAAI/Japanreceipt_ocr_v1.0. |
| [ilhamanggraini/course-document-ocr](https://huggingface.co/datasets/ilhamanggraini/course-document-ocr) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Audio metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/ilhamanggraini/course-document-ocr. |
| [gsarch/ocrbench_500_lite](https://huggingface.co/datasets/gsarch/ocrbench_500_lite) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		ocrbench: 500-sample lite benchmark
	

500 evaluation examples sampled with seed 42. Sampling: uniform random rows without replacement.

	
		
	
	
		Sources and attribution
	


echo840/OCRBench, revision 92a54bd1384387c178d5a07140a2d85e0a3d12e1.

Original dataset and source-image terms apply; this subset does not relicense them. See the linked upstream datasets for their license and citation information.

	
		
	
	
		Reproducibility
	

subset.json records the pinned sources, selected… See the full description on the dataset page: https://huggingface.co/datasets/gsarch/ocrbench_500_lite. |
| [ddavisamber/document-ocr-audio-text](https://huggingface.co/datasets/ddavisamber/document-ocr-audio-text) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Audio Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/ddavisamber/document-ocr-audio-text. |
| [Chowderlena2002/document-ocr-dataset](https://huggingface.co/datasets/Chowderlena2002/document-ocr-dataset) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		Document OCR Multimodal3 Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Multimodal3 inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/Chowderlena2002/document-ocr-dataset. |
| [ANRICHARD/undergrad-document-ocr](https://huggingface.co/datasets/ANRICHARD/undergrad-document-ocr) | 2026-10-07 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Sensor Fusion data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/ANRICHARD/undergrad-document-ocr. |
| [nicoleherna90/document-ocr-data](https://huggingface.co/datasets/nicoleherna90/document-ocr-data) | 2026-10-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Audio Video data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/nicoleherna90/document-ocr-data. |
| [JerryLeeji/document-ocr-data](https://huggingface.co/datasets/JerryLeeji/document-ocr-data) | 2026-10-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Video Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/JerryLeeji/document-ocr-data. |
| [annaszymanski/document-ocr-dataset](https://huggingface.co/datasets/annaszymanski/document-ocr-dataset) | 2026-10-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Multimodal3 Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Multimodal3 data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/annaszymanski/document-ocr-dataset. |
| [alvesdiegopib/document-ocr-text-tabular](https://huggingface.co/datasets/alvesdiegopib/document-ocr-text-tabular) | 2026-10-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Text Tabular metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/alvesdiegopib/document-ocr-text-tabular. |
| [akme-lnyk/document-ocr-text-tabular-benchmark](https://huggingface.co/datasets/akme-lnyk/document-ocr-text-tabular-benchmark) | 2026-10-06 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Text Tabular inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/akme-lnyk/document-ocr-text-tabular-benchmark. |
| [Kumarakashsy/document-ocr-pointcloud-text](https://huggingface.co/datasets/Kumarakashsy/document-ocr-pointcloud-text) | 2026-10-05 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/Kumarakashsy/document-ocr-pointcloud-text. |
| [koussedia/nko-ocr-dataset](https://huggingface.co/datasets/koussedia/nko-ocr-dataset) | 2026-10-05 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		N'Ko OCR Dataset
	

Training dataset for N'Ko (ߒߞߏ) optical character recognition — the script of Manding languages (Bambara, Maninka, Dioula), ~50 million speakers in West Africa.
Built from scratch (Oct 2026) because no usable N'Ko OCR dataset existed anywhere.

	
		
	
	
		Contents
	


4,422 PNG images + transcriptions (.gt.txt) + Tesseract box files (.box)
2,211 unique N'Ko lines (Bambara, Mali), each rendered in 2 variants (clean 40pt / noisy 32pt)
2 fonts: Noto Sans NKo… See the full description on the dataset page: https://huggingface.co/datasets/koussedia/nko-ocr-dataset. |
| [Chauhan93/study-document-ocr](https://huggingface.co/datasets/Chauhan93/study-document-ocr) | 2026-10-04 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/Chauhan93/study-document-ocr. |
| [al00992/farsi-ocr-test-100](https://huggingface.co/datasets/al00992/farsi-ocr-test-100) | 2026-10-03 | text-recognition | candidate | — |
| [sagepond/ocr](https://huggingface.co/datasets/sagepond/ocr) | 2026-10-02 | text-recognition | candidate | — |
| [jktanggraini/document-ocr-sensor-fusion](https://huggingface.co/datasets/jktanggraini/document-ocr-sensor-fusion) | 2026-10-02 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


loader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/jktanggraini/document-ocr-sensor-fusion. |
| [fwgpiyawudk/Thai_Name-Addr_OCR](https://huggingface.co/datasets/fwgpiyawudk/Thai_Name-Addr_OCR) | 2026-10-02 | text-recognition | candidate | Thai Names are randomly generated from the PyThaiNLP Corpus: thai_female_names/thai_male_names + thai_family_names
Address (only sub-district, district, and province) are from: https://api.openadmindata.org/api/v1/countries/th.json
Other Address: house no -> randomly generated , village + street name -> from PyThaiNLP Corpus.
 |
| [albertklorer/safedocs-prime-ocr-20k-sft-80k-grpo](https://huggingface.co/datasets/albertklorer/safedocs-prime-ocr-20k-sft-80k-grpo) | 2026-10-02 | text-recognition | candidate | 
	
		
	
	
		Safedocs Prime OCR — 20K SFT / 80K GRPO
	

Canonical reward labels is outside all training data configurations. Preparation remains provisional until manifest.json confirms completion and training readiness.
Repository visibility: public. The legacy private/ path contains only canonical reward labels and references, excluded from all model-input dataset configurations. Raw judge annotations and preparation checkpoints are encrypted and excluded from dataset loading.
 |
| [wuvictor/document-ocr-video-text-clean](https://huggingface.co/datasets/wuvictor/document-ocr-video-text-clean) | 2026-10-01 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Video Text data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/wuvictor/document-ocr-video-text-clean. |
| [kwiatkowskibev/document-ocr-samples73](https://huggingface.co/datasets/kwiatkowskibev/document-ocr-samples73) | 2026-10-01 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Audio Video inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/kwiatkowskibev/document-ocr-samples73. |
| [CjangCjengh/novel-ocr-curated](https://huggingface.co/datasets/CjangCjengh/novel-ocr-curated) | 2026-10-01 | text-recognition | candidate | 
	
		
	
	
		小说扫图转录数据
	

扫描图片及对应的文字、段落与样式标注。
 |
| [vladlinv/ru-ocr-benchmark-hard](https://huggingface.co/datasets/vladlinv/ru-ocr-benchmark-hard) | 2026-09-30 | text-recognition | candidate | A text recognition benchmark with 2,196 cropped text images: real crops from Russian-language documents and synthetic examples. They vary in fonts, image quality, distortions, and content. The dataset is intentionally challenging and includes a wide range of difficult recognition cases. It is intended for comparing OCR models and is provided in the test split.

	
		
	
	
		Benchmark Results
	


	
		
Model
1-NED
Accuracy
CER
WER


		
PP-OCRv6 Medium RU
0.9242
48.95%
6.86%
23.45%


PP-OCRv6 Tiny… See the full description on the dataset page: https://huggingface.co/datasets/vladlinv/ru-ocr-benchmark-hard. |
| [Vbanerjeesem/document-ocr-data](https://huggingface.co/datasets/Vbanerjeesem/document-ocr-data) | 2026-09-30 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Vbanerjeesem/document-ocr-data. |
| [PiotrSty/slayer-ocr-experiment-evidence](https://huggingface.co/datasets/PiotrSty/slayer-ocr-experiment-evidence) | 2026-09-30 | text-recognition | candidate | 
	
		
	
	
		SLAYER-OCR experiment evidence registry
	

Evidence, metrics, predictions, environment records, result reports and the non-code artifact timeline recovered from GitHub. Failed and negative experiments are intentionally retained.

Source repository: PiotrStyla/OCR_engine
Source commit: 6c246e0cd79d2a36443cd147e56964dd826a4293
Registry generated: 2026-09-30T06:36:23.096415+00:00
Visibility: public
Integrity: see MANIFEST.jsonl and MANIFEST.sha256

Historical Polish spelling and… See the full description on the dataset page: https://huggingface.co/datasets/PiotrSty/slayer-ocr-experiment-evidence. |
| [PiotrSty/slayer-ocr-datasets](https://huggingface.co/datasets/PiotrSty/slayer-ocr-datasets) | 2026-09-30 | text-recognition | candidate | 
	
		
	
	
		SLAYER-OCR dataset registry
	

Scans, annotations, frozen benchmark inputs, development splits, review workspaces and clean layout candidates. Upstream provenance and license limitations remain attached to their source artifacts.

Source repository: PiotrStyla/OCR_engine
Source commit: 6c246e0cd79d2a36443cd147e56964dd826a4293
Registry generated: 2026-09-30T06:36:23.096415+00:00
Visibility: public
Integrity: see MANIFEST.jsonl and MANIFEST.sha256

Historical Polish spelling and… See the full description on the dataset page: https://huggingface.co/datasets/PiotrSty/slayer-ocr-datasets. |
| [itsle-onguo/phd-document-ocr](https://huggingface.co/datasets/itsle-onguo/phd-document-ocr) | 2026-09-30 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Audio records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/itsle-onguo/phd-document-ocr. |
| [crystallieli/phd-document-ocr](https://huggingface.co/datasets/crystallieli/phd-document-ocr) | 2026-09-30 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Image Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/crystallieli/phd-document-ocr. |
| [mohamedwasef/egyptian-official-documents-ocr](https://huggingface.co/datasets/mohamedwasef/egyptian-official-documents-ocr) | 2026-09-29 | text-recognition | candidate | 
	
		
	
	
		Egyptian Tax Legislation OCR
	

Page-level OCR dataset of scanned Egyptian tax legislation (laws and ministerial decisions published in the
Official Gazette, الجريدة الرسمية). Each row is one full page image with a structured transcription: typed layout
elements, article (section) links, document metadata, and the full page text.
Built for fine-tuning vision-language models on full-page Arabic document OCR, and for structure-aware RAG over legal text.

	
		
	
	
		Statistics… See the full description on the dataset page: https://huggingface.co/datasets/mohamedwasef/egyptian-official-documents-ocr. |
| [MarcoAlho/unlimited-ocr-olmocr-bench-results](https://huggingface.co/datasets/MarcoAlho/unlimited-ocr-olmocr-bench-results) | 2026-09-29 | text-recognition | candidate | — |
| [MarcoAlho/unlimited-ocr-olmocr-bench](https://huggingface.co/datasets/MarcoAlho/unlimited-ocr-olmocr-bench) | 2026-09-29 | text-recognition | candidate | — |
| [junyeong-nero/synthetic-ocr-images-ko-1M](https://huggingface.co/datasets/junyeong-nero/synthetic-ocr-images-ko-1M) | 2026-09-29 | text-recognition | candidate | 
	
		
	
	
		Synthetic OCR Dataset
	


Work in progress. This dataset is generated and uploaded shard by shard. 515,000 of 1,000,000 samples are available so far (train 463,500 / test 51,500, as of 2026-09-30 21:55 UTC). This card is regenerated when the last shard is uploaded, so the counts below are partial.

This repository contains a synthetic OCR dataset generated by the Synthetic OCR Image Generator pipeline.
It is intended for benchmarking and evaluating OCR or VLM systems on… See the full description on the dataset page: https://huggingface.co/datasets/junyeong-nero/synthetic-ocr-images-ko-1M. |
| [Hoshino121/steel-ocr-dataset](https://huggingface.co/datasets/Hoshino121/steel-ocr-dataset) | 2026-09-29 | text-recognition | candidate | 
	
		
	
	
		Steel OCR Dataset
	

鉄骨の手書き製品コード認識のための学習データセット。

	
		
	
	
		データセット構成
	

train_data/
├── det/                    # 検出モデル用
│   ├── train.txt           # 学習データラベル
│   ├── val.txt             # 検証データラベル
│   └── images/             # 画像ファイル (319枚)
└── rec/                    # 認識モデル用
    ├── rec_gt_train.txt    # 学習データラベル
    ├── rec_gt_val.txt      # 検証データラベル
    ├── dict.txt            # 文字辞書
    └── crop_img/           # クロップ画像 (467枚)

test_data/
├── det/                    #… See the full description on the dataset page: https://huggingface.co/datasets/Hoshino121/steel-ocr-dataset. |
| [cloudaocr/clouda-ocr-canonical-v1](https://huggingface.co/datasets/cloudaocr/clouda-ocr-canonical-v1) | 2026-09-29 | text-recognition | candidate | 
	
		
	
	
		clouda-ocr-canonical-v1 — canonical Clouda OCR dataset release
	

Canonical WebDataset-style corpus: one real source page + one canonical clean
image + one authoritative GT + complete provenance/license metadata + SHA256
hashes + dynamic on-the-fly augmentation at training time.
Built by the canonical dataset engineering pipeline (master prompt:
CLOUDA_OCR_GLM_MAX_THROUGHPUT_FULL_DATASET_PROMPT.md) on 2026-09-29 from the
following pinned sources (revisions verified UNCHANGED… See the full description on the dataset page: https://huggingface.co/datasets/cloudaocr/clouda-ocr-canonical-v1. |
| [shijithpk/ncert-history-ocr-bench-48-smoke](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48-smoke) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR using Tesseract
	

This dataset contains OCR results from images in shijithpk/ncert-history-ocr-bench-48 using Tesseract, the classical open-source CPU OCR engine — a cheap, no-GPU baseline alongside the VLM OCR recipes.

	
		
	
	
		Processing Details
	


Source Dataset: shijithpk/ncert-history-ocr-bench-48
Engine: Tesseract 5.3.0
Language(s): eng
Number of Samples: 3
Processing Time: 0.1 min
Processing Date: 2026-09-28 13:00 UTC


	
		
	
	
		Configuration
	


Image… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48-smoke. |
| [shijithpk/ncert-history-ocr-bench-48-output-results](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48-output-results) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		OCR Bench Results: ncert-history-ocr-bench-48-output
	

VLM-as-judge pairwise evaluation of OCR models. Rankings depend on document type — there is no single best OCR model.

	
		
	
	
		Leaderboard
	


	
		
Rank
Model
Params
ELO
95% CI
Wins
Losses
Ties
Win%


		
1
ATH-MaaS/OvisOCR2
0.9B
1661
1619–1703
209
75
4
73%


2
PaddlePaddle/PaddleOCR-VL-1.6
0.9B
1638
1600–1679
201
84
3
70%


3
lightonai/LightOnOCR-2-1B
1B
1551
1515–1589
163
118
7
57%


4
deepseek-ai/DeepSeek-OCR-2
3.4B
1491… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48-output-results. |
| [shijithpk/ncert-history-ocr-bench-48-output](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48-output) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR using olmOCR-2-7B-1025-FP8
	

This dataset contains markdown-formatted OCR results from images in shijithpk/ncert-history-ocr-bench-48 using olmOCR-2-7B.

	
		
	
	
		Processing Details
	


Source Dataset: shijithpk/ncert-history-ocr-bench-48
Model: allenai/olmOCR-2-7B-1025-FP8
Number of Samples: 48
Processing Time: 0h 4m 29s
Processing Date: 2026-09-28 16:35 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset Split: train
Batch Size:… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48-output. |
| [shijithpk/ncert-history-ocr-bench-48](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history OCR benchmark: 48 pages
	

48 English-text transcription test pages selected from 12 active PDFs (grades VI–VIII, four curriculum periods), rendered at 200 dpi. Each row includes image, stable id, source_pdf, 1-based pdf_page, benchmark_split (36 development, 12 holdout), and feature (why selected). train has all 48; smoke has three development pages from different books, ordered old image-only scan, 2005 sidebars, 2023 matching table. Holdout images are present in… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-bench-48. |
| [shijithpk/ncert-history-ocr-2023-paddleocr-vl-1.6](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2023-paddleocr-vl-1.6) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 2023: PaddleOCR-VL-1.6 page transcription
	

Image inputs: the 2023 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original PaddleOCR-VL-1.6 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2023-paddleocr-vl-1.6. |
| [shijithpk/ncert-history-ocr-2023-ovis-ocr2](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2023-ovis-ocr2) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 2023: OvisOCR2 page transcription
	

Image inputs: the 2023 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original OvisOCR2 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script omitted], not… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2023-ovis-ocr2. |
| [shijithpk/ncert-history-ocr-2023-input](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2023-input) | 2026-09-28 | text-recognition | candidate | — |
| [shijithpk/ncert-history-ocr-2022-paddleocr-vl-1.6](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2022-paddleocr-vl-1.6) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 2022: PaddleOCR-VL-1.6 page transcription
	

Image inputs: the 2022 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original PaddleOCR-VL-1.6 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2022-paddleocr-vl-1.6. |
| [shijithpk/ncert-history-ocr-2022-ovis-ocr2](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2022-ovis-ocr2) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 2022: OvisOCR2 page transcription
	

Image inputs: the 2022 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original OvisOCR2 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script omitted], not… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2022-ovis-ocr2. |
| [shijithpk/ncert-history-ocr-2022-input](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2022-input) | 2026-09-28 | text-recognition | candidate | — |
| [shijithpk/ncert-history-ocr-2005-paddleocr-vl-1.6](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2005-paddleocr-vl-1.6) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 2005: PaddleOCR-VL-1.6 page transcription
	

Image inputs: the 2005 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original PaddleOCR-VL-1.6 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2005-paddleocr-vl-1.6. |
| [shijithpk/ncert-history-ocr-2005-ovis-ocr2](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2005-ovis-ocr2) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 2005: OvisOCR2 page transcription
	

Image inputs: the 2005 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original OvisOCR2 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script omitted], not… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2005-ovis-ocr2. |
| [shijithpk/ncert-history-ocr-2005-input](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-2005-input) | 2026-09-28 | text-recognition | candidate | — |
| [shijithpk/ncert-history-ocr-1988-paddleocr-vl-1.6](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-1988-paddleocr-vl-1.6) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 1988: PaddleOCR-VL-1.6 page transcription
	

Image inputs: the 1988 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original PaddleOCR-VL-1.6 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-1988-paddleocr-vl-1.6. |
| [shijithpk/ncert-history-ocr-1988-ovis-ocr2](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-1988-ovis-ocr2) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		NCERT history 1988: OvisOCR2 page transcription
	

Image inputs: the 1988 source dataset.
One row per page, in PDF order. id, source_pdf and 1-based pdf_page identify
the source page. The pdf_sha256 and input_revision fields pin its provenance.
markdown is the original OvisOCR2 transcription, including any foreign script.
english_markdown is a deterministic English-script-only view of the same text:
non-Latin characters are explicitly marked [non-English script omitted], not… See the full description on the dataset page: https://huggingface.co/datasets/shijithpk/ncert-history-ocr-1988-ovis-ocr2. |
| [shijithpk/ncert-history-ocr-1988-input](https://huggingface.co/datasets/shijithpk/ncert-history-ocr-1988-input) | 2026-09-28 | text-recognition | candidate | — |
| [legalsynopsis/legalsynopsis-unlimited-ocr](https://huggingface.co/datasets/legalsynopsis/legalsynopsis-unlimited-ocr) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		LONE Unlimited-OCR Training Dataset
	


	
		
	
	
		Training objective
	

Teach Unlimited-OCR LegalSynopsis document recognition with emphasis on:

Kannada
English
Kannada + English mixed pages
Legal documents
Court records
Sale deeds
Agreements
RTC / land records
Revenue documents
Survey records
Government orders
Registration documents
Tables
Stamps and seals
degraded scans
old printed Kannada


	
		
	
	
		Every training sample should contain
	


Original page image
Correct… See the full description on the dataset page: https://huggingface.co/datasets/legalsynopsis/legalsynopsis-unlimited-ocr. |
| [kaa-ml/kaa-cyrl-ocr-synthetic](https://huggingface.co/datasets/kaa-ml/kaa-cyrl-ocr-synthetic) | 2026-09-28 | text-recognition | candidate | 
	
		
	
	
		Karakalpak Cyrillic OCR — synthetic text lines
	

Line images of Karakalpak (Cyrillic) text for fine-tuning OCR models such as Tesseract LSTM. Each row is one rendered text line (image) and its exact transcription (text).

	
		
Config
Lines
How it was made


		
synthetic_news
30,000
14 system fonts (Arial, Times New Roman, PT Serif/Sans, Courier, Georgia, …), paper tint, noise, blur, ink spread, skew, down/up-scaling. Half of the lines are sampled to contain ў ҳ ә ғ қ ң ө ү.… See the full description on the dataset page: https://huggingface.co/datasets/kaa-ml/kaa-cyrl-ocr-synthetic. |
| [disharoy1403/hindi_ocr_par_dataset](https://huggingface.co/datasets/disharoy1403/hindi_ocr_par_dataset) | 2026-09-28 | text-recognition | candidate | — |
| [disharoy1403/hindi_ocr_dataset](https://huggingface.co/datasets/disharoy1403/hindi_ocr_dataset) | 2026-09-28 | text-recognition | candidate | — |
| [disharoy1403/bengali-ocr-dataset](https://huggingface.co/datasets/disharoy1403/bengali-ocr-dataset) | 2026-09-28 | text-recognition | candidate | — |
| [sfidan42/turkish-ocr-noise-corpus-v2](https://huggingface.co/datasets/sfidan42/turkish-ocr-noise-corpus-v2) | 2026-09-27 | text-recognition | candidate | 
	
		
	
	
		Turkish OCR Noise Corpus, version 2
	

This corpus contains rendered Turkish document pages under one clean condition and five synthetic degradations, together with their PP-OCRv5 transcriptions. It supports the study of how OCR errors affect dense retrieval of Turkish question-answer text (Chapter 6 of the thesis cited below).
Version 2 keeps the pages, the clean renders and the blur and low-resolution images of version 1. It makes rotation, noise and JPEG compression harsher… See the full description on the dataset page: https://huggingface.co/datasets/sfidan42/turkish-ocr-noise-corpus-v2. |
| [SeeWye/TuringMachine_OCR_qwen_grpo_v3](https://huggingface.co/datasets/SeeWye/TuringMachine_OCR_qwen_grpo_v3) | 2026-09-27 | text-recognition | candidate | — |
| [niwalker/document-ocr-image-audio-2024](https://huggingface.co/datasets/niwalker/document-ocr-image-audio-2024) | 2026-09-27 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Audio metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


dataloader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/niwalker/document-ocr-image-audio-2024. |
| [junaidaslam/gojri-nastaliq-ocr-gold](https://huggingface.co/datasets/junaidaslam/gojri-nastaliq-ocr-gold) | 2026-09-27 | text-recognition | candidate | 
	
		
	
	
		Gojri Nastaliq OCR Gold Set
	

A small, carefully checked benchmark for reading Gojri (ISO 639-3: gju)
in Nastaliq script from page images.
This is experimental work, done for the love of Gojri and to help the language
show up properly in AI, NLP, and related tech. The maintainer is a software
engineer who learns by intuition and experiment; this gold set is also practice
in the OCR and NLP domain. It is not a finished product. If you care about
Gojri too, you are welcome here.… See the full description on the dataset page: https://huggingface.co/datasets/junaidaslam/gojri-nastaliq-ocr-gold. |
| [chrishonselaar/ocr-mineru-payload](https://huggingface.co/datasets/chrishonselaar/ocr-mineru-payload) | 2026-09-27 | text-recognition | candidate | — |
| [MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_MQ1](https://huggingface.co/datasets/MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_MQ1) | 2026-09-26 | text-recognition | candidate | — |
| [MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_MQ](https://huggingface.co/datasets/MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_MQ) | 2026-09-26 | text-recognition | candidate | — |
| [MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_LQ](https://huggingface.co/datasets/MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_LQ) | 2026-09-26 | text-recognition | candidate | — |
| [MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_HQ](https://huggingface.co/datasets/MikeDd2025/ProseOnlyRepair_linguistic_OCRrepair_HQ) | 2026-09-26 | text-recognition | candidate | — |
| [GONZALEZRYAN/document-ocr-dataset46](https://huggingface.co/datasets/GONZALEZRYAN/document-ocr-dataset46) | 2026-09-26 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Image Depth inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/GONZALEZRYAN/document-ocr-dataset46. |
| [emgena/emgena_os_screen_ocr_pii_redactor_mcp_teaser](https://huggingface.co/datasets/emgena/emgena_os_screen_ocr_pii_redactor_mcp_teaser) | 2026-09-26 | text-recognition | candidate | 
	
		
	
	
		🚀 OS Security - Screen Frame PII Redactor & Vision Privacy Shield (Evaluation Teaser)
	


⚡ Official Free Evaluation Teaser (50 Verified Scenarios + Executable MCP Server)🏆 Get the Full Production Package & Commercial EULA on Gumroad:👉 Purchase Full Package on Gumroad🏷️ Use coupon code LAUNCH20 for €20 off at checkout!



	
		
	
	
		🌟 Domain Overview & Features
	

Calculates masking bounding boxes for credit cards, emails, and passwords on screen frames before transmitting… See the full description on the dataset page: https://huggingface.co/datasets/emgena/emgena_os_screen_ocr_pii_redactor_mcp_teaser. |
| [SeeWye/TuringMachine_OCR_qwen_grpo_v2](https://huggingface.co/datasets/SeeWye/TuringMachine_OCR_qwen_grpo_v2) | 2026-09-25 | text-recognition | candidate | — |
| [SeeWye/TuringMachine_OCR_qwen_grpo_v1](https://huggingface.co/datasets/SeeWye/TuringMachine_OCR_qwen_grpo_v1) | 2026-09-25 | text-recognition | candidate | — |
| [pixelpalsuit/ocr-b2](https://huggingface.co/datasets/pixelpalsuit/ocr-b2) | 2026-09-24 | text-recognition | candidate | — |
| [fwgpiyawudk/Thai_Insurance_Docs_OCR-calib-chandra2](https://huggingface.co/datasets/fwgpiyawudk/Thai_Insurance_Docs_OCR-calib-chandra2) | 2026-09-24 | text-recognition | candidate | — |
| [haoranzhengport/document-ocr-image-text-curated](https://huggingface.co/datasets/haoranzhengport/document-ocr-image-text-curated) | 2026-09-23 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Image Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/haoranzhengport/document-ocr-image-text-curated. |
| [albertklorer/safedocs-cc-2m-paddle-vl-1-6-ocr](https://huggingface.co/datasets/albertklorer/safedocs-cc-2m-paddle-vl-1-6-ocr) | 2026-09-23 | text-recognition | candidate | 
	
		
	
	
		SafeDocs selected PaddleOCR-VL 1.6 OCR
	

OCR outputs for the PDFs accepted by the content-filtered selection. Each page row retains the complete native PaddleOCR result and its source document identity. Processing state is tracked in the run manifests.
 |
| [Yukino0301/azalea-ocr-production-v1](https://huggingface.co/datasets/Yukino0301/azalea-ocr-production-v1) | 2026-09-22 | text-recognition | candidate | 
	
		
	
	
		azalea-ocr-production-v1 (portable Colab pack)
	

Frozen venv/prefix pack of live azalea-ocr-production-v1. This is not conda. Do not run conda-unpack.
Colab notebook: colab_frame_hub_azalea_worker.ipynb (also in AIC2026/notebooks/ingestion/). It downloads these files to /content, SHA-checks, extracts locally, relocates interpreters, self-tests, smokes 4 FrameHub OCR jobs, then packed-golden equivalence. --run-forever is gated on equivalence PASS.

	
		
	
	
		Files
	


	
		
File… See the full description on the dataset page: https://huggingface.co/datasets/Yukino0301/azalea-ocr-production-v1. |
| [Vishnu1186/handwriting-ocr](https://huggingface.co/datasets/Vishnu1186/handwriting-ocr) | 2026-09-22 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Handwriting OCR (Lance Format)
	

This Lance-formatted version of the Doctor's Handwritten Prescription BD dataset contains 4,680 cropped PNG images of handwritten medicine names from Bangladesh. Each row keeps the original image bytes with the medicine and generic-name labels, plus deterministic search metadata derived from those labels. The dataset contains three source-preserved splits: train, validation, and test.

[!NOTE]
Training note: The same samples appear repeatedly… See the full description on the dataset page: https://huggingface.co/datasets/Vishnu1186/handwriting-ocr. |
| [phoenix11000/image-to-text-ocr-serp-snapshot](https://huggingface.co/datasets/phoenix11000/image-to-text-ocr-serp-snapshot) | 2026-09-22 | text-recognition | candidate | 
	
		
	
	
		Image-to-Text OCR SERP Snapshot
	

An English-language, US Google organic-results snapshot for image to text converter, collected on 2026-09-22.

	
		
	
	
		Files
	


image-to-text-ocr-serp-snapshot.csv is the machine-readable row-by-row dataset.
comparison.md is the same comparison as a readable Markdown table with methodology and limitations.


	
		
	
	
		How to read the dataset
	

Each row is one result. The classification column distinguishes the Android app-store listing from… See the full description on the dataset page: https://huggingface.co/datasets/phoenix11000/image-to-text-ocr-serp-snapshot. |
| [Oyussi/mongolian_ocr_texts](https://huggingface.co/datasets/Oyussi/mongolian_ocr_texts) | 2026-09-22 | text-recognition | candidate | — |
| [SeeWye/Turing_Machine_OCR_v1](https://huggingface.co/datasets/SeeWye/Turing_Machine_OCR_v1) | 2026-09-21 | text-recognition | candidate | — |
| [SeeWye/Turing_machine_OCR_QwenSFT_v1](https://huggingface.co/datasets/SeeWye/Turing_machine_OCR_QwenSFT_v1) | 2026-09-21 | text-recognition | candidate | — |
| [nasutionallen/document-ocr-image-depth-mini](https://huggingface.co/datasets/nasutionallen/document-ocr-image-depth-mini) | 2026-09-21 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Image Depth data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/nasutionallen/document-ocr-image-depth-mini. |
| [Leon-klein/test-document-ocr](https://huggingface.co/datasets/Leon-klein/test-document-ocr) | 2026-09-20 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Audio Video inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/Leon-klein/test-document-ocr. |
| [V4ldeLund/Faroese-Handwritten-OCR](https://huggingface.co/datasets/V4ldeLund/Faroese-Handwritten-OCR) | 2026-09-19 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Faroese Handwritten OCR
	

Public draft, version 0.1: an alignment pilot with 16 line-image/text pairs from one
historical Faroese manuscript page. No rows are verified benchmark ground truth.
The page is image 3 of D IV – Ániasar táttur, held by Landsbókasavnið
(National Library of the Faroe Islands) and digitized on HandRit. The manuscript
is associated with the scribe Jóhan Hendrik Schrøter (1842–1911). Proposed
reference text is aligned from Eivind Weyhe's scholarly edition of… See the full description on the dataset page: https://huggingface.co/datasets/V4ldeLund/Faroese-Handwritten-OCR. |
| [raogaurav/document-ocr-samples](https://huggingface.co/datasets/raogaurav/document-ocr-samples) | 2026-09-19 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/raogaurav/document-ocr-samples. |
| [Xrenya/rvl_ocr](https://huggingface.co/datasets/Xrenya/rvl_ocr) | 2026-09-18 | text-recognition | candidate | — |
| [Siddharthcmehta/intern-document-ocr10](https://huggingface.co/datasets/Siddharthcmehta/intern-document-ocr10) | 2026-09-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Depth metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/Siddharthcmehta/intern-document-ocr10. |
| [jankowskijulia/document-ocr-video-text-clean](https://huggingface.co/datasets/jankowskijulia/document-ocr-video-text-clean) | 2026-09-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Video Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


loader.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/jankowskijulia/document-ocr-video-text-clean. |
| [jaeminparkland/document-ocr-corpus](https://huggingface.co/datasets/jaeminparkland/document-ocr-corpus) | 2026-09-18 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Text Tabular data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/jaeminparkland/document-ocr-corpus. |
| [iamkushagratomar/devanagari-ocr-synthetic-80k](https://huggingface.co/datasets/iamkushagratomar/devanagari-ocr-synthetic-80k) | 2026-09-18 | text-recognition | candidate | 
	
		
	
	
		Devanagari OCR Synthetic 80K
	

80,000 synthetically rendered Devanagari (Hindi) text-line images paired with
their ground-truth transcription, intended for training / fine-tuning OCR and
text-recognition models (e.g. TrOCR, Donut, CRNN-CTC).
Each image is a single line of Hindi text rendered with a randomly chosen
font and font size.

	
		
	
	
		Dataset Structure
	


	
		
column
type
description


		
image
Image
rendered text-line image (RGB PNG, 900x64 px)


text
string… See the full description on the dataset page: https://huggingface.co/datasets/iamkushagratomar/devanagari-ocr-synthetic-80k. |
| [saeid1999/fa-en-ar-handwritten-ocr-v1](https://huggingface.co/datasets/saeid1999/fa-en-ar-handwritten-ocr-v1) | 2026-09-17 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Multi-script Synthetic Handwritten OCR — fa / ar / en
	

A large, clean, augmentation-rich synthetic handwriting dataset for
training and benchmarking OCR / HTR models on Persian (fa), Arabic
(ar) and English (en). Every line image ships with an exact Unicode
transcription plus rich provenance metadata (writer style, font, ink, script
direction, digit system). Page-level PAGE-XML and COCO ground truth support
layout-aware training and evaluation out of the box.

1,000 rendered… See the full description on the dataset page: https://huggingface.co/datasets/saeid1999/fa-en-ar-handwritten-ocr-v1. |
| [OdiaGenAIOCR/odia-ocr-chatml](https://huggingface.co/datasets/OdiaGenAIOCR/odia-ocr-chatml) | 2026-09-17 | text-recognition | candidate | — |
| [justtaeyoungoh/document-ocr-collection](https://huggingface.co/datasets/justtaeyoungoh/document-ocr-collection) | 2026-09-16 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/justtaeyoungoh/document-ocr-collection. |
| [fwgpiyawudk/Thai_Insurance_Docs_OCR](https://huggingface.co/datasets/fwgpiyawudk/Thai_Insurance_Docs_OCR) | 2026-09-16 | text-recognition | candidate | — |
| [fwgpiyawudk/Thai_e-Government_Procurement_OCR](https://huggingface.co/datasets/fwgpiyawudk/Thai_e-Government_Procurement_OCR) | 2026-09-16 | text-recognition | candidate | — |
| [uv-scripts/ocr-demo](https://huggingface.co/datasets/uv-scripts/ocr-demo) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR demo: Food for Space Flight
	

Seven scanned pages from NASA's Food for Space Flight booklet, with headings,
columns, photographs, food lists and tables. This small dataset is an input for
trying OCR recipes and inspecting their results.
The images are PDF pages 3-9 (printed pages 2-8) of the original booklet.
The selection omits the reproduction disclaimer and dark cover. The complete
original PDF and a matching seven-page extract are in the
OCR demo Bucket.

	
		
	
	
		Use as… See the full description on the dataset page: https://huggingface.co/datasets/uv-scripts/ocr-demo. |
| [TPELEE83/document-ocr-image-audio](https://huggingface.co/datasets/TPELEE83/document-ocr-image-audio) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Audio metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/TPELEE83/document-ocr-image-audio. |
| [Sigurdur/icelandic-ocr-benchmark](https://huggingface.co/datasets/Sigurdur/icelandic-ocr-benchmark) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Dataset Card for Icelandic OCR Benchmark
	


	
		
	
	
		Dataset Details
	


	
		
	
	
		Dataset Description
	

Icelandic OCR Benchmark is a ground-truth dataset for evaluating OCR accuracy on
Icelandic-language documents. It consists of manually transcribed page images with
matching layout annotations (text regions, line polygons, baselines) in both ALTO
and PAGE XML.

Curated by: Sigurdur Haukur Birgisson
Language(s): Icelandic (is)
License: CC BY-SA 4.0


	
		
	
	
		Dataset… See the full description on the dataset page: https://huggingface.co/datasets/Sigurdur/icelandic-ocr-benchmark. |
| [nicholasnelson/document-ocr-audio-video-v2-2023](https://huggingface.co/datasets/nicholasnelson/document-ocr-audio-video-v2-2023) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Audio Video metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/nicholasnelson/document-ocr-audio-video-v2-2023. |
| [meharuhanzz/OCR-Bench1000-Telugu](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Telugu) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Telugu
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Telugu OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
telugu_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Telugu. |
| [meharuhanzz/OCR-Bench1000-Tamil](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Tamil) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Tamil
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Tamil OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
tamil_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character count… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Tamil. |
| [meharuhanzz/OCR-Bench1000-Sanskrit](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Sanskrit) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Sanskrit
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Sanskrit OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
sanskrit_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Sanskrit. |
| [meharuhanzz/OCR-Bench1000-Punjabi](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Punjabi) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Punjabi
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Punjabi OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
punjabi_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Punjabi. |
| [meharuhanzz/OCR-Bench1000-Marathi](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Marathi) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Marathi
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Marathi OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
marathi_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Marathi. |
| [meharuhanzz/OCR-Bench1000-Malayalam](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Malayalam) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Malayalam
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Malayalam OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
malayalam_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Malayalam. |
| [meharuhanzz/OCR-Bench1000-Kannada](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Kannada) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Kannada
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Kannada OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
kannada_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Kannada. |
| [meharuhanzz/OCR-Bench1000-Hindi](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Hindi) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Hindi
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Hindi OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
hindi_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character count… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Hindi. |
| [meharuhanzz/OCR-Bench1000-Gujarati](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Gujarati) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Gujarati
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Gujarati OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
gujarati_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Gujarati. |
| [meharuhanzz/OCR-Bench1000-Bengali](https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Bengali) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		OCR-Bench1000-Bengali
	

1000 synthetic printed-text line images with ground-truth transcriptions,
sampled from a larger locally-held Bengali OCR training corpus.
This is a benchmark/sample release, not the full training set.

	
		
	
	
		Data fields
	


	
		
Field
Description


		
file_name
relative path to the image (images/...)


text
ground-truth transcription


category
bengali_only / english_only / mixed / numeric_and_symbols


length_bucket
short / medium / long, by character… See the full description on the dataset page: https://huggingface.co/datasets/meharuhanzz/OCR-Bench1000-Bengali. |
| [koharugwatanabe/document-ocr-audio-text-curated6-2024](https://huggingface.co/datasets/koharugwatanabe/document-ocr-audio-text-curated6-2024) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Audio Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/koharugwatanabe/document-ocr-audio-text-curated6-2024. |
| [icfoss/malayalam-ocr-words](https://huggingface.co/datasets/icfoss/malayalam-ocr-words) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Malayalam OCR Words
	

A word-level Malayalam OCR dataset: cropped word images paired with their
transcribed text label, split into train/validation/test sets.

	
		
	
	
		Dataset structure
	

train.csv / val.csv / test.csv   # tab-separated: <relative image path>\t<Malayalam word>
train/ val/ test/                # image files referenced by the corresponding CSV

Each CSV row maps one image file (path relative to its split folder) to its
ground-truth Malayalam word transcription.… See the full description on the dataset page: https://huggingface.co/datasets/icfoss/malayalam-ocr-words. |
| [gaelferre/personal-document-ocr](https://huggingface.co/datasets/gaelferre/personal-document-ocr) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Audio Video metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/gaelferre/personal-document-ocr. |
| [DestinyJdj/learn-document-ocr](https://huggingface.co/datasets/DestinyJdj/learn-document-ocr) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Audio records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/DestinyJdj/learn-document-ocr. |
| [davanstrien/ocr-demo-results](https://huggingface.co/datasets/davanstrien/ocr-demo-results) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR using GLM-OCR
	

This dataset contains OCR results from images in uv-scripts/ocr-demo using GLM-OCR, a compact 0.9B OCR model achieving SOTA performance.

	
		
	
	
		Processing Details
	


Source Dataset: uv-scripts/ocr-demo
Model: zai-org/GLM-OCR
Task: text recognition
Number of Samples: 7
Processing Time: 2.4 min
Processing Date: 2026-09-15 16:30 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset Split: train
Batch Size: 16
Max… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/ocr-demo-results. |
| [danielcybq/document-ocr-samples](https://huggingface.co/datasets/danielcybq/document-ocr-samples) | 2026-09-15 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.… See the full description on the dataset page: https://huggingface.co/datasets/danielcybq/document-ocr-samples. |
| [sophiesmith/document-ocr-sensor-fusion](https://huggingface.co/datasets/sophiesmith/document-ocr-sensor-fusion) | 2026-09-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Sensor Fusion inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/sophiesmith/document-ocr-sensor-fusion. |
| [PiotrSty/impact-psnc-polish-ocr](https://huggingface.co/datasets/PiotrSty/impact-psnc-polish-ocr) | 2026-09-14 | text-recognition | candidate | 
	
		
	
	
		IMPACT-PSNC Polish OCR Diverse Subset
	

Compact, provenance-preserving subset of the Polish IMPACT ground truth released by the Poznan Supercomputing and Networking Center (PSNC). It is intended for OCR experiments on diverse historical Polish printed material.
This subset contains:

89 full-page images from 30 source collections;
599 text-region crops derived from PAGE XML polygons;
the 89 corresponding original PAGE XML files;
page and region transcriptions;
document-level train… See the full description on the dataset page: https://huggingface.co/datasets/PiotrSty/impact-psnc-polish-ocr. |
| [Arthursouza03/document-ocr-samples](https://huggingface.co/datasets/Arthursouza03/document-ocr-samples) | 2026-09-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Sensor Fusion data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/Arthursouza03/document-ocr-samples. |
| [andersonoao/document-ocr-dataset42-2024](https://huggingface.co/datasets/andersonoao/document-ocr-dataset42-2024) | 2026-09-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Audio Video inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/andersonoao/document-ocr-dataset42-2024. |
| [aidendparker/document-ocr-audio-video-clean](https://huggingface.co/datasets/aidendparker/document-ocr-audio-video-clean) | 2026-09-14 | text-recognition | candidate | 
	
		
	
	
		Document OCR Audio Video Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Audio Video inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/aidendparker/document-ocr-audio-video-clean. |
| [yusukeyama0705/research-document-ocr](https://huggingface.co/datasets/yusukeyama0705/research-document-ocr) | 2026-09-13 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Audio metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/yusukeyama0705/research-document-ocr. |
| [SeeWye/NFA_OCR_qwen_grpo_formatv2](https://huggingface.co/datasets/SeeWye/NFA_OCR_qwen_grpo_formatv2) | 2026-09-13 | text-recognition | candidate | — |
| [SeeWye/NFA_OCR_qwen_grpo_format1](https://huggingface.co/datasets/SeeWye/NFA_OCR_qwen_grpo_format1) | 2026-09-13 | text-recognition | candidate | — |
| [ryantanakawyn/document-ocr-image-audio-benchmark](https://huggingface.co/datasets/ryantanakawyn/document-ocr-image-audio-benchmark) | 2026-09-13 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Audio records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/ryantanakawyn/document-ocr-image-audio-benchmark. |
| [GwendalTsang/OCR-grec-polytonique](https://huggingface.co/datasets/GwendalTsang/OCR-grec-polytonique) | 2026-09-13 | text-recognition | candidate | 
	
		
	
	
		Dataset OCR aligné — grec polytonique imprimé (Legrand 1918)
	

Petit jeu de données page-image ↔ texte grec, destiné à évaluer des modèles
sur la transcription de grec ancien polytonique imprimé.

	
		
	
	
		Source
	


Fac-similé : bibliographiehel0001unse_t9o1.pdf (588 p.), numérisation
Internet Archive de É. Legrand, Bibliographie hellénique ou description
raisonnée des ouvrages publiés par des Grecs au dix-huitième siècle, t. 1,
Paris, 1918 —… See the full description on the dataset page: https://huggingface.co/datasets/GwendalTsang/OCR-grec-polytonique. |
| [francescores/document-ocr-pointcloud-text](https://huggingface.co/datasets/francescores/document-ocr-pointcloud-text) | 2026-09-13 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/francescores/document-ocr-pointcloud-text. |
| [PiotrSty/ocr-pl-lines](https://huggingface.co/datasets/PiotrSty/ocr-pl-lines) | 2026-09-12 | text-recognition | candidate | 
	
		
	
	
		ocr-pl-lines
	

Syntetyczny zbiór linii tekstu po polsku do fine-tuningu OCR (TrOCR).
Pary NNNNN.png (obraz linii) + NNNNN.txt (transkrypcja).

	
		
	
	
		Struktura
	


train/ — 2000 par (seed 42)
val/ — 200 par (seed 123)


	
		
	
	
		Generowanie
	

OCR_engine —
python -m training.generate_synthetic
Korpus: zdania potoczne i urzędowe, domeny (faktury, umowy, medyczne,
prawnicze), losowe daty/kwoty/adresy/NIP/PESEL, zdania z pl.wikipedia.org.
Augmentacje: pochylenie, blur, szum… See the full description on the dataset page: https://huggingface.co/datasets/PiotrSty/ocr-pl-lines. |
| [tehnik-tehnolog/bilingual-ocr-ru-en-synthetic](https://huggingface.co/datasets/tehnik-tehnolog/bilingual-ocr-ru-en-synthetic) | 2026-09-11 | text-recognition | candidate | 
	
		
	
	
		Bilingual OCR RU-EN Synthetic Dataset
	

This synthetic dataset is designed for bilingual text recognition (OCR) and script classification tasks (cyrillic / latin) at the word and short-line level.

	
		
	
	
		Why are numbers, mathematical symbols, and the Greek alphabet included in the generation?
	

When creating synthetic OCR datasets, including an expanded set of characters (digits, mathematical signs, and Greek letters) is a deliberate step aimed at two main goals:… See the full description on the dataset page: https://huggingface.co/datasets/tehnik-tehnolog/bilingual-ocr-ru-en-synthetic. |
| [Smartlearners/LaTeX_OCR](https://huggingface.co/datasets/Smartlearners/LaTeX_OCR) | 2026-09-11 | text-recognition | candidate | — |
| [Nexdata-kr/104320-Images-Korean-and-Hindi-OCR-Data-in-Natural-Scenes](https://huggingface.co/datasets/Nexdata-kr/104320-Images-Korean-and-Hindi-OCR-Data-in-Natural-Scenes) | 2026-09-11 | text-recognition | candidate | 
	
		
	
	
		Description
	

104,320장 규모의 한국어 및 힌디어 자연 환경 OCR 데이터셋입니다. 데이터는 포장지, 포스터, 티켓, 안내문, 메뉴, 건물 표지판 등 다양한 실환경에서 수집되었습니다. 다양한 자연 환경, 촬영 각도 및 조명 조건을 포함하여 데이터의 다양성을 확보했습니다.
어노테이션은 텍스트의 행 단위 폴리곤 바운딩 박스(또는 사각형/직사각형 바운딩 박스), 전사 및 텍스트 속성(언어 유형) 정보를 포함하며, 세로 방향 텍스트에 대해서도 폴리곤 바운딩 박스(또는 사각형/직사각형 바운딩 박스), 전사 및 텍스트 속성(언어 유형) 정보를 제공합니다. 본 데이터셋은 자연 환경에서의 한국어 및 힌디어 OCR 작업에 활용할 수 있습니다.
자세한 내용은 아래 링크를 참고해 주세요: https://ko.nexdata.ai/datasets/ocr/1254?source=hf.kr

	
		
	
	
		Data size
	

한국어 이미지 76,861장… See the full description on the dataset page: https://huggingface.co/datasets/Nexdata-kr/104320-Images-Korean-and-Hindi-OCR-Data-in-Natural-Scenes. |
| [nlpctx/sansad-ocr](https://huggingface.co/datasets/nlpctx/sansad-ocr) | 2026-09-10 | text-recognition | candidate | — |
| [HugoFernandeznon/ml-document-ocr](https://huggingface.co/datasets/HugoFernandeznon/ml-document-ocr) | 2026-09-10 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Video Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small… See the full description on the dataset page: https://huggingface.co/datasets/HugoFernandeznon/ml-document-ocr. |
| [Elliot-Data/ocrvqa_train_cleaned](https://huggingface.co/datasets/Elliot-Data/ocrvqa_train_cleaned) | 2026-09-10 | text-recognition | candidate | 
	
		
	
	
		ocrvqa_train_cleaned
	

The ocrvqa_train family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
501,894


QA turns
3,616,618


answers rewritten by the cleaning pass
0


QA created by the cleaning pass (new_qa)
not measured for this family


shards
104


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it… See the full description on the dataset page: https://huggingface.co/datasets/Elliot-Data/ocrvqa_train_cleaned. |
| [Somtharu181coder/Legal_domain_ocr_extracted_Nepali_sft_dataset](https://huggingface.co/datasets/Somtharu181coder/Legal_domain_ocr_extracted_Nepali_sft_dataset) | 2026-09-09 | text-recognition | candidate | 
	
		
	
	
		Nepali Legal SFT Dataset — Software Development & Operation Committee Order, 2083
	


	
		
	
	
		Dataset Summary
	

This dataset contains 31 single-turn instruction/response pairs in Nepali (Devanagari script), derived from a single Government of Nepal legal instrument:

सफ्टवेयर विकास तथा सञ्चालन समिति (गठन) आदेश, २०८३
(Software Development and Operation Committee (Formation) Order, 2083)

The order was issued by the Government of Nepal under Section 3 of the विकास समिति ऐन, २०१३… See the full description on the dataset page: https://huggingface.co/datasets/Somtharu181coder/Legal_domain_ocr_extracted_Nepali_sft_dataset. |
| [lab-ii/sakha-ocr-synth](https://huggingface.co/datasets/lab-ii/sakha-ocr-synth) | 2026-09-09 | text-recognition | candidate | 
	
		
	
	
		Синтетические строки якутского текста для OCR
	

500 000 изображений строк с точной разметкой. Сделано для обучения
распознавателя якутского (саха) текста: готовые движки для этого языка не
работают, а размеченных строк почти нет.
Зачем вообще синтетика: у tesseract-rus и ABBYY FineReader 10 на якутской
печати доля правильно прочитанных специфических букв ҕ ҥ ө һ ү равна нулю.
Не «низкая» — ноль на 460 тысячах букв, при том что эти буквы составляют около
7% всех букв и встречаются… See the full description on the dataset page: https://huggingface.co/datasets/lab-ii/sakha-ocr-synth. |
| [Elliot-Data/ureader_ocr_cleaned](https://huggingface.co/datasets/Elliot-Data/ureader_ocr_cleaned) | 2026-09-09 | text-recognition | candidate | 
	
		
	
	
		ureader_ocr_cleaned
	

The ureader_ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
862


QA turns
6,038


answers rewritten by the cleaning pass
403


QA created by the cleaning pass (new_qa)
3,952 (65.5%)


shards
1


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it finds wrong but… See the full description on the dataset page: https://huggingface.co/datasets/Elliot-Data/ureader_ocr_cleaned. |
| [Elliot-Data/latex_ocr_cleaned](https://huggingface.co/datasets/Elliot-Data/latex_ocr_cleaned) | 2026-09-09 | text-recognition | candidate | 
	
		
	
	
		latex_ocr_cleaned
	

The latex_ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
72,345


QA turns
132,970


answers rewritten by the cleaning pass
7,072


QA created by the cleaning pass (new_qa)
66,310 (49.9%)


shards
1


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it finds wrong but… See the full description on the dataset page: https://huggingface.co/datasets/Elliot-Data/latex_ocr_cleaned. |
| [Elliot-Data/invoices-and-receipts_ocr_cleaned](https://huggingface.co/datasets/Elliot-Data/invoices-and-receipts_ocr_cleaned) | 2026-09-09 | text-recognition | candidate | 
	
		
	
	
		invoices-and-receipts_ocr_cleaned
	

The invoices-and-receipts_ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
2,221


QA turns
7,696


answers rewritten by the cleaning pass
1,517


QA created by the cleaning pass (new_qa)
4,651 (60.4%)


shards
4


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites… See the full description on the dataset page: https://huggingface.co/datasets/Elliot-Data/invoices-and-receipts_ocr_cleaned. |
| [baicai1145/pp-ocr-mnn-eval](https://huggingface.co/datasets/baicai1145/pp-ocr-mnn-eval) | 2026-09-09 | text-recognition | candidate | 
	
		
	
	
		PP-OCR MNN evaluation dataset (811-cell matrix)
	

Images (273) + canonical paddle.inference baselines (808 json) + configs
for scoring pp-ocr-mnn outputs. See README.md and
https://github.com/baicai1145/pp-ocr-mnn (tools/score.py).
A single-file snapshot is also included as ppocr-eval-dataset.tar.zst.
 |
| [arolstar52/ocr-synthetic-multilingual-v1-tokenized-en](https://huggingface.co/datasets/arolstar52/ocr-synthetic-multilingual-v1-tokenized-en) | 2026-09-09 | text-recognition | candidate | — |
| [AndyC01/raw_4experts_ocr_chart_gd_zoom](https://huggingface.co/datasets/AndyC01/raw_4experts_ocr_chart_gd_zoom) | 2026-09-09 | text-recognition | candidate | — |
| [sshenfiona1992/document-ocr-pointcloud-text-mini](https://huggingface.co/datasets/sshenfiona1992/document-ocr-pointcloud-text-mini) | 2026-09-08 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Pointcloud Text inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/sshenfiona1992/document-ocr-pointcloud-text-mini. |
| [Nexdata-kr/5711-Images-Korean-Handwriting-OCR-Dataset](https://huggingface.co/datasets/Nexdata-kr/5711-Images-Korean-Handwriting-OCR-Dataset) | 2026-09-08 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Description
	

5,711장의 한국어 손글씨 OCR 데이터셋으로, A4 용지, 줄노트, 모눈종이 등 다양한 형태의 용지에 작성된 한국어 손글씨 데이터를 포함하고 있습니다. 총 593명의 참여자로부터 수집되었으며, 스마트폰을 사용하여 정면 시점에서 촬영되었습니다. 데이터 내용은 한국어 작문, 시, 산문, 뉴스, 이야기 등 다양한 유형의 텍스트로 구성되어 있습니다. 어노테이션은 텍스트 라인 단위의 사각형 영역과 라인 단위 텍스트 전사로 구성되어 있습니다. 본 데이터셋은 한국어 손글씨 OCR 인식 및 관련 AI 모델 학습에 활용할 수 있습니다.
자세한 내용은 아래 링크를 참고해 주세요: https://ko.nexdata.ai/datasets/ocr/1297?source=hf.kr

	
		
	
	
		Specifications
	


	
		
	
	
		Data size
	

5,711장

	
		
	
	
		Speaker
	

총 593명성별 분포:… See the full description on the dataset page: https://huggingface.co/datasets/Nexdata-kr/5711-Images-Korean-Handwriting-OCR-Dataset. |
| [Nexdata-kr/500000-Images-Multilingual-OCR-Dataset-in-21-Languages](https://huggingface.co/datasets/Nexdata-kr/500000-Images-Multilingual-OCR-Dataset-in-21-Languages) | 2026-09-08 | text-recognition | candidate | 
	
		
	
	
		Description
	

500,000장 규모의 21개국 다국어 OCR 데이터로, 자연 환경, 문서 촬영 환경 및 전자 환경에서 수집된 이미지로 구성되어 있습니다. 본 데이터셋은 총 21개 언어를 지원하며, 각 언어별 데이터 수량은 약 20,000~25,000장입니다. 데이터 유형은 자연 환경 이미지, 문서 촬영 이미지, 전자 환경 이미지로 구성되어 있으며, 다양한 데이터 유형과 촬영 각도, 다국어 데이터를 포함하여 높은 데이터 다양성을 제공합니다. 어노테이션은 행(열) 단위의 사각형 또는 폴리곤 영역과 행(열) 단위의 텍스트 전사 방식으로 구성되어 있습니다. 본 데이터셋은 다국어 OCR 인식 및 관련 AI 모델 학습에 활용할 수 있습니다.
자세한 내용은 아래 링크를 참고해 주세요: https://ko.nexdata.ai/datasets/ocr/1862?source=hf.kr

	
		
	
	
		Specifications… See the full description on the dataset page: https://huggingface.co/datasets/Nexdata-kr/500000-Images-Multilingual-OCR-Dataset-in-21-Languages. |
| [arolstar52/ocr-synthetic-multilingual-v1-tokenized-ja](https://huggingface.co/datasets/arolstar52/ocr-synthetic-multilingual-v1-tokenized-ja) | 2026-09-08 | text-recognition | candidate | — |
| [hocnt84/vi-ocr-rec-v17-dataset](https://huggingface.co/datasets/hocnt84/vi-ocr-rec-v17-dataset) | 2026-09-07 | text-recognition | candidate | 
	
		
	
	
		vi-ocr-rec-v17-dataset
	

Dataset nhận dạng dòng chữ (PP-OCR recognition) dùng để train
hocnt84/vi-ocr-rec-v17.
Snapshot đúng lúc train V17 (2026-08-14): không phải rec_train.txt hiện tại
của repo (đã append V18/V19/V20…).

	
		
	
	
		Splits
	


	
		
File
Dòng
Vai trò


		
rec_train.txt
14.836
Train — nguồn rec_train.txt.bak_pre_v18


rec_val.txt
645
Val đã soi tay — thước đo cố định


vi_dict.txt
234 ký tự
Dict khớp V7/V15/V16/V17


lines/<hh>/
15.481 ảnh
Crop dòng (jpg); hh = 2… See the full description on the dataset page: https://huggingface.co/datasets/hocnt84/vi-ocr-rec-v17-dataset. |
| [cloudfrm-site/ocr-document-processing-eval](https://huggingface.co/datasets/cloudfrm-site/ocr-document-processing-eval) | 2026-09-07 | text-recognition | candidate | — |
| [cloudfrm-site/nepali-deva-ocr-eval](https://huggingface.co/datasets/cloudfrm-site/nepali-deva-ocr-eval) | 2026-09-07 | text-recognition | candidate | — |
| [cloudfrm-site/indic-deva-ocr-eval](https://huggingface.co/datasets/cloudfrm-site/indic-deva-ocr-eval) | 2026-09-07 | text-recognition | candidate | — |
| [cloudfrm-site/devanagari_ocr_pretrain](https://huggingface.co/datasets/cloudfrm-site/devanagari_ocr_pretrain) | 2026-09-07 | text-recognition | candidate | — |
| [chagatai-project/ocr](https://huggingface.co/datasets/chagatai-project/ocr) | 2026-09-07 | text-recognition | candidate | 
	
		
	
	
		Chagatai OCR
	

Chagatai text in Arabic script, with Cyrillic transcriptions and Kazakh translations.
The dataset is available as Dataset_OCR.xlsx and UTF-8 Dataset_OCR.csv. Both contain 875 non-empty data rows.

	
		
Column
Contents


		
Original
Text in Arabic script


Transcript
Cyrillic transcription


Translation (?)
Kazakh translation; the original column label is retained


Pages
Page markers, provided on selected rows


	

The Excel workbook is provided unchanged. The CSV… See the full description on the dataset page: https://huggingface.co/datasets/chagatai-project/ocr. |
| [xgboostgod/ottoman-newdata-ocr](https://huggingface.co/datasets/xgboostgod/ottoman-newdata-ocr) | 2026-09-06 | text-recognition | candidate | 
	
		
	
	
		📚 Ottoman NewData OCR Dataset (Matbu Nesih & Rika El Yazısı)
	

Bu veri kümesi, tarihî Osmanlıca belgeler ve matbuat arşivinden derlenmiş 1.951 satırlık yüksek kaliteli satır görseli (line crops) ve harfiyen doğrulanmış zemin gerçeği (ground truth) metinlerini içerir.

	
		
	
	
		📊 Dağılım ve İstatistikler
	


	
		
Alt Küme (Source)
Satır Sayısı
Yazı Türü / Baskı Tipi
Açıklama


		
naskh (Matbu)
376
Tarihî Matbuat / Nesih Font
Kitap ve gazetelerden kesilmiş satırlar… See the full description on the dataset page: https://huggingface.co/datasets/xgboostgod/ottoman-newdata-ocr. |
| [Safak11/lilly-ocr-paddle-runs](https://huggingface.co/datasets/Safak11/lilly-ocr-paddle-runs) | 2026-09-06 | text-recognition | candidate | — |
| [Raphael2099/zhou-ancient-texts-ocr-sources-20260906](https://huggingface.co/datasets/Raphael2099/zhou-ancient-texts-ocr-sources-20260906) | 2026-09-06 | text-recognition | candidate | 
	
		
	
	
		周代古文字编注与复旦教材 OCR 来源仓
	

公开 source-only 仓库，供来源审查和 OCR 流程复核。此仓库不是 OCR 结果仓，也不授予原书再分发许可。

	
		
	
	
		文件
	


	
		
ID
文件
页数
SHA-256
古文字策略


		
LZB-01
sources/LZB-01.pdf
977
6417f63272f8e6c9396ba7bceeb49159af0d30e3b0498dd0e92be20219de87ba
dictionary_whole_page_figure


LZB-02
sources/LZB-02.pdf
961
d6d60e245c1e4122c2def09f5c8dcb91272ff561c16848f408ee5664454b8948
dictionary_whole_page_figure


LZB-03
sources/LZB-03.pdf
973
714f16bfbe2a8e21ac6887b9056a6cf958c2a82292e19c088fff78a1e75728a8… See the full description on the dataset page: https://huggingface.co/datasets/Raphael2099/zhou-ancient-texts-ocr-sources-20260906. |
| [OCR-Data-new/ocr_data](https://huggingface.co/datasets/OCR-Data-new/ocr_data) | 2026-09-06 | text-recognition | candidate | 
	
		
	
	
		ocr_data
	

Synthetic Arabic document images with layout annotations, for OCR training.

	
		
	
	
		Layout
	

WebDataset .tar shards. Files sharing a basename are one sample, so the
image becomes the image column and the annotation the json column.
data/<contributor>_<NNN>.tar            originals (PNG + JSON)
data_aug/<contributor>_<NNN>_aug<K>.tar augmented variants (JPEG/PNG + JSON)

Each shard holds up to 9990 samples (~1.2 GB). data/ and data_aug/
are separate so you can train… See the full description on the dataset page: https://huggingface.co/datasets/OCR-Data-new/ocr_data. |
| [Kotomiya07/premodern-japanese-books-ocr-pairs](https://huggingface.co/datasets/Kotomiya07/premodern-japanese-books-ocr-pairs) | 2026-09-06 | text-recognition | candidate | 
	
		
	
	
		Premodern Japanese Books OCR Pairs
	


	
		
	
	
		日本語
	


	
		
	
	
		概要
	

日本古典籍統一データセット v0.1.0 の公開用Viewです。固定済み内部Releaseから、再配布と機械学習利用が許可された行だけを収録しています。収録行数は 641,400 行、収録SourceDataset数は 1 件です。

	
		
	
	
		用途
	

日本語歴史資料の研究、検索、OCRまたは言語モデル用データ処理に利用できます。個々の行には採用したCanonical ID、権利判定、必要な帰属を保持しています。

	
		
	
	
		権利
	

単一のライセンス値は全行の条件を表しません。必ず NOTICE.md と行単位の権利列を確認してください。

	
		
	
	
		限界
	

v0.1.0 は監査対象52候補のうち、固定入力が成立した21 SourceDatasetを対象とする段階公開です。内容の正確性、外部参照の永続性、特定用途への適合性を保証しません。… See the full description on the dataset page: https://huggingface.co/datasets/Kotomiya07/premodern-japanese-books-ocr-pairs. |
| [Raphael2099/qiuli-collected-works-ocr-sources-20260905](https://huggingface.co/datasets/Raphael2099/qiuli-collected-works-ocr-sources-20260905) | 2026-09-05 | text-recognition | candidate | 
	
		
	
	
		裘李全集：36册源书
	

公开来源核验与 OCR 工作档案（按用户要求供比赛评委核查）。李学勤30册、裘锡圭6册，15719 PDF页。原书仅作为来源材料，尚未完成本次OCR与GPT复核。文件映射、字节数、SHA256和页数见 SOURCE_MANIFEST.json。两个完全相同副本排除重复上传；裘集20页总目是辅助材料，不计入36册。
PDF页从1起；印刷页码另行OCR核定。本仓不授予原书公开再分发许可。
裘锡圭集按原页保留繁体，李学勤集按原页保留简体；引用古字、隶定字、异体不做全局繁简转换。模型配置沿用上一轮正式PaddleOCR-VL-1.5、PP-DocLayoutV3与Qwen3.5-9B。
 |
| [Raphael2099/qiuli-collected-works-ocr-reviewed-20260906](https://huggingface.co/datasets/Raphael2099/qiuli-collected-works-ocr-reviewed-20260906) | 2026-09-05 | text-recognition | candidate | 
	
		
	
	
		裘李全集逐页审核输出
	

当前只有以下 2页 按百度首扫、千问疑难/全页盘点、GPT本地原图全文审核分工验收并冻结。千问盘点不等于千问全文校对。

LXQ-01 PDF第6页：revision3，原冻结包保留；PDF7仅跨页证据。
QXG-4 PDF第30页（书页25）：revision3；PDF31仅跨页证据。

逐页canonical JSON是唯一当前真值，原始证据、模型版本/SHA与绝对路径映射均保留。源PDF仍在独立source-only仓。本仓不表示36册均审核完成，不额外授予原书版权许可。
 |
| [LocalDoc/azerbaijani-ocr-lines](https://huggingface.co/datasets/LocalDoc/azerbaijani-ocr-lines) | 2026-09-05 | text-recognition | candidate | 
	
		
	
	
		Azerbaijani OCR Lines
	

Line-level training data for Azerbaijani text recognition, in Latin and
Cyrillic script, extracted from scanned books.

	
		
	
	
		Fields
	


	
		
field
description


		
image
cropped text line, grayscale, height 48 px


text
transcription


script
az_latin or az_cyrillic


book
anonymised source-book id


	


	
		
	
	
		How it was built
	

Pages come from scanned PDFs that already carried an OCR text layer. Line
boxes were taken from that layer, rendered… See the full description on the dataset page: https://huggingface.co/datasets/LocalDoc/azerbaijani-ocr-lines. |
| [LocalDoc/azerbaijani-ocr-benchmark](https://huggingface.co/datasets/LocalDoc/azerbaijani-ocr-benchmark) | 2026-09-05 | text-recognition | candidate | 
	
		
	
	
		Azerbaijani OCR Benchmark
	

Line-level OCR benchmark for Azerbaijani in both Latin and Cyrillic script,
built from scanned books.

	
		
	
	
		Fields
	


	
		
field
description


		
image
cropped text line, grayscale, height 48 px


text
verbatim transcription


script
az_latin or az_cyrillic


book
anonymised source-book id


	


	
		
	
	
		How labels were produced
	

Every line carries a label agreed on independently by three sources: the
OCR text layer already present in the… See the full description on the dataset page: https://huggingface.co/datasets/LocalDoc/azerbaijani-ocr-benchmark. |
| [KunanonKhai/Synthetic-GOaT-OCR](https://huggingface.co/datasets/KunanonKhai/Synthetic-GOaT-OCR) | 2026-09-05 | text-recognition | candidate | — |
| [YortHurng/Shan_OCR_Dataset](https://huggingface.co/datasets/YortHurng/Shan_OCR_Dataset) | 2026-09-04 | text-recognition | candidate | — |
| [philippschulz/document-ocr-image-depth](https://huggingface.co/datasets/philippschulz/document-ocr-image-depth) | 2026-09-04 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Depth Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Image Depth metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/philippschulz/document-ocr-image-depth. |
| [ivrit-ai/hebrew-handwriting-ocr-benchmark](https://huggingface.co/datasets/ivrit-ai/hebrew-handwriting-ocr-benchmark) | 2026-09-04 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Hebrew Handwriting OCR Benchmark
	

A small, human-verified benchmark for OCR / handwritten text recognition (HTR) on
modern Hebrew handwriting: 225 gold lines across 10 pages, one page per
writer, drawn from the transcriptor.ivrit.ai
volunteer transcription corpus.
This is a test set. There is no train split, by design — it exists to be held
out. It is deliberately small and clean rather than large and noisy: every line
was transcribed by at least two volunteers independently and… See the full description on the dataset page: https://huggingface.co/datasets/ivrit-ai/hebrew-handwriting-ocr-benchmark. |
| [tadad/kat57-ocr-bench-results](https://huggingface.co/datasets/tadad/kat57-ocr-bench-results) | 2026-09-03 | text-recognition | candidate | 
	
		
	
	
		Kat57 OCR smoke benchmark results
	

Exact ground-truth scoring for a 50-card Tesseract integration run over tadad/kat57-ground-truth-smoke. OCR outputs are published in the tesseract config of tadad/kat57-ocr-bench.

	
		
Model
CER
WER
Evaluated
Empty outputs
Error sentinels
Skipped references


		
Tesseract 5
0.4656
0.8605
50
1
0
0


	

The corpus totals are 4,629 character edits over 9,941 reference characters and 1,221 word edits over 1,419 reference words. Scoring used… See the full description on the dataset page: https://huggingface.co/datasets/tadad/kat57-ocr-bench-results. |
| [tadad/kat57-ocr-bench-500-results](https://huggingface.co/datasets/tadad/kat57-ocr-bench-500-results) | 2026-09-03 | text-recognition | candidate | 
	
		
	
	
		Kat57 OCR benchmark — CER/WER
	

Strict reference-based evaluation of 16 OCR models on a deterministic 500-card sample from Lund University Library's Kat57 catalogue-card collection. This result set contains only Character Error Rate (CER) and Word Error Rate (WER); it does not contain VLM judging or ELO ratings.
The sample was drawn with seed 57 from tadad/kat57-ground-truth and is published as tadad/kat57-ground-truth-500. The OCR outputs are retained in… See the full description on the dataset page: https://huggingface.co/datasets/tadad/kat57-ocr-bench-500-results. |
| [tadad/kat57-ocr-bench-500](https://huggingface.co/datasets/tadad/kat57-ocr-bench-500) | 2026-09-03 | text-recognition | candidate | 
	
		
	
	
		Kat57 OCR outputs
	

Raw outputs from 16 OCR models on the same deterministic 500-card sample of Lund University Library's Kat57 catalogue-card collection.
Each model is stored as a separate dataset configuration. Every configuration retains the source card identifiers, image, PAGE XML reference transcription, model output, and inference metadata so the results can be rescored without rerunning inference.

Source sample
CER/WER results and limitations
ocr-bench… See the full description on the dataset page: https://huggingface.co/datasets/tadad/kat57-ocr-bench-500. |
| [tadad/kat57-ocr-bench](https://huggingface.co/datasets/tadad/kat57-ocr-bench) | 2026-09-03 | text-recognition | candidate | 
	
		
	
	
		Document OCR using Tesseract
	

This dataset contains OCR results from images in tadad/kat57-ground-truth-smoke using Tesseract, the classical open-source CPU OCR engine — a cheap, no-GPU baseline alongside the VLM OCR recipes.

	
		
	
	
		Processing Details
	


Source Dataset: tadad/kat57-ground-truth-smoke
Engine: Tesseract 5.3.0
Language(s): eng
Number of Samples: 50
Processing Time: 1.1 min
Processing Date: 2026-09-03 18:39 UTC


	
		
	
	
		Configuration
	


Image Column: image… See the full description on the dataset page: https://huggingface.co/datasets/tadad/kat57-ocr-bench. |
| [sarmisarmitha/sinhala-handwritten-ocr-623](https://huggingface.co/datasets/sarmisarmitha/sinhala-handwritten-ocr-623) | 2026-09-03 | handwriting-recognition, text-recognition | candidate | — |
| [Raphael2099/oracle-ocr-project-backup-private](https://huggingface.co/datasets/Raphael2099/oracle-ocr-project-backup-private) | 2026-09-03 | text-recognition | candidate | 
	
		
	
	
		甲骨文 OCR：本机可读关键资产的部分备份
	

状态：部分备份；不是完整项目备份，不能据此删除整个源目录。

原目录：/Users/wyf/Desktop/AI4S 古文字/甲骨文OCR
生成时间：2026-09-03，Asia/Singapore。
压缩包：readable_critical_assets.tar.zst
包大小：4,127,757,967 字节。
内容：16,383 个文件或链接，归档源文件逻辑大小合计 4,421,632,250 字节。
压缩包 SHA-256：1fabb055bad4bc03b6ac3ed35eddb71438097bf7c06975885061a11ab2d9720e。
校验：独立解压数据流，逐文件比较大小和 SHA-256；链接比较目标；完整 zstd 数据流通过。
原件没有删除或覆盖。没有包含 macOS 扩展属性；不是完整的系统级恢复镜像。


	
		
	
	
		包含与缺失… See the full description on the dataset page: https://huggingface.co/datasets/Raphael2099/oracle-ocr-project-backup-private. |
| [OCR-Data/ocr_data](https://huggingface.co/datasets/OCR-Data/ocr_data) | 2026-09-03 | text-recognition | candidate | 
	
		
	
	
		ocr_data
	

Synthetic Arabic document images with layout annotations, for OCR training.

	
		
	
	
		Layout
	

WebDataset .tar shards. Files sharing a basename are one sample, so the
image becomes the image column and the annotation the json column.
data/<contributor>_<NNN>.tar            originals (PNG + JSON)
data_aug/<contributor>_<NNN>_aug<K>.tar augmented variants (JPEG/PNG + JSON)

Each shard holds up to 9990 samples (~1.2 GB). data/ and data_aug/
are separate so you can train… See the full description on the dataset page: https://huggingface.co/datasets/OCR-Data/ocr_data. |
| [beatsprom/multimodal-vision-ocr-document-parsing-2026](https://huggingface.co/datasets/beatsprom/multimodal-vision-ocr-document-parsing-2026) | 2026-09-03 | document-parsing, text-recognition | candidate | 
	
		
	
	
		📐 Multimodal Vision-Language & Industrial OCR Document Parsing SFT/DPO Suite (2026)
	





This repository provides the official 100-sample production teaser of the Multimodal Vision-Language & Industrial OCR Document Parsing SFT/DPO Suite (2026) by BeatsProm AI Research Lab.
The dataset is engineered to train open-weights Vision-Language Models (Qwen2-VL, Pixtral-12B, Llama-3.2-Vision, ColPali) on dense document parsing, normalized spatial bounding boxes (<box>[ymin, xmin, ymax… See the full description on the dataset page: https://huggingface.co/datasets/beatsprom/multimodal-vision-ocr-document-parsing-2026. |
| [TajikNLPWorld/tajik-ocr](https://huggingface.co/datasets/TajikNLPWorld/tajik-ocr) | 2026-09-02 | text-recognition | candidate | 
	
		
	
	
		Dataset Card for TajikOCR
	


	
		
	
	
		Dataset Details
	


	
		
	
	
		Dataset Description
	

TajikOCR is a synthetic dataset of page images containing texts in Tajik (Cyrillic script). The pages imitate old book leaves with classical poetry (Ferdowsi, Saadi, Rumi, Nizami, Bedil, Asadi, and others). Each page features various backgrounds (from plain white to aged paper with vignetting), borders, ornaments, and realistic defects (noise, blur, ink stains, folds, fiber texture). The… See the full description on the dataset page: https://huggingface.co/datasets/TajikNLPWorld/tajik-ocr. |
| [abzoo/arabic-names-synthetic-ocr](https://huggingface.co/datasets/abzoo/arabic-names-synthetic-ocr) | 2026-09-02 | text-recognition | candidate | — |
| [wuvictor/work-document-ocr](https://huggingface.co/datasets/wuvictor/work-document-ocr) | 2026-09-01 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Image Audio records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/wuvictor/work-document-ocr. |
| [srilubis/document-ocr-corpus50-2023](https://huggingface.co/datasets/srilubis/document-ocr-corpus50-2023) | 2026-09-01 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This repository contains a preparation pipeline and a small metadata sample for Document OCR work with Sensor Fusion inputs. It does not claim to be a complete benchmark release; the loader documents how source data is normalized and validated.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl —… See the full description on the dataset page: https://huggingface.co/datasets/srilubis/document-ocr-corpus50-2023. |
| [Raphael2099/chujian-ocr-shiwen-20260901](https://huggingface.co/datasets/Raphael2099/chujian-ocr-shiwen-20260901) | 2026-09-01 | text-recognition | candidate | 
	
		
	
	
		OCR 释文三步流水线
	

本目录是 2026-09-01 正式释文 OCR 的本地交付根目录。
固定顺序：

百度 PaddleOCR-VL-1.5 保守首识；
Qwen3-VL-4B-Instruct 对照页图和百度结果复核；
GPT-5.6 只处理分歧、低置信和版式异常页，不对已一致页做语言润色。

字段分离保存：paddle_raw、qwen_review、gpt_review、accepted_text、review_status、source_sha256。古字图版、无码字和无法解释的分歧必须进入 quarantine，不得静默改成通顺文字。
资产详情、页数、SHA-256 与模型 revision 见 HF_ASSET_MANIFEST_20260901.json。
 |
| [ram-lexsi/curatorkit-testrun-OCR](https://huggingface.co/datasets/ram-lexsi/curatorkit-testrun-OCR) | 2026-09-01 | text-recognition | candidate | 
  
    
      
        
      
    
  



	
		
	
	
		curatorkit-testrun-OCR
	

Built using CuratorKIT — provenance-grounded curation and synthesis for LLM post-training.

	
		




		
Method
qa


Backend
litellm


Model
openai/Qwen/Qwen2.5-0.5B-Instruct


Formats
—


Artifact
dataset


Published
2026-09-01 06:26 UTC


	


	
		
	
	
		Usage
	

from datasets import load_dataset

ds = load_dataset("ram-lexsi/curatorkit-testrun-OCR")

 |
| [JustANormalTinkerer/animetext-ocr](https://huggingface.co/datasets/JustANormalTinkerer/animetext-ocr) | 2026-09-01 | text-recognition | candidate | — |
| [yadavrajesh/document-ocr-dataset96](https://huggingface.co/datasets/yadavrajesh/document-ocr-dataset96) | 2026-08-31 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Image Text data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


build_dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md… See the full description on the dataset page: https://huggingface.co/datasets/yadavrajesh/document-ocr-dataset96. |
| [SeeWye/NFA_OCR_qwen_sft_format_test6](https://huggingface.co/datasets/SeeWye/NFA_OCR_qwen_sft_format_test6) | 2026-08-31 | text-recognition | candidate | — |
| [large-language-leonid/e_cup_2026_ocr](https://huggingface.co/datasets/large-language-leonid/e_cup_2026_ocr) | 2026-08-31 | text-recognition | candidate | — |
| [kreativetimebox/ktb-ocr-dataset](https://huggingface.co/datasets/kreativetimebox/ktb-ocr-dataset) | 2026-08-31 | text-recognition | candidate | — |
| [infokreativetimebox/ktb-ocr-dataset](https://huggingface.co/datasets/infokreativetimebox/ktb-ocr-dataset) | 2026-08-31 | text-recognition | candidate | 
	
		
	
	
		PDFA OCR Dataset
	

Curated and Published by KREATIVE TIME BOX
This dataset contains document page images along with their corresponding OCR layout bounding box annotations derived from PDFA document extraction pipelines.


	
		
	
	
		Dataset Overview
	


Organization / Creator: KREATIVE TIME BOX
Total Images: 42,627 PNG files (~19 GB)
Total JSON Annotations: 42,628 JSON files (~322 MB)
Image Format: PNG (RGB document page renders)
Annotation Format: JSON with text lines… See the full description on the dataset page: https://huggingface.co/datasets/infokreativetimebox/ktb-ocr-dataset. |
| [elliot-mllm/tal_ocr_eng_cleaned](https://huggingface.co/datasets/elliot-mllm/tal_ocr_eng_cleaned) | 2026-08-31 | text-recognition | candidate | 
	
		
	
	
		tal_ocr_eng_cleaned
	

The tal_ocr_eng__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
231,524


QA turns
581,960


answers rewritten by the cleaning pass
111,158


QA created by the cleaning pass (new_qa)
352,691 (60.6%)


shards
9


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it finds… See the full description on the dataset page: https://huggingface.co/datasets/elliot-mllm/tal_ocr_eng_cleaned. |
| [elliot-mllm/OCRVQA_RS_think](https://huggingface.co/datasets/elliot-mllm/OCRVQA_RS_think) | 2026-08-31 | text-recognition | candidate | — |
| [elliot-mllm/OCRVQA_rejected](https://huggingface.co/datasets/elliot-mllm/OCRVQA_rejected) | 2026-08-31 | text-recognition | candidate | — |
| [elliot-mllm/OCRVQA_longform](https://huggingface.co/datasets/elliot-mllm/OCRVQA_longform) | 2026-08-31 | text-recognition | candidate | — |
| [elliot-mllm/ocr_cleaned](https://huggingface.co/datasets/elliot-mllm/ocr_cleaned) | 2026-08-31 | text-recognition | candidate | 
	
		
	
	
		ocr_cleaned
	

The ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
234,142


QA turns
1,232,495


answers rewritten by the cleaning pass
0


QA created by the cleaning pass (new_qa)
not measured for this family


shards
172


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it finds wrong but… See the full description on the dataset page: https://huggingface.co/datasets/elliot-mllm/ocr_cleaned. |
| [tetrak/armenian-ocr-crops](https://huggingface.co/datasets/tetrak/armenian-ocr-crops) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		Tetrak Armenian OCR crops
	

Training data for tetrak_hy, the Armenian text recogniser we are
building as an EasyOCR custom model in
tetrak-hy-trainer
for Tetrak, an OCR pipeline for community
archives.
The dataset has two configurations:

corpus — 1,190 proofread pages of the Armenian Soviet
Encyclopedia, as plain text with full Wikisource provenance.
crops — the v0 synthetic pre-training set: 181,800 rendered
word crops with transcriptions.


	
		
	
	
		The corpus configuration… See the full description on the dataset page: https://huggingface.co/datasets/tetrak/armenian-ocr-crops. |
| [Reza2kn/persian-ocr-gemini37-wins-bina-misses-viewer](https://huggingface.co/datasets/Reza2kn/persian-ocr-gemini37-wins-bina-misses-viewer) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		Gemini 3.7 exact / Bina miss OCR crops
	

53 non-empty bbox crops from the PersianVLM submitted-10 benchmark where
google/gemini-3.7-flash was normalized-exact and Bina Koochik 0.1 was not.
This is a minimal Hugging Face ImageFolder dataset for reliable viewer support.
It contains exactly two columns: image and ocr. The ocr value is Gemini's
actual output for the corresponding crop.
 |
| [Reza2kn/persian-ocr-gemini37-wins-bina-misses-v2](https://huggingface.co/datasets/Reza2kn/persian-ocr-gemini37-wins-bina-misses-v2) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		Gemini 3.7 exact / Bina miss OCR crops
	

53 non-empty bbox crops from the PersianVLM submitted-10 benchmark where
google/gemini-3.7-flash produced a normalized-exact transcription and
Bina Koochik 0.1 did not.
This release uses the standard Hugging Face ImageFolder layout. The viewer's
first column is image, followed by ocr containing Gemini's actual output.
Gold and Bina outputs are retained for comparison.
 |
| [Reza2kn/persian-ocr-gemini37-wins-bina-misses-parquet](https://huggingface.co/datasets/Reza2kn/persian-ocr-gemini37-wins-bina-misses-parquet) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		Gemini 3.7 exact / Bina miss OCR crops
	

53 bbox crops. Columns: image and ocr.
 |
| [Reza2kn/persian-ocr-gemini37-wins-bina-misses](https://huggingface.co/datasets/Reza2kn/persian-ocr-gemini37-wins-bina-misses) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		Gemini 3.7 vs Bina OCR comparison crops
	

53 non-empty bbox crops where Gemini 3.7 Flash was normalized-exact and Bina
Koochik 0.1 was not. The first columns are image, gemini_ocr, bina_ocr,
and gold_text for direct visual and OCR comparison.
 |
| [Raphael2099/chujian-ocr-sources](https://huggingface.co/datasets/Raphael2099/chujian-ocr-sources) | 2026-08-30 | text-recognition | candidate | — |
| [Formian/ocra-v2.1](https://huggingface.co/datasets/Formian/ocra-v2.1) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		O-CRA Model Disposition Scores (V2.1)
	

Organizational Cognitive Resonance & Alignment (O-CRA) is a framework for measuring the disposition of AI language models — not their benchmark performance, but their underlying behavioural tendencies across six dimensions that determine how they fit into organisations and workflows.
This dataset contains disposition scores for 135 models from 29 labs, tested under the V2.1 protocol across 203+ scenarios. It is the current public reference… See the full description on the dataset page: https://huggingface.co/datasets/Formian/ocra-v2.1. |
| [Formian-Labs/ocra-v2.1](https://huggingface.co/datasets/Formian-Labs/ocra-v2.1) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		Which AI Model Fits Your Organisation?
	

Disposition scores for 135 AI language models from 29 labs — O-CRA V2.1
Organizational Cognitive Resonance & Alignment (O-CRA) is a framework for measuring the disposition of AI language models — not their benchmark performance, but their underlying behavioural tendencies across six dimensions that determine how they fit into organisations and workflows.
This dataset contains disposition scores for 135 models from 29 labs, tested under the… See the full description on the dataset page: https://huggingface.co/datasets/Formian-Labs/ocra-v2.1. |
| [Emulated-Inc/captcha-ocr-verifier](https://huggingface.co/datasets/Emulated-Inc/captcha-ocr-verifier) | 2026-08-30 | text-recognition | candidate | — |
| [elliot-mllm/ureader_ocr_cleaned](https://huggingface.co/datasets/elliot-mllm/ureader_ocr_cleaned) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		ureader_ocr_cleaned
	

The ureader_ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
862


QA turns
6,038


answers rewritten by the cleaning pass
403


QA created by the cleaning pass (new_qa)
3,952 (65.5%)


shards
1


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it finds wrong but… See the full description on the dataset page: https://huggingface.co/datasets/elliot-mllm/ureader_ocr_cleaned. |
| [elliot-mllm/OCRVQA_RS_nothink](https://huggingface.co/datasets/elliot-mllm/OCRVQA_RS_nothink) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		OCRVQA — OCRVQA_RS_nothink
	

Rejection-sampled from the OCRVQA train split. This split holds the accepted items, answer only.

	
		




		
rows
450,389


QA pairs
1,298,217


shards
1959


accepted / rejected (whole family)
1,298,217 / 794,326


accept rate
62.0%


verifier
anls


	


	
		
	
	
		How the data was produced
	

A VLM answers every question at temperature 0 with reasoning enabled. Its answer is compared with
the official ground truth by the verifier described below;… See the full description on the dataset page: https://huggingface.co/datasets/elliot-mllm/OCRVQA_RS_nothink. |
| [elliot-mllm/latex_ocr_cleaned](https://huggingface.co/datasets/elliot-mllm/latex_ocr_cleaned) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		latex_ocr_cleaned
	

The latex_ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
72,345


QA turns
132,970


answers rewritten by the cleaning pass
7,072


QA created by the cleaning pass (new_qa)
66,310 (49.9%)


shards
1


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites answers it finds wrong but… See the full description on the dataset page: https://huggingface.co/datasets/elliot-mllm/latex_ocr_cleaned. |
| [elliot-mllm/invoices-and-receipts_ocr_cleaned](https://huggingface.co/datasets/elliot-mllm/invoices-and-receipts_ocr_cleaned) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		invoices-and-receipts_ocr_cleaned
	

The invoices-and-receipts_ocr__x family of the ElliotVL supervised-fine-tuning pool, after VLM cleaning.

	
		




		
images
2,221


QA turns
7,696


answers rewritten by the cleaning pass
1,517


QA created by the cleaning pass (new_qa)
4,651 (60.4%)


shards
4


	


	
		
	
	
		How this was cleaned
	

A vision-language model read each image together with its QA and judged the item. The pass is
not a filter that only removes rows — it rewrites… See the full description on the dataset page: https://huggingface.co/datasets/elliot-mllm/invoices-and-receipts_ocr_cleaned. |
| [abzoo/egyptian-id-ocr](https://huggingface.co/datasets/abzoo/egyptian-id-ocr) | 2026-08-30 | text-recognition | candidate | — |
| [a7x3a/qai-ocr-v1-small](https://huggingface.co/datasets/a7x3a/qai-ocr-v1-small) | 2026-08-30 | text-recognition | candidate | 
	
		
	
	
		QAI OCR v1 Small
	

OCR image-text dataset stored as WebDataset TAR shards.

	
		
	
	
		Dataset structure
	

train/
val/
test/
Each split contains TAR shards and metadata.jsonl.

	
		
	
	
		Sample structure
	

Each OCR sample contains two files with the SAME key:
000000000000.jpg
000000000000.txt
The TXT file contains only the OCR transcription.
Labels are stored as UTF-8 text.
Original metadata is preserved in metadata.jsonl.

	
		
	
	
		Splits
	

train - training data
val -… See the full description on the dataset page: https://huggingface.co/datasets/a7x3a/qai-ocr-v1-small. |
| [SeeWye/NFA_OCR_reinforcement_learning_format_TEST6](https://huggingface.co/datasets/SeeWye/NFA_OCR_reinforcement_learning_format_TEST6) | 2026-08-29 | text-recognition | candidate | — |
| [SeeWye/NFA_OCR_reinforcement_learning_format_TEST5](https://huggingface.co/datasets/SeeWye/NFA_OCR_reinforcement_learning_format_TEST5) | 2026-08-29 | text-recognition | candidate | — |
| [SeeWye/NFA_OCR_reinforcement_learning_format_TEST4](https://huggingface.co/datasets/SeeWye/NFA_OCR_reinforcement_learning_format_TEST4) | 2026-08-28 | text-recognition | candidate | — |
| [Reza2kn/persian-ocr-bench-submitted10-bbox-crops](https://huggingface.co/datasets/Reza2kn/persian-ocr-bench-submitted10-bbox-crops) | 2026-08-28 | text-recognition | candidate | 
	
		
	
	
		Persian OCR benchmark — selected submitted bbox crops
	

This dataset contains the non-empty OCR bboxes from the ten explicitly selected
submitted pages in persian_ocr_bench_bbox_review.
Each row is one PNG crop. gold_text is the current editable OCR content from
the live Argilla bbox field (content_text). Geometry is stored both as source
page pixels and as percentages of the source page. The original record ID,
external ID, bbox ID, source URL, and SHA-256 hashes are included for… See the full description on the dataset page: https://huggingface.co/datasets/Reza2kn/persian-ocr-bench-submitted10-bbox-crops. |
| [Reza2kn/persian-ocr-bench-submitted10-additional4-results](https://huggingface.co/datasets/Reza2kn/persian-ocr-bench-submitted10-additional4-results) | 2026-08-28 | text-recognition | candidate | 
	
		
	
	
		Persian OCR benchmark
	

This run evaluates 4 vision OCR lanes over 193 bbox crops from Reza2kn/persian-ocr-bench-submitted10-bbox-crops.
Each row in results.jsonl preserves the crop identity and current gold content_text, then records the model output, latency, usage, provider hint, HTTP status, and normalized OCR metrics. Failures are retained.
OpenRouter constraints: Grok uses xai/zdr, GPT uses openai, GLM uses baseten/fp8, Gemma 4 26B uses cloudflare, and Gemma 4 31B uses… See the full description on the dataset page: https://huggingface.co/datasets/Reza2kn/persian-ocr-bench-submitted10-additional4-results. |
| [pan-dece/document-ocr-image-text-v2-2024](https://huggingface.co/datasets/pan-dece/document-ocr-image-text-v2-2024) | 2026-08-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Text Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Image Text data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


load_data.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/pan-dece/document-ocr-image-text-v2-2024. |
| [kkumarmanoj/document-ocr-pointcloud-text-clean](https://huggingface.co/datasets/kkumarmanoj/document-ocr-pointcloud-text-clean) | 2026-08-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Pointcloud Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/kkumarmanoj/document-ocr-pointcloud-text-clean. |
| [Jes-cott/document-ocr-data](https://huggingface.co/datasets/Jes-cott/document-ocr-data) | 2026-08-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR Image Audio Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Image Audio data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md — data… See the full description on the dataset page: https://huggingface.co/datasets/Jes-cott/document-ocr-data. |
| [hsbharadwaj/ocr_datasets](https://huggingface.co/datasets/hsbharadwaj/ocr_datasets) | 2026-08-28 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Combined OCR Dataset for Text Recognition
	


	
		
	
	
		Dataset Description
	

This is a large-scale dataset (~11M training, ~0.9M validation images) for Optical Character Recognition (OCR), aggregated from several common benchmarks and sources (see Sources below). It includes scene text, handwritten text, and synthetic images with corresponding text labels.
Training Code: https://github.com/ducto489/lib_ocr

	
		
	
	
		Dataset Structure
	

./data/
├── train/
│   ├── images/*.jpg… See the full description on the dataset page: https://huggingface.co/datasets/hsbharadwaj/ocr_datasets. |
| [davanstrien/moh-ocr-sample-20](https://huggingface.co/datasets/davanstrien/moh-ocr-sample-20) | 2026-08-28 | text-recognition | candidate | — |
| [darrenten/assignment-document-ocr40](https://huggingface.co/datasets/darrenten/assignment-document-ocr40) | 2026-08-28 | text-recognition | candidate | 
	
		
	
	
		Document OCR Sensor Fusion Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Sensor Fusion metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


prepare.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/darrenten/assignment-document-ocr40. |
| [alphabot2/28_Aug_OCR_Bimanual_Niranjan](https://huggingface.co/datasets/alphabot2/28_Aug_OCR_Bimanual_Niranjan) | 2026-08-28 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 35,
    "total_frames": 16309,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:35"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/28_Aug_OCR_Bimanual_Niranjan. |
| [Takumiabe0213/document-ocr-pointcloud-text](https://huggingface.co/datasets/Takumiabe0213/document-ocr-pointcloud-text) | 2026-08-27 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Pointcloud Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


clean.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.… See the full description on the dataset page: https://huggingface.co/datasets/Takumiabe0213/document-ocr-pointcloud-text. |
| [phamrita/study-document-ocr](https://huggingface.co/datasets/phamrita/study-document-ocr) | 2026-08-27 | text-recognition | candidate | 
	
		
	
	
		Document OCR Text Tabular Data Notes
	


	
		
	
	
		Dataset summary
	

Preparation notes and schema examples for Document OCR tasks using Text Tabular data. Full source material is intentionally not bundled, so provenance and licensing remain explicit.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/phamrita/study-document-ocr. |
| [OCR-Data/ocr_dataset](https://huggingface.co/datasets/OCR-Data/ocr_dataset) | 2026-08-27 | text-recognition | candidate | — |
| [EDWINSANTOSO/document-ocr-pointcloud-text-benchmark](https://huggingface.co/datasets/EDWINSANTOSO/document-ocr-pointcloud-text-benchmark) | 2026-08-27 | text-recognition | candidate | 
	
		
	
	
		Document OCR Pointcloud Text Data Notes
	


	
		
	
	
		Dataset summary
	

A documented Document OCR data-preparation workflow for Pointcloud Text records. The bundled rows demonstrate the schema and validation path rather than pretending to be a full training corpus.

	
		
	
	
		Included material
	


dataset.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the… See the full description on the dataset page: https://huggingface.co/datasets/EDWINSANTOSO/document-ocr-pointcloud-text-benchmark. |
| [christopherxzyx/ocr_financials_statements_2020_2025](https://huggingface.co/datasets/christopherxzyx/ocr_financials_statements_2020_2025) | 2026-08-27 | text-recognition | candidate | 
	
		
	
	
		📋 Vietnam Annual Financial Statements (2020–2025) (PDF & OCR)
	


	
		
	
	
		📌 Overview
	

OCR Vietnam Annual Financial Statements (2020–2025) là bộ dữ liệu báo cáo tài chính thường niên của các doanh nghiệp niêm yết tại Việt Nam. Đây là phiên bản được chọn lọc và tinh chỉnh từ bộ dữ liệu gốc TiniX Vietnam OCR Annual Financial Statements do TiniX AI thu thập.
Điểm khác biệt của bộ dữ liệu này:

Tập trung chuyên sâu vào giai đoạn mới nhất: 2020–2025.
Cung cấp song song cả định… See the full description on the dataset page: https://huggingface.co/datasets/christopherxzyx/ocr_financials_statements_2020_2025. |
| [alphabot2/Aibot2_27Aug_STEA_Pick_OCR](https://huggingface.co/datasets/alphabot2/Aibot2_27Aug_STEA_Pick_OCR) | 2026-08-27 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 10,
    "total_frames": 3891,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:10"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/Aibot2_27Aug_STEA_Pick_OCR. |
| [minh2128/colab-paddle-env-for-ocr](https://huggingface.co/datasets/minh2128/colab-paddle-env-for-ocr) | 2026-08-26 | text-recognition | candidate | — |
| [MingxuChai/SCVER-fr-ocr](https://huggingface.co/datasets/MingxuChai/SCVER-fr-ocr) | 2026-08-26 | text-recognition | candidate | — |
| [kailasa-ngpt/gemini-3.7-flash-ocr-26-aug-2026](https://huggingface.co/datasets/kailasa-ngpt/gemini-3.7-flash-ocr-26-aug-2026) | 2026-08-26 | text-recognition | candidate | 
	
		
	
	
		gemini-3.7-flash-ocr-26-aug-2026
	

Page-image → transcription pairs for finetuning a vision-language model to OCR
Devanagari and Tamil printed books.
These labels are not human ground truth. They are the output of a teacher
model, so its accuracy is the ceiling for anything trained on them.

	
		
	
	
		Provenance
	


	
		




		
Teacher model
google/gemini-3.7-flash (via OpenRouter, reasoning.effort=low)


Page render
PyMuPDF at 200 DPI, grayscale JPEG q90


Sampling
stratified —… See the full description on the dataset page: https://huggingface.co/datasets/kailasa-ngpt/gemini-3.7-flash-ocr-26-aug-2026. |
| [Darmm/darmm-ocr-kazakh-v2](https://huggingface.co/datasets/Darmm/darmm-ocr-kazakh-v2) | 2026-08-26 | text-recognition | candidate | 
	
		
	
	
		Darmm Kazakh OCR v2
	

Synthetic OCR dataset for printed Kazakh (Cyrillic script), built to train and evaluate models on realistic document conditions — scans, photos, and degraded print — not just clean renders. It supersedes Darmm/darmm-ocr-kazakh-cyrillic, which it fully includes as its clean tier.
Full coverage of the Kazakh-specific letters: Ә Ғ Қ Ң Ө Ұ Ү Һ І (all 17 fonts used were verified to render them).

	
		
	
	
		Tiers
	


	
		
tier
level
what it is


		
clean
word… See the full description on the dataset page: https://huggingface.co/datasets/Darmm/darmm-ocr-kazakh-v2. |
| [ankitamam/document-ocr-video-text-mini](https://huggingface.co/datasets/ankitamam/document-ocr-video-text-mini) | 2026-08-26 | text-recognition | candidate | 
	
		
	
	
		Document OCR Video Text Data Notes
	


	
		
	
	
		Dataset summary
	

This data card accompanies a lightweight Document OCR loader for Video Text metadata. It is meant for pipeline inspection, source adaptation, and reproducible split preparation.

	
		
	
	
		Included material
	


preprocess.py — loading, cleaning, and split preparation code.
dataset_infos.json — schema and split metadata.
metadata_sample.jsonl — small, human-readable records for checking the schema.
README.md —… See the full description on the dataset page: https://huggingface.co/datasets/ankitamam/document-ocr-video-text-mini. |
| [srmistbiolab/ocr-lab56](https://huggingface.co/datasets/srmistbiolab/ocr-lab56) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		dataloader.py
	


	
		
	
	
		Dataset Summary
	

A education dataset with image text modality, stored in npy sharded format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: adaptive
Augmentation: light


	
		
	
	
		Splits & Sampling
	


Split strategy: random 90 10
Sampling: curriculum


	
		
	
	
		Quality & Labeling
	


Quality filtering: lenient
Labeling: pseudo label


	
		
	
	
		Files
	


dataloader.py — main artifact of this repository


	
		
	
	
		License
	

See… See the full description on the dataset page: https://huggingface.co/datasets/srmistbiolab/ocr-lab56. |
| [OCR-Data/datatest_nihal](https://huggingface.co/datasets/OCR-Data/datatest_nihal) | 2026-08-25 | text-recognition | candidate | — |
| [michalkowalski/llm-ocr-lite91](https://huggingface.co/datasets/michalkowalski/llm-ocr-lite91) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		prepare.py
	


	
		
	
	
		Dataset Summary
	

A security dataset with pointcloud text modality, stored in lmdb format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: progressive
Augmentation: heavy


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: contrastive


	
		
	
	
		Quality & Labeling
	


Quality filtering: lenient
Labeling: pseudo label


	
		
	
	
		Files
	


prepare.py — main artifact of this repository


	
		
	
	
		License
	

See the license… See the full description on the dataset page: https://huggingface.co/datasets/michalkowalski/llm-ocr-lite91. |
| [lucasvandijk/roberta-ocr](https://huggingface.co/datasets/lucasvandijk/roberta-ocr) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		build_dataset.py
	


	
		
	
	
		Dataset Summary
	

A wildlife dataset with video text modality, stored in hdf5 format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: adaptive
Augmentation: mixup cutmix


	
		
	
	
		Splits & Sampling
	


Split strategy: random 90 10
Sampling: curriculum


	
		
	
	
		Quality & Labeling
	


Quality filtering: moderate
Labeling: pseudo label


	
		
	
	
		Files
	


build_dataset.py — main artifact of this repository


	
		
	
	
		License… See the full description on the dataset page: https://huggingface.co/datasets/lucasvandijk/roberta-ocr. |
| [kaylaedwa/ocr-lite](https://huggingface.co/datasets/kaylaedwa/ocr-lite) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		prepare.py
	


	
		
	
	
		Dataset Summary
	

A memes dataset with image depth modality, stored in csv format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: standard
Augmentation: light


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: stratified


	
		
	
	
		Quality & Labeling
	


Quality filtering: adaptive
Labeling: weak supervision


	
		
	
	
		Files
	


prepare.py — main artifact of this repository


	
		
	
	
		License
	

See the license field… See the full description on the dataset page: https://huggingface.co/datasets/kaylaedwa/ocr-lite. |
| [kaizhangana/ocr](https://huggingface.co/datasets/kaizhangana/ocr) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		loader.py
	


	
		
	
	
		Dataset Summary
	

A movie posters dataset with image depth modality, stored in huggingface format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: minimal
Augmentation: none


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: active


	
		
	
	
		Quality & Labeling
	


Quality filtering: strict
Labeling: manual


	
		
	
	
		Files
	


loader.py — main artifact of this repository


	
		
	
	
		License
	

See the license field… See the full description on the dataset page: https://huggingface.co/datasets/kaizhangana/ocr. |
| [Jiangnan-genomics1/ocr-playground](https://huggingface.co/datasets/Jiangnan-genomics1/ocr-playground) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		clean.py
	


	
		
	
	
		Dataset Summary
	

A finance dataset with pointcloud text modality, stored in lmdb format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: minimal
Augmentation: mixup cutmix


	
		
	
	
		Splits & Sampling
	


Split strategy: random 90 10
Sampling: hard negative


	
		
	
	
		Quality & Labeling
	


Quality filtering: lenient
Labeling: pseudo label


	
		
	
	
		Files
	


clean.py — main artifact of this repository


	
		
	
	
		License
	

See the… See the full description on the dataset page: https://huggingface.co/datasets/Jiangnan-genomics1/ocr-playground. |
| [dijohnson/ocr-v2](https://huggingface.co/datasets/dijohnson/ocr-v2) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		clean.py
	


	
		
	
	
		Dataset Summary
	

A speech dataset with image audio modality, stored in lmdb format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: adaptive
Augmentation: none


	
		
	
	
		Splits & Sampling
	


Split strategy: stratified 90 10
Sampling: contrastive


	
		
	
	
		Quality & Labeling
	


Quality filtering: strict
Labeling: manual


	
		
	
	
		Files
	


clean.py — main artifact of this repository


	
		
	
	
		License
	

See the license field above.
 |
| [Blrmehta01/ocr-playground](https://huggingface.co/datasets/Blrmehta01/ocr-playground) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		build_dataset.py
	


	
		
	
	
		Dataset Summary
	

A robotics dataset with pointcloud text modality, stored in parquet format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: curriculum
Augmentation: none


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: hard negative


	
		
	
	
		Quality & Labeling
	


Quality filtering: moderate
Labeling: pseudo label


	
		
	
	
		Files
	


build_dataset.py — main artifact of this repository


	
		
	
	
		License… See the full description on the dataset page: https://huggingface.co/datasets/Blrmehta01/ocr-playground. |
| [amitiyerpaw/ocr-tryout](https://huggingface.co/datasets/amitiyerpaw/ocr-tryout) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		prepare.py
	


	
		
	
	
		Dataset Summary
	

A traffic dataset with text tabular modality, stored in webdataset format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: progressive
Augmentation: heavy


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: balanced


	
		
	
	
		Quality & Labeling
	


Quality filtering: moderate
Labeling: weak supervision


	
		
	
	
		Files
	


prepare.py — main artifact of this repository


	
		
	
	
		License
	

See the… See the full description on the dataset page: https://huggingface.co/datasets/amitiyerpaw/ocr-tryout. |
| [Aleksanderszyma/gpt2-ocr-v2](https://huggingface.co/datasets/Aleksanderszyma/gpt2-ocr-v2) | 2026-08-25 | text-recognition | candidate | 
	
		
	
	
		preprocess.py
	


	
		
	
	
		Dataset Summary
	

A news media dataset with audio text modality, stored in webdataset format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: standard
Augmentation: heavy


	
		
	
	
		Splits & Sampling
	


Split strategy: kfold 5
Sampling: hard negative


	
		
	
	
		Quality & Labeling
	


Quality filtering: strict
Labeling: self training


	
		
	
	
		Files
	


preprocess.py — main artifact of this repository


	
		
	
	
		License
	

See the… See the full description on the dataset page: https://huggingface.co/datasets/Aleksanderszyma/gpt2-ocr-v2. |
| [Hisham20/ocr-bundles](https://huggingface.co/datasets/Hisham20/ocr-bundles) | 2026-08-24 | text-recognition | candidate | — |
| [elichen-skymizer/GAP-ocrbench-v2](https://huggingface.co/datasets/elichen-skymizer/GAP-ocrbench-v2) | 2026-08-24 | text-recognition | candidate | — |
| [elichen-skymizer/GAP-ocrbench-v1](https://huggingface.co/datasets/elichen-skymizer/GAP-ocrbench-v1) | 2026-08-24 | text-recognition | candidate | — |
| [context212/context212-alhazen-ocr-khattmix](https://huggingface.co/datasets/context212/context212-alhazen-ocr-khattmix) | 2026-08-24 | text-recognition | candidate | — |
| [NicholasThomas/dataset_152013975_document_ocr_multimodal3](https://huggingface.co/datasets/NicholasThomas/dataset_152013975_document_ocr_multimodal3) | 2026-08-23 | text-recognition | candidate | 
	
		
	
	
		dataset_152013975_document_ocr_multimodal3.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with multimodal3 modality, stored in huggingface format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: progressive
Augmentation: randaugment


	
		
	
	
		Splits & Sampling
	


Split strategy: random 90 10
Sampling: contrastive


	
		
	
	
		Quality & Labeling
	


Quality filtering: lenient
Labeling: manual


	
		
	
	
		Files… See the full description on the dataset page: https://huggingface.co/datasets/NicholasThomas/dataset_152013975_document_ocr_multimodal3. |
| [JuanfelipeX123/high-quality-invoice-images-for-ocr](https://huggingface.co/datasets/JuanfelipeX123/high-quality-invoice-images-for-ocr) | 2026-08-23 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Dataset Card for high_quality_invoice_images_ocr
	


This is a FiftyOne dataset containing 8,181 high-quality synthetic invoice images for OCR and document understanding tasks. The dataset includes 1,489 fully annotated samples with structured JSON metadata and raw OCR text, plus 6,692 unannotated images for semi-supervised learning or annotation projects.

	
		
	
	
		Installation
	

If you haven't already, install FiftyOne:
pip install -U fiftyone


	
		
	
	
		Usage
	

import… See the full description on the dataset page: https://huggingface.co/datasets/JuanfelipeX123/high-quality-invoice-images-for-ocr. |
| [hoainv/ocr-lmdb-vi-sample20pct](https://huggingface.co/datasets/hoainv/ocr-lmdb-vi-sample20pct) | 2026-08-23 | text-recognition | candidate | 
	
		
	
	
		ocr-lmdb-vi (20% random sample)
	

Random 20% subsample of each LMDB sub-dataset from the
private hoainv/ocr-lmdb-vi dataset, sampled without replacement with a fixed
seed (42) for reproducibility. Directory structure and LMDB key
scheme (image-%09d, label-%09d, wh-%09d, num-samples, 1-indexed)
are unchanged, so it's a drop-in replacement for LMDBDataSet
(octools/data/lmdb_dataset.py).

	
		
folder
total samples
sampled


		
lmdb_pdf/pdf_line_crops_0905
2169
434


	

 |
| [context212/context212-alhazen-ocr](https://huggingface.co/datasets/context212/context212-alhazen-ocr) | 2026-08-23 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Alhazen-OCR Data
	

alhazen-ocr is the training dataset behind
context212/alhazen-ocr, an
Arabic-first OCR vision-language model. It combines license-clean Arabic
OCR sources — synthetic documents, institutional invoices, and handwritten
text — into a single normalized image + text format, with a held-out eval
split for CER/WER benchmarking.
Quick links:

🤗 Model: context212/alhazen-ocr
🛠️ Code (data pipeline, training, eval): github.com/context212/atlas-ocr
📊 External… See the full description on the dataset page: https://huggingface.co/datasets/context212/context212-alhazen-ocr. |
| [context212/atlas-ocr-data](https://huggingface.co/datasets/context212/atlas-ocr-data) | 2026-08-23 | text-recognition | candidate | — |
| [SeeWye/NFA_OCR_reinforcement_learning_format_TEST3](https://huggingface.co/datasets/SeeWye/NFA_OCR_reinforcement_learning_format_TEST3) | 2026-08-22 | text-recognition | candidate | — |
| [murchgrey/docparser-ocr-samples](https://huggingface.co/datasets/murchgrey/docparser-ocr-samples) | 2026-08-22 | text-recognition | candidate | — |
| [IshaanKaur/dataset_152150257_document_ocr_image_depth](https://huggingface.co/datasets/IshaanKaur/dataset_152150257_document_ocr_image_depth) | 2026-08-22 | text-recognition | candidate | 
	
		
	
	
		dataset_152150257_document_ocr_image_depth.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with image depth modality, stored in parquet format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: aggressive
Augmentation: autoaugment


	
		
	
	
		Splits & Sampling
	


Split strategy: stratified 90 10
Sampling: balanced


	
		
	
	
		Quality & Labeling
	


Quality filtering: adaptive
Labeling: weak supervision


	
		
	
	
		Files… See the full description on the dataset page: https://huggingface.co/datasets/IshaanKaur/dataset_152150257_document_ocr_image_depth. |
| [gonzalezadrian/dataset_153097816_document_ocr_audio_video](https://huggingface.co/datasets/gonzalezadrian/dataset_153097816_document_ocr_audio_video) | 2026-08-22 | text-recognition | candidate | 
	
		
	
	
		dataset_153097816_document_ocr_audio_video.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with audio video modality, stored in huggingface format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: adaptive
Augmentation: mixup cutmix


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: random


	
		
	
	
		Quality & Labeling
	


Quality filtering: strict
Labeling: semi auto


	
		
	
	
		Files
	


dataset_153097816_document_ocr_audio_video.py —… See the full description on the dataset page: https://huggingface.co/datasets/gonzalezadrian/dataset_153097816_document_ocr_audio_video. |
| [themohal/saraiki-ocr-general-dataset](https://huggingface.co/datasets/themohal/saraiki-ocr-general-dataset) | 2026-08-21 | text-recognition | candidate | 
	
		
	
	
		Saraiki OCR General Dataset (Gemini-generated, Jataki dialect)
	

Original Jataki Saraiki text -- spanning 21 everyday genres (poetry, prose, dialogue, proverbs,
riddles, lists/notes, letters, instructions, recipes, news-style reports, table-style data,
receipts/bills, form fields, classified ads, public notices, exam questions, SMS-style messages,
signage/labels, weather notes, numeral-heavy text, and children's stories) -- generated by Gemini,
quality/dialect-purity judged, then… See the full description on the dataset page: https://huggingface.co/datasets/themohal/saraiki-ocr-general-dataset. |
| [rydalharbi/dataset_150683796_document_ocr_video_text](https://huggingface.co/datasets/rydalharbi/dataset_150683796_document_ocr_video_text) | 2026-08-21 | text-recognition | candidate | 
	
		
	
	
		dataset_150683796_document_ocr_video_text.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with video text modality, stored in npy sharded format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: domain specific
Augmentation: light


	
		
	
	
		Splits & Sampling
	


Split strategy: leave one out
Sampling: contrastive


	
		
	
	
		Quality & Labeling
	


Quality filtering: moderate
Labeling: semi auto


	
		
	
	
		Files… See the full description on the dataset page: https://huggingface.co/datasets/rydalharbi/dataset_150683796_document_ocr_video_text. |
| [Peterleo5/uae-ocr-test](https://huggingface.co/datasets/Peterleo5/uae-ocr-test) | 2026-08-21 | text-recognition | candidate | — |
| [MR3z4/persian-handwriting-ocr](https://huggingface.co/datasets/MR3z4/persian-handwriting-ocr) | 2026-08-21 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Persian Handwriting OCR Dataset
	


	
		
	
	
		Dataset Summary
	

A standardized dataset of Persian (Farsi) handwritten pages with word-level
bounding-box annotations and transcriptions. The dataset is page-level:
each sample is a full page scan; annotations are one row per word bbox on
that page. This is the most flexible form -- users can train page-level OCR,
word detection (DBNet/PaddleOCR), or derive word/line crops as needed.

Pages: 1115 scanned pages (canonical IDs… See the full description on the dataset page: https://huggingface.co/datasets/MR3z4/persian-handwriting-ocr. |
| [mason1998/kurdish-ocr-100](https://huggingface.co/datasets/mason1998/kurdish-ocr-100) | 2026-08-21 | text-recognition | candidate | — |
| [lingamvamshikrishnareddy/ramanv-document-ocr-2](https://huggingface.co/datasets/lingamvamshikrishnareddy/ramanv-document-ocr-2) | 2026-08-21 | text-recognition | candidate | — |
| [lingamvamshikrishnareddy/ramanv-document-ocr](https://huggingface.co/datasets/lingamvamshikrishnareddy/ramanv-document-ocr) | 2026-08-21 | text-recognition | candidate | — |
| [Ihayashi/dataset_149844858_document_ocr_image_text](https://huggingface.co/datasets/Ihayashi/dataset_149844858_document_ocr_image_text) | 2026-08-21 | text-recognition | candidate | 
	
		
	
	
		dataset_149844858_document_ocr_image_text.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with image text modality, stored in csv format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: aggressive
Augmentation: autoaugment


	
		
	
	
		Splits & Sampling
	


Split strategy: stratified 90 10
Sampling: balanced


	
		
	
	
		Quality & Labeling
	


Quality filtering: lenient
Labeling: self training


	
		
	
	
		Files… See the full description on the dataset page: https://huggingface.co/datasets/Ihayashi/dataset_149844858_document_ocr_image_text. |
| [gabrielvieiraah/dataset_150426115_document_ocr_audio_text](https://huggingface.co/datasets/gabrielvieiraah/dataset_150426115_document_ocr_audio_text) | 2026-08-21 | text-recognition | candidate | 
	
		
	
	
		dataset_150426115_document_ocr_audio_text.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with audio text modality, stored in jsonl format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: adaptive
Augmentation: randaugment


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: curriculum


	
		
	
	
		Quality & Labeling
	


Quality filtering: moderate
Labeling: manual


	
		
	
	
		Files
	


dataset_150426115_document_ocr_audio_text.py — main… See the full description on the dataset page: https://huggingface.co/datasets/gabrielvieiraah/dataset_150426115_document_ocr_audio_text. |
| [daan-dekker/dataset_150386258_document_ocr_audio_text](https://huggingface.co/datasets/daan-dekker/dataset_150386258_document_ocr_audio_text) | 2026-08-21 | text-recognition | candidate | 
	
		
	
	
		dataset_150386258_document_ocr_audio_text.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with audio text modality, stored in parquet format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: adaptive
Augmentation: none


	
		
	
	
		Splits & Sampling
	


Split strategy: stratified 90 10
Sampling: balanced


	
		
	
	
		Quality & Labeling
	


Quality filtering: moderate
Labeling: self training


	
		
	
	
		Files
	


dataset_150386258_document_ocr_audio_text.py —… See the full description on the dataset page: https://huggingface.co/datasets/daan-dekker/dataset_150386258_document_ocr_audio_text. |
| [andrewtya04/dataset_152294269_document_ocr_image_depth](https://huggingface.co/datasets/andrewtya04/dataset_152294269_document_ocr_image_depth) | 2026-08-21 | text-recognition | candidate | 
	
		
	
	
		dataset_152294269_document_ocr_image_depth.py
	


	
		
	
	
		Dataset Summary
	

A document ocr dataset with image depth modality, stored in parquet format.

	
		
	
	
		Preprocessing & Augmentation
	


Preprocessing: auto ml
Augmentation: autoaugment


	
		
	
	
		Splits & Sampling
	


Split strategy: temporal
Sampling: balanced


	
		
	
	
		Quality & Labeling
	


Quality filtering: adaptive
Labeling: pseudo label


	
		
	
	
		Files
	


dataset_152294269_document_ocr_image_depth.py —… See the full description on the dataset page: https://huggingface.co/datasets/andrewtya04/dataset_152294269_document_ocr_image_depth. |
| [OCR-Data/dataset_nihal](https://huggingface.co/datasets/OCR-Data/dataset_nihal) | 2026-08-20 | text-recognition | candidate | — |
| [nikhitrivedi1/OCR4_Base_STRATIFIED_20K](https://huggingface.co/datasets/nikhitrivedi1/OCR4_Base_STRATIFIED_20K) | 2026-08-20 | text-recognition | candidate | — |
| [Ericu950/swedish-print-ocr-training-data](https://huggingface.co/datasets/Ericu950/swedish-print-ocr-training-data) | 2026-08-20 | text-recognition | candidate | 
	
		
	
	
		Swedish Print OCR — training and evaluation data
	

Training mixture and benchmarks for
Ericu950/swedish-print-ocr-3b (production)
and
Ericu950/swedish-print-ocr-3b-benchmark
(held-out evaluation model). Each training row is a chat-format example:
{"messages": [{"role": "user", "content": "<image>Transkribera sidans brödtext normaliserat: ..."},
              {"role": "assistant", "content": "..."}],
 "images": ["<absolute path on the training cluster>"]}

Images are included under… See the full description on the dataset page: https://huggingface.co/datasets/Ericu950/swedish-print-ocr-training-data. |
| [Ericu950/swedish-print-ocr-code](https://huggingface.co/datasets/Ericu950/swedish-print-ocr-code) | 2026-08-20 | text-recognition | candidate | 
	
		
	
	
		Swedish Print OCR — training and evaluation code
	

The code behind the paper A Vision–Language OCR Model and an Open Corpus
(Cullhed). This is the curated pipeline that produced the released models,
benchmarks and corpus — exploratory and superseded experiment code is not
included. Comments and docstrings are in Swedish; they document not just what
each script does but why it is built the way it is.

	
		
	
	
		Companion repositories
	


Evaluation model:… See the full description on the dataset page: https://huggingface.co/datasets/Ericu950/swedish-print-ocr-code. |
| [Yesianrohn/ocr_image_urls](https://huggingface.co/datasets/Yesianrohn/ocr_image_urls) | 2026-08-19 | text-recognition | candidate | — |
| [Werea-co/werea-tr-doc-ocr-enterprise-v2](https://huggingface.co/datasets/Werea-co/werea-tr-doc-ocr-enterprise-v2) | 2026-08-19 | text-recognition | candidate | 
	
		
	
	
		Werea Turkish Enterprise Documents v2 📄🇹🇷
	

v1 setinin
enterprise sürümü: 12 belge türü × 3 çekim koşulu, 12.960 train + 900 test
sayfası. Werea-DocOCR v2 modellerinin eğitimi için üretilmiştir.

	
		
	
	
		Belge türleri (12)
	

Genel vekaletname · DASK poliçesi · e-Arşiv fatura · Konut kira sözleşmesi ·
Banka dekontu · Tapu senedi · Maaş bordrosu · Kasko poliçesi · Araç tescil
bilgi formu · Resmî kurum yazısı · Ticaret sicil ilanı · SGK hizmet dökümü

	
		
	
	
		Çekim… See the full description on the dataset page: https://huggingface.co/datasets/Werea-co/werea-tr-doc-ocr-enterprise-v2. |
| [thundarstrom/synthetic-indian-anpr-ocr](https://huggingface.co/datasets/thundarstrom/synthetic-indian-anpr-ocr) | 2026-08-19 | text-recognition | candidate | 
	
		
	
	
		Synthetic Indian License Plate Character Generator Corpus
	

Part of the Edge-AI Traffic & Vehicle Analytics System repository by thundarstrom.

	
		
	
	
		Dataset Summary
	

18,000 synthetically generated Indian plate crops covering all 36 Indian states and Union Territories with diverse fonts, spacing, distortion, and noise.
Ideal for pretraining sequence recognition models on rare RTO state codes before real data fine-tuning.


	
		
	
	
		How to Access and Download… See the full description on the dataset page: https://huggingface.co/datasets/thundarstrom/synthetic-indian-anpr-ocr. |
| [thundarstrom/indian-anpr-ocr-corpus](https://huggingface.co/datasets/thundarstrom/indian-anpr-ocr-corpus) | 2026-08-19 | text-recognition | candidate | 
	
		
	
	
		Indian License Plate Character Recognition (PARSeq & LMDB)
	

Part of the Edge-AI Traffic & Vehicle Analytics System repository by thundarstrom.

	
		
	
	
		Dataset Summary
	

A curated dataset of 18,537 normalized license plate image crops aligned strictly with Indian Motor Vehicle Act alphanumeric formats (^[A-Z]{2}[0-9]{1,2}[A-Z]{1,3}[0-9]{4}$).

	
		
	
	
		Formats Provided
	


Raw Crops & Ground Truth: parseq_dataset/ with gt.txt (Tab-delimited: filename \t text).… See the full description on the dataset page: https://huggingface.co/datasets/thundarstrom/indian-anpr-ocr-corpus. |
| [thundarstrom/indian-anpr-ocr-benchmark](https://huggingface.co/datasets/thundarstrom/indian-anpr-ocr-benchmark) | 2026-08-19 | text-recognition | candidate | 
	
		
	
	
		DashCop Real-World Out-of-Distribution ANPR Benchmark
	

Part of the Edge-AI Traffic & Vehicle Analytics System repository by thundarstrom.

	
		
	
	
		Dataset Summary
	

A frozen evaluation benchmark of 3,034 real dashcam plate crops captured in challenging conditions (low resolution median 56x34 px, motion blur, direct sunlight, rain).

	
		
	
	
		Policy
	


FROZEN TEST SET: Never train, augment, or fine-tune models on this dataset.
Use exclusively to evaluate zero-shot… See the full description on the dataset page: https://huggingface.co/datasets/thundarstrom/indian-anpr-ocr-benchmark. |
| [Peterleo5/uae-ocr-gemma4](https://huggingface.co/datasets/Peterleo5/uae-ocr-gemma4) | 2026-08-19 | text-recognition | candidate | — |
| [Ericu950/litteraturbanken-ocr-corpus](https://huggingface.co/datasets/Ericu950/litteraturbanken-ocr-corpus) | 2026-08-19 | text-recognition | candidate | 
	
		
	
	
		Litteraturbanken OCR Corpus
	

Machine-read text of Litteraturbanken's facsimile collection, produced by a fine-tuned
vision-language OCR model (see
Ericu950/swedish-print-ocr-3b).
13,647 works, 2,260,417 pages, 2.95 billion characters, one row per printed page, keyed by
the catalogue's own page name. 179,768 of those pages (247.6 million characters) predate 1800,
including the 1541 Gustav Vasa Bible in full and all five volumes of Rudbeck's Atlantica
(1679–1702).
This is the only… See the full description on the dataset page: https://huggingface.co/datasets/Ericu950/litteraturbanken-ocr-corpus. |
| [BIUS-batch1/ocr-1fps](https://huggingface.co/datasets/BIUS-batch1/ocr-1fps) | 2026-08-19 | text-recognition | candidate | — |
| [Werea-co/werea-tr-doc-ocr-synthetic](https://huggingface.co/datasets/Werea-co/werea-tr-doc-ocr-synthetic) | 2026-08-18 | text-recognition | candidate | 
	
		
	
	
		Werea Turkish Enterprise Documents 📄🇹🇷
	

Türkçe kurumsal belge OCR eğitimi için tamamı sentetik sayfa görüntüleri ve
birebir eşleşen markdown ground-truth metinleri. Werea
tarafından Werea-DocOCR modellerinin eğitimi için üretilmiştir.

	
		
	
	
		Belge türleri
	


	
		
Tür
Train
Test
İçerik


		
Genel vekaletname
500
50
Noter başlığı, taraflar, yetki maddeleri, noter şerhi


DASK poliçesi
500
50
Poliçe/sigortalı/bina bilgileri, prim tablosu


e-Arşiv fatura
500
50
Satıcı/alıcı… See the full description on the dataset page: https://huggingface.co/datasets/Werea-co/werea-tr-doc-ocr-synthetic. |
| [themohal/saraiki-ocr-poetry-dataset](https://huggingface.co/datasets/themohal/saraiki-ocr-poetry-dataset) | 2026-08-18 | text-recognition | candidate | 
	
		
	
	
		Saraiki OCR Poetry Dataset (Gemini-generated, Jataki dialect)
	

Original Jataki Saraiki poems generated by Gemini, quality/dialect-purity judged, then rendered as images with the Mehr Nastaliq Saraiki font (RAQM-shaped for correct Perso-Arabic joining) -- for OCR / text-recognition training.
Row format:
{"id": ..., "image": <PIL image>, "text": "<poem, \n-separated lines>",
  "length_category": "short|medium|long", "line_count": ..., "word_count": ..., "judge_score": ...}… See the full description on the dataset page: https://huggingface.co/datasets/themohal/saraiki-ocr-poetry-dataset. |
| [rocky1410/goat-ocr-color-synth-300k-v0](https://huggingface.co/datasets/rocky1410/goat-ocr-color-synth-300k-v0) | 2026-08-18 | text-recognition | candidate | — |
| [hydroshiba/aic26-b1-ocr](https://huggingface.co/datasets/hydroshiba/aic26-b1-ocr) | 2026-08-18 | text-recognition | candidate | — |
| [florapeterpaul3/geeklink-ocr-benchmark](https://huggingface.co/datasets/florapeterpaul3/geeklink-ocr-benchmark) | 2026-08-18 | text-recognition | candidate | 
	
		
	
	
		GeekLink OCR Benchmark
	

A benchmark for burned-in video subtitle OCR: 600 subtitle images across
6 languages (English, Spanish, Japanese, Korean, Chinese, Greek), rendered
onto real film footage with exact known ground truth — so there's no
ambiguity about what the "correct" answer is, and no privacy or copyright
risk in the images themselves.
Unlike document-OCR benchmarks (scanned pages, receipts, street signs), this
targets the specific failure modes of subtitle OCR in video:… See the full description on the dataset page: https://huggingface.co/datasets/florapeterpaul3/geeklink-ocr-benchmark. |
| [vaishnavi0901/kannada-ocr-dataset](https://huggingface.co/datasets/vaishnavi0901/kannada-ocr-dataset) | 2026-08-17 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Kannada OCR Fine-Tuning Dataset
	

Fine-tuning dataset for training vision-language models to read handwritten Kannada text from historical birth and death register images.

	
		
	
	
		Dataset Description
	

This dataset pairs scanned register page images with structured JSON ground truth extracted from verified source data. The goal is to fine-tune a model that can look at a register page and output the correct field values for every row on that page.

	
		
	
	
		Source… See the full description on the dataset page: https://huggingface.co/datasets/vaishnavi0901/kannada-ocr-dataset. |
| [nubuwwat/khatme-nubuwwat-ocr-dataset](https://huggingface.co/datasets/nubuwwat/khatme-nubuwwat-ocr-dataset) | 2026-08-17 | text-recognition | candidate | 
	
		
	
	
		Khatme-Nubuwwat Urdu OCR Corpus
	

This is a structure-aware, fully OCR'd text dataset of around 215 Urdu Khatme Nubuwat books/volumes (approximately 86,557 pages of text). The text dataset is paried with source-page scans.
The books are composed of Nastaliq prose with heavy references to Quran and Hadith. Effort was made to ensure that the OCR pipeline transcribed the text verbatim without any modifications. The transcribed pages were passed through a multi-signal accuracy layer… See the full description on the dataset page: https://huggingface.co/datasets/nubuwwat/khatme-nubuwwat-ocr-dataset. |
| [hotsheep/legal-ocr](https://huggingface.co/datasets/hotsheep/legal-ocr) | 2026-08-17 | text-recognition | candidate | — |
| [formospeech/yttd_ocrcap](https://huggingface.co/datasets/formospeech/yttd_ocrcap) | 2026-08-16 | text-recognition | candidate | 
	
		
	
	
		TRAIN
	


	
		
Subset
lang_name
hours
n_utts
n_chars_in_utts
secs/utt
chars/sec
n_sents
n_chars_in_sents


		
nan_tw
Taigi
97.87
169,038
1,540,824
2.08
4.37
0
0


Total
-
97.87
169,038
1,540,824
2.08
4.37
0
0


	

 |
| [remots/ocr-corrections-digar-est](https://huggingface.co/datasets/remots/ocr-corrections-digar-est) | 2026-08-15 | text-recognition | candidate | — |
| [kdeng03/mol-rep-ocr-v1.1](https://huggingface.co/datasets/kdeng03/mol-rep-ocr-v1.1) | 2026-08-14 | text-recognition | candidate | — |
| [alphabot2/14_RGB_OCR](https://huggingface.co/datasets/alphabot2/14_RGB_OCR) | 2026-08-14 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 62,
    "total_frames": 25168,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:62"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/14_RGB_OCR. |
| [alphabot2/14_Merged_RGB_ocr](https://huggingface.co/datasets/alphabot2/14_Merged_RGB_ocr) | 2026-08-14 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 126,
    "total_frames": 54648,
    "total_tasks": 3,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:126"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/14_Merged_RGB_ocr. |
| [alphabot2/14_Merged_Depth_ocr](https://huggingface.co/datasets/alphabot2/14_Merged_Depth_ocr) | 2026-08-14 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 126,
    "total_frames": 52829,
    "total_tasks": 3,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:126"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/14_Merged_Depth_ocr. |
| [alphabot2/14_Depth_OCR](https://huggingface.co/datasets/alphabot2/14_Depth_OCR) | 2026-08-14 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 62,
    "total_frames": 24846,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:62"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/14_Depth_OCR. |
| [OCR-Data/dataset](https://huggingface.co/datasets/OCR-Data/dataset) | 2026-08-13 | text-recognition | candidate | — |
| [ymfl/LaTeX_OCR](https://huggingface.co/datasets/ymfl/LaTeX_OCR) | 2026-08-12 | text-recognition | candidate | 
	
		
	
	
		LaTeX OCR 的数据仓库
	

本数据仓库是专为 LaTeX_OCR 及 LaTeX_OCR_PRO 制作的数据，来源于 https://zenodo.org/record/56198#.V2p0KTXT6eA 以及 https://www.isical.ac.in/~crohme/ 以及我们自己构建。
如果这个数据仓库有帮助到你的话，请点亮 ❤️like ++
后续追加新的数据也会放在这个仓库 ~~

原始数据仓库在github LinXueyuanStdio/Data-for-LaTeX_OCR.


	
		
	
	
		数据集
	

本仓库有 5 个数据集

small 是小数据集，样本数 110 条，用于测试
full 是印刷体约 100k 的完整数据集。实际上样本数略小于 100k，因为用 LaTeX 的抽象语法树剔除了很多不能渲染的 LaTeX。
synthetic_handwrite 是手写体 100k 的完整数据集，基于 full 的公式，使用手写字体合成而来，可以视为人类在纸上的手写体。样本数实际上略小于 100k，理由同上。… See the full description on the dataset page: https://huggingface.co/datasets/ymfl/LaTeX_OCR. |
| [SeeWye/Nondeterministic_Finite_Automata_OCR_Conversations_Format2](https://huggingface.co/datasets/SeeWye/Nondeterministic_Finite_Automata_OCR_Conversations_Format2) | 2026-08-12 | text-recognition | candidate | — |
| [Roy229/hf7192-ocr-testsuite-504791](https://huggingface.co/datasets/Roy229/hf7192-ocr-testsuite-504791) | 2026-08-12 | text-recognition | candidate | — |
| [kdeng03/mol-rep-ocr-v1](https://huggingface.co/datasets/kdeng03/mol-rep-ocr-v1) | 2026-08-12 | text-recognition | candidate | — |
| [zhuq41/huggingface_5318_20260811_cand_ocr_pub_nk9x](https://huggingface.co/datasets/zhuq41/huggingface_5318_20260811_cand_ocr_pub_nk9x) | 2026-08-11 | text-recognition | candidate | — |
| [ussooraj/OCR-bench-Malayalam](https://huggingface.co/datasets/ussooraj/OCR-bench-Malayalam) | 2026-08-11 | text-recognition | candidate | — |
| [mehdigououiad/permis-ocr-surya](https://huggingface.co/datasets/mehdigououiad/permis-ocr-surya) | 2026-08-11 | text-recognition | candidate | 
	
		
	
	
		Surya OCR 2 (ocr) on mehdigououiad/permis-ocr-bench
	

Full-page ocr (structured html + bounding boxes) over images in
mehdigououiad/permis-ocr-bench using
Surya OCR 2 (650M, Qwen3.5-based) by Datalab, via the
surya-ocr package, run as offline vLLM batch
inference on Hugging Face Jobs.

	
		
	
	
		Processing Details
	


Source Dataset: mehdigououiad/permis-ocr-bench
Model: datalab-to/surya-ocr-2
Task: ocr
Input column: image (image)
Text column: markdown (flattened, reading-order… See the full description on the dataset page: https://huggingface.co/datasets/mehdigououiad/permis-ocr-surya. |
| [mehdigououiad/permis-ocr-ppocrv6](https://huggingface.co/datasets/mehdigououiad/permis-ocr-ppocrv6) | 2026-08-11 | text-recognition | candidate | 
	
		
	
	
		OCR with PP-OCRv6 Medium
	

Plain-text OCR results for images from mehdigououiad/permis-ocr-bench, produced by
PaddlePaddle's PP-OCRv6
medium pipeline (34.5M (22M det + 19M rec)).

	
		
	
	
		Processing details
	


Source: mehdigououiad/permis-ocr-bench
Model: PP-OCRv6_medium (PP-OCRv6_medium_det + PP-OCRv6_medium_rec)
Tier: medium (34.5M (22M det + 19M rec))
Recognition accuracy: 83.2%
Languages: 50 languages (zh, zh-Hant, en, ja + 46 Latin-script)
Engine: paddle_static
Samples: 2… See the full description on the dataset page: https://huggingface.co/datasets/mehdigououiad/permis-ocr-ppocrv6. |
| [mehdigououiad/permis-ocr-ovis](https://huggingface.co/datasets/mehdigououiad/permis-ocr-ovis) | 2026-08-11 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Document OCR using OvisOCR2
	

This dataset contains OCR results from images in mehdigououiad/permis-ocr-bench using OvisOCR2, a compact 0.9B document parsing model (96.58 on OmniDocBench v1.6).

	
		
	
	
		Processing Details
	


Source Dataset: mehdigououiad/permis-ocr-bench
Model: ATH-MaaS/OvisOCR2
Number of Samples: 2
Processing Time: 5.4 min
Processing Date: 2026-08-11 13:57 UTC


	
		
	
	
		Configuration
	


Image Column: image
Dataset Split: train
Batch Size: 16
Max Model… See the full description on the dataset page: https://huggingface.co/datasets/mehdigououiad/permis-ocr-ovis. |
| [mehdigououiad/permis-ocr-nuextract3](https://huggingface.co/datasets/mehdigououiad/permis-ocr-nuextract3) | 2026-08-11 | document-parsing, text-recognition | candidate | 
	
		
	
	
		NuExtract3 on mehdigououiad/permis-ocr-bench
	

This dataset contains outputs from mehdigououiad/permis-ocr-bench processed with NuExtract3, a 4B vision-language model for document understanding.

	
		
	
	
		Processing Details
	


Source Dataset: mehdigououiad/permis-ocr-bench
Model: numind/NuExtract3
Mode: markdown
Number of Samples: 2
Processing Time: 4.4 min
Processing Date: 2026-08-11 13:55 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset… See the full description on the dataset page: https://huggingface.co/datasets/mehdigououiad/permis-ocr-nuextract3. |
| [mehdigououiad/permis-ocr-lighton2](https://huggingface.co/datasets/mehdigououiad/permis-ocr-lighton2) | 2026-08-11 | text-recognition | candidate | 
	
		
	
	
		Document OCR using LightOnOCR-2-1B
	

This dataset contains OCR results from images in mehdigououiad/permis-ocr-bench using LightOnOCR-2, a fast and compact 1B OCR model trained with RLVR.

	
		
	
	
		Processing Details
	


Source Dataset: mehdigououiad/permis-ocr-bench
Model: lightonai/LightOnOCR-2-1B
Number of Samples: 2
Processing Time: 1.8 min
Processing Date: 2026-08-11 13:50 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset Split: train… See the full description on the dataset page: https://huggingface.co/datasets/mehdigououiad/permis-ocr-lighton2. |
| [mehdigououiad/permis-ocr-glm](https://huggingface.co/datasets/mehdigououiad/permis-ocr-glm) | 2026-08-11 | text-recognition | candidate | 
	
		
	
	
		Document OCR using GLM-OCR
	

This dataset contains OCR results from images in mehdigououiad/permis-ocr-bench using GLM-OCR, a compact 0.9B OCR model achieving SOTA performance.

	
		
	
	
		Processing Details
	


Source Dataset: mehdigououiad/permis-ocr-bench
Model: zai-org/GLM-OCR
Task: text recognition
Number of Samples: 2
Processing Time: 1.3 min
Processing Date: 2026-08-11 13:48 UTC


	
		
	
	
		Configuration
	


Image Column: image
Output Column: markdown
Dataset Split: train… See the full description on the dataset page: https://huggingface.co/datasets/mehdigououiad/permis-ocr-glm. |
| [ilsilfverskiold/ocr-benchmark](https://huggingface.co/datasets/ilsilfverskiold/ocr-benchmark) | 2026-08-11 | text-recognition | candidate | 
	
		
	
	
		OCR Benchmark — Documents
	

The 93 document images and ground truth used by the
ocr-benchmark harness.
The benchmark code, the reference run results, and the full methodology live
in the GitHub repo — this dataset is the document corpus only.

	
		
	
	
		Structure
	

One train split, 93 rows, one row per document:

	
		
Column
Type
Description


		
image
Image
The document page (PNG/JPG)


stem
string
Filename stem (e.g. invoice_000)


tier
string
Difficulty: easy, medium, or hard… See the full description on the dataset page: https://huggingface.co/datasets/ilsilfverskiold/ocr-benchmark. |
| [alphabot2/07-08-2026_OCR_Bimanual_no_depth](https://huggingface.co/datasets/alphabot2/07-08-2026_OCR_Bimanual_no_depth) | 2026-08-11 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 37,
    "total_frames": 19053,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:37"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/07-08-2026_OCR_Bimanual_no_depth. |
| [kdeng03/mol-rep-ocr-v0](https://huggingface.co/datasets/kdeng03/mol-rep-ocr-v0) | 2026-08-10 | text-recognition | candidate | — |
| [ha684/nxscan-ocr-dataset-v7](https://huggingface.co/datasets/ha684/nxscan-ocr-dataset-v7) | 2026-08-10 | text-recognition | candidate | — |
| [NeuralMetrics/ocr-benchmark](https://huggingface.co/datasets/NeuralMetrics/ocr-benchmark) | 2026-08-09 | text-recognition | candidate | 


	
		
	
	
		Neural Metrics · How good is your OCR, really?
	






A benchmark of real documents paired with ground-truth JSON, designed to score end-to-end accuracy rather than raw character error rate. That distinction matters: an OCR pass can be 99% correct at the character level and still get the invoice total wrong.
We use it for: scoring candidate OCR models on the metric that actually pays the bills - regression testing before a model swap.


	
		
	
	
		Attribution
	

This is an… See the full description on the dataset page: https://huggingface.co/datasets/NeuralMetrics/ocr-benchmark. |
| [NeuralMetrics/invoices-and-receipts-ocr-v1](https://huggingface.co/datasets/NeuralMetrics/invoices-and-receipts-ocr-v1) | 2026-08-09 | table-recognition, text-recognition | candidate | 


	
		
	
	
		Neural Metrics · Receipts too - the hardest easy documents.
	






Invoices and receipts with OCR annotations. Receipts are deceptively hard: thermal print fades, columns drift, and the total is rarely where you expect it.
We use it for: expanding coverage beyond clean A4 invoices - stress-testing line-item table extraction.


	
		
	
	
		Attribution
	

This is an unmodified fork of mychen76/invoices-and-receipts_ocr_v1, created by the Qwen team.
All weights, files and behaviour… See the full description on the dataset page: https://huggingface.co/datasets/NeuralMetrics/invoices-and-receipts-ocr-v1. |
| [harsha-desaraju/telugu-line-ocr-bench](https://huggingface.co/datasets/harsha-desaraju/telugu-line-ocr-bench) | 2026-08-09 | text-recognition | candidate | 
	
		
	
	
		Telugu Wikisource OCR — human-verified line crops
	

1044 single-line crops from Telugu Wikisource page scans, each with a
transcription checked against the image by a human. Grayscale, height 64px,
width a multiple of 8 — the form the encoder consumes.

	
		
	
	
		Columns
	


	
		
column
meaning


		
image
the line crop


text
gold transcription, human-verified


n_graphemes
akshara count of text (regex.\X)


has_english
text contains a Latin-script letter. Digits/punctuation do… See the full description on the dataset page: https://huggingface.co/datasets/harsha-desaraju/telugu-line-ocr-bench. |
| [Ba2han/trl-ocr-dataset](https://huggingface.co/datasets/Ba2han/trl-ocr-dataset) | 2026-08-09 | text-recognition | candidate | — |
| [themohal/saraiki-synthetic-ocr-dataset](https://huggingface.co/datasets/themohal/saraiki-synthetic-ocr-dataset) | 2026-08-08 | text-recognition | candidate | — |
| [SeeWye/Nondeterministic_Finite_Automata_OCR_Conversations_Format](https://huggingface.co/datasets/SeeWye/Nondeterministic_Finite_Automata_OCR_Conversations_Format) | 2026-08-08 | text-recognition | candidate | — |
| [jpeglle/epstein-files-ocr-complete](https://huggingface.co/datasets/jpeglle/epstein-files-ocr-complete) | 2026-08-08 | text-recognition | candidate | 
	
		
	
	
		Epstein Files — Complete OCR Dataset
	


This is a comprehensive, structured publication of the Epstein Files OCR dataset, significantly expanding upon the earlier Datasets 1-8 release.


	
		
	
	
		Dataset Summary
	

This dataset contains page-level OCR output compiled from an extensive release of documents related to Jeffrey Epstein / the Epstein case.
Each row in this dataset represents one scanned PDF document from the original release using a proprietary automated OCR pipeline… See the full description on the dataset page: https://huggingface.co/datasets/jpeglle/epstein-files-ocr-complete. |
| [Congo-digital-service/ocr-lingala-dataset-augmented](https://huggingface.co/datasets/Congo-digital-service/ocr-lingala-dataset-augmented) | 2026-08-08 | text-recognition | candidate | — |
| [alphabot2/07-08-2026_OCR_Bimanual](https://huggingface.co/datasets/alphabot2/07-08-2026_OCR_Bimanual) | 2026-08-07 | text-recognition | candidate | This dataset was created using LeRobot.







	
		
	
	
		Dataset Structure
	

meta/info.json:
{
    "codebase_version": "v3.0",
    "robot_type": "aibot2",
    "total_episodes": 37,
    "total_frames": 17770,
    "total_tasks": 1,
    "chunks_size": 1000,
    "data_files_size_in_mb": 100,
    "video_files_size_in_mb": 200,
    "fps": 10,
    "splits": {
        "train": "0:37"
    },
    "data_path": "data/chunk-{chunk_index:03d}/file-{file_index:03d}.parquet",
    "video_path":… See the full description on the dataset page: https://huggingface.co/datasets/alphabot2/07-08-2026_OCR_Bimanual. |
| [boffire/adlis-pdfs-ocr-kab](https://huggingface.co/datasets/boffire/adlis-pdfs-ocr-kab) | 2026-08-06 | text-recognition | candidate | — |
| [PersianML/persian-ocr-benchmark](https://huggingface.co/datasets/PersianML/persian-ocr-benchmark) | 2026-08-05 | text-recognition | candidate | 
	
		
	
	
		Persian OCR Evaluation Dataset
	

This benchmark contains paired Persian document images and UTF-8 transcription
targets for OCR evaluation. Each JSONL row references one image under
bench_data/images/ and contains its transcription in the text field.

	
		
	
	
		Schema
	


image: image path relative to the repository
id: stable image identifier
page: page number, currently 1
type: evaluation item type, currently transcription
text: reference transcription
language: fa
checked:… See the full description on the dataset page: https://huggingface.co/datasets/PersianML/persian-ocr-benchmark. |
| [jswhitworth/ocr-demo-documents](https://huggingface.co/datasets/jswhitworth/ocr-demo-documents) | 2026-08-05 | text-recognition | candidate | 
	
		
	
	
		OCR Demo Documents — state court opinions
	

Public state appellate opinions parsed with
baidu/Unlimited-OCR, served on
vLLM. Each document is published as the original PDF, the raw model output,
the converted HTML, and the PDF's own text layer.

	
		
	
	
		Layout
	


	
		
Path
Contents


		
pdf/
Source PDFs, exactly as downloaded from the court


pages/
Page images fed to the model (PNG, 300 dpi)


raw/
Unmodified model output, including <|det|> layout markers


html/
Converted… See the full description on the dataset page: https://huggingface.co/datasets/jswhitworth/ocr-demo-documents. |
| [bhumika-tewari-282006/assistive-ocr-benchmark-results](https://huggingface.co/datasets/bhumika-tewari-282006/assistive-ocr-benchmark-results) | 2026-08-05 | text-recognition | candidate | 
	
		
	
	
		Assistive OCR — Benchmark Results
	

Real, reproducible benchmark results for the assistive OCR wearable module (offline, multilingual — English, Bengali+English, Hindi+English). This repository is self-contained: it holds the results, the ground-truth manifest, and the 98 real images they were computed from, so it can be run and demoed directly with no other dataset needed. (The same images are also published at Arko007/assistive-ocr-data-acquisition, folder… See the full description on the dataset page: https://huggingface.co/datasets/bhumika-tewari-282006/assistive-ocr-benchmark-results. |
| [SeeWye/Nondeterministic_Finite_Automata_OCR_vtest](https://huggingface.co/datasets/SeeWye/Nondeterministic_Finite_Automata_OCR_vtest) | 2026-08-04 | text-recognition | candidate | — |
| [p4ulbr4dl3y/passport-ocr-vlm](https://huggingface.co/datasets/p4ulbr4dl3y/passport-ocr-vlm) | 2026-08-04 | text-recognition | candidate | — |
| [christinamaria/cord-v2-ocr](https://huggingface.co/datasets/christinamaria/cord-v2-ocr) | 2026-08-04 | text-recognition | candidate | 
	
		
	
	
		CORD-v2 text-only — receipt OCR text → structured JSON
	

A text-only derivative of CORD-v2 (Consolidated Receipt Dataset; Park et al., 2019), the standard benchmark for document information extraction used by Donut and similar models. The original dataset pairs 1,000 receipt photos with a rich ground-truth schema (~30 field types across 4 groups, including menu line items). This version drops the images and pairs the OCR text of each receipt with its target parse, so text-only… See the full description on the dataset page: https://huggingface.co/datasets/christinamaria/cord-v2-ocr. |
| [arolstar52/ocr-synthetic-multilingual-v1-tokenized-zh-hans](https://huggingface.co/datasets/arolstar52/ocr-synthetic-multilingual-v1-tokenized-zh-hans) | 2026-08-04 | text-recognition | candidate | — |
| [Zeldeo/ocr-handwritten-receipt](https://huggingface.co/datasets/Zeldeo/ocr-handwritten-receipt) | 2026-08-03 | handwriting-recognition, text-recognition | candidate | — |
| [Zeldeo/ocr-handwritten-labeled](https://huggingface.co/datasets/Zeldeo/ocr-handwritten-labeled) | 2026-08-03 | handwriting-recognition, text-recognition | candidate | — |
| [swastikgahukar007/odia-ocr-benchmark](https://huggingface.co/datasets/swastikgahukar007/odia-ocr-benchmark) | 2026-08-03 | handwriting-recognition, text-recognition | candidate | 
	
		
	
	
		Odia OCR Benchmark Dataset
	


	
		
	
	
		Description
	

A curated benchmark dataset for evaluating OCR models on Odia (Oriya) text recognition.
Contains handwritten, printed, scene text, newspaper, books, and digital categories,
including both short samples and long-text examples for OCR evaluation.

	
		
	
	
		Dataset Structure
	


id: Unique identifier for each sample
image: The input image (PIL Image)
ground_truth: The correct Odia text transcription
category: Type of text… See the full description on the dataset page: https://huggingface.co/datasets/swastikgahukar007/odia-ocr-benchmark. |
| [SeeWye/Nondeterministic_Finite_Automata_OCR_v2](https://huggingface.co/datasets/SeeWye/Nondeterministic_Finite_Automata_OCR_v2) | 2026-08-02 | text-recognition | candidate | — |
| [BDRC/tibetan-ocr-diagnostic-benchmark](https://huggingface.co/datasets/BDRC/tibetan-ocr-diagnostic-benchmark) | 2026-08-02 | text-recognition | candidate | 
	
		
	
	
		Tibetan OCR Diagnostic Benchmark (OFAT)
	

A small, controlled diagnostic OCR benchmark of 300 synthetic Tibetan pecha-page images with exact, noise-free ground truth.
It is a scientific instrument for measuring how OCR character error rate (CER) responds to individual difficulty factors one at a time (OFAT) — not a coverage-maximizing training set.
Code & regeneration: https://github.com/buda-base/synthetic-ocr-benchmark-tools (diagnostic_benchmark/)

	
		
	
	
		What's inside… See the full description on the dataset page: https://huggingface.co/datasets/BDRC/tibetan-ocr-diagnostic-benchmark. |
| [mossbee/hippocamp_ocr](https://huggingface.co/datasets/mossbee/hippocamp_ocr) | 2026-08-01 | text-recognition | candidate | — |
| [mimimimi2002/license-detection-paligemma-ocr](https://huggingface.co/datasets/mimimimi2002/license-detection-paligemma-ocr) | 2026-08-01 | text-recognition | candidate | — |
| [vaishnavi0901/student-answer-ocr-v2](https://huggingface.co/datasets/vaishnavi0901/student-answer-ocr-v2) | 2026-07-31 | text-recognition | candidate | — |
| [vaishnavi0901/student-answer-ocr-notebook](https://huggingface.co/datasets/vaishnavi0901/student-answer-ocr-notebook) | 2026-07-31 | text-recognition | candidate | — |
| [vaishnavi0901/student-answer-ocr](https://huggingface.co/datasets/vaishnavi0901/student-answer-ocr) | 2026-07-30 | text-recognition | candidate | — |
| [mustaphaelkady/arabic-ocr-books](https://huggingface.co/datasets/mustaphaelkady/arabic-ocr-books) | 2026-07-30 | document-parsing, text-recognition | candidate | 
	
		
	
	
		Scanned Book Page Images
	

This dataset contains page images rendered from 9 PDF file(s).

	
		
	
	
		Dataset structure
	


One image per PDF page.
One subfolder per source PDF.
data/metadata.jsonl contains technical provenance for each page.


	
		
	
	
		Image settings
	


DPI: 300
Maximum width: 1600
Grayscale: True
Contrast factor: 1.4
JPEG quality: 95
White-margin cropping: True


	
		
	
	
		Intended use
	

OCR, document understanding, knowledge extraction, fine-tuning,
and… See the full description on the dataset page: https://huggingface.co/datasets/mustaphaelkady/arabic-ocr-books. |
| [egolqa/ocrv2](https://huggingface.co/datasets/egolqa/ocrv2) | 2026-07-30 | text-recognition | candidate | 
	
		
	
	
		OCR
	

The primary artifact is ocr.jsonl

	
		
	
	
		ocr.jsonl
	

Each line is one OCRFragment, a visible text region in one keyframe.
Common fields:

fragment_id: stable OCR observation identifier
video_id: source video identifier
time_span: [timestamp_ms, timestamp_ms] in source video time
text: recognized visible text
bbox: normalized text region with x_min, y_min, x_max, and y_max

There is no placeholder for frames without text and no fabricated confidence score. Join OCR with… See the full description on the dataset page: https://huggingface.co/datasets/egolqa/ocrv2. |
| [egolqa/ocr](https://huggingface.co/datasets/egolqa/ocr) | 2026-07-30 | text-recognition | candidate | 
	
		
	
	
		OCR
	

The primary artifact is ocr.jsonl còn artifact_metadata.jsonl records the input, model, prompt version, subset, and Git lineage

	
		
	
	
		ocr.jsonl
	

Each line is one OCRFragment, a visible text region in one keyframe.
Common fields:

fragment_id: OCR observation identifier
video_id: source video identifier
time_span: [timestamp_ms, timestamp_ms] in source video time
text: recognized visible text
bbox: normalized text region with x_min, y_min, x_max, and y_max

There is… See the full description on the dataset page: https://huggingface.co/datasets/egolqa/ocr. |
| [davanstrien/pr4598-header-ocr-test](https://huggingface.co/datasets/davanstrien/pr4598-header-ocr-test) | 2026-07-29 | text-recognition | candidate | 
	
		
	
	
		Document OCR using Unlimited-OCR
	

This dataset contains OCR results for davanstrien/bhl-impact-groundtruth
produced by baidu/Unlimited-OCR with vLLM.

	
		
	
	
		Processing Details
	


Source Dataset: davanstrien/bhl-impact-groundtruth
Model: baidu/Unlimited-OCR
Number of Samples: 10
Processing Time: 2.6 min
Processing Date: 2026-07-29 10:44 UTC
Output Column: markdown
Split: train


	
		
	
	
		Output
	

The column holds the model's raw layout-grounded markdown: text spans tagged… See the full description on the dataset page: https://huggingface.co/datasets/davanstrien/pr4598-header-ocr-test. |
| [Arko007/assistive-ocr-data-acquisition](https://huggingface.co/datasets/Arko007/assistive-ocr-data-acquisition) | 2026-07-29 | text-recognition | candidate | 
	
		
	
	
		Assistive OCR Benchmark Data
	

Multilingual OCR benchmark for visually impaired assistance — Indian medicine labels, packaged goods, and signage in Bengali, Hindi, and English.

	
		
	
	
		Dataset Summary
	


	
		
Property
Value


		
Total images
7,004 rows in manifest


Image sources
images/hf_medicines/, images/openfoodfacts/, images/synthetic/


Domains
medicine_packaging (6,588), packaged_goods (386), signage (30)


Languages
bn+en (5,337), hi+en (868), en (799)


Splits
dev… See the full description on the dataset page: https://huggingface.co/datasets/Arko007/assistive-ocr-data-acquisition. |
| [Wukong-OCR](https://wukong-dataset.github.io/wukong-dataset/) | unknown | text-recognition | needs-review | — |
| [TextVQA](https://textvqa.org/dataset/) | unknown | document-vqa | needs-review | — |
| [TextOCR](https://textvqa.org/textocr/dataset/) | unknown | text-recognition | needs-review | — |
| [SynthText](https://github.com/ankush-me/SynthText) | unknown | text-recognition | needs-review | — |
| [SynthDoG-ZH](https://github.com/clovaai/donut/tree/master/synthdog) | unknown | text-recognition | needs-review | — |
| [SynthDoG-EN](https://github.com/clovaai/donut/tree/master/synthdog) | unknown | text-recognition | needs-review | — |
| [ST-VQA](https://rrc.cvc.uab.es/?ch=11) | unknown | document-vqa | needs-review | — |
| [SROIE](https://rrc.cvc.uab.es/?ch=13) | unknown | text-recognition, key-information-extraction | needs-review | — |
| [ReCTs](https://rrc.cvc.uab.es/?ch=12) | unknown | text-recognition | needs-review | — |
| [RCTW-17](https://rctw.vlrlab.net/) | unknown | text-recognition | needs-review | — |
| [POIE](https://drive.google.com/file/d/1eEMNiVeLlD-b08XW_GfAGfPmmII-GDYs/view) | unknown | key-information-extraction | needs-review | — |
| [ParsynthOCR](https://huggingface.co/datasets/hezarai/parsynth-ocr-200k) | unknown | text-recognition | needs-review | — |
| [OCRVQA](https://ocr-vqa.github.io/) | unknown | document-vqa | needs-review | — |
| [NAF](https://github.com/herobd/NAF_dataset) | unknown | key-information-extraction | needs-review | — |
| [MTWI](https://www.modelscope.cn/datasets/iic/MTWI/) | unknown | text-recognition | needs-review | — |
| [LSVT](https://rrc.cvc.uab.es/?ch=16) | unknown | text-recognition | needs-review | — |
| [LaionCOCO-OCR](https://laion.ai/blog/laion-coco/) | unknown | text-recognition | needs-review | — |
| [InfoVQA](https://www.docvqa.org/datasets/infographicvqa) | unknown | document-vqa | needs-review | — |
| [IAM](https://fki.tic.heia-fr.ch/databases/iam-handwriting-database) | unknown | text-recognition | needs-review | — |
| [HME100K](https://ai.100tal.com/dataset) | unknown | formula-recognition | needs-review | — |
| [EST-VQA](https://github.com/xinke-wang/EST-VQA/blob/main/README.md) | unknown | document-vqa | needs-review | — |
| [EATEN](https://github.com/beacandler/EATEN) | unknown | key-information-extraction | needs-review | — |
| [CTW](https://ctwdataset.github.io/) | unknown | text-recognition | needs-review | — |
| [COCO-Text](https://vision.cornell.edu/se3/coco-text-2/) | unknown | text-recognition | needs-review | — |
| [Chinese-OCR](https://huggingface.co/datasets/longmaodata/Chinese-OCR) | unknown | text-recognition | needs-review | — |
| [CASIA](https://dataloaderx.github.io/datasetsome/casia/CASIA%E6%89%8B%E5%86%99%E6%B1%89%E5%AD%97%E7%AE%80%E4%BB%8B.html) | unknown | text-recognition | needs-review | — |
| [ArT](https://rrc.cvc.uab.es/?ch=14) | unknown | text-recognition | needs-review | — |
