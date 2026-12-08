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


# Corrective RAG:

Corrective Retrieval-Augmented Generation (CRAG) is a recent technique in NLP that aims to correct factual inconsistencies (to reduce AI hallucinations) and errors in generated text. It combines text generation with self-correcting information retrieval to produce reliable, accurate, and factually aligned answers.

## Working

- Document Evaluation: Before generating the final response, CRAG checks the quality and relevance of the retrieved documents.

- Corrective Action: If the retrieved data is found to be weak, incomplete, or irrelevant, it automatically triggers a fallback search (such as a web search) to fetch accurate information.

- Final Generation: Using the verified and corrected facts, the model generates a trustworthy and factually accurate output.


## CRAG Architecture:

![CRAG Architecture](images/crag_architecture.png)

- Correct: Retrieved documents are completely relevant and accurate, so they are directly used to generate the answer.

- Ambiguous: Retrieved documents are only partially relevant or uncertain, so they are combined with a web search for missing details.

- Incorrect: Retrieved documents are completely irrelevant or wrong, so they are discarded and replaced by a web search.


### Part-1 Knowledge Refinement:

- Decompose: Splits the retrieved documents (d_1, d_2) into smaller, fine-grained knowledge strips ($strip_1, strip_2, ... , strip_k).

- Filter: Evaluates each strip to remove irrelevant or noisy parts, keeping only the useful strips.

- Recompose: Combines the selected relevant strips back together into clean internal knowledge (k_in) for answer generation.


### Part-2 Knowledge Searching:

- Query Rewrite: Rewrites the original user question into concise, keyword-focused search queries optimized for web search engines.

- Web Search: Fetches external information from the web using a search tool (e.g., Google/Tavily) using the rewritten queries to retrieve relevant external web pages or snippets.

- Select: Extracts and filters the most relevant external knowledge (k_ex) from the retrieved web results (using the same Decompose-Filter-Recompose pipeline) for final answer generation.



## CRAG Working (For 2 Retrieved Documents d_1, d_2):


1. Retrieval & Relevance Scoring:
- The retriever fetches 2 documents ($d_1, d_2$) for the user query ($q$).
- Both documents are passed along with the query to an **Evaluator LLM**, which assigns each document a relevance score between **0.0 and 1.0** ($s_1$ for $d_1$, $s_2$ for $d_2$):
* **High Score (e.g., 0.9):** Highly relevant document.
* **Medium Score (e.g., 0.5):** Partially relevant document.
* **Low Score (e.g., 0.1):** Very low relevance / irrelevant document.



2. **Threshold Comparison & Stage Decision:**
- Two thresholds are defined: **Upper Threshold ($T_{upper}$)** and **Lower Threshold ($T_{lower}$)**.
- By evaluating the document scores ($s_1, s_2$) against these thresholds, the system decides one of three stages:

* **Correct (`max(s_1, s_2) >= T_upper`):** At least one document is highly relevant.
* *Action:* The irrelevant document is dropped, and **Part-1 (Knowledge Refinement)** runs only on the relevant document to produce internal knowledge ($k_{in}$).

* **Incorrect (`max(s_1, s_2) < T_lower`):** Both documents are irrelevant.
* *Action:* Both $d_1$ and $d_2$ are discarded, and only **Part-2 (Knowledge Searching)** runs to retrieve external knowledge ($k_{ex}$) from the web.


* **Ambiguous (`T_lower <= max(s_1, s_2) < T_upper`):** The documents are partially relevant and cannot be fully trusted alone.
* *Action:* Both **Part-1 (Knowledge Refinement)** and **Part-2 (Knowledge Searching)** run to extract internal knowledge ($k_{in}$) and external knowledge ($k_{ex}$).



3. Answer Generation:

- The selected knowledge ($k_{in}$, $k_{ex}$, or $k_{in} + k_{ex}$) is passed to the **Generator LLM** to produce the final grounded response.