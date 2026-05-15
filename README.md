# 📄 AI Exam PDF Extractor

A Jupyter notebook pipeline that scans German university exam PDFs using OCR ([Docling](https://github.com/DS4SD/docling) + EasyOCR), then sends the extracted text to an OpenAI model to pull out structured metadata — exam date, professor name, and key AI topics.

---

## 🧠 What It Does

```
PDF Files (2 folders)
        │
        ▼
  collect_pdfs()         ← deduplicates across both folders (Unicode-aware)
        │
        ▼
   Docling OCR           ← EasyOCR-backed, converts scanned PDFs to markdown text
        │
        ▼
  extract_with_llm()     ← GPT-4o parses OCR text → JSON {exam_date, professor, keywords}
        │
        ▼
  pandas DataFrame       ← summary table with stats + per-file results
```

---

## 🗂️ Project Structure

```
├── notebook.ipynb          # Main pipeline (5 cells, runs top to bottom)
├── .env                    # API key storage (not committed)
├── GKI Fachgruppe Wirtschaft/          # Input folder 1 — PDF source
└── Grundlagen_der_künstlichen_Intelligenz/   # Input folder 2 — PDF source
```

---

## ⚙️ Configuration

| Variable | Location | Description |
|---|---|---|
| `OPENAI_API_KEY` | `.env` | OpenAI API key |
| `BASE_DIR` | Cell 1 | Root path containing the two PDF folders |
| `FOLDER_1` / `FOLDER_2` | Cell 1 | Subfolders to scan for PDFs |
| `OPENAI_MODEL` | Cell 1 / Cell 4 | Model used for extraction (default: `gpt-4o`) |
| `MAX_OCR_CHARS` | Cell 1 | Max characters from each PDF sent to the LLM (default: `3000`) |

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-...
```

> **Note:** `OPENAI_API_KEY` is also hardcoded as `"insert here"` in cells 1 and 4. Replace these placeholders with your actual key or, preferably, load from `.env` and remove the hardcoded strings before sharing.

---

## 🚀 Setup & Installation

### 1. Clone / open the notebook

```bash
git clone https://github.com/your-repo/ai-exam-extractor.git
cd ai-exam-extractor
```

### 2. Install dependencies

```bash
pip install openai pandas tqdm docling python-dotenv
```

> **First run:** Docling downloads EasyOCR model weights (~200–400 MB) automatically. Subsequent runs use the cached models and are much faster.

### 3. Set your folder paths

In **Cell 1**, update `BASE_DIR` to point to your local directory:

```python
BASE_DIR = pathlib.Path(r"C:\your\path\here")
```

### 4. Run all cells top to bottom

The notebook is designed to execute sequentially. Each cell's output feeds into the next.

---

## 📋 Pipeline Details

### Cell 1 — Configuration
Loads `.env`, sets paths and constants, initialises the OpenAI client.

### Cell 2 — `collect_pdfs()`
Scans both folders for `*.pdf` files and deduplicates by filename. Deduplication is **Unicode-aware** (NFC normalisation + lowercase) to correctly handle composed vs. decomposed variants of German characters like `ü`, `ö`, `ä`. `FOLDER_1` takes priority over `FOLDER_2` for duplicates.

### Cell 3 — OCR with Docling
Builds a `DocumentConverter` configured for OCR (`do_ocr=True`, table detection disabled for speed). Runs each PDF through EasyOCR and exports the result as markdown text, truncated to `MAX_OCR_CHARS`.

### Cell 4 — LLM Extraction
Sends the OCR text to OpenAI with this extraction prompt:

```
Fields extracted:
  - exam_date   → semester or specific date (e.g. "WS 2022/23")
  - professor   → full name of the exam author
  - keywords    → exactly 5 AI topic keywords (German preferred)
```

The model is prompted to return **raw JSON only**. The function also strips markdown code fences in case the model adds them anyway, and catches both `json.JSONDecodeError` and `openai.APIError` gracefully.

### Cell 5 — DataFrame Summary
Assembles all records into a `pandas.DataFrame` and prints extraction statistics:

```
Total files    : N
OCR succeeded  : N/N
Date extracted : N/N
Prof extracted : N/N
```

---

## 📊 Output Schema

| Column | Type | Description |
|---|---|---|
| `filename` | `str` | PDF filename |
| `folder` | `str` | Source folder name |
| `ocr_status` | `str` | `"ok"` or `"failed"` |
| `exam_date` | `str \| None` | Extracted exam date / semester |
| `professor` | `str \| None` | Extracted professor name |
| `keywords_str` | `str` | Comma-separated list of 5 AI topic keywords |

---

## 📦 Key Dependencies

| Package | Purpose |
|---|---|
| `docling` | PDF-to-markdown conversion with EasyOCR backend |
| `openai` | GPT-4o API for structured field extraction |
| `pandas` | Tabular result assembly and display |
| `tqdm` | Progress bars for OCR and LLM loops |
| `python-dotenv` | `.env` file loading |

---

## 🔒 Security Notes

- **Do not commit** your API key. Remove the `"insert here"` placeholders and load exclusively from `.env`.
- Add the following to `.gitignore`:
  ```
  .env
  ```

---

## 💡 Tips & Troubleshooting

**OCR quality is poor** — Docling/EasyOCR works best on cleanly scanned PDFs. Very low-resolution or skewed scans may produce garbled text. Consider pre-processing with a tool like `img2pdf` + image enhancement first.

**JSON parsing errors** — If the LLM returns unexpected output despite the prompt, try switching to a stronger model (`gpt-4o` instead of a mini variant) or increase `max_completion_tokens`.

**Slow first run** — EasyOCR downloads model weights on first use. This is normal; subsequent runs are fast.

**Duplicate PDFs** — If the same exam appears in both folders under slightly different filenames (e.g. `Klausur_SS22.pdf` vs `Klausur_SS22 (1).pdf`), both will be included since only exact (normalised) name matches are deduplicated.

---

## 📝 License

MIT