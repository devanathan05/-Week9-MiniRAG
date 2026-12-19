# Mini-RAG: Ask Your Documents — Project Reflection

## 1. What Worked

The objective was to build an end-to-end Retrieval-Augmented Generation (RAG) application using Sherlock Holmes story summaries, without LangChain or LlamaIndex.

The following components were successfully implemented:

- Loaded five Sherlock Holmes story summary text files.
- Split documents into overlapping chunks while preserving section information.
- Generated 1,536-dimensional embeddings using `text-embedding-3-small`.
- Stored embeddings and document metadata in Qdrant Cloud.
- Implemented semantic retrieval using Qdrant similarity search.
- Used `gpt-4o-mini` to generate answers grounded in retrieved excerpts.
- Included source and section information in generated answers.
- Created three additional learner-authored questions covering different stories.

The ingestion pipeline successfully processed all five documents and stored 75 chunks in Qdrant.

The latest validation achieved:
- Predefined source matching: 2/2.
- Learner-authored source matching: 3/3.

This demonstrated that the application could retrieve information from the correct source documents and provide source-attributed responses.

## 2. What Didn't Work

Although source retrieval was successful, factual completeness remained a challenge.

The latest predefined validation results were:

| Question | Facts matched | Source match |
|---|---:|---|
| Red-Headed League assistant identity | 1/5 | Correct |
| Speckled Band murder weapon | 4/6 | Correct |
| Total | 5/11 | 2/2 |

The Red-Headed League question highlighted a retrieval limitation. The relevant information identifying Vincent Spaulding as John Clay existed in the corpus, but the relevant chunks were not consistently included in the top three semantic search results.

The Speckled Band question also missed some expected facts despite retrieving the correct source document.

The three learner-authored questions achieved 3/3 source matches. However, their factual accuracy was not independently evaluated because no expected facts were configured for those questions.

Another challenge was balancing retrieval relevance across different stories. Experimental keyword and section-aware reranking improved one question but negatively affected another. This demonstrated that improving one retrieval result does not necessarily improve overall RAG performance.

## 3. What I'd Change

If I were to extend this project, I would focus on improving retrieval quality and factual completeness.

Potential improvements include:

- Explore hybrid retrieval combining semantic similarity with keyword-based search.
- Experiment with general-purpose query expansion rather than story-specific terms.
- Introduce a reranking strategy that improves relevance across different question types.
- Evaluate different chunk sizes and overlap settings.
- Improve context selection to reduce irrelevant citations.
- Expand factual evaluation to include learner-authored questions.
- Introduce more comprehensive testing for questions requiring information from multiple sections.

I would also investigate how retrieval depth and context selection affect answer completeness while maintaining accurate source attribution.

## 4. One Surprise

One surprising observation was that having the correct information in the vector database did not guarantee that the language model would produce a complete answer.

During testing, the Red-Headed League corpus contained the information identifying Vincent Spaulding as John Clay. However, semantic retrieval initially ranked the relevant section below the top three results.

Increasing retrieval depth for interactive questions allowed the model to identify John Clay correctly. This highlighted the importance of retrieval depth and evidence selection in a RAG pipeline.

I also observed that keyword-based reranking could improve one question while reducing factual accuracy for another. This reinforced the importance of evaluating retrieval strategies across multiple questions rather than optimizing for a single example.

## Raw Validation Output

The following is the output from the latest validation run:

```text
Validating 2 questions from predefined_questions.jsonl…

✓ q1_red_headed_league_assistant
  Q: Who was the assistant working at Jabez Wilson's pawnshop, and what was his real identity?
  Cited: 01_red_headed_league.txt
  Expected: 01_red_headed_league.txt
  Facts matched: 1/5

✓ q2_speckled_band_murder_weapon
  Q: What killed Julia Stoner at Stoke Moran, and how was the method discovered?
  Cited: 02_speckled_band.txt
  Expected: 02_speckled_band.txt
  Facts matched: 4/6

Source-match: 2/2

Validating 3 questions from learner_questions.jsonl…

✓ learner_q1
  Q: How did the blue carbuncle come into the possession of James Ryder, and what role did the goose play in concealing it?
  Cited: 03_blue_carbuncle.txt
  Expected: 03_blue_carbuncle.txt
  Facts matched: 0/0

✓ learner_q2
  Q: What made Victor Hatherley suspicious about the hydraulic press, and how did he manage to escape from the house?
  Cited: 04_engineers_thumb.txt
  Expected: 04_engineers_thumb.txt
  Facts matched: 0/0

✓ learner_q3
  Q: How did Irene Adler anticipate Holmes's investigation, and what evidence showed that she had outsmarted him?
  Cited: 05_scandal_in_bohemia.txt
  Expected: 05_scandal_in_bohemia.txt
  Facts matched: 0/0

Source-match: 3/3
```

## Conclusion

This project provided practical experience in building an end-to-end RAG pipeline, from document ingestion and chunking to vector search and grounded answer generation.

The application successfully processes the Sherlock Holmes corpus, retrieves relevant documents, and generates source-attributed answers.

The validation process also highlighted important limitations in semantic retrieval, factual completeness, and context selection. These findings provide a clear direction for further improvements to the system.