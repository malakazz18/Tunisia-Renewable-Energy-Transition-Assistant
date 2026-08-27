# Tunisia Renewable Energy RAG Chatbot

A document-grounded chatbot that answers questions about Tunisia's renewable
energy incentive programs (PROSOL, PROSOL Elec, PROSOL Elec Économique) using
Retrieval-Augmented Generation (RAG).

## Project Overview

Built for the AI Foundations / AI Agents formation — Project 2 (Documentary
Chatbot). Instead of relying on an LLM's own (often outdated or invented)
knowledge, this chatbot retrieves relevant passages from real government
documents and answers strictly from that retrieved context.

## Problem / Motivation

General-purpose LLMs don't reliably know the specifics of niche national
programs like Tunisia's solar subsidy schemes, and will often generate
plausible-sounding but incorrect details (wrong subsidy amounts, made-up
eligibility rules). This project demonstrates a RAG pipeline that grounds
every answer in real source documents, and explicitly says "I don't know"
when the answer isn't present in the retrieved chunks — rather than guessing.

## Documents Used

- **`cahier_des_charges_prosol_elec_2023.pdf`** — ANME's official program
  specification for PROSOL Elec (2023)
- **`guide_sections_1_2_5.txt`** — Extracted sections (energy context,
  regulatory framework/Law 2015-12, and investment/incentive environment)
  from ANME's "Projets d'Énergie Renouvelable en Tunisie — Guide Détaillé"
  (2019), originally a 329-slide presentation; trimmed to the sections
  relevant to subsidies, financing, and eligibility

## Architecture / Pipeline

```
Documents (PDF + TXT)
        ↓
Text extraction & loading (PyPDFLoader / TextLoader)
        ↓
Chunking (RecursiveCharacterTextSplitter, chunk_size=1000, overlap=200)
        ↓
Embeddings (Gemini embedding model)
        ↓
Vector storage (ChromaDB)
        ↓
Similarity retrieval (top-k=4 chunks per question)
        ↓
Grounded generation (Gemini LLM, answers restricted to retrieved context)
        ↓
Answer + cited source chunks
```

## Technologies

- **LangChain** — document loading, text splitting, orchestration
- **ChromaDB** — vector storage and similarity search
- **Google Gemini** — embeddings (`gemini-embedding-001`) and generation
  (`gemini-3.6-flash`)
- **Python / Google Colab**

## Installation & Usage

1. Open the notebook in Google Colab
2. Run the install cell to set up dependencies
3. Enter your Gemini API key when prompted (`getpass`, not stored in the
   notebook)
4. Upload `cahier_des_charges_prosol_elec_2023.pdf` and
   `guide_sections_1_2_5.txt` when prompted
5. Run all cells in order to load, chunk, embed, and store the documents
6. Use the `ask("your question")` function to query the chatbot

## Example Queries & Results

**Q: "Quels sont les mécanismes de financement disponibles pour les projets
d'énergies renouvelables en Tunisie ?"**
Correctly synthesized a multi-part answer covering self-funding, subsidies,
bank loans, leasing, SICAR equity participation, specific credit lines
(FADES, QFF, GGF, EIB), and FTE financing tools — pulled from multiple
retrieved chunks across both source documents.

**Q: "Quelles sont les conditions d'éligibilité pour bénéficier du programme
PROSOL Elec ?"**
The chatbot responded that the specific eligibility conditions weren't
present in the retrieved context, rather than inventing an answer —
demonstrating the grounding constraint working as intended.

## Limitations

- Retrieval is imperfect: some questions (e.g. exact subsidy amounts) didn't
  surface the relevant chunk in the top-4 results, even though the
  information likely exists elsewhere in the source documents
- The 329-page source guide was trimmed to relevant sections only, due to
  free-tier embedding rate limits and to keep the corpus focused
- No frontend/UI — command-line/notebook interaction only, per project
  requirements

## Future Improvements

- Expand the document corpus (more ANME/STEG documents, full guide sections)
- Tune chunk size/overlap and retrieval k for better recall on specific
  figures (subsidy amounts, eligibility thresholds)
- Add a Streamlit interface for a proper interactive UI
- Deploy as a public-facing web app
