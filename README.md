# ScholarAgent

An agentic RAG framework for academic knowledge retrieval, integrating LangGraph, CrewAI, MCP, semantic search and LLM-based evaluation.

## Overview

Academic coursework for CS781 Assignment 6 at IIT Kanpur. The notebook contains instructor-provided scaffolding and student implementation; it is not an independently authored production system. The selected submission option is A (LangGraph), with additional CrewAI experiments.

## Architecture

```mermaid
flowchart TD
 A[DOAA documents] --> B[Chunking]
 B --> C[BGE embeddings]
 C --> D[FAISS retrieval]
 D --> E[LangGraph agent]
 D --> F[CrewAI experiments]
 E --> G[Qwen answer generation]
 F --> G
 G --> H[Human and LLM evaluation]
```

## Components

- Document extraction, fixed and sentence-aware chunking, FAISS retrieval and BM25 comparison.
- Qwen2.5-0.5B-Instruct and BAAI/bge-small-en-v1.5.
- LangGraph reasoner, tool executor, answer generator and quality checker.
- Academic knowledge search, SPI/CPI calculation, thesis and schedule lookup.
- MCP integration, ReAct comparison, memory and CrewAI experiments.

## Recorded results

| Chunk size (characters) | Hit@2 | Precision@2 | MRR@10 |
|---:|---:|---:|---:|
| 256 | 0.833 | 0.583 | 0.861 |
| 512 | 0.833 | 0.667 | 0.861 |
| 1024 | 0.667 | 0.583 | 0.739 |
| 2048 | 0.500 | 0.417 | 0.539 |

Human–judge exact agreement: 5/15 (33.33%); within one point: 12/15 (80%). These are historical notebook results, not independently reproduced benchmarks.

## Usage

Open `notebook.ipynb` to inspect saved outputs. For execution, use a compatible Jupyter or GPU notebook environment and install dependencies as needed. The notebook contains its original installation and scraping cells. The scraped `RAGretrievalcontentfile.txt` is not included; regenerate it using the notebook where permitted. Kaggle-specific paths and environment setup may need adjustment. No end-to-end rerun has been performed for this repository package.

## Attribution and publication

Student: Preet Patel. Course: CS781, Assignment 6, instructor Prof. Ashutosh Modi. Original assignment instructions, scaffolding and LLM usage declaration are retained. Keep this repository private unless the instructor permits publication of solutions and course materials. No license is asserted over third-party course content.

## Limitations

Small evaluation set, imperfect retrieval and judge agreement, and missing source corpus snapshot. This is a coursework demonstration, not an official IIT Kanpur service. Personal roll number and institutional email have been replaced in the repository copy.
