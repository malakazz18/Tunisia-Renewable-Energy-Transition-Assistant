# \# Tunisia Renewable Energy RAG Chatbot

# 

# A document-grounded chatbot that answers questions about Tunisia's renewable

# energy incentive programs (PROSOL, PROSOL Elec, PROSOL Elec Économique) using

# Retrieval-Augmented Generation (RAG).

# 

# \## Project Overview

# 

# Built for the AI Foundations / AI Agents formation — Project 2 (Documentary

# Chatbot). Instead of relying on an LLM's own (often outdated or invented)

# knowledge, this chatbot retrieves relevant passages from real government

# documents and answers strictly from that retrieved context.

# 

# \## Problem / Motivation

# 

# General-purpose LLMs don't reliably know the specifics of niche national

# programs like Tunisia's solar subsidy schemes, and will often generate

# plausible-sounding but incorrect details (wrong subsidy amounts, made-up

# eligibility rules). This project demonstrates a RAG pipeline that grounds

# every answer in real source documents, and explicitly says "I don't know"

# when the answer isn't present in the retrieved chunks — rather than guessing.

# 

# \## Documents Used

# 

# \- \*\*`cahier\_des\_charges\_prosol\_elec\_2023.pdf`\*\* — ANME's official program

# &#x20; specification for PROSOL Elec (2023)

# \- \*\*`guide\_sections\_1\_2\_5.txt`\*\* — Extracted sections (energy context,

# &#x20; regulatory framework/Law 2015-12, and investment/incentive environment)

# &#x20; from ANME's "Projets d'Énergie Renouvelable en Tunisie — Guide Détaillé"

# &#x20; (2019), originally a 329-slide presentation; trimmed to the sections

# &#x20; relevant to subsidies, financing, and eligibility

# 

# \## Architecture / Pipeline

# 

# ```

# Documents (PDF + TXT)

# &#x20;       ↓

# Text extraction \& loading (PyPDFLoader / TextLoader)

# &#x20;       ↓

# Chunking (RecursiveCharacterTextSplitter, chunk\_size=1000, overlap=200)

# &#x20;       ↓

# Embeddings (Gemini embedding model)

# &#x20;       ↓

# Vector storage (ChromaDB)

# &#x20;       ↓

# Similarity retrieval (top-k=4 chunks per question)

# &#x20;       ↓

# Grounded generation (Gemini LLM, answers restricted to retrieved context)

# &#x20;       ↓

# Answer + cited source chunks

# ```

# 

# \## Technologies

# 

# \- \*\*LangChain\*\* — document loading, text splitting, orchestration

# \- \*\*ChromaDB\*\* — vector storage and similarity search

# \- \*\*Google Gemini\*\* — embeddings (`gemini-embedding-001`) and generation

# &#x20; (`gemini-3.6-flash`)

# \- \*\*Python / Google Colab\*\*

# 

# \## Installation \& Usage

# 

# 1\. Open the notebook in Google Colab

# 2\. Run the install cell to set up dependencies

# 3\. Enter your Gemini API key when prompted (`getpass`, not stored in the

# &#x20;  notebook)

# 4\. Upload `cahier\_des\_charges\_prosol\_elec\_2023.pdf` and

# &#x20;  `guide\_sections\_1\_2\_5.txt` when prompted

# 5\. Run all cells in order to load, chunk, embed, and store the documents

# 6\. Use the `ask("your question")` function to query the chatbot

# 

# \## Example Queries \& Results

# 

# \*\*Q: "Quels sont les mécanismes de financement disponibles pour les projets

# d'énergies renouvelables en Tunisie ?"\*\*

# Correctly synthesized a multi-part answer covering self-funding, subsidies,

# bank loans, leasing, SICAR equity participation, specific credit lines

# (FADES, QFF, GGF, EIB), and FTE financing tools — pulled from multiple

# retrieved chunks across both source documents.

# 

# \*\*Q: "Quelles sont les conditions d'éligibilité pour bénéficier du programme

# PROSOL Elec ?"\*\*

# The chatbot responded that the specific eligibility conditions weren't

# present in the retrieved context, rather than inventing an answer —

# demonstrating the grounding constraint working as intended.

# 

# \## Limitations

# 

# \- Retrieval is imperfect: some questions (e.g. exact subsidy amounts) didn't

# &#x20; surface the relevant chunk in the top-4 results, even though the

# &#x20; information likely exists elsewhere in the source documents

# \- The 329-page source guide was trimmed to relevant sections only, due to

# &#x20; free-tier embedding rate limits and to keep the corpus focused

# \- No frontend/UI — command-line/notebook interaction only, per project

# &#x20; requirements

# 

# \## Future Improvements

# 

# \- Expand the document corpus (more ANME/STEG documents, full guide sections)

# \- Tune chunk size/overlap and retrieval k for better recall on specific

# &#x20; figures (subsidy amounts, eligibility thresholds)

# \- Add a Streamlit interface for a proper interactive UI

# \- Deploy as a public-facing web app

