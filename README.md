# Mini-RAG: Ask Your Documents

An end-to-end Retrieval-Augmented Generation application built using Python, OpenAI embeddings, Qdrant Cloud and GPT-4o-mini.

## Features
- Loads Sherlock Holmes story summaries.
- Chunks documents with overlap.
- Generates embeddings using text-embedding-3-small.
- Stores vectors and metadata in Qdrant Cloud.
- Retrieves relevant chunks using semantic search.
- Generates grounded answers with source citations.

## Setup
1. Install dependencies:
   pip install -r requirements.txt

2. Copy .env.example to .env and configure your API credentials.

3. Load environment variables:
   source .env

4. In Vocareum, configure the OpenAI-compatible endpoint:
   export OPENAI_BASE_URL=https://openai.vocareum.com/v1

5. Ingest documents:
   python3 mp2_rag.py ingest

6. Ask a question:
   python3 mp2_rag.py ask "What killed Julia Stoner?"

7. Run validation:
   python3 mp2_rag.py validate

## Project Structure
- mp2_rag.py: Main RAG application
- corpus/: Source documents
- data/: Predefined and learner-authored questions
- mp2_reflection.md: Project reflection
- requirements.txt: Dependencies
