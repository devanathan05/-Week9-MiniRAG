# Mini-RAG: Ask Your Documents — Project Reflection

## 1. Project Overview

The objective was to build an end-to-end Retrieval-Augmented Generation (RAG) application using Sherlock Holmes story summaries, without LangChain or LlamaIndex.

## 2. Implementation

- Loaded five Sherlock Holmes story summary text files.
- Split documents into overlapping chunks to preserve context.
- Generated 1,536-dimensional embeddings using text-embedding-3-small.
- Stored embeddings and metadata in Qdrant Cloud.
- Implemented semantic retrieval using Qdrant similarity search.
- Used gpt-4o-mini to generate answers grounded in retrieved excerpts.
- Included source and section information in generated answers.

## 3. Predefined Validation Results

| Question | Facts matched | Source match |
|---|---:|---|
| Red-Headed League assistant identity | 3/5 | Correct |
| Speckled Band murder weapon | 6/6 | Correct |
| Total | 9/11 | 2/2 |

The factual match rate was approximately 81.8%.

Query expansion improved retrieval for the Speckled Band question. Adding terms such as swamp adder, bell-rope, ventilator and Doctor Roylott helped retrieve the relevant explanation of Julia Stoner's death.

## 4. Learner-Authored Questions

Three additional questions were created and tested:

1. Why did Doctor Roylott want to kill Julia Stoner, and what would have changed after her marriage?
2. How did Sherlock Holmes discover the identity of Vincent Spaulding, and what was Spaulding's real name?
3. What unusual arrangements did Holmes discover in Julia Stoner's bedroom, and how did they help Roylott carry out his plan?

The answers correctly explained Roylott's financial motive and the unusual bedroom arrangements. The Spaulding answer did not explicitly identify John Clay, showing that answer completeness can still be improved.

## 5. Challenges and Learnings

An important challenge was retrieving all relevant information when facts were spread across multiple chunks.

Initially, the Speckled Band question retrieved relevant passages but missed details about the snake, bell-rope and ventilator. Query expansion improved retrieval and increased the factual match from 3/6 to 6/6.

This demonstrated that retrieval quality is critical to RAG performance. Even when information exists in the source documents, answers can be incomplete if the relevant chunks are not retrieved.

I also learned about chunk size, overlap, embeddings, vector similarity, metadata, source attribution and grounding generated answers in retrieved evidence.

## 6. Future Improvements

With more time, I would explore:

- General query expansion across different stories and question types.
- Hybrid retrieval combining semantic and keyword search.
- Reranking retrieved chunks.
- Better context selection to reduce irrelevant citations.
- More comprehensive testing for multi-chunk questions.
- Improved factual completeness and citation evaluation.

## 7. Conclusion

This project provided practical experience in building a complete RAG pipeline, from document ingestion and chunking to vector search and grounded answer generation.

The application successfully retrieves information from the Sherlock Holmes corpus and generates source-attributed responses. The validation results also highlighted opportunities to improve retrieval relevance and answer completeness.

Overall, the project strengthened my understanding of how RAG systems connect unstructured documents with large language models to provide context-aware answers.
