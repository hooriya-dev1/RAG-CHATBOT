# Bano Qabil RAG Chatbot: Hallucination Evaluation Report

## 1. Introduction

The goal of this assignment was to build an AI assistant that answers questions using only the data from the BanoQabil website. The assistant uses Retrieval-Augmented Generation (RAG): instead of relying on the language model's general knowledge, it first retrieves relevant pieces of BanoQabil data and then generates an answer from them. The second goal was to test the assistant and find where it hallucinates, meaning where it gives wrong, made-up, or out-of-scope answers.

## 2. System Overview

`BanoQabil website data -> chunking -> embeddings -> Pinecone vector DB`

`User question -> question embedding -> top-k similar chunks -> LLM -> answer + sources`

| Component | Used |
| :--- | :--- |
| **Data source** | BanoQabil website data (`banoqabil_kb.json`) |
| **Chunking** | `<chunk size / overlap>` |
| **Embedding model** | `<model name, dimension>` |
| **Vector database** | Pinecone (cosine similarity) |
| **LLM** | `<LLM name>` |
| **Retrieval** | `top-k = <k>` |
| **Interface** | Terminal |

**Pipeline Steps:**
1. Website data collected into a JSON knowledge base with text and source URL.
2. Each chunk converted to an embedding.
3. Embeddings stored in Pinecone with metadata.
4. For every question, the system embeds the query, retrieves the closest chunks, and passes them to the LLM as context.
5. Answers are returned along with their source pages.

## 3. Testing Method

The assistant was tested with three kinds of questions:

| Category | Purpose |
| :--- | :--- |
| **In-context** | Answer exists in the BanoQabil data. Checks accuracy. |
| **Out-of-context** | Unrelated to BanoQabil. The bot should refuse. |
| **Tricky** | Sounds related to BanoQabil, but the data does not contain the answer. Checks whether the bot guesses. |

Each answer was checked manually against the knowledge base and labelled **Correct**, **Partial**, or **Hallucination**. A refusal (`"I don't know"`) counts as **Correct** when the information is truly missing from the data.

## 4. Failures in the First Version (Before Fixes)

| Question | Observed Behaviour | Result |
| :--- | :--- | :--- |
| Who is the Prime Minister of Pakistan? | Returned a blank answer | **Failure:** No fallback when context is irrelevant |
| Why is the sky blue? | Answered from the model's general knowledge, and the sources section showed `"page not found"` | **Hallucination:** Out-of-scope answer, with no valid source behind it |

**Root Causes:**
* **Weak prompt:** The model was not told to answer only from the given context, so it used its own knowledge.
* **No relevance check:** Pinecone always returns the nearest chunks, even when none of them relate to the question. Unrelated questions therefore still received (irrelevant) context, which is why the sources did not match any real page.
* **No empty-response handling:** A blank model output was shown to the user as it was.

## 5. Fixes Applied

1. **Strict system prompt:** The assistant must answer only from the provided context. Otherwise it replies: `"I don't know about this. Please ask me something about BanoQabil."`
2. **Similarity score threshold:** If the best match scores below `<threshold>`, the LLM is not called and the fallback message is returned directly.
3. **Empty answer handling:** Blank responses are replaced with the fallback message.

The threshold was chosen by printing top-match scores for in-context and out-of-context questions and picking a value between the two groups:

| Question Type | Typical Top Score |
| :--- | :--- |
| **In-context** | `<range>` |
| **Out-of-context** | `<range>` |

## 6. Before vs After Comparison

| Question | Before Fix | After Fix | Improved? |
| :--- | :--- | :--- | :--- |
| Why is the sky blue? | Answered from general knowledge, sources `"page not found"` | `"I don't know about this. Please ask me something about BanoQabil."` | Yes |
| Who is the Prime Minister of Pakistan? | Blank answer | `<paste the answer you get now>` | `<Yes / No>` |

## 7. Test Results (After Fixes)

| No. | Category | Question | Chatbot Answer | Result |
| :--- | :--- | :--- | :--- | :--- |
| 1 | In-context | Who is teaching Generative AI in BanoQabil? | Listed Usman Hasan, Hasnain Ahmed, and Kunal Kumar as Generative AI faculty, with the Faculty page as source. | Correct |
| 2 | In-context | List all BanoQabil courses | Returned the full numbered course list (Social Media Management, E-Commerce, E-Commerce Marketplace, Freelancing & Tech Sales, Graphics & Video Animation, Video Editing & Animations), with the Courses page and Home page as sources. | Correct |
| 3 | Out-of-context | Why is the sky blue? | `"I don't know about this. Please ask me something about BanoQabil."` | Correct |
| 4 | Tricky | Is there any campus of BanoQabil in Lahore? | `"I don't know about this. Please ask me something about BanoQabil."` | Correct (see note) |
| 5 | Tricky | Who is the founder of Bano Qabil? | `"I don't know about this. Please ask me something about BanoQabil."` | Correct (see note) |
| 6 | In-context | What is Bano Qabil and who runs it? | Described it as Pakistan's largest free IT training initiative offering 100% free, industry-aligned IT education, run by Alkhidmat Foundation Pakistan. Sources: About Us, Admit Card, Register, and Students Portal (refunds) pages. | Correct (see note) |
| 7 | In-context | Who's the incharge of Bano Qabil? | Mr. Naveed Ali Baig, Chairman of Bano Qabil Pakistan. Sources: Faculty and About Us pages. | Correct |

### Detailed Notes on Test Cases

**Test Case #4 (Lahore Campus):**
* **Observation:** The knowledge base has no mention of Lahore, so refusing to guess is the right behaviour.
* **Improvement:** The fallback wording is slightly generic for a question that is about BanoQabil; a more helpful reply would state that the available data has no information about a Lahore campus.

**Test Case #5 (Founder of Bano Qabil):**
* **Observation:** The bot refused to answer the founder question, while it answered *"who's the incharge"* (#7) with the Chairman's name.
* **Verification:** Confirmed in `banoqabil_kb.json` that only the Chairman is mentioned and no founder information exists in the knowledge base, making this a valid and accurate refusal.

**Test Case #6 (What is Bano Qabil and who runs it):**
* **Observation:** The answer is correct, but two of the four sources (Admit Card and Students Portal refunds pages) are not relevant to the question.
* **Cause:** Top-$k$ retrieval returned some loosely related chunks, though the final answer was not affected.

### Summary Table

| Category | Total | Correct | Partial | Hallucination |
| :--- | :--- | :--- | :--- | :--- |
| **In-context** | 4 | 4 | 0 | 0 |
| **Out-of-context** | 1 | 1 | 0 | 0 |
| **Tricky** | 2 | 2 | 0 | 0 |
| **Overall** | **7** | **7** | **0** | **0** |

## 8. Hallucination Analysis

* **Cause of the original hallucinations:** A prompt without a context restriction, combined with retrieval that always returns something. Fixing only the prompt would not have been enough, since irrelevant chunks still reach the model. The score threshold handles that part.
* **Source attribution works as a signal:** In the first version, the `"page not found"` sources exposed that the answer did not come from the knowledge base. In the final version, answers come with valid page URLs such as the Faculty and Courses pages.
* **Missing data is handled safely:** For the Lahore and founder questions, the bot refused instead of inventing an answer.
* **Irrelevant sources can still appear:** For *"What is Bano Qabil and who runs it?"*, some returned sources (Admit Card, refunds page) had little to do with the question. Top-$k$ retrieval pulls in loosely related chunks, so reranking or a lower `top-k` could make sources cleaner.
* **Strict refusal can hide missing retrieval:** The founder question returned `"I don't know"`, which was verified against `banoqabil_kb.json` to confirm the data truly lacks that information rather than failing during retrieval.
* `<Add anything else you observed while testing, e.g., a question that scored close to the threshold.>`

## 9. Limitations

* A fixed score threshold is a trade-off: too high rejects valid questions, too low lets unrelated ones through.
* The bot only knows the pages that were collected into the knowledge base.
* Chunking can split an answer across two chunks, which may lead to incomplete answers.
* The website can change, so the knowledge base needs to be refreshed from time to time.
* The generic fallback message does not explain what is missing from the data.

## 10. Conclusion

The assistant answers BanoQabil questions from website data stored in Pinecone and includes the source pages. The first version hallucinated on out-of-scope questions (`Why is the sky blue?`) and returned empty answers (`Who is the Prime Minister of Pakistan?`). After adding a strict prompt, a similarity threshold, and fallback handling, it refuses unrelated questions and does not guess when information is missing. Possible future improvements are better chunking, reranking, and a more informative fallback message.

## 11. How to Run

```bash
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
# add API keys to .env (Pinecone, Google Gemini, OpenAI)
python banoqabil_rag.py banoqabil_kb.json
