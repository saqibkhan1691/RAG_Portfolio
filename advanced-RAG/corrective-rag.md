# Limitation of traditional RAG system:

- Blindly trust in Retrieved documents (No Quality Control)

For ex-> If retrieved document is insufficient/irrelevant to answer query then generate wrong response


- Static Knowledge Base Dependency (No Fallback Mechanism)

For ex-> If the answer requires real-time info not present in the retrieved documents, Traditional RAG cannot look outside and ends up giving an outdated response


- Coarse Granularity and Context Pollution

For ex-> If a retrieved document has only one relevant sentence buried inside 500 words of extra text, Traditional RAG passes the entire chunk to the LLM, where the extra noise distracts the model and degrades answer quality.

How CRAG fixes it -> It breaks chunks into smaller strips, filters out the irrelevant noise, and keeps only the useful sentences.


- Suboptimal Query Formulation for External Search

For ex -> If a user asks a long, conversational question, Traditional RAG sends the raw prompt directly for retrieval, which yields poor search results compared to clean keywords.

How CRAG fixes it -> It rewrites the messy prompt into short, keyword-focused search queries before searching the web.

