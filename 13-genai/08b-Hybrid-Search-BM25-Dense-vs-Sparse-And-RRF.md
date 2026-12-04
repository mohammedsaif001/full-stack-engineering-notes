# 08b — Hybrid Search: BM25, Dense vs Sparse Retrieval, and RRF

> **Cohort Series**: Generative AI Notes
> **Topic**: Why basic RAG breaks, keyword search and BM25 step by step, dense vs sparse retrieval, hybrid search, Reciprocal Rank Fusion (RRF) with worked examples, and weighted RRF.
> **Builds on**: [07 — RAG](07-Retrieval-Augmented-Generation-RAG.md), [08 — Advanced RAG Patterns](08-Advanced-RAG-Patterns.md)
> **One-line idea**: Vector search understands meaning but misses exact words. Keyword search catches exact words but misses meaning. So we run both and merge the results by rank.

---

## Roadmap of this module

1. Problems with basic RAG
2. Keyword search and BM25
3. Dense vs sparse retrieval
4. Hybrid search RAG
5. RRF (Reciprocal Rank Fusion)
6. Reranking and optimization (covered in [08, section 9](08-Advanced-RAG-Patterns.md#-9-re-ranking-with-cross-encoders))

---

## 1. Problems with basic RAG

Basic RAG means: chunk the docs, embed them, do a similarity search, and pass the top-k chunks to the LLM. That works in a demo. With real data, these are the things that go wrong.

### Poor chunk boundaries
The splitter cuts in the wrong place. Half a sentence ends up in one chunk and the other half in the next.

### Relevant information split across chunks
The answer needs two pieces of info, but they sit in two different chunks. Top-k only brings back one of them, so the LLM gets half the story.

### Wrong documents being retrieved
Say the knowledge base has these chunks:

```
Chunk A - ERR_PAYMENT_401: payment credentials are invalid
Chunk B - ERR_PAYMENT_402: the payment method requires attention
Chunk C - ERR_PAYMENT_403: the payment operation is not permitted
Chunk D - General advice for unsuccessful payments
```

Query: *"What is my issue with payments, I got ERR_PAYMENT_401"*

The right answer is clearly **Chunk A**. But to an embedding model all four chunks look almost the same. They're all about payments, and `401`, `402` and `403` are nearly identical tokens in vector space. So the similarity scores come out very close, and B, C or D can easily rank above A.

```
                    Semantic similarity search  |  Keyword search
Finds Chunk A?               ✗                  |       ✓
```

Keyword search just looks for the exact token `ERR_PAYMENT_401` and finds Chunk A straight away. This one example is the main reason hybrid search exists.

### Semantic similarity is not the same as actual relevance
- Question: *"Can I use the course materials commercially?"*
- Chunk retrieved: *"The commercial version of our platform supports team accounts."*

The words "commercial" and "commercially" make it look similar, but the chunk doesn't answer the question at all. Being similar doesn't make it relevant.

### Exact keywords being ignored
Error codes, SKUs, product names and rare jargon get blurred inside the embedding. The exact match you actually needed gets lost.

### Ambiguous queries
- *"How do I reset it?"* Reset what? The query has no subject.
- *"Tell me about Java."* The island, or the programming language?

The retriever can only work with what's in the query. A vague query gets you vague chunks back.

### Conflicting documents (chunks)
Old and new versions don't match. Example: the refund policy for 2025 says 7 days, the 2026 version says 15 days, and there's a 2027 draft too. All three get ingested, all three are about "refund policy", so all three come back. Now the LLM has to guess which one is current.
Fix: store version or date metadata and filter on it, or remove old versions when you ingest the new ones.

### Missing relevant results
Sometimes the correct passage just doesn't show up. The usual reasons:
- It was never ingested.
- A filter excluded it.
- Chunking removed context it needed.
- The embedding model represented it badly at ingestion time.
- ANN (approximate nearest neighbor) search missed a useful neighbor. ANN is approximate, so it doesn't always return the true top match.
- The candidate limit was too small (e.g. top-3 when the answer was at rank 7).

> Several of these (wrong docs, exact keywords ignored, rare terms) come back to one weakness: **pure semantic search is bad at exact matching.** The rest of this note fixes that.

---

## 2. Keyword search and BM25

We'll build this up in 7 steps.

### Step 1: Lexical search
Lexical search finds information using the **words or tokens** that appear in both the query and the **indexed content** (which could be something like 10,000 pages).

Example query: `ERR_PAYMENT_402`. A lexical index can find the chunks that contain that exact token.

But keyword search does more than check whether a string exists (a real user writes *"what is the issue with my payment, the error code is ERR_PAYMENT_402?"*, not just the code). A typical pipeline looks like this:

1. Analyze the text.
2. Look up matching terms.
3. Collect candidate documents.
4. Score and rank them.

**BM25 is the ranking function used in step 4.** It's not the whole search engine, just the scoring part.

### Step 2: Text analysis and tokenization
Before indexing, text gets converted into tokens.

```
"Refund requests are accepted."
   → ["refund", "requests", "are", "accepted"]
```

Depending on how it's configured, the analyzer might also do:
- Lowercasing
- Stemming (`requests` → `request`)
- Stopword removal (dropping `are`, `the`, `is`)
- Accent normalization (`café` → `cafe`)
- Synonym expansion

These choices decide what can match. Some examples:
- `ERR_PAYMENT_402` could stay as one token, or get split into `err`, `payment`, `402`. If it gets split, an exact error-code search becomes much weaker.
- `C++`, `C#` and `C` must not all get reduced to plain `c` when the difference matters.

So the analyzer settings matter a lot. A bad config quietly breaks keyword search.

### Step 3: Inverted indexes
An inverted index maps **terms → the documents that contain them** (the reverse of a normal document → words view).

```
D1: recorded course refund
D2: live workshop refund
D3: recorded course certificate

Index:
recorded    ──── D1, D3
course      ──── D1, D3
refund      ──── D1, D2
live        ──── D2
workshop    ──── D2
certificate ──── D3
```

Each of these document lists is called a **posting list**.

For the query *"recorded refund"*, the system only reads the posting lists for `recorded` and `refund` instead of scanning every document. That's why keyword search is so fast.

Postings can also store **frequencies** (how many times the term appears) and **positions** (where it appears). Those are used for ranking and for phrase matching.

### Step 4: Term Frequency (TF)
TF is how many times a term appears in a document.

If "refund" appears 3 times in a chunk:

$$TF(\text{refund}, d) = 3$$

More occurrences usually mean the document is focused on that topic. But 10 occurrences shouldn't make a document 10 times more relevant than 1 occurrence. Otherwise anyone could spam a word and win the ranking.

BM25 handles this with **term-frequency saturation**: each extra occurrence adds a bit less than the one before. After a few, the score barely moves.

### Step 5: Inverse Document Frequency (IDF)
Some terms tell you more than others. Across a set of company documents:
- A common word like "company" shows up almost everywhere, so it tells you very little.
- `ERR_PAYMENT_402` might be in just one document, so matching it is strong evidence.

Rare terms should get more weight. A commonly used (always positive) IDF variant:

$$IDF(t) = \ln\left(1 + \frac{N - df(t) + 0.5}{df(t) + 0.5}\right)$$

- **N**: number of indexed documents
- **df(t)**: number of documents that contain term t

The more documents a term appears in, the lower its IDF.

Quick check with the 3 docs from step 3 (N = 3):
- `refund` is in 2 docs → IDF = ln(1 + 1.5/2.5) ≈ **0.47**
- `certificate` is in 1 doc → IDF = ln(1 + 2.5/1.5) ≈ **0.98**

So the rarer word gets roughly twice the weight.

**What this means for RAG:** if your retrieval units are chunks, then BM25's "documents" are those chunks. That means **your chunking changes document frequency, average length, and the final scores.** If you change the chunk size, BM25 scores change too.

### Step 6: Document length normalization
Two documents each mention "refund" once:
- Document A: 30 tokens
- Document B: 3,000 tokens

The mention counts for more in A, because it's a bigger share of a short text. BM25 compares document length against the **corpus average**, so long documents don't win just because they have more words.

$$\underbrace{\frac{tf_{t,d}\,(k_1 + 1)}{tf_{t,d} + k_1\left(1 - b + b\,\dfrac{|d|}{\text{avgdl}}\right)}}_{\text{saturated TF with length normalization}}$$

The parameter **b** controls how much length matters:
- `b = 0`: no length normalization
- `b = 1`: full normalization
- values in between: partial normalization

The parameter **k₁** controls how quickly TF saturates.

Common starting values are **k₁ = 1.2** and **b = 0.75**. These are also the Elasticsearch defaults. Treat them as starting points, not as the best values for every dataset. When you're first learning this, leave them alone and look at the actual retrieval results before you tune anything.

### Step 7: BM25 (Best Matching 25)
BM25 is a keyword-based ranking algorithm that search engines and retrieval systems use to score how relevant a document is to a query. It improves on plain TF-IDF by adding **diminishing returns for repeated words** and **adjusting for document length**.

Put IDF from step 5 and saturated TF from step 6 together, and sum over every unique query term:

$$BM25(q, d) = \sum_{t \in \text{unique}(q)} \underbrace{\ln\left(1 + \frac{N - df_t + 0.5}{df_t + 0.5}\right)}_{\text{IDF}} \cdot \underbrace{\frac{tf_{t,d}\,(k_1 + 1)}{tf_{t,d} + k_1\left(1 - b + b\,\dfrac{|d|}{\text{avgdl}}\right)}}_{\text{saturated TF with length normalization}}$$

- `k₁`: controls TF saturation
- `b`: controls length normalization
- `avgdl`: average indexed document length

So BM25 scores a document on three things:
1. **TF with saturation**: more matches raise the score, but it levels off, so keyword stuffing doesn't take over.
2. **IDF**: rare terms count more than common ones.
3. **Length normalization**: long documents don't get a free advantage just for having more words.

> Reference: Elastic blog, *"Practical BM25 – Part 2: The BM25 Algorithm and its Variables"*

### BM25: advantages and limitations

| Advantages | Limitations |
|---|---|
| No embedding model needed | Vocabulary mismatch ("car" won't match "automobile") |
| Strong lexical baseline | Weak at handling paraphrases unless you add query expansion |
| Fast retrieval through the inverted index | Depends heavily on analyzer settings |
| Good for rare identifiers (error codes, SKUs) | Doesn't understand applicability or truth (it matches words, not meaning) |
| Scoring is fairly easy to interpret | Can overvalue incidental rare terms |
| Covers the weak spots of dense retrieval | |

---

## 3. Dense vs sparse retrieval

**Dense = meaning-based search. Sparse = keyword / term-based search.**

| | Dense retrieval | Sparse retrieval |
|---|---|---|
| **What it is** | Finds information based on **semantic meaning**, using continuous numerical vectors (embeddings). | Finds information through **exact keyword or term matching**, using high-dimensional vectors where most values are zero. |
| **How text is represented** | Neural models (dual encoders / embedding models) turn queries and docs into compact **continuous vectors**, usually hundreds or thousands of dimensions, where **most values are non-zero**. | Text is spread across a large vocabulary (tens of thousands of dimensions). **Only terms that are present get non-zero weights**, and everything else is zero. Classic examples: **TF-IDF and BM25**. |
| **How it matches** | Measures conceptual similarity with **cosine similarity or dot product**, using **ANN indexes** like FAISS or HNSW. | Relies on **lexical term overlap** and fast **inverted indexes**. |
| **Strength** | Picks up context, **synonyms and paraphrases**, even when the exact words don't overlap. | Fast, low memory use, and accurate for **exact keywords, codes, names and rare terms**. |
| **Weakness** | Can miss **exact identifiers, product SKUs, error codes** and rare domain jargon. Also needs more memory and compute. | Struggles with **synonyms, different phrasings** and broader conceptual meaning. |

Picture the difference:

```
Dense vector  (768 dims):  [0.12, -0.53, 0.08, 0.91, -0.27, ... ]   ← almost every slot filled
Sparse vector (50k dims):  [0, 0, 0, 2.1, 0, 0, ..., 0, 4.7, 0, ...] ← only the words in the text
```

Look at the strengths and weaknesses rows: each one is good exactly where the other is weak. That's why we combine them.

---

## 4. Hybrid search RAG (dense + sparse)

> Hybrid search combines **independently retrieved** dense and lexical candidates into **one ranked result list**.

```
                         source data chunks
                                │
                                ▼
                         ┌─────────────┐      ┌── Dense retrieval  ▢ ▢ ▢ ▢ ──┐
 User query ───────────▶ │  Vector DB  │ ─────┤                               ├──▶ ▢ ▢ ▢ ▢ ──▶ ┌─────┐ ──▶ Response
      │                  └─────────────┘      └── Sparse retrieval ▢ ▢ ▢ ▢ ──┘    top-k       │ LLM │
      │                                                                           chunks      └─────┘
      └──────────────────────── original query also goes to the LLM ─────────────────────────▲
```

The query runs through both retrievers in parallel. Each one gives back its own top results. We merge them into one top-k list and send that (plus the query) to the LLM.

### The problem with merging the two lists
Each retriever gives scores on its **own scale**:

```
Dense retrieval scores:  0.82   0.76   0.65   0.61     (cosine, roughly 0–1)
Sparse retrieval scores: 8.6    3.2    1.6    2.0      (BM25, no fixed upper limit)
```

Suppose one chunk has a dense cosine score of **0.83** and a BM25 score of **12.7**. If you just add them, BM25 takes over completely and the dense side barely counts.

The problem isn't which number is bigger. **They measure different things on different scales.**

Same warning for thresholds:
- You can't reuse a cosine threshold (e.g. "keep if > 0.7") as a BM25 threshold.
- You can't reuse either one as a threshold on the fused score.

So we need a way to merge that ignores the raw scores. That's RRF.

---

## 5. RRF (Reciprocal Rank Fusion)

> RRF combines **positions in ranked lists**, not raw scores.

```
                 ┌── Dense retrieval  ▢ ▢ ▢ ▢ ──┐
 Vector DB ──────┤                               ├──▶ ( RRF ) ──▶ top-k ▢ ▢ ▢ ▢ ──▶ LLM ──▶ Response
                 └── Sparse retrieval ▢ ▢ ▢ ▢ ──┘
```

$$RRF(d) = \sum_{i} \frac{1}{c + rank_i(d)}$$

- `i`: each retriever (dense, BM25, ...)
- `rank_i(d)`: the position of document d in that retriever's list (1 = top)
- `c`: smoothing constant, **usually c = 60**

A document gets points from every list it shows up in. Higher up the list means more points. If it isn't in a list, it gets nothing from that list. Since we only use positions, the scale problem goes away.

> Reference: the original RRF paper, Cormack, Clarke & Büttcher, *"Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods"* (SIGIR 2009).

### Worked example
Both retrievers return their top 5:

| Rank | Dense | BM25 |
|---|---|---|
| 1 | Chunk A | Chunk C |
| 2 | Chunk B | Chunk A |
| 3 | Chunk C | Chunk E |
| 4 | Chunk D | Chunk F |
| 5 | Chunk E | Chunk B |

**With c = 0** (just to see how it works):

| Chunk | Dense part | BM25 part | RRF score |
|---|---|---|---|
| A | 1/1 = 1 | 1/2 = 0.5 | **1.5** |
| C | 1/3 = 0.33 | 1/1 = 1 | **1.33** |
| B | 1/2 = 0.5 | 1/5 = 0.2 | **0.70** |
| E | 1/5 = 0.2 | 1/3 = 0.33 | **0.53** |
| D | 1/4 = 0.25 | — | **0.25** |
| F | — | 1/4 = 0.25 | **0.25** |

Look at Chunk C. It was only #3 in dense, but it moves up to #2 overall because BM25 had it at #1. A and C are near the top of both lists, so they win.

**With c = 60** (the usual setting):

| Chunk | Dense part | BM25 part | RRF score |
|---|---|---|---|
| A | 1/61 = 0.0164 | 1/62 = 0.0161 | **0.0325** |
| C | 1/63 = 0.0159 | 1/61 = 0.0164 | **0.0323** |
| B | 1/62 = 0.0161 | 1/65 = 0.0154 | **0.0315** |
| E | 1/65 = 0.0154 | 1/63 = 0.0159 | **0.0313** |
| D | 1/64 = 0.0156 | — | **0.0156** |
| F | — | 1/64 = 0.0156 | **0.0156** |

**Final order: A → C → B → E → D → F**

> Note: in the lecture the c = 60 totals were written as 0.325, 0.323 and so on. The correct values are 0.0325, 0.0323, etc. The ranking is the same either way.

**Why c = 60 and not 0?** With c = 0, rank 1 (1.0) is worth twice rank 2 (0.5), so one retriever's #1 pick can dominate. With c = 60 the gap between ranks is small (0.0164 vs 0.0161), so what matters most is **showing up in several lists**. Chunks D and F each appear in only one list, and they fall far behind everything that appears in both.

### Fusion weights (weighted RRF)
Sometimes you trust one retriever more than the other. Give each one a weight:

$$RRF(d) = \sum_{i} \frac{w_i}{c + rank_i(d)}$$

Example config:
- `w_dense = 0.7`: 70% weight on semantic results
- `w_sparse = 0.3`: 30% weight on keyword search

Same lists, c = 60:

| Weights | Ranking |
|---|---|
| dense 0.7 / sparse 0.3 | A (0.0163) → C (0.0160) → B (0.0159) → E (0.0155) → D → F |
| dense 0.3 / sparse 0.7 | **C** (0.01624) → **A** (0.01621) → E → B → F → D |

When you move the weight toward keywords, C (BM25's #1) overtakes A, and F moves above D.

**Rough guide for picking weights:**
- Users ask natural-language questions → lean dense (e.g. 0.7 / 0.3).
- Lots of error codes, SKUs, IDs and names → lean sparse.
- Not sure? Start at equal weights (plain RRF) and tune using real queries and an eval set (see [25 — Evaluation](25-Evaluation-Observability-And-LLMOps-Ragas-Langfuse-OpenTelemetry.md)).

### Small code sketch

```js
// Reciprocal Rank Fusion: lists = [{ ids: [...], weight }]
function rrf(lists, c = 60) {
  const scores = new Map();
  for (const { ids, weight = 1 } of lists) {
    ids.forEach((id, idx) => {
      const rank = idx + 1;
      scores.set(id, (scores.get(id) ?? 0) + weight / (c + rank));
    });
  }
  return [...scores.entries()].sort((a, b) => b[1] - a[1]);
}

rrf([
  { ids: ["A", "B", "C", "D", "E"], weight: 0.7 }, // dense
  { ids: ["C", "A", "E", "F", "B"], weight: 0.3 }, // BM25
]);
// → [["A",0.0163],["C",0.0160],["B",0.0159],["E",0.0155],["D",0.0109],["F",0.0047]]
```

In practice most vector DBs do this for you. Qdrant, Elasticsearch/OpenSearch, Weaviate and Pinecone all support hybrid queries with built-in fusion. You usually just turn on sparse vectors or BM25 and pick RRF as the fusion method.

---

## 6. What comes after fusion: reranking

RRF gives you a good merged candidate list. It still only uses ranks, though. It never actually reads the query and the chunk together. The next step is to run the fused top ~50–100 through a **cross-encoder reranker** and keep the top 5 for the LLM. That's covered in [08, section 9 — Re-Ranking with Cross-Encoders](08-Advanced-RAG-Patterns.md#-9-re-ranking-with-cross-encoders).

Full flow:

```
Query → [Dense retrieval + BM25 retrieval] → RRF fusion → Cross-encoder rerank → Top-5 → LLM → Answer
```

---

## Quick revision

| Concept | Remember it as |
|---|---|
| Basic RAG failures | Bad chunks, wrong docs, similar ≠ relevant, exact keywords lost, vague queries, conflicting versions, missing results |
| Lexical search | Match the actual words/tokens. Pipeline: analyze → look up → collect → score |
| Analyzer | Lowercase, stem, stopwords, accents, synonyms. Decides what can match (watch out for `ERR_PAYMENT_402`, `C++`) |
| Inverted index | term → posting list of docs. Fast because you skip scanning everything |
| TF | More mentions = more relevant, but with saturation |
| IDF | Rare terms count more. Chunking changes df |
| Length norm | `b` (0 = off, 1 = full), `k₁` = saturation. Defaults k₁=1.2, b=0.75 |
| BM25 | IDF × saturated, length-normalized TF, summed over query terms |
| Dense vs sparse | Meaning vs exact words. Each covers the other's weak spot |
| Hybrid search | Run both, merge into one list |
| Why not add scores | Different scales (0.83 vs 12.7). Thresholds don't carry over either |
| RRF | Sum of 1/(c + rank), c = 60. Uses rank only |
| Weighted RRF | w/(c + rank). e.g. 0.7 dense / 0.3 sparse |
