#  RAG Pipeline Evaluation

This project implements a complete Evaluation Pipeline for a Retrieval-Augmented Generation (RAG) system. It evaluates both the retrieval mechanism and the generation quality using automated metrics and an LLM-as-a-Judge framework.

---

## Features

*   **Retrieval Evaluation:** Measures the quality of the vector database context retrieval using Mean Reciprocal Rank (**MRR**) and Normalized Discounted Cumulative Gain (**nDCG**).
*   **Answer Evaluation:** Uses a powerful LLM Judge to evaluate generated answers across three core dimensions: **Accuracy**, **Completeness**, and **Relevance**.
*   **Structured Outputs:** Leverages Pydantic validation to guarantee structured JSON responses from the evaluation judge.
*   **Multi-Model Architecture:** Uses `llama-3.1-8b-instant` for fast answer generation and `llama-3.3-70b-versatile` as the high-capability evaluation judge.

---

## Evaluation Metrics

### 1. Retrieval Metrics
*   **MRR (Mean Reciprocal Rank):** Evaluates how high up the correct context chunks appear in the retrieved results.
*   **nDCG (Normalized Discounted Cumulative Gain):** Measures the usefulness (gain) of a document based on its position in the result list.
*   **Keyword Coverage:** Tracks the percentage of ground-truth keywords successfully captured in the top-k retrieved documents.

### 2. Generation Metrics (Scored 1-5)
*   **Accuracy:** Is the generated answer factually correct compared to the reference answer?
*   **Completeness:** Does the answer thoroughly cover all key points from the reference answer?
*   **Relevance:** Does the answer directly address the question without hallucinating or adding fluff?

---

## Setup & Installation

1. Clone the repository and navigate to the project directory:


2. Create a `.env` file in the root directory and add your Groq API key:

```text
   GROQ_API_KEY=your_groq_api_key_here

```

3. Run the evaluation script using `uv` or your active Python environment:

```bash
   python eval.py <test_row_number>

```

