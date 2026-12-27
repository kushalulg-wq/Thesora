# Thesora

**Evidence-grounded RAG research assistant for scientific PDFs**

Thesora lets you upload research papers and ask questions across them. Answers are generated locally, cited to the supporting passage, checked against the cited text, and refused when the uploaded papers do not contain sufficient evidence.

[Project documentation](THESORA_PROJECT.md) · [Screenshots](docs/screenshots/) · [Sample papers](data/papers/)

> Built with Python 3.11, FastAPI, Streamlit, Ollama, FAISS, and sentence transformers. No API keys or cloud services are required.

---

## Interface

| Answer and source highlight | Citation verification |
|---|---|
| ![Answer with source](docs/screenshots/02-answer-with-source.png) | ![Citation details](docs/screenshots/03-citations.png) |
| ![Explain panel](docs/screenshots/04-explain.png) | ![Honest refusal](docs/screenshots/05-refusal.png) |
| ![Compare papers](docs/screenshots/06-compare.png) | ![Agree mode](docs/screenshots/07-agree.png) |
| ![Dark theme](docs/screenshots/08-dark.png) | ![Start screen](docs/screenshots/01-home.png) |

---

## Features

### Core RAG pipeline

- **Hybrid retrieval** - combines BM25 keyword search and semantic dense retrieval with reciprocal rank fusion.
- **Cross-encoder reranking** - reranks candidates with `ms-marco-MiniLM-L-6-v2`.
- **Citation verification** - checks claims, numbers, and supporting sentences against cited passages.
- **Abstention and confidence** - refuses unsupported questions instead of inventing an answer.
- **Evaluation harness** - measures retrieval, faithfulness, context precision and recall, abstention, and answer relevance.

### Research workflow

- **Ask** - ask a question and receive a grounded, cited answer.
- **Compare** - create a per-paper evidence table and a research-gaps section.
- **Agree?** - find quoted positions across papers and identify whether they agree or conflict.
- **Explain** - show a plain-language explanation, source sentences, and suggested follow-up questions.
- **Sentence and table checks** - inspect each answer sentence or comparison-table claim.
- **Prompt refiner** - convert a rough question into a clearer retrieval query.
- **BibTeX and notes export** - export detected metadata or verified answer citations.
- **Glossary** - extract abbreviations and definitions from the uploaded papers.
- **PDF source viewer** - open the cited page and highlight the supporting sentence.

### PDF handling

- Detects and handles multi-column layouts.
- Extracts tables as citable Markdown passages.
- Removes many headers, footers, page numbers, running stamps, reference sections, and footnotes.
- Keeps section context for chunk retrieval and source attribution.
- Automatically detects paper metadata where possible.

Scanned PDFs without a text layer are not supported.

---

## How it works

```text
PDF
  -> text and layout extraction
  -> section-aware cleaning
  -> table and text chunking
  -> MiniLM embeddings + BM25 index
  -> reciprocal rank fusion
  -> cross-encoder reranking
  -> evidence-aware Ollama generation
  -> claim and citation verification
  -> FastAPI + Streamlit
```

| Component | Implementation |
|---|---|
| PDF extraction | PyMuPDF and layout processing |
| Chunking | 512-character chunks with 100-character overlap |
| Semantic search | `all-MiniLM-L6-v2` embeddings with FAISS |
| Keyword search | BM25 |
| Fusion | Reciprocal Rank Fusion |
| Reranking | `ms-marco-MiniLM-L-6-v2` |
| Generation | Local Ollama model |
| Verification | Fuzzy matching, number checks, recall checks, optional NLI |
| API | FastAPI |
| Interface | Streamlit |

---

## Prerequisites

- Windows 10 or 11
- Python 3.11
- Git
- [Ollama](https://ollama.com/download)
- The `qwen3:4b-instruct` Ollama model

Keep the project outside OneDrive or another continuously synced folder. Synced virtual environments can become unstable.

---

## Installation

### 1. Clone the repository

```powershell
git clone https://github.com/Praveenraj2206/Thesora.git
cd Thesora
```

### 2. Create a virtual environment

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install --timeout 120 --retries 10 -r requirements.txt
```

If installation stops with a read timeout, rerun the package-install command. Pip will continue with the remaining packages.

### 3. Download the language model

Start Ollama, then run:

```powershell
ollama pull qwen3:4b-instruct
ollama list
```

The first backend startup may also download the embedding and reranking models from Hugging Face. Set `THESORA_OFFLINE=1` after those models are cached to prevent network access.

### 4. Run the tests

```powershell
python -m unittest discover -s tests -v
```

The test suite does not require Ollama or model downloads.

---

## Running Thesora

Start the Ollama application or run `ollama serve`.

Open two terminals in the project directory.

**Terminal 1 - API**

```powershell
.venv\Scripts\activate
python -m uvicorn app.api.main:app --host 127.0.0.1 --port 8000
```

Wait for `Application startup complete`. Do not use `--reload` on Windows.

**Terminal 2 - Streamlit interface**

```powershell
.venv\Scripts\activate
python -m streamlit run ui/streamlit_app.py
```

Open <http://localhost:8501>.

Optional backend verification, while the API is running:

```powershell
python scripts/verify_backend.py
```

---

## Using Thesora

1. Confirm that the sidebar shows **Ready · qwen3:4b-instruct**.
2. Upload one or more PDFs and select **Ingest papers**.
3. Choose **Ask a question**, enter a question, and press Enter or **➤**.
4. Open **Citations** to review evidence and verification results.
5. Select **Open source** to view the page with the supporting sentence highlighted.
6. Use **Explain** for a plain-language explanation and follow-up questions.
7. Select **Compare papers** to compare the uploaded papers by a topic.
8. Select **Agree?** to find agreements and contradictions across papers.

Every browser session starts a separate in-memory chat. Refreshing the page or selecting **New chat** removes the previous documents and chat state.

---

## Upload limits

| Setting | Default |
|---|---|
| PDFs per chat | No fixed count |
| Maximum size per PDF | 15 MB |
| Maximum total size per chat | 200 MB |
| Maximum files per upload | 0, meaning unlimited |
| Chat timeout | 120 minutes |

Uploads are processed from temporary files that are deleted immediately. Chat content is held only in backend memory and is lost when the backend restarts.

Configuration examples:

```powershell
$env:MAX_UPLOAD_MB="15"
$env:MAX_SESSION_PDF_MB="200"
$env:MAX_FILES_PER_REQUEST="0"
```

---

## Example questions

| Mode | Example question |
|---|---|
| Exact keyword | `What is omni-moderation-latest used for?` |
| Semantic search | `Which moderation model screens user queries in Ai2 Scholar QA?` |
| Retrieval | `What value of K is used in Reciprocal Rank Fusion?` |
| Citation | `How often does GPT-4o hallucinate citations according to OpenScholar?` |
| Table | `What accuracy and precision did PaperQA get on LitQA?` |
| Partial answer | `What chunk size does PaperQA use? What is the price of an NVIDIA H100 GPU?` |
| Abstention | `What is the price of an NVIDIA H100 GPU?` |
| Compare | `Compare how these papers retrieve and rerank evidence` |
| Agree | `citation accuracy` |

The following sample sets are included:

- `data/papers/` - primary survey papers
- `data/papers/Sample 1/` - an additional copy of the primary survey set
- `data/papers/Sample 2/` - six biomedical RAG papers

---

## Evaluation

Run answer quality evaluation:

```powershell
python scripts/evaluate.py
```

By default, the script evaluates 12 questions and writes `data/eval/results.json`.

```powershell
python scripts/evaluate.py --no-judge
python scripts/evaluate.py --limit 3
```

Compare retrieval strategies:

```powershell
python scripts/compare_retrievers.py
```

This compares dense-only, BM25-only, hybrid, reranked, and relevance-floor retrieval and writes `data/eval/retriever_comparison.json`.

Run the quick, model-free retrieval checks:

```powershell
python scripts/survey_check.py
python scripts/sample2_check.py
```

Use `--docs FOLDER` with evaluation scripts to test another PDF collection.

### Reference retrieval results

The following measurements are based on the six survey papers in the project.

| Retriever | Hit rate | MRR | Exact-term hit | Reworded hit |
|---|---:|---:|---:|---:|
| Dense only | 0.60 | 0.24 | 0.70 | 0.50 |
| BM25 only | 0.65 | 0.59 | 0.80 | 0.50 |
| Hybrid RRF | 0.70 | 0.53 | 0.80 | 0.60 |
| Hybrid + rerank | 0.70 | 0.68 | 0.80 | 0.60 |
| Hybrid + rerank + floor | 0.70 | 0.68 | 0.80 | 0.60 |
| **Thesora v2** | **0.85** | **0.78** | **0.90** | **0.80** |

Hit rate means the passage containing the answer appears among the passages supplied to the model.

---

## API

Interactive API documentation is available at <http://127.0.0.1:8000/docs>.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Backend, Ollama, model, limit, and chat status |
| `POST` | `/sessions` | Create an empty chat |
| `GET` | `/sessions/{id}` | Get documents and chunk count |
| `DELETE` | `/sessions/{id}` | End a chat |
| `POST` | `/sessions/{id}/ingest` | Upload and ingest PDF files |
| `GET` | `/sessions/{id}/documents` | List documents in a chat |
| `POST` | `/sessions/{id}/ask` | Ask a grounded question |
| `POST` | `/sessions/{id}/synthesize` | Compare papers |
| `POST` | `/sessions/{id}/refine` | Refine a question or comparison topic |

API errors use JSON responses shaped as `{"detail": "..."}`. Common status codes are:

- `400` - invalid input
- `404` - chat not found or ended
- `413` - file exceeds the configured size limit
- `422` - unreadable PDF
- `502` - invalid or failed language-model response
- `503` - Ollama unavailable or model missing

---

## Configuration

Settings are declared in `app/config.py` and overridden through environment variables with the same name.

```powershell
$env:OLLAMA_MODEL="qwen3:4b-instruct"
$env:ABSTAIN_THRESHOLD="0.35"
$env:RELEVANCE_FLOOR="0.1"
$env:THESORA_API_URL="http://127.0.0.1:8000"
$env:UI_DEFAULT_THEME="light"
$env:THESORA_OFFLINE="1"
```

For Linux or Git Bash, use `export` instead of `$env:NAME="value"`.

Common settings include:

| Setting | Description |
|---|---|
| `OLLAMA_MODEL` | Ollama model used for answers |
| `ABSTAIN_THRESHOLD` | Minimum relevance required before answering |
| `RELEVANCE_FLOOR` | Minimum reranker score for retrieved passages |
| `CONTEXT_EXPANSION` | Include adjacent passages for better context |
| `CONTEXT_EXPANSION_TOP` | Number of passages expanded |
| `CONTEXT_HEADERS` | Add title and section text to retrieval input |
| `MULTI_QUERY` | Generate multiple retrieval queries |
| `NLI_ENABLED` | Enable meaning-based verification |
| `PDF_LAYOUT_MODE` | Control layout extraction behavior |
| `PDF_CLEAN` | Enable or disable cleaned PDF extraction |
| `PDF_PANEL_MODE` | Use the page highlight or PDF.js viewer |
| `SESSION_TTL_MIN` | Idle chat lifetime |
| `REFINE_MAX_WORDS` | Maximum prompt-refiner output length |

---

## Project structure

```text
app/
  api/            FastAPI routes and request validation
  core/           Models and error types
  embeddings/     Sentence-transformer embedding wrapper
  generation/     Ollama, verification, citations, explain, and Agree?
  ingestion/      PDF loading, layout cleaning, tables, and chunking
  pipelines/      Ask, compare, sessions, and retrieval workflow
  retrieval/      Hybrid search and reranking
  store/          In-memory FAISS and chat state
ui/
  streamlit_app.py Streamlit interface
  styles.py        Themes and layout CSS
  page_viewer.py   PDF page and highlight viewer
  text_format.py   Answer and table formatting
scripts/           Evaluation and verification tools
tests/             Unit and integration tests
data/papers/       Included sample PDF collections
data/eval/         Evaluation questions and results
docs/screenshots/  Application screenshots
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Read timed out` during pip install | Rerun the install command with the timeout and retry options |
| `No module named ...` | Activate `.venv` and reinstall `requirements.txt` |
| `No pyvenv.cfg file` | Delete `.venv`, recreate it, and move the project outside OneDrive if needed |
| Ollama is unreachable | Start the Ollama application or run `ollama serve` |
| Model missing | Run `ollama pull qwen3:4b-instruct` |
| Chat has ended | The backend restarted or the chat expired; upload the PDFs again |
| PDF is rejected | The PDF may be scanned or lack a text layer |
| Port already in use | Stop the existing process or choose another port |

---

## Known limitations

- Semantic verification with NLI may load a 283 MB model and can slow the first answer.
- Scanned PDFs and OCR workloads are not supported.
- Upload metadata is inferred where possible and may require correction through the API.
- If the reranker cannot load, retrieval falls back to embedding similarity.
- Very broad questions may be refused; use **Compare papers** for cross-paper summaries.
- A passage may contain accurate evidence for its own claims even when the source paper itself is incorrect.
- Restarting the FastAPI process ends every chat.
- Some citations can remain unverified or partially supported; unverified claims are reported rather than hidden.

---

## Contributors

| Contributor | Focus |
|---|---|
| **Praveen Raj S** | Hybrid retrieval, abstention, prompt refinement, metadata, exports, and large-file handling |
| **ReddyMasi Manasa** | Reranking, citation verification, evaluation, PDF tables, NLI, self-repair, and Agree? |
| **Pramod V** | Documentation, literature survey, research-gap analysis, and feature design |
| **E Akhila Reddy** | Technology selection, environment setup, architecture, and system design |
| **Kushal U G** | Interface, PDF viewer, Explain panel, glossary, and testing |

---

## License

No license is currently declared by this repository. Use and distribution require permission from the repository owner.
