
# 📚 DocuMind AI

### Local AI-Powered Research Assistant with Retrieval-Augmented Generation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-2563EB?style=for-the-badge)
![NLP](https://img.shields.io/badge/NLP-0F766E?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge)

DocuMind AI is a locally hosted, AI-powered research assistant that allows users to upload PDF documents, ask natural-language questions, compare multiple documents, and generate answers supported by traceable source passages.

The application uses Retrieval-Augmented Generation (RAG), semantic search, sentence embeddings, and locally hosted Gemma language models through Ollama.

In addition to document question answering, DocuMind AI includes model evaluation and retrieval analytics dashboards designed to measure accuracy, citation reliability, retrieval performance, and response latency.

**No paid language model API is required.**

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Application Screenshots](#-application-screenshots)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Installation and Setup](#-installation-and-setup)
- [How to Use](#-how-to-use)
- [Experimental Results](#-experimental-results)
- [Evaluation Methodology](#-evaluation-methodology)
- [Project Structure](#-project-structure)
- [Automated Testing](#-automated-testing)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)
- [What I Learned](#-what-i-learned)
- [Author](#-author)

---

## 🎯 Project Overview

Reading and analyzing lengthy research papers, academic documents, and technical PDFs can be time-consuming.

Traditional keyword-based search can locate specific terms but does not always capture the semantic meaning behind a user's question.

DocuMind AI addresses this problem by combining document processing, semantic information retrieval, and local language models into a unified research workspace.

The project was developed to explore:

- Natural language processing and text embeddings
- Retrieval-Augmented Generation
- Semantic and traditional information retrieval
- Local large language model integration
- Model benchmarking and performance evaluation
- Data visualization and application development
- Responsible AI and source-grounded answer generation

The goal is not only to generate AI responses but also to evaluate how effectively the system retrieves and uses supporting evidence.

---

## ✨ Key Features

### PDF Document Processing

- Upload and process multiple text-based PDF documents.
- Extract text using PyPDF.
- Split documents into overlapping text chunks.
- Preserve original filenames and page numbers.
- Generate searchable sentence embeddings.

### AI-Powered Research Assistant

- Ask natural-language questions about uploaded PDFs.
- Retrieve relevant passages using semantic similarity.
- Generate context-grounded answers using local Gemma models.
- Display citation markers alongside supporting source passages.
- Distinguish referenced passages from retrieved but uncited passages.
- Maintain conversation history within the current session.
- Encourage the model to acknowledge missing information.

### Multi-Document Comparison

- Compare two or three selected PDF documents.
- Retrieve relevant passages independently from each selected document.
- Generate summaries, comparisons, and explanations.
- Preserve document-specific citation references.

### Interactive Model Selection

Switch between the following locally hosted models:

| Model | Parameters | Purpose |
|---|---:|---|
| Gemma 3 1B | 1 billion | Lightweight local inference |
| Gemma 3 4B | 4 billion | Higher-capacity local inference |

### Model Evaluation Dashboard

- Evaluate both models using identical benchmark questions.
- Track generation latency and errors.
- Measure retrieval page recall.
- Validate citation identifiers.
- Manually assess answer correctness and citation support.
- Export benchmark results as CSV files.

### Retrieval Analytics Dashboard

- Compare TF-IDF against embedding-based semantic search.
- Analyze Recall@1, Recall@3, and Recall@5.
- Measure page hit rate and retrieval latency.
- Filter results by question category.
- Visualize saved experimental results.

### Research Report Export

- Download research answers as Markdown reports.
- Export printable HTML reports.
- Include questions, generated answers, model information, response times, citations, and supporting source excerpts.
- Convert HTML reports to PDF using the browser's print functionality.

---

## 📸 Application Screenshots

### Research Assistant

![Research Assistant](assets/research-chat.png)

Ask natural-language questions and inspect source-grounded answers with document-level and page-level references.

### Multi-Document Comparison

![Multi-Document Comparison](assets/document-comparison.png)

Compare information across multiple PDFs using document-aware semantic retrieval.

### Model Evaluation Dashboard

![Model Evaluation Dashboard](assets/model-evaluation.png)

Compare model performance using answer correctness, citation support, retrieval coverage, and generation latency.

### Retrieval Analytics Dashboard

![Retrieval Analytics Dashboard](assets/retrieval-analytics.png)

Analyze measured retrieval performance across TF-IDF and semantic search.

---

## 🏗️ System Architecture

DocuMind AI uses a Retrieval-Augmented Generation architecture that combines document ingestion, information retrieval, and local language model inference.

```mermaid
flowchart TD
    A[Upload PDF Documents] --> B[PDF Text Extraction]
    B --> C[Text Cleaning and Chunking]
    C --> D[Sentence Transformer Embeddings]
    D --> E[In-Memory Search Index]

    F[User Question] --> G[Question Embedding]
    G --> H[Cosine Similarity Search]
    E --> H

    H --> I[Relevant Source Passages]
    I --> J[Context and Citation Construction]
    F --> J

    J --> K[Ollama Local LLM]
    K --> L[Gemma 3 1B or 4B]
    L --> M[AI-Generated Answer]

    M --> N[Answer and Citation Display]
    I --> N

    N --> O[Research Report Export]
    N --> P[Response Time Tracking]

    Q[Benchmark Questions] --> R[Evaluation Pipeline]
    C --> S[TF-IDF Retrieval Baseline]
    E --> R
    S --> R
    K --> R

    R --> T[Performance Metrics]
    T --> U[Evaluation and Analytics Dashboards]
```

### How the RAG Pipeline Works

1. **Document ingestion:** Uploaded PDFs are processed using PyPDF.
2. **Text chunking:** Extracted text is divided into overlapping passages.
3. **Embedding generation:** Sentence Transformers convert passages into numerical vectors.
4. **Question processing:** The user's question is converted into an embedding using the same model.
5. **Semantic retrieval:** Cosine similarity ranks document passages according to relevance.
6. **Context construction:** Retrieved passages are assigned citation identifiers and supplied to the language model.
7. **Answer generation:** Ollama runs the selected Gemma model locally to generate a response.
8. **Source display:** The application displays the answer and supporting PDF excerpts.
9. **Evaluation:** Benchmarking tools measure retrieval and generation performance.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive web application |
| Ollama | Local language model inference |
| Gemma 3 1B and 4B | Natural language answer generation |
| Sentence Transformers | Text embeddings and semantic search |
| all-MiniLM-L6-v2 | Pretrained sentence embedding model |
| PyPDF | PDF text extraction |
| NumPy | Numerical operations and similarity calculations |
| pandas | Benchmark data processing and analysis |
| scikit-learn | TF-IDF retrieval baseline |
| Vega-Lite | Interactive performance visualizations |
| python-dotenv | Environment configuration |
| pytest | Automated software testing |
| Git and GitHub | Version control and documentation |

---

## 🚀 Installation and Setup

### Prerequisites

- Python 3.11 or another Python version compatible with the project dependencies
- Git
- Ollama
- Sufficient storage and memory for the selected local language model

A Windows environment was used during development.

### 1. Clone the Repository

Clone this repository using GitHub Desktop or the GitHub repository URL.

Open the cloned repository folder in Visual Studio Code.

### 2. Create a Virtual Environment

On Windows, open a terminal inside the project directory:

```powershell
py -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Python Dependencies

```powershell
python -m pip install -r requirements.txt
```

### 4. Install Ollama

Download Ollama from:

https://ollama.com/download

After installation, verify that Ollama is available:

```powershell
ollama --version
```

### 5. Download the Local AI Models

```powershell
ollama pull gemma3:1b
ollama pull gemma3:4b
```

Verify that both models are installed:

```powershell
ollama list
```

Both models are required to run the model comparison benchmark. A single installed model is sufficient for ordinary research chat when that model is selected.

### 6. Configure the Environment

Create a file named `.env` in the root project directory.

Add the following configuration:

```dotenv
OLLAMA_MODEL=gemma3:4b
```

This selects Gemma 3 4B as the default model.

The `.env` file should remain excluded from version control.

### 7. Launch the Application

Make sure Ollama is running.

Execute:

```powershell
python -m streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

The initial embedding model download and dependency installation may require an internet connection.

Once the required models are installed, language model inference runs locally through Ollama.

---

## 💻 How to Use

### Research Chat

1. Launch the Streamlit application.
2. Upload one or more text-based PDFs.
3. Select a local AI model.
4. Choose **Research chat**.
5. Select **Ask PDFs**.
6. Enter a question about the uploaded documents.
7. Inspect the generated answer and source passages.

Example questions:

- Summarize the main findings of this document.
- Explain the methodology used in this research.
- What are the limitations of the proposed approach?
- Identify the key conclusions and cite your sources.

### Multi-Document Comparison

1. Upload at least two PDFs.
2. Select **Compare PDFs**.
3. Choose two or three documents.
4. Adjust the number of sources retrieved per document.
5. Ask a comparison question.

Example questions:

- Compare the methodologies described in both documents.
- Which approach is more computationally efficient?
- What similarities and differences exist between these studies?

### Model Evaluation

1. Upload the original synthetic evaluation documents, `DocuMind_Test_A.pdf` and `DocuMind_Test_B.pdf`.
2. Select **Model evaluation**.
3. Click **Run benchmark: both models**.
4. Review the generated answers against the reference answers.
5. Grade answer correctness and citation support.
6. Export the measured results as a CSV file.

### Retrieval Analytics

1. Select **Retrieval analytics**.
2. Choose a saved benchmark run.
3. Select a question category.
4. Analyze recall, hit rate, and latency charts.
5. Download the summary or detailed results.

### Exporting Research Reports

After generating a research answer, select either:

- **Research report (.md)**
- **Printable report (.html)**

To save an HTML report as a PDF, open it in a browser, select Print, and choose Save as PDF.

---

## 📊 Experimental Results

Two controlled experiments were conducted to evaluate local model performance and information retrieval quality.

### Experiment 1: Local Language Model Comparison

The initial experiment compared Gemma 3 1B and Gemma 3 4B using six questions per model, producing 12 model responses.

| Metric | Gemma 3 1B | Gemma 3 4B |
|---|---:|---:|
| Questions evaluated | 6 | 6 |
| Generation errors | 0 | 0 |
| Average generation time | 15.30 s | 6.43 s |
| Retrieval page recall | 100% | 100% |
| Valid citation markers | 75% | 100% |
| Reviewed answer accuracy* | 83.3% | 100% |
| Answers reviewed* | 6/6 | 5/6 |

*The accuracy figures reflect the recorded preliminary review snapshot. The 4B model still had one unreviewed answer at that point. These percentages should not be interpreted as final or comprehensive model accuracy.*

#### Key Findings

- Gemma 3 4B demonstrated better instruction following during preliminary testing.
- The 4B model produced valid citation identifiers more consistently.
- The 4B model had approximately 57.9% lower average generation latency in this particular benchmark.
- The measured generation latency was approximately 2.38 times lower for the 4B model.

Generation speed depends on hardware, model loading, response length, memory availability, and runtime configuration. Additional repeated experiments are required before drawing general conclusions about model speed.

The initial retrieval benchmark used two short synthetic PDFs, making retrieval coverage relatively easy to achieve.

Baseline results:

[Model Benchmark CSV](eval/results/baseline_benchmark_v1.csv)

### Experiment 2: TF-IDF vs. Semantic Retrieval

An expanded benchmark was developed using four synthetic data science research documents.

| Dataset characteristic | Value |
|---|---:|
| Documents | 4 |
| PDF pages | 12 |
| Indexed text chunks | 17 |
| Total benchmark questions | 30 |
| Answerable questions | 26 |
| Unanswerable questions | 4 |
| Cross-document questions | 6 |
| Retrieval methods | 2 |
| Top-K configurations | 1, 3, 5 |

The benchmark documents cover campus transit prediction, energy forecasting, library search, and dining demand forecasting.

### Retrieval Recall Results

| Retrieval Method | Recall@1 | Recall@3 | Recall@5 |
|---|---:|---:|---:|
| TF-IDF | **73.08%** | 88.46% | 98.08% |
| Semantic Search | 61.54% | **92.31%** | 98.08% |

### Retrieval Hit Rate Results

| Retrieval Method | Hit@1 | Hit@3 | Hit@5 |
|---|---:|---:|---:|
| TF-IDF | **76.92%** | 100% | 100% |
| Semantic Search | 69.23% | 100% | 100% |

### Average Top-5 Retrieval Latency

| Retrieval Method | Average Query Latency |
|---|---:|
| TF-IDF | **0.822 ms** |
| Semantic Search | 13.543 ms |

### Key Findings

- TF-IDF achieved higher recall when retrieving only one passage.
- Semantic search achieved a 3.85 percentage-point recall advantage at Top-3.
- Both retrieval methods achieved 98.08% page recall at Top-5.
- Both methods retrieved at least one relevant evidence page for every answerable question at Top-3 and Top-5.
- TF-IDF achieved approximately 16.5 times lower query latency in this experiment.

These results highlight the trade-offs between retrieval quality, the number of retrieved passages, and computational efficiency.

Semantic search was not universally superior to traditional keyword-based retrieval. The findings demonstrate the importance of benchmarking different approaches rather than assuming that more complex models always perform better.

The results are specific to a small synthetic dataset and the development machine.

Full experimental results are available in:

[Benchmark Results Directory](eval/results/)

---

## 🔬 Evaluation Methodology

### Controlled Model Evaluation

Both Gemma models receive the same benchmark questions, retrieved source passages, system instructions, and generation settings.

The evaluation separates automatic measurements from manually assessed answer quality.

### Retrieval Evaluation

The expanded retrieval benchmark evaluates TF-IDF and semantic search against labeled expected evidence pages.

Retrieval is evaluated at K = 1, 3, and 5.

Unanswerable questions are excluded from retrieval recall and hit rate calculations.

No language model generation is required for this retrieval experiment.

### Evaluation Metrics

| Metric | Definition |
|---|---|
| Answer Accuracy | Percentage of manually reviewed answers marked correct |
| Citation Support | Percentage of reviewed answerable responses whose citations support their important factual claims |
| Citation Marker Validity | Percentage of applicable responses containing recognized citation IDs within the retrieved source list |
| Page Recall@K | Fraction of expected evidence pages found among the top K retrieved passages |
| Hit Rate@K | Percentage of answerable questions with at least one expected evidence page retrieved |
| Generation Latency | Time required to generate a model response, potentially including model loading |
| Retrieval Latency | Time required to retrieve relevant passages, excluding initial document indexing |

Valid citation identifiers do not guarantee that the associated claims are factually supported.

The benchmark therefore includes human review of answer correctness and citation support.

### Reproduce the Retrieval Experiment

From the root project directory:

```powershell
python -m eval.run_retrieval_benchmark
```

The script generates a timestamped results folder containing:

- `details.csv`: Question-level retrieval results.
- `summary.csv`: Aggregated retrieval performance metrics.

---

## 📁 Project Structure

```text
AI_Starter/
│
├── .streamlit/
│   └── config.toml
│
├── assets/
│   ├── research-chat.png
│   ├── document-comparison.png
│   ├── model-evaluation.png
│   └── retrieval-analytics.png
│
├── data/
│   ├── benchmark_v2/
│   │   ├── Campus_Transit.pdf
│   │   ├── Campus_Energy.pdf
│   │   ├── Library_Search.pdf
│   │   └── Dining_Demand.pdf
│   └── sample_docs/
│
├── eval/
│   ├── results/
│   │   ├── baseline_benchmark_v1.csv
│   │   └── retrieval_v2_[timestamp]/
│   │       ├── details.csv
│   │       └── summary.csv
│   ├── __init__.py
│   ├── benchmark_v2.json
│   ├── evaluate_retrieval.py
│   ├── questions_template.csv
│   └── run_retrieval_benchmark.py
│
├── src/
│   ├── __init__.py
│   ├── answer.py
│   ├── evaluation.py
│   ├── pipeline.py
│   └── presentation.py
│
├── tests/
│   ├── test_pipeline.py
│   ├── test_comparison.py
│   ├── test_evaluation.py
│   └── test_presentation.py
│
├── .env.example
├── .gitattributes
├── .gitignore
├── app.py
├── requirements.txt
└── README.md
```

### Core Modules

| File | Responsibility |
|---|---|
| `app.py` | Streamlit interface, research chat, model evaluation, and analytics |
| `src/pipeline.py` | PDF extraction, chunking, embedding indexing, and retrieval |
| `src/answer.py` | Ollama integration and grounded answer generation |
| `src/evaluation.py` | Model benchmarking and performance calculations |
| `src/presentation.py` | Citation displays, report generation, and saved result processing |
| `eval/run_retrieval_benchmark.py` | TF-IDF and semantic retrieval experiments |
| `tests/` | Automated unit tests |

---

## 🧪 Automated Testing

The project includes 16 automated test cases covering:

- PDF processing and text chunking
- Semantic retrieval logic
- Balanced multi-document retrieval
- Citation identifier extraction
- Retrieval recall calculations
- Evaluation metric calculations
- Response error handling
- Research report generation
- HTML content escaping
- Benchmark CSV validation

Run the test suite:

```powershell
python -m pytest -q
```

Automated unit tests verify the application logic. They do not guarantee that every generated AI answer is accurate.

Live model responses are evaluated separately using benchmark questions and manual review.

---

## ⚠️ Limitations

- Scanned or image-based PDFs require OCR, which is not currently implemented.
- Local model response times depend on available system resources.
- Language models may generate incorrect facts or unsupported citations.
- Retrieval quality depends on the embedding model, chunking strategy, and uploaded document content.
- Chat history is session-based, and earlier conversation turns are not automatically supplied to the model.
- Live evaluation results are session-based unless exported.
- Benchmark datasets are relatively small and synthetic.
- Citation identifier validation does not automatically establish factual correctness.
- Answer accuracy and citation support currently require human review.
- TF-IDF is currently implemented as an experimental retrieval baseline rather than a selectable research chat retrieval mode.
- The application is designed primarily for local use and is not currently hosted as a public production service.

---

## 🔮 Future Improvements

- Implement hybrid retrieval combining TF-IDF and semantic embeddings.
- Add document reranking to improve retrieval precision.
- Support OCR for scanned PDF documents.
- Expand evaluation datasets using larger and more diverse documents.
- Add automated factual grounding and citation verification.
- Introduce persistent conversation storage.
- Support conversational follow-up questions using prior context.
- Integrate a persistent vector database such as FAISS or Chroma.
- Add direct PDF research report generation.
- Develop a containerized deployment configuration.
- Improve retrieval latency and model inference efficiency.

---

## 📖 What I Learned

Developing DocuMind AI provided practical experience with end-to-end AI application development and experimental evaluation.

Key areas of learning included:

- Designing a Retrieval-Augmented Generation pipeline.
- Processing unstructured PDF documents.
- Generating and comparing sentence embeddings.
- Implementing semantic similarity search.
- Understanding the strengths and limitations of TF-IDF.
- Integrating locally hosted language models.
- Improving prompts and evaluating model behavior.
- Measuring retrieval quality and response latency.
- Developing interactive data visualization dashboards.
- Writing automated tests and managing source code with GitHub.

One of the most important findings was that a more complex retrieval approach does not necessarily outperform a traditional baseline in every scenario.

The project emphasized the importance of measuring performance, validating assumptions, and iteratively improving AI systems using experimental evidence.

---

## 👨‍💻 Author

**Aaron Nathan**

Data Science Student  
New Jersey Institute of Technology (NJIT)

Interests:

- Machine Learning
- Artificial Intelligence
- Natural Language Processing
- Data Analytics
- Software Engineering

[LinkedIn](https://www.linkedin.com/in/aaron-nathan31/)

---

## 🙏 Acknowledgments

This project uses open-source libraries and publicly available pretrained models from the Python, Streamlit, Ollama, Google Gemma, Sentence Transformers, and scikit-learn ecosystems.

The expanded benchmark documents were created specifically for controlled educational evaluation and do not represent real campus research studies.

This project was developed with AI-assisted coding guidance, iterative debugging, local application testing, and experimental evaluation.

---

**DocuMind AI — Research smarter, retrieve better, and evaluate with evidence.**
