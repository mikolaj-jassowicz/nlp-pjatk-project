# RAG system for answering students' questions about content of documents available on a university's website

## Code owners

- Mikołaj Jassowicz s32062
- Wiktor Wiliński s30308

## Main goal
The main goal of the project is to build a RAG system to answer questions about documents such as Study Regulations, Tuition Fee Regulations, Student Benefits Regulations, Internship Regulations, and Thesis Defense Guidelines prevailing on Polish-Japanese Academy of Information Technology (PJAIT). This system can be useful for students to find information they look for in the documents quicker than for example in a situation when they would be searching for the information by themselves. We will compare different information retrieval approaches to achieve this goal, such as BM25 algorithm, dense retrieval using 2-3 embedding models, and a hybrid approach with reranking.

The problems we suspect that will occur while comparing the information retrieval approaches and that we will examine are:
1. worsening of information retrieval quality because of the presence of Polish inflection in the documents that we will use,
2. the use of colloquialisms in student's queries to the system.

Although there already exists a system that achieved the goal that we are trying to achieve, we chose this topic for educational purposes.

## Data
### Source
The data we will use to achieve the main goal are documents that are publicly available on PJAIT's website and that are written in Polish.

### Purposes of use
1. Serving as the knowledge base for answering users' questions.
2. Creating a test set to evaluate and compare approaches, used in our project, of achieving the main goal.

### Example of an input to the system and expected output
**Student**:
What does the diploma exam look like?

**Answer**:
The diploma exam (theoretical part) is an oral exam held before the Diploma Examination Committee. Its detailed format is set by the Committee chair [5.3, pt. 1–2].
During the exam you receive three questions: two on your field of study and one on your specialization. They are based on the list of diploma exam topics published in advance by the faculty [5.3, pt. 3]. After receiving the questions, you get time to prepare and then answer each of them. Committee members may ask follow-up questions related to them [5.3, pt. 4].
The Committee grades each answer and gives an overall exam grade according to the Study Regulations [5.3, pt. 5]. To complete your studies you need at least a satisfactory grade (3.0) [5.3, pt. 6]. If you fail or miss the exam without a valid excuse, the Dean sets a second and final date at your request [5.3, pt. 7]. After the exam, the Committee determines the final result of studies that appears on your diploma [5.3, pt. 8].
Source - Thesis Defense Guidelines, section 5.3 "Exam procedure"

> [!NOTE]
> The system operates on Polish documents and queries. The example above has been presented in English for documentation purposes.

## Clear Project Boundaries

This project is experimental and research-oriented, focusing on **comparing Information Retrieval (IR) methods** within a RAG architecture for Polish documents, rather than building a production-ready product.

### **In-scope:**
* **Static document corpus:** Working with a closed, pre-downloaded set of official PJAIT (PJATK) regulations and ordinances (without real-time web scraping of university updates).
* **Evaluation dataset:** Creating and manually verifying 100–200 question–answer pairs mapped to specific structural sections of the documents.
* **Retrieval experiments:** Implementing and benchmarking lexical search (BM25), dense retrieval (2–3 embedding models), and a hybrid approach with reranking on the exact same set of questions.
* **Evaluation and error analysis:** Measuring retrieval quality using `Recall@k`, performing auxiliary evaluation of answer faithfulness and correctness, and conducting qualitative error analysis (e.g., the impact of Polish inflection on BM25 or ungrounded answers).
* **Simple demo:** A minimalist interface allowing interactive testing of the best-performing retrieval pipeline.

### **Optional / Stretch goals (time-permitting):**
* **Agentic query rewriting:** Adding an agentic step to reformulate or expand colloquial/ambiguous student queries into formal legal terminology before retrieval, to reduce vocabulary mismatch and improve retrieval accuracy (`Recall@k`).
    
### **Out-of-scope:**
* **Production deployment and scalability:** The project does not cover building scalable cloud infrastructure, user authentication systems, task queues, or production monitoring.
* **Knowledge outside the regulations:** The system answers strictly based on the provided PJAIT legal acts—it does not handle queries regarding class schedules, faculty members, university news, or general world knowledge.
* **Model fine-tuning:** We rely exclusively on pre-trained embedding models, rerankers, and LLMs without fine-tuning them on university data.
* **Advanced multimedia processing:** OCR of low-quality scans and parsing complex charts or non-standard visual layouts are excluded—we assume text-based PDF files.
* **Legal advice guarantee:** Generated responses are for informational purposes only and do not constitute an official legal interpretation by the university authorities.
  
## Data Acquisition & Fallback Plan

### **Primary Data Acquisition Plan (PJAIT Regulations):**
* **Corpus collection:** Download publicly available, text-based PDF documents directly from the official Polish-Japanese Academy of Information Technology (PJAIT / PJATK) website and Public Information Bulletin (BIP), including Study Regulations, Tuition Fee Regulations, Student Benefits Regulations, Internship Regulations, and Thesis Defense Guidelines.
* **Parsing and chunking:** Extract raw text using Python libraries (e.g., `pypdf` or `pdfplumber`) and split the documents along their natural legal structure (by paragraphs `§` and subsections `ust.`), assigning each chunk a unique ID and metadata header to enable exact `Recall@k` evaluation.
* **Semi-synthetic QA dataset creation:** Generate 100–200 question–answer pairs from selected chunks using an LLM prompted to formulate natural, colloquial student queries (avoiding exact lexical overlap with legal phrasing), followed by manual verification and filtering by both team members to ensure 100% grounding in the assigned `relevant_chunk_id`.

### **Fallback Plan (Plan B):**
* **Parsing issues (scanned or complex PDFs):** If specific PJAIT PDFs turn out to be non-searchable scans or have broken multi-column layouts that degrade text extraction, we will immediately replace them with cleaner, plain-text or HTML-based regulations from other Polish universities (e.g., Gdańsk University of Technology or University of Gdańsk) or national legal acts (Internetowy System Aktów Prawnych / Ustawa Prawo o szkolnictwie wyższym i nauce).
* **Insufficient time for manual QA verification:** If creating and validating a custom 100–200 QA dataset proves too time-consuming, we will fall back to an existing, pre-annotated Polish retrieval dataset from the **PIRB** (*Polish Information Retrieval Benchmark*) on Hugging Face (such as Polish legal QA subsets or **PolQA**) to ensure full completion of the retrieval benchmarks and error analysis.
