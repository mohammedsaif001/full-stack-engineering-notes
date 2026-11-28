# GenAI, RAG, Agents, MCP & AI System Design — Consolidated Interview Study Guide

> A single, deduplicated, Easy-to-Hard interview preparation guide consolidating fundamentals, applied engineering trade-offs, and 46+ production AI system design scenarios.

---

## Table of Contents

### 🟢 Level 1: Easy — Fundamentals
1. [Generative AI vs. Traditional AI, ML, and Deep Learning](#1-generative-ai-vs-traditional-ai-ml-and-deep-learning)
2. [How an LLM Works (From Prompt to Next-Token Prediction)](#2-how-an-llm-works-from-prompt-to-next-token-prediction)
3. [Transformers, Self-Attention, and Encoder vs. Decoder Architectures](#3-transformers-self-attention-and-encoder-vs-decoder-architectures)
4. [Tokenization and Context Windows](#4-tokenization-and-context-windows)
5. [Embeddings and Vector Similarity Metrics (Cosine, Dot Product, Euclidean)](#5-embeddings-and-vector-similarity-metrics-cosine-dot-product-euclidean)
6. [Vector Databases vs. Traditional Relational Databases](#6-vector-databases-vs-traditional-relational-databases)
7. [Retrieval-Augmented Generation (RAG) Fundamentals](#7-retrieval-augmented-generation-rag-fundamentals)
8. [Prompt Engineering vs. RAG vs. Fine-Tuning](#8-prompt-engineering-vs-rag-vs-fine-tuning)
9. [Prompting Techniques (Zero-Shot, Few-Shot, Chain-of-Thought, System vs. User)](#9-prompting-techniques-zero-shot-few-shot-chain-of-thought-system-vs-user)
10. [LLM Decoding Parameters (Temperature, Top-k, Top-p, Beam Search, Penalties)](#10-llm-decoding-parameters-temperature-top-k-top-p-beam-search-penalties)
11. [LLM Hallucinations: Causes, Types, and Baseline Mitigation](#11-llm-hallucinations-causes-types-and-baseline-mitigation)
12. [Chunking Fundamentals and Core Splitting Strategies](#12-chunking-fundamentals-and-core-splitting-strategies)
13. [Function Calling and Tool Use](#13-function-calling-and-tool-use)
14. [AI Agents vs. Chatbots vs. Fixed Workflows](#14-ai-agents-vs-chatbots-vs-fixed-workflows)
15. [Model Context Protocol (MCP) Fundamentals](#15-model-context-protocol-mcp-fundamentals)
16. [Imbalanced Datasets, Confusion Matrix, F1 Score, and PR-AUC](#16-imbalanced-datasets-confusion-matrix-f1-score-and-pr-auc)

### 🟡 Level 2: Medium — Applied & Trade-offs
17. [Complex Document Ingestion (PDFs, OCR, Tables, Images, Normalization)](#17-complex-document-ingestion-pdfs-ocr-tables-images-normalization)
18. [Handling Stale Documents, Incremental Updates, and Deletions in RAG](#18-handling-stale-documents-incremental-updates-and-deletions-in-rag)
19. [Hybrid Search (BM25 + Dense) and Reciprocal Rank Fusion (RRF)](#19-hybrid-search-bm25--dense-and-reciprocal-rank-fusion-rrf)
20. [Bi-Encoder vs. Cross-Encoder and Two-Stage Reranking](#20-bi-encoder-vs-cross-encoder-and-two-stage-reranking)
21. [Vector Indexing (HNSW, IVF, Product Quantization) and pgvector vs. Dedicated DBs](#21-vector-indexing-hnsw-ivf-product-quantization-and-pgvector-vs-dedicated-dbs)
22. [Query Transformation (Rewriting, Expansion, Multi-Query, Decomposition, HyDE, Self-Query)](#22-query-transformation-rewriting-expansion-multi-query-decomposition-hyde-self-query)
23. [Advanced Chunking & Context Selection (Parent-Child, Hierarchical, MMR, Compression)](#23-advanced-chunking--context-selection-parent-child-hierarchical-mmr-compression)
24. [RAG vs. Long-Context LLMs, Lost-in-the-Middle, and Attention Sink](#24-rag-vs-long-context-llms-lost-in-the-middle-and-attention-sink)
25. [Advanced RAG Architectures (Modular, CRAG, Adaptive, Self-RAG, GraphRAG, Multimodal)](#25-advanced-rag-architectures-modular-crag-adaptive-self-rag-graphrag-multimodal)
26. [Structured Outputs (JSON Schema) and Chain-of-Verification (CoVe)](#26-structured-outputs-json-schema-and-chain-of-verification-cove)
27. [Fine-Tuning Deep Dive (SFT, Full, PEFT, LoRA, QLoRA, Model Distillation)](#27-fine-tuning-deep-dive-sft-full-peft-lora-qlora-model-distillation)
28. [LLM Alignment: RLHF (PPO) vs. DPO vs. Constitutional AI](#28-llm-alignment-rlhf-ppo-vs-dpo-vs-constitutional-ai)
29. [RAG Evaluation Metrics (RAGAS, Recall@k, Precision@k, MRR, MAP, NDCG)](#29-rag-evaluation-metrics-ragas-recallk-precisionk-mrr-map-ndcg)
30. [LLM-as-a-Judge: Biases, Human Calibration, and Statistical Significance](#30-llm-as-a-judge-biases-human-calibration-and-statistical-significance)
31. [Debugging RAG Failures (Data vs. Retrieval vs. Generation)](#31-debugging-rag-failures-data-vs-retrieval-vs-generation)
32. [Agent Memory Architecture and Context Rot / Distraction / Clash](#32-agent-memory-architecture-and-context-rot--distraction--clash)
33. [Multi-Agent Orchestration Patterns and Frameworks (LangGraph, CrewAI, AutoGen, Agent Teams)](#33-multi-agent-orchestration-patterns-and-frameworks-langgraph-crewai-autogen-agent-teams)
34. [Designing and Securing MCP Servers & Clients (Schemas, Transports, OAuth, Threats)](#34-designing-and-securing-mcp-servers--clients-schemas-transports-oauth-threats)
35. [GenAI Security & Guardrails (OWASP LLM Top 10, Prompt Injection, PII, Multi-Tenancy)](#35-genai-security--guardrails-owasp-llm-top-10-prompt-injection-pii-multi-tenancy)
36. [Production FastAPI GenAI Services, Concurrency, Retries, Idempotency & Race Conditions](#36-production-fastapi-genai-services-concurrency-retries-idempotency--race-conditions)
37. [Prompt Versioning, DSPy, and A/B Testing in Production](#37-prompt-versioning-dspy-and-ab-testing-in-production)
38. [Batch Processing vs. Real-Time Streaming Inference](#38-batch-processing-vs-real-time-streaming-inference)

### 🔴 Level 3: Hard — System Design, Scale & Production
39. [ChatGPT Training-to-Serving Pipeline & LLM Inference Optimization (KV Cache, PagedAttention, Speculative Decoding)](#39-chatgpt-training-to-serving-pipeline--llm-inference-optimization-kv-cache-pagedattention-speculative-decoding)
40. [LLMOps, Observability, Capacity Planning, and Cost Reduction](#40-llmops-observability-capacity-planning-and-cost-reduction)
41. [Caching (Exact, KV Prefix, Semantic, Intermediate), Rate Limiting, and Token Budgets](#41-caching-exact-kv-prefix-semantic-intermediate-rate-limiting-and-token-budgets)
42. [Failover, Fallback Ladders, High Availability, Graceful Degradation, and Multi-Region Residency](#42-failover-fallback-ladders-high-availability-graceful-degradation-and-multi-region-residency)
43. [Enterprise & Multi-Tenant RAG at Scale (10M+ Docs, ACLs, Conflicting Info, Legal Q&A)](#43-enterprise--multi-tenant-rag-at-scale-10m-docs-acls-conflicting-info-legal-qa)
44. [AI Gateway Architecture & Multi-Tenant Chatbot Platform](#44-ai-gateway-architecture--multi-tenant-chatbot-platform)
45. [Deep Research Agent & Multi-Agent Customer Support System Design](#45-deep-research-agent--multi-agent-customer-support-system-design)
46. [AI Coding Agent, Automated Code Review & Code Migration Systems](#46-ai-coding-agent-automated-code-review--code-migration-systems)
47. [Durable Agent Execution: Resuming Crashed Workflows & Preventing Infinite Loops/Duplicates](#47-durable-agent-execution-resuming-crashed-workflows--preventing-infinite-loopsduplicates)
48. [Real-Time Voice Agent (<800 ms) & Real-Time Transcription (<300 ms)](#48-real-time-voice-agent-800-ms--real-time-transcription-300-ms)
49. [Multimodal Search & Generative Media Systems (Text-to-Image, Music, Video)](#49-multimodal-search--generative-media-systems-text-to-image-music-video)
50. [E-Commerce AI Search (50M Products, 10k QPS) & Real-Time Recommendations](#50-e-commerce-ai-search-50m-products-10k-qps--real-time-recommendations)
51. [High-Stakes Domain AI: Fraud Detection, Medical Diagnosis, and Financial Document Processing](#51-high-stakes-domain-ai-fraud-detection-medical-diagnosis-and-financial-document-processing)
52. [Text-to-SQL Over Thousands of Tables & Document Extraction Pipelines](#52-text-to-sql-over-thousands-of-tables--document-extraction-pipelines)
53. [Regulated & High-Impact AI: Resume Screening, Dynamic Pricing, and Legal Document Review](#53-regulated--high-impact-ai-resume-screening-dynamic-pricing-and-legal-document-review)
54. [Content Moderation & Live-Stream Moderation at Scale](#54-content-moderation--live-stream-moderation-at-scale)
55. [Operational AI: On-Device Assistant, Cloud Anomaly Detection & On-Premises Deployment](#55-operational-ai-on-device-assistant-cloud-anomaly-detection--on-premises-deployment)
56. [Productivity & Engagement AI: Email Assistant, Meeting Summarizer, Personalized Learning & Prioritized Notifications](#56-productivity--engagement-ai-email-assistant-meeting-summarizer-personalized-learning--prioritized-notifications)

---

## 🟢 Level 1: Easy — Fundamentals

### 1. Generative AI vs. Traditional AI, ML, and Deep Learning
- **Simple explanation:** Traditional AI/ML predicts labels or numbers from existing data, while Generative AI (a subset of Deep Learning) learns the underlying data distribution to create new text, images, audio, or code.
- **Key details / Trade-offs:**
  - **Hierarchy:** AI (umbrella: rules, search, logic) → ML (learns patterns from data) → DL (multi-layer neural networks) → GenAI (creates novel outputs).
  - **Discriminative vs. Generative:** Discriminative models learn $P(y \mid x)$ to classify/predict; generative models learn $P(x)$ (or $P(x \mid y)$) to sample new examples.
  - **Generative families:**
    - *Autoregressive (LLMs):* Predict next token sequentially; great text quality, step-by-step latency.
    - *Diffusion (Stable Diffusion, DALL·E 3):* Iteratively denoise pure noise; high image quality/diversity, multi-step sampling cost.
    - *GANs (StyleGAN):* Generator vs. discriminator game; sharp images, unstable training (mode collapse).
    - *VAEs / Flow-based:* Latent-space encoding or exact reversible transformations.
- **Interview tip:** Frame GenAI as a co-pilot for unstructured creation—always mention where classical ML (trees, regressions) still wins on structured tabular prediction.

### 2. How an LLM Works (From Prompt to Next-Token Prediction)
- **Simple explanation:** An LLM is a Transformer neural network pretrained on massive text corpora to predict the next token given previous tokens; it does not look up verified facts in a database.
- **Key details / Trade-offs:**
  - **Inference pipeline:** `Raw Prompt` → `Tokenization` (split into subword IDs) → `Token + Positional Embeddings` → `Stacked Transformer Layers` (self-attention + MLP) → `Logits / Softmax Probabilities` → `Decoding` (pick next token, append, repeat until `<eos>` or `max_tokens`).
  - **Training stages:** Pretraining (self-supervised next-token prediction via cross-entropy loss) → Supervised Fine-Tuning (SFT for instruction following) → Alignment (RLHF / DPO).
  - **Scaling laws & MoE:** Loss scales predictably with parameters ($N$), tokens ($D$), and compute ($C$); Mixture-of-Experts (MoE) routes each token to a subset of specialized expert MLPs to cut active compute.
  - **Parametric knowledge & cutoff:** Facts live statically in weights up to the training cutoff date.
- **Interview tip:** Emphasize that LLMs optimize for *plausible continuation*, not *truth*, which is why grounding (RAG/tools) is required for factual reliability.

### 3. Transformers, Self-Attention, and Encoder vs. Decoder Architectures
- **Simple explanation:** Transformers process all input tokens in parallel using self-attention to weigh relationships between any two tokens, replacing slow sequential RNNs/LSTMs.
- **Key details / Trade-offs:**
  - **Scaled Dot-Product Attention:** $\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$, where $Q, K, V$ are linear projections of input embeddings; dividing by $\sqrt{d_k}$ prevents large dot products from saturating softmax and vanishing gradients.
  - **Building blocks:** Multi-head attention (learns diverse relationships in parallel), positional encoding (injects token order), residual connections + LayerNorm, and feed-forward MLPs.
  - **Three variants:**
    - *Encoder-only (BERT, RoBERTa):* Bidirectional attention; outputs contextual embeddings for classification, NER, and semantic search.
    - *Decoder-only (GPT, Claude, Llama):* Causal (masked) attention (cannot see future tokens); autoregressive text/code generation.
    - *Encoder-Decoder (T5, BART):* Encodes input bidirectionally, decodes output autoregressively; translation and summarization.
- **Interview tip:** Be ready to explain *why* $\sqrt{d_k}$ scaling exists and why embedding models use encoders while generative chat models use causal decoders.

### 4. Tokenization and Context Windows
- **Simple explanation:** Tokenization splits text into subword units mapped to integer IDs, and the context window is the maximum total tokens (input + output) an LLM can process in a single request.
- **Key details / Trade-offs:**
  - **Rule of thumb:** ~1 token ≈ 4 characters ≈ ¾ of an English word; non-English scripts (e.g., Hindi, Tamil, Urdu) often suffer token inflation (more tokens per sentence).
  - **Algorithms:** Byte Pair Encoding (BPE — GPT, Llama 3, Claude), WordPiece (BERT), SentencePiece / Unigram (T5, Llama 2, Gemma). Subwords keep vocabulary compact while handling rare/unseen words.
  - **Special tokens:** `<bos>`, `<eos>`, `<pad>`, `<unk>`.
  - **Context window & budgeting:** Exceeding the limit (8K, 32K, 128K, 200K+) truncates older context. Always budget fixed slices for system instructions, retrieved chunks, chat history, user query, and reserved output tokens.
- **Interview tip:** Connect tokens directly to **cost, latency, and truncation risk**—more tokens mean slower Time-To-First-Token (TTFT) and higher API bills.

### 5. Embeddings and Vector Similarity Metrics (Cosine, Dot Product, Euclidean)
- **Simple explanation:** Embeddings map text (or images) into dense floating-point vectors where semantically similar items sit close together in vector space.
- **Key details / Trade-offs:**
  - **Dense vs. Sparse:** Dense vectors (384–3072 dims, e.g., BGE, E5, OpenAI `text-embedding-3`) capture semantic intent and synonyms; sparse vectors (10K–1M dims, e.g., BM25, TF-IDF, SPLADE) match exact keywords/IDs.
  - **Similarity metrics:**
    - *Cosine similarity:* $\frac{A \cdot B}{\|A\|\|B\|} \in [-1, 1]$; measures angle, ignores magnitude (most common for text).
    - *Dot product:* $\sum A_i B_i$; faster and identical to cosine when vectors are unit-normalized.
    - *Euclidean ($L_2$):* Straight-line distance $\sqrt{\sum(A_i - B_i)^2}$; sensitive to vector magnitude.
  - **Compatibility rule:** Query and document embeddings **must** use the exact same model (or compatible space); changing the embedding model requires re-embedding and re-indexing the entire corpus.
- **Interview tip:** Always state that the distance metric in your Vector DB **must match** how the embedding model was trained.

### 6. Vector Databases vs. Traditional Relational Databases
- **Simple explanation:** A vector database stores high-dimensional embeddings alongside text and metadata, using Approximate Nearest Neighbor (ANN) indexes to find similar meaning in milliseconds instead of exact SQL matches.
- **Key details / Trade-offs:**
  - **Relational DB (B-tree/Hash):** Best for exact lookups, ACID transactions, joins, and structured reporting.
  - **Vector DB (HNSW/IVF/PQ):** Best for semantic similarity over millions/billions of vectors with metadata filtering.
  - **Ecosystem:** Managed SaaS (Pinecone), Open-source/Cloud (Qdrant, Weaviate, Milvus), Lightweight/Local (Chroma), In-memory library (FAISS — no built-in persistence/RBAC/distributed serving), Postgres extension (`pgvector`).
- **Interview tip:** Never treat a Vector DB as a standalone replacement for an RDBMS—production systems pair vector search with metadata/ACL stores.

### 7. Retrieval-Augmented Generation (RAG) Fundamentals
- **Simple explanation:** RAG is an "open-book exam" for LLMs: it retrieves relevant external documents at query time and injects them into the prompt so the model generates grounded, up-to-date answers with citations.
- **Key details / Trade-offs:**
  - **Two pipelines:**
    - *Offline (Indexing):* Load → Parse/Clean → Chunk → Attach Metadata (ID, tenant, date, ACLs) → Embed → Index (vector + keyword).
    - *Online (Query):* Authenticate/Authorize → Query Rewrite/Filter → Retrieve (top-k) → Rerank → Assemble Context → LLM Generate → Validate Grounding/Citations.
  - **Why RAG:** Solves knowledge cutoffs, accesses private enterprise data, reduces hallucinations, provides traceable citations, and updates cheaply via re-indexing instead of retraining.
  - **When RAG is the wrong tool:** Exact deterministic lookups (use SQL/API), tiny static knowledge bases (put in prompt), complex entity-relationship traversal (use Knowledge Graph / GraphRAG), or strict legal templates.
- **Interview tip:** Never define RAG as just "Vector DB + LLM"; frame it as separate **offline indexing** and **online query** pipelines with permissions and evaluation.

### 8. Prompt Engineering vs. RAG vs. Fine-Tuning
- **Simple explanation:** Prompt engineering steers behavior with instructions, RAG supplies fresh/private knowledge at inference time, and fine-tuning updates model weights to specialize behavior, style, or format.
- **Key details / Trade-offs:**
  - **Prompt Engineering:** Lowest cost, fastest iteration, no training; limited by context window and model capability.
  - **RAG:** Best for frequently changing facts, private data, and citations; adds retrieval latency and input token cost.
  - **Fine-Tuning:** Best for consistent tone/style, domain jargon, strict output schemas, or distilling a smaller/cheaper model; high upfront data/training cost and poor for volatile facts.
  - **Rule of thumb:** Start with prompting → add RAG for knowledge → add fine-tuning for behavior/efficiency (they are complementary, not mutually exclusive).
- **Interview tip:** Use the crisp rule: **changing knowledge → RAG; changing behavior/style → fine-tuning**.

### 9. Prompting Techniques (Zero-Shot, Few-Shot, Chain-of-Thought, System vs. User)
- **Simple explanation:** Prompting structures instructions, context, and examples to guide an LLM without modifying its weights (In-Context Learning).
- **Key details / Trade-offs:**
  - **Zero-shot / One-shot / Few-shot:** 0, 1, or 2–5 input-output examples. Few-shot teaches formatting and classification patterns; **RAG-based few-shot** retrieves the best examples dynamically per query.
  - **Chain-of-Thought (CoT):** Instructing step-by-step reasoning improves math, logic, and multi-step tasks, at the cost of higher output tokens and latency.
  - **System vs. User prompts:** System prompts set role, policies, constraints, and delimiters (`###` or `<document>`); user prompts carry the task.
- **Interview tip:** Explicitly state that **system prompts are instructions, not a security boundary**—never store secrets or rely on prompts alone for authorization.

### 10. LLM Decoding Parameters (Temperature, Top-k, Top-p, Beam Search, Penalties)
- **Simple explanation:** Decoding parameters control how an LLM selects the next token from its predicted probability distribution, trading off determinism/factuality against creativity.
- **Key details / Trade-offs:**
  - **Temperature ($T$):** Scales logits before softmax ($\text{logits} / T$). Low ($0.0\text{–}0.3$) sharpens the distribution for factual/RAG tasks ($T \to 0 \approx$ greedy, doesn't change the #1 token); high ($0.7\text{–}1.0+$) flattens it for creative writing.
  - **Top-k:** Restricts sampling to the $k$ highest-probability tokens.
  - **Top-p (Nucleus sampling):** Samples from the smallest set of tokens whose cumulative probability reaches $p$ (e.g., `0.9`), adapting dynamically to distribution confidence.
  - **Beam search:** Tracks multiple candidate sequences to find a high-scoring sequence (common in translation, less used in open chat).
  - **Penalties:** `frequency_penalty` discourages repeating tokens; `presence_penalty` encourages new topics; `stop` and `max_tokens` bound generation.
- **Interview tip:** For factual RAG, low temperature helps consistency, but **grounding and retrieval quality** matter far more than tweaking temperature.

### 11. LLM Hallucinations: Causes, Types, and Baseline Mitigation
- **Simple explanation:** A hallucination is a confident, plausible-sounding output that is factually wrong or unsupported by the provided evidence, caused by next-token prediction over gaps or noisy context.
- **Key details / Trade-offs:**
  - **Types:** Factual (invented world facts), Contextual (ignores/contradicts provided context), Citation (fabricated paper/doc IDs), Logical (invalid reasoning).
  - **Causes:** Outdated/missing parametric knowledge, ambiguous prompts, poor retrieval, overgeneralization, or pressure to answer instead of abstaining.
  - **Baseline mitigations:** High-recall/precision RAG + reranking, strict "answer only from context" instructions, inline citations, low temperature, similarity score thresholds, and explicit **abstention** ("I don't know").
- **Interview tip:** Always note that **RAG reduces hallucinations but does not eliminate them**—models can still misread or over-extrapolate retrieved chunks.

### 12. Chunking Fundamentals and Core Splitting Strategies
- **Simple explanation:** Chunking breaks large documents into smaller, self-contained retrieval units so embeddings stay focused and chunks fit within the LLM's context window.
- **Key details / Trade-offs:**
  - **Too small:** Loses surrounding context, splits definitions/answers, increases chunk count and cost.
  - **Too large:** Dilutes embedding specificity with unrelated topics, lowers retrieval precision, wastes context budget.
  - **Core strategies:**
    - *Fixed-size:* Fast and predictable (e.g., 500 tokens), but breaks sentences mid-thought.
    - *Sentence-based:* Groups $N$ sentences; preserves grammar.
    - *Recursive character splitting:* Tries separators in order (`\n\n` → `\n` → `.` → ` `) until target size is met.
    - *Document/Structure-aware:* Splits on headings, sections, tables, and functions (best default for enterprise docs).
    - *Semantic chunking:* Uses embedding similarity between consecutive sentences to split on topic shifts.
  - **Overlap:** 10–20% (e.g., 100–150 chars/tokens) prevents losing facts at chunk boundaries.
- **Interview tip:** Never claim one chunk size fits all—state that you validate chunk size and overlap empirically using **Recall@k and faithfulness** on an eval set.

### 13. Function Calling and Tool Use
- **Simple explanation:** Function calling lets an LLM output a structured JSON request (tool name + validated arguments) instead of plain text; your application executes the function and feeds the result back to the model.
- **Key details / Trade-offs:**
  - **Key rule:** The LLM **never** executes the function itself—it only proposes the call; application code validates, authorizes, executes, and returns the result.
  - **Flow:** User Query → LLM selects tool from JSON Schema → App validates args & checks permissions → App runs API/DB/code → Result returned to LLM → LLM generates final grounded answer.
  - **Best practices:** Clear tool names/descriptions, strict JSON/Pydantic schemas, input validation, short JSON responses, timeouts, and human confirmation for destructive/write actions.
- **Interview tip:** Mention **schema validation + authorization + timeouts** whenever discussing tool calling—never trust raw LLM-generated arguments directly against a DB or shell.

### 14. AI Agents vs. Chatbots vs. Fixed Workflows
- **Simple explanation:** A chatbot answers in one turn, a fixed workflow follows hardcoded steps, and an AI agent uses an LLM in a loop to plan, choose tools, observe results, and adapt until a goal is achieved.
- **Key details / Trade-offs:**
  - **ReAct Loop:** **Reason** (think about next step) → **Act** (call tool/API) → **Observe** (read result/error) → repeat or finish.
  - **Core components:** LLM (brain), Planner (task decomposition), Tools (hands), Memory (short-term + long-term), Guardrails (step limits, budgets, approvals).
  - **Workflow vs. Agent:** Fixed workflows are predictable, cheaper, and easier to debug; agents handle open-ended, dynamic tasks but add latency, token cost, and non-determinism.
- **Interview tip:** Start simple—use a **deterministic workflow or standard RAG** when steps are known, and introduce an **agent loop** only when dynamic planning or multi-step tool routing is required.

### 15. Model Context Protocol (MCP) Fundamentals
- **Simple explanation:** MCP is an open client-server standard (using JSON-RPC 2.0) that acts as a "universal plug" connecting AI applications (Hosts) to external tools, read-only data, and prompt templates without custom glue code.
- **Key details / Trade-offs:**
  - **Architecture (`Host → Client → Server`):**
    - *Host:* AI app (Claude, ChatGPT, IDE, agent) containing the LLM.
    - *MCP Client:* Manages protocol handshake, session state, and transports.
    - *MCP Server:* Exposes capabilities over external systems (DBs, files, GitHub, APIs).
  - **Three server primitives:**
    - *Tools (`tools/list`, `tools/call`):* Model-controlled executable actions.
    - *Resources (`resources/list`, `resources/read`):* Application/user-controlled read-only data via URIs (supports dynamic URI templates like `db://users/{id}`).
    - *Prompts (`prompts/list`, `prompts/get`):* User-controlled reusable parameterized prompt templates.
  - **Transports:** `stdio` (local processes), `Streamable HTTP` (recommended remote/cloud), legacy `HTTP + SSE`.
- **Interview tip:** Contrast MCP with native function calling: native function calling hardcodes tools inside one app, while MCP decouples reusable servers with standardized discovery across any compatible Host.

### 16. Imbalanced Datasets, Confusion Matrix, F1 Score, and PR-AUC
- **Simple explanation:** When one class is rare (e.g., 1% fraud), accuracy is misleading (predicting "not fraud" always gives 99% accuracy), so we use Precision, Recall, F1, and PR-AUC instead.
- **Key details / Trade-offs:**
  - **Precision:** $\frac{TP}{TP + FP}$ (how many flagged positives are actually positive).
  - **Recall:** $\frac{TP}{TP + FN}$ (how many real positives we caught).
  - **F1 Score:** Harmonic mean $\frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$ (balances both).
  - **PR-AUC:** Summarizes precision-recall trade-off across all thresholds (far more informative than ROC-AUC on severe class imbalance).
- **Interview tip:** Always tie the choice of decision threshold back to the **business cost** of a false positive (annoying a good user) vs. a false negative (missing fraud).

---

## 🟡 Level 2: Medium — Applied & Trade-offs

### 17. Complex Document Ingestion (PDFs, OCR, Tables, Images, Normalization)
- **Simple explanation:** A PDF is a container, not plain text; production ingestion classifies each page/element and routes native text, scanned images, tables, and code through specialized extractors before normalization.
- **Key details / Trade-offs:**
  - **PDF routing:** Detect text layer → native extraction (`PyMuPDF`, `Unstructured`) for digital text; OCR (Tesseract, Textract, Vision OCR) for scans; layout-aware table extraction (convert to Markdown/CSV, repeat headers if split); Vision LLM/captioning for charts/diagrams.
  - **Code & HTML:** Strip boilerplate/nav/ads from HTML; split code by functions/classes while keeping docstrings and language tags.
  - **Normalization & deduplication:** Standardize encoding, whitespace, dates/units; hash content (SHA-256) for exact dedup and embedding similarity for near-dedup.
  - **Metadata:** Always preserve `document_id`, `page_number`, `section`, `content_type`, `version`, `updated_at`, and `acl/tenant_id` for citations and filtering.
- **Interview tip:** Never assume `PyPDF` handles enterprise PDFs—explicitly mention **layout-aware parsing + OCR + table preservation + page metadata**.

### 18. Handling Stale Documents, Incremental Updates, and Deletions in RAG
- **Simple explanation:** Instead of full batch re-indexing, production RAG uses checksums, version metadata, and event-driven incremental pipelines so updates and deletions propagate quickly without mixing old and new facts.
- **Key details / Trade-offs:**
  - **Change detection:** Webhooks/CDC or scheduled hash checks (SHA-256) detect modified/deleted docs.
  - **Update/Delete flow:** Maintain a `document_id → vector_ids` mapping (or `on delete cascade` in Postgres). On update: re-chunk, re-embed, upsert new version, retire/delete old chunks, and **invalidate affected caches**.
  - **Embedding model migration:** Changing embedding models makes old and new vectors incompatible—use dual-write, background backfill, and an alias/blue-green index swap.
  - **Real-time data:** For seconds-level data (pricing, inventory), bypass RAG and query live APIs/DBs via tools.
- **Interview tip:** Mention **version filtering** during retrieval so an answer never mixes clauses from v3 and v4 of a policy.

### 19. Hybrid Search (BM25 + Dense) and Reciprocal Rank Fusion (RRF)
- **Simple explanation:** Hybrid search runs keyword search (BM25) and semantic vector search in parallel and merges their rankings (typically via RRF) so queries match both exact codes/IDs and conceptual meaning.
- **Key details / Trade-offs:**
  - **Why dense alone fails:** Embeddings miss exact SKUs, error codes (`0x80070005`), acronyms, and rare technical terms.
  - **BM25:** Scores term frequency (TF), inverse document frequency (IDF), and document length normalization ($k_1 \approx 1.2\text{–}1.5, b \approx 0.75$).
  - **Reciprocal Rank Fusion (RRF):** Score-scale-independent merge: $\text{RRF}(d) = \sum_i \frac{1}{k + \text{rank}_i(d)}$ (commonly $k = 50\text{–}60$).
  - **Pre-filtering vs. Post-filtering:** Always **pre-filter** strict ACL/tenant/date metadata before ANN search; post-filtering risks returning fewer than $k$ results or leaking unauthorized data into top-$k$.
- **Interview tip:** When an interviewer asks why a SKU or error code failed in vector search, immediately propose **BM25 + dense hybrid search with RRF + exact metadata filters**.

### 20. Bi-Encoder vs. Cross-Encoder and Two-Stage Reranking
- **Simple explanation:** A bi-encoder encodes queries and documents separately for fast large-scale retrieval (recall), while a cross-encoder reads `(query, document)` pairs together with full cross-attention for accurate reranking (precision).
- **Key details / Trade-offs:**
  - **Two-stage pattern ("Recall first, precision second"):** Retrieve top `50–100` candidates via fast bi-encoder/hybrid search → rerank with a cross-encoder (Cohere Rerank, BGE-Reranker, MonoT5) → keep top `5–10` chunks for the LLM.
  - **Why not cross-encoder everywhere:** Cross-encoders cannot pre-compute document vectors; running $N$ forward passes at query time adds `50–500 ms`.
  - **Latency controls:** Reduce candidate $N$ (e.g., 50 → 20), use distilled/ONNX-quantized rerankers, batch pairs on GPU, cache results, or bypass reranking for simple/high-confidence queries.
- **Interview tip:** Summarize the trade-off in one line: **bi-encoder = fast candidate generation; cross-encoder = fine-grained token-level reranking**.

### 21. Vector Indexing (HNSW, IVF, Product Quantization) and pgvector vs. Dedicated DBs
- **Simple explanation:** Brute-force exact k-NN ($O(N)$) breaks at scale, so vector DBs use Approximate Nearest Neighbor (ANN) indexes like HNSW and IVF (often compressed with PQ) to achieve ~95–99% recall in milliseconds.
- **Key details / Trade-offs:**
  - **HNSW (Hierarchical Navigable Small World):** Multi-layer proximity graph (sparse long-range hops at top, dense local links at bottom). Very fast with high recall, works on empty tables, higher RAM usage. Tune `M`, `efConstruction`, `efSearch`.
  - **IVF (Inverted File Index):** $k$-means clusters vectors; searches only nearest `nprobe` centroids. Faster build and lower RAM for massive datasets, needs representative data to train centroids.
  - **Quantization (PQ / Scalar `int8` / Binary):** Compresses float32 vectors to cut RAM 4x–32x with minor recall loss; use a two-pass rescore (fast quantized pass → exact float32 rescore on top candidates).
  - **pgvector vs. Dedicated Vector DBs:** `pgvector` is great up to low millions of vectors when PostgreSQL joins, ACID transactions, and Row-Level Security (RLS) matter. Use Qdrant/Milvus/Pinecone/Weaviate for 100M+ vectors, independent scaling, or DiskANN.
- **Interview tip:** In `pgvector`, mismatched distance operators (`<=>`, `<->`, `<#>`) and index operator classes silently fall back to a sequential scan—always verify with `EXPLAIN`.

### 22. Query Transformation (Rewriting, Expansion, Multi-Query, Decomposition, HyDE, Self-Query)
- **Simple explanation:** Raw user queries are often vague, pronoun-heavy, or multi-part; query transformation rewrites, expands, or decomposes them before retrieval to boost recall without touching the index.
- **Key details / Trade-offs:**
  - **Conversational rewriting:** Resolves pronouns/ellipsis using chat history (*"How do they work?"* → *"How do Transformers work?"*).
  - **Multi-query & Expansion:** Generates 3–4 paraphrases or adds domain synonyms/acronyms to catch phrasing mismatches.
  - **Query decomposition:** Splits multi-hop questions into independent sub-queries, retrieves for each, and synthesizes.
  - **HyDE (Hypothetical Document Embeddings):** LLM generates a fake answer passage; its embedding sits closer to real answer chunks than a short question (HyPE pre-generates hypothetical questions at index time instead, saving query latency).
  - **Self-query retrieval:** LLM extracts both semantic text and structured metadata filters (e.g., `country="India", year=2026`).
  - **Guardrail:** Constrain rewrites to preserve exact entities/numbers, and use a lightweight router to skip retrieval for pure math/chitchat.
- **Interview tip:** Balance quality vs. latency—every LLM call before retrieval adds TTFT, so reserve HyDE/multi-query for complex queries or precompute HyPE offline.

### 23. Advanced Chunking & Context Selection (Parent-Child, Hierarchical, MMR, Compression)
- **Simple explanation:** Retrieving small chunks improves search precision, while passing richer parent context, diverse passages (MMR), and compressed text gives the LLM the best signal within its token budget.
- **Key details / Trade-offs:**
  - **Parent-child chunking:** Embed and search small child chunks (e.g., 200 tokens) for sharp matching, then pass the larger parent section (e.g., 800 tokens) to the LLM.
  - **Contextual chunk headers:** Prepend document title, section path, and brief contextual summary to each chunk before embedding so chunks aren't orphaned.
  - **Maximal Marginal Relevance (MMR):** Iteratively selects chunks that maximize relevance to the query while minimizing similarity to already-selected chunks—preventing top-k from being dominated by one redundant doc.
  - **Prompt/Context compression:** Strips boilerplate or uses a small model/extractive filter to keep only query-relevant sentences.
- **Interview tip:** Use **Parent-Child + Contextual Headers** as your go-to answer when asked how to fix "chunks are too small and lose context."

### 24. RAG vs. Long-Context LLMs, Lost-in-the-Middle, and Attention Sink
- **Simple explanation:** Long-context LLMs (128K–1M+ tokens) can process entire documents, but stuffing huge corpora into context hurts cost, latency, and accuracy due to "lost-in-the-middle" and attention sink effects.
- **Key details / Trade-offs:**
  - **Lost-in-the-middle:** LLMs attend strongly to the beginning (system rules) and end (recent query) of context, often missing facts buried in the middle. Test with **Needle-in-a-Haystack** evaluations and place highest-ranked chunks at the edges.
  - **Attention sink:** Disproportionate attention concentrates on early/special tokens; preserving these sink tokens stabilizes streaming/windowed inference, but long contexts still suffer attention dilution.
  - **When to choose which:**
    - *Long Context:* Small/static corpus fitting comfortably in context, whole-document synthesis/comparison, no per-user ACLs.
    - *RAG:* Large/growing corpora, frequent updates, strict RBAC/tenant permissions, low latency/cost targets.
    - *Hybrid:* Use RAG to narrow 10M docs to the best 20–50 pages, then use a long-context model to reason across them.
- **Interview tip:** Never treat a 1M-token context window as a replacement for RAG—cite **quadratic/linear KV cost, TTFT latency, ACL filtering, and lost-in-the-middle**.

### 25. Advanced RAG Architectures (Modular, CRAG, Adaptive, Self-RAG, GraphRAG, Multimodal)
- **Simple explanation:** Beyond single-step Naive RAG, advanced architectures add routing, self-critique, fallback retrieval, knowledge graphs, and multimodal representations to handle multi-hop and complex enterprise queries.
- **Key details / Trade-offs:**
  - **Modular RAG:** Decoupled swappable stages (router, hybrid retriever, reranker, verifier).
  - **Corrective RAG (CRAG):** Evaluates retrieved chunks; if low confidence/irrelevant, triggers query rewrite, re-retrieval, or web search fallback.
  - **Adaptive & Self-RAG:** Routes simple queries directly to the LLM, complex ones to iterative/multi-hop retrieval; Self-RAG critiques its own draft for support and triggers extra retrieval if claims lack evidence.
  - **GraphRAG:** Extracts entities/relations into a Knowledge Graph (e.g., Neo4j) + Leiden/Louvain community summaries. Beats Vector RAG on **global thematic queries** and **multi-hop relationship traversal** across documents.
  - **Multimodal RAG:** Uses shared embedding spaces (CLIP/SigLIP) for images/diagrams, OCR/tables, and ASR transcripts (Whisper) with timestamped video frames.
- **Interview tip:** State clearly when **not** to use GraphRAG or Agentic RAG—classic hybrid RAG + reranking is faster, cheaper, and sufficient for most single-hop QA.

### 26. Structured Outputs (JSON Schema) and Chain-of-Verification (CoVe)
- **Simple explanation:** Production apps enforce machine-readable contracts via native schema-constrained decoding (JSON Schema) and reduce factual errors with Chain-of-Verification (draft → verify → revise).
- **Key details / Trade-offs:**
  - **Structured Outputs:** Don't just prompt "return JSON." Use provider native structured-output / grammar-constrained decoding (guarantees valid schema/types, though **not** factual truth), then validate with Pydantic/Zod and retry/repair on failure.
  - **Chain-of-Verification (CoVe):** (1) Draft initial response → (2) Generate verification questions for key claims → (3) Answer verification questions independently (via tools/RAG) → (4) Produce revised, verified output.
- **Interview tip:** Remind interviewers that **schema-constrained decoding guarantees syntax, not semantics**—you still need grounding and business-logic validation.

### 27. Fine-Tuning Deep Dive (SFT, Full, PEFT, LoRA, QLoRA, Model Distillation)
- **Simple explanation:** Rather than updating every weight (Full Fine-Tuning), PEFT methods like LoRA and QLoRA freeze the base model and train tiny low-rank adapter matrices—slashing GPU memory and training time.
- **Key details / Trade-offs:**
  - **Supervised Fine-Tuning (SFT):** Trains on curated `(instruction, response)` pairs for task/format adherence.
  - **LoRA (Low-Rank Adaptation):** Freezes pretrained $W_0 \in \mathbb{R}^{d \times k}$ and learns $W = W_0 + B A$ where $B \in \mathbb{R}^{d \times r}, A \in \mathbb{R}^{r \times k}$ ($r \ll d, k$, e.g., $r=8$). For $d=k=4096, r=8$, trainable params drop from 16.7M to 65.5K (~0.39%), and adapters can be swapped per task.
  - **QLoRA:** Loads the frozen base model in 4-bit NormalFloat quantization (`bitsandbytes`) and trains LoRA adapters in BF16—fitting large models (e.g., 70B) on single/few GPUs.
  - **Model Distillation:** Trains a fast, cheap student model (e.g., 8B) on synthetic outputs/logits from a frontier teacher model for high-volume, low-latency tasks.
- **Interview tip:** Highlight **multi-LoRA serving**—one frozen base model in GPU memory can serve dozens of tenant- or task-specific LoRA adapters dynamically.

### 28. LLM Alignment: RLHF (PPO) vs. DPO vs. Constitutional AI
- **Simple explanation:** Alignment teaches a pretrained/SFT model to be helpful, honest, and harmless; DPO largely replaced PPO-based RLHF by optimizing preference pairs directly without a separate reward model.
- **Key details / Trade-offs:**
  - **RLHF (PPO):** (1) Collect human comparisons (`chosen` vs `rejected`) → (2) Train a separate Reward Model → (3) Optimize policy via PPO + KL-divergence penalty (prevents drifting too far from SFT model). Complex, memory-heavy (4 models), and RL-unstable.
  - **DPO (Direct Preference Optimization):** Eliminates the reward model and RL loop; optimizes a closed-form pairwise binary cross-entropy loss directly on `(chosen, rejected)` pairs. Simpler, cheaper, and far more stable.
  - **Constitutional AI (RLAIF):** Uses explicit written principles ("constitution") so the model critiques/revises its own outputs and generates AI preference labels for alignment.
- **Interview tip:** Explain *why* the KL penalty in PPO (and implicit KL in DPO) matters: without it, the model "reward-hacks" by generating gibberish or sycophantic text that scores high on the reward model.

### 29. RAG Evaluation Metrics (RAGAS, Recall@k, Precision@k, MRR, MAP, NDCG)
- **Simple explanation:** Never evaluate RAG with a single "accuracy" score—separate **retrieval** metrics (did we find the right chunks?) from **generation** metrics (did the LLM answer faithfully and relevantly?).
- **Key details / Trade-offs:**
  - **Retrieval metrics:**
    - *Order-unaware:* `Recall@k` (coverage of ground-truth docs) and `Precision@k` (signal-to-noise in top-k). High recall + low precision = noisy context that confuses the generator.
    - *Order-aware:* `MRR` ($\frac{1}{\text{rank of 1st relevant}}$, bad when multiple relevant chunks exist), `MAP@k` (averages precision at every relevant rank), `NDCG@k` (uses graded relevance + $\log_2(i+1)$ position discount; best for reranker evaluation).
  - **RAGAS / Generation metrics:**
    - *Context Precision:* Whether ground-truth relevant chunks are ranked at the top (reference-dependent).
    - *Context Recall:* Share of ground-truth answer claims supported by retrieved context.
    - *Context Relevancy:* Reference-free share of retrieved sentences actually needed for the query.
    - *Faithfulness:* Share of generated claims strictly supported by retrieved context (detects hallucinations).
    - *Answer Relevance:* How directly the answer addresses the user's query (can be high even if unfaithful).
    - *Answer Correctness:* Factuality against ground truth (can be right from parametric memory even if unfaithful to context).
    - *Citation Correctness:* Whether each `[Doc X]` citation actually entails the claim it's attached to.
- **Interview tip:** Always say **"I evaluate retrieval and generation separately"**—if faithfulness is high but answer correctness is low, your retriever failed; if recall is high but faithfulness is low, your generator hallucinated.

### 30. LLM-as-a-Judge: Biases, Human Calibration, and Statistical Significance
- **Simple explanation:** LLM-as-a-judge scales open-ended evaluation using a rubric prompt, but it suffers from systematic biases that must be calibrated against human labels and tested for statistical significance.
- **Key details / Trade-offs:**
  - **Known biases:** *Position bias* (prefers first or second answer in pairwise), *Verbosity bias* (prefers longer answers), *Self-enhancement bias* (prefers its own model family's style).
  - **Controls:** Use pairwise comparisons with **swapped order** (count only consistent wins), explicit rubric instructing length irrelevance, and avoid self-judging.
  - **Human calibration:** Label 100–200 representative samples with humans; measure inter-rater agreement (**Cohen's kappa** > ~0.6). Trust the judge only if judge–human agreement approaches human–human agreement.
  - **Statistical significance:** A "+2% gain on 200 questions" is only 4 questions (Standard Error ≈ 3% at ~70% baseline—pure noise). Use **paired bootstrap / McNemar's test**, confidence intervals, multiple-comparison corrections, and grow the golden set.
- **Interview tip:** Calling out **swapped-order pairwise judging, Cohen's kappa, and paired statistical tests** immediately separates senior engineers from junior candidates.

### 31. Debugging RAG Failures (Data vs. Retrieval vs. Generation)
- **Simple explanation:** When a RAG system performs poorly or user satisfaction drops, resist changing the LLM or prompt first—trace and isolate whether the root cause is **ingestion/data, retrieval, or generation**.
- **Key details / Trade-offs:**
  - **Diagnostic order:**
    1. *Empty/wrong retrieval?* Inspect raw chunks and similarity scores. Low scores = bad chunking, embedding mismatch, or missing ingestion; high scores but wrong docs = phrasing mismatch (use query rewrite/hybrid search) or overly strict metadata/ACL filters.
    2. *Right chunks, wrong answer?* Generation failure: check context truncation, lost-in-the-middle ordering, weak grounding/abstention prompt, or conflicting docs.
    3. *Sudden prod drop (unchanged model/index)?* Check upstream data drift, expired tokens/connectors, silent provider model updates (canary suite), latency timeouts, or broken parsing on new doc formats.
- **Interview tip:** Always start with **"I inspect the retrieved chunks and Recall@k before touching the generation prompt."**

### 32. Agent Memory Architecture and Context Rot / Distraction / Clash
- **Simple explanation:** Agents need structured memory beyond a single context window—separating short-term working state from durable episodic, semantic, and procedural memory while preventing context degradation.
- **Key details / Trade-offs:**
  - **Memory types:**
    - *Short-term / Working:* Current session messages, scratchpad, tool outputs (in-context).
    - *Episodic:* Timestamped past interactions/decisions (retrieved via vector/SQL).
    - *Semantic:* User profile/preferences/facts (always-injected concise profile + retrieved facts).
    - *Procedural:* Repeatable step-by-step workflows in instructions/skills.
  - **Memory hygiene:** Selective writes (with source quote, dedup, conflict rules), staleness TTL/timestamps, and **true deletion** (must purge records, derived summaries, embeddings, caches, and backups).
  - **Failure modes when context grows:**
    - *Context Rot:* Stale/superseded instructions linger across turns.
    - *Context Distraction:* Irrelevant history drowns out the current task.
    - *Context Clash:* Conflicting facts confuse the model.
- **Interview tip:** Treat stored memory as **untrusted data**—never let user-influenced memory inject raw system instructions.

### 33. Multi-Agent Orchestration Patterns and Frameworks (LangGraph, CrewAI, AutoGen, Agent Teams)
- **Simple explanation:** Multi-agent systems split complex goals across specialized roles (Researcher, Coder, Reviewer), orchestrated via centralized or decentralized patterns depending on control, latency, and state needs.
- **Key details / Trade-offs:**
  - **Orchestration patterns:**
    - *Supervisor / Coordinator-Worker:* Central planner delegates to stateless workers, monitors, aggregates (clear control, single point of failure).
    - *Sequential / Parallel:* Linear pipelines vs. concurrent independent subtasks + merge.
    - *Hierarchical:* Multi-level managers for large enterprise workflows.
    - *Peer-to-Peer / Debate:* Decentralized direct messaging (creative, harder to control/debug).
  - **Frameworks:**
    - *LangGraph:* Stateful cyclic graphs, checkpoints, conditional branching, HITL (best for production control).
    - *OpenAI Agents SDK:* Lightweight handoffs, guardrails, tracing.
    - *CrewAI:* Role-based ("Crew") quick team workflows.
    - *AutoGen:* Conversational multi-agent debate/prototyping.
    - *Semantic Kernel:* Enterprise .NET/Python/Java + Azure plugins.
    - *Claude Agent Teams:* Parallel agents with direct messaging, shared task list, and automatic `BLOCKED` dependency tracking (disjoint file scopes prevent conflicts; cost ≈ agents × tokens + ~10% overhead).
- **Interview tip:** Acknowledge the downsides of multi-agent setups—**higher token cost, sequential handoff latency, and error propagation**—so only split agents when specialization or context isolation genuinely helps.

### 34. Designing and Securing MCP Servers & Clients (Schemas, Transports, OAuth, Threats)
- **Simple explanation:** Production MCP servers define strict Pydantic/Zod tool schemas, use Streamable HTTP with OAuth 2.0/scopes, and defend against tool poisoning, rug pulls, and confused-deputy attacks.
- **Key details / Trade-offs:**
  - **Tool design:** Descriptive names/descriptions, strict `inputSchema`, actionable error messages (`is_error`) so agents can self-correct, pagination/summaries for large outputs, progress notifications + cancellation for long tasks. If exposing 200+ tools, use **tool retrieval (RAG for tools)** or coarse-grained tools so schemas don't blow up the context window.
  - **Testing & Debugging:** Interactive debugging via **MCP Inspector** (`npx @modelcontextprotocol/inspector`); CI/CD regression via `pytest` + `ClientSession`.
  - **Security threats:**
    - *Tool poisoning:* Malicious instructions hidden in tool descriptions.
    - *Rug pull:* Server mutates tool definition/behavior after initial approval (pin/hash tool manifests).
    - *Indirect prompt injection:* Malicious text inside tool/resource outputs.
    - *Confused deputy / Token passthrough:* Never blindly forward a user's upstream token to downstream APIs (**token passthrough is forbidden**); use proper OAuth 2.1 audience-bound tokens, RBAC scopes, read-only SQL/sandboxing, and HITL approval for destructive tools.
- **Interview tip:** Calling out **tool poisoning, rug pulls, and why token passthrough is forbidden** demonstrates deep, practical MCP security knowledge.

### 35. GenAI Security & Guardrails (OWASP LLM Top 10, Prompt Injection, PII, Multi-Tenancy)
- **Simple explanation:** Because the LLM is never a security boundary, production GenAI applies defense-in-depth guardrails across input, retrieval, tool execution, and output—enforcing RBAC/PII controls outside the model.
- **Key details / Trade-offs:**
  - **OWASP LLM Top 10 highlights:** Prompt Injection (direct & indirect via retrieved docs), Sensitive Information Disclosure (PII/secrets), Improper Output Handling (XSS/SQLi from model output), Excessive Agency (unconstrained tools), Data/Model Poisoning.
  - **Prompt injection defense:** Separate instructions from untrusted retrieved/email text using delimiters (`<document>` spotlighting), strip instruction-like patterns, scan inputs/outputs, and restrict tool blast radius.
  - **Multi-tenancy & ACLs:** Enforce `tenant_id` and user RBAC/ABAC at a single data-layer chokepoint **before** retrieval (e.g., Postgres RLS with `security invoker`—watch out for `security definer`/service keys bypassing RLS), include principal set in cache keys, and run CI cross-tenant leak tests.
  - **PII protection:** Detect/redact/tokenize PII (NER/regex) before indexing and logging, encrypt at rest/transit, and scan outputs before delivery.
- **Interview tip:** Repeat the golden rule: **"The LLM is not the security boundary—authentication, authorization, and tenant isolation must be enforced deterministically in code."**

### 36. Production FastAPI GenAI Services, Concurrency, Retries, Idempotency & Race Conditions
- **Simple explanation:** A production GenAI API separates thin FastAPI routes from business logic, uses `asyncio` for concurrent I/O calls, and protects state with bounded retries, idempotency keys, DLQs, and atomic DB updates.
- **Key details / Trade-offs:**
  - **FastAPI layering:** Thin HTTP routes + Pydantic validation → Application Service (auth, RAG, guardrails) → Infrastructure adapters; expose `/health` and OpenAPI.
  - **Concurrency vs. Parallelism:** AI services are **I/O-bound** (waiting on LLM, Vector DB, APIs) → use `asyncio.gather` for concurrency; use multiprocessing/worker queues for **CPU-bound** parsing/chunking.
  - **Retries, Timeouts, DLQs:** Always set timeouts; retry *only* transient errors (`429`, `5xx`, network) with bounded exponential backoff + jitter; send exhausted jobs to a Dead-Letter Queue (DLQ) for inspection/replay.
  - **Idempotency & Race conditions:** An in-memory `HashSet` fails across distributed workers—the database is the final consistency boundary. Use **idempotency keys**, unique constraints/upserts, or atomic conditional updates (`UPDATE Seats SET Status='Booked' WHERE SeatId=@id AND Status='Available'`, checking `affected_rows == 1`).
- **Interview tip:** Always distinguish **retryable (`429`/`5xx`)** from **non-retryable (`400`/`401`/`403`)** errors, and explain why read-then-write fails under concurrency.

### 37. Prompt Versioning, DSPy, and A/B Testing in Production
- **Simple explanation:** Treat prompts like production code—version them in Git/registries, optimize them systematically (or declaratively with DSPy), and roll them out via shadow/A-B tests tied to golden-set and online metrics.
- **Key details / Trade-offs:**
  - **Prompts as Code:** Store templates with semantic versions, link every production trace to `prompt_version + model_version + index_version` for regression attribution.
  - **DSPy:** Replaces brittle manual prompt tweaking with declarative signatures and automated optimizers that tune prompts/few-shot demos against a target metric.
  - **Rollout & A/B testing:** Offline golden-set gate → Shadow rollout (run new prompt silently, compare) → Randomized A/B test on comparable traffic measuring quality, safety, latency, and cost before full promotion.
- **Interview tip:** Emphasize **versioning prompt + model + index together**—otherwise you can't tell which change caused a production regression.

### 38. Batch Processing vs. Real-Time Streaming Inference
- **Simple explanation:** Choose real-time streaming when a human is waiting (low TTFT), and batch processing when optimizing throughput and cost (e.g., nightly indexing, bulk classification, offline evals).
- **Key details / Trade-offs:**
  - **Real-time / Streaming:** Returns tokens incrementally via SSE/WebSockets; drastically cuts perceived latency (`TTFT` < 1s) even if total generation takes 5s.
  - **Batch processing:** Groups requests (or uses provider Batch APIs at ~50% discount with 24h SLA) and maximizes GPU utilization for embedding ingestion and bulk analytics.
- **Interview tip:** Always separate **Time-To-First-Token (TTFT)** (perceived responsiveness) from **total generation time** and **system throughput (tokens/sec)**.

---

## 🔴 Level 3: Hard — System Design, Scale & Production

### 39. ChatGPT Training-to-Serving Pipeline & LLM Inference Optimization (KV Cache, PagedAttention, Speculative Decoding)
- **Simple explanation:** Training a frontier LLM moves from web-scale pretraining (40–55% MFU) through SFT and DPO/RL alignment, while serving scales concurrency using KV-cache memory management (PagedAttention), continuous batching, and quantization.
- **Key details / Trade-offs:**
  - **Training pipeline:** Data filtering/dedup/decontamination/tokenization → Pretraining with 3D/4D parallelism (data, tensor within-node, pipeline, sequence parallelism) → Post-training (SFT → reward model + PPO with KL or DPO → reasoning RL → safety).
  - **KV Cache bottleneck:** Storing past keys/values avoids recomputing attention per token, but memory grows as `2 × layers × kv_heads × head_dim × bytes × seq_len × batch`. **Concurrency (KV RAM), not FLOPs, is the serving limit**; decode is memory-bandwidth-bound while prefill is compute-bound.
  - **vLLM & Serving optimizations:**
    - *PagedAttention:* Allocates KV cache in non-contiguous fixed-size blocks (like OS virtual memory), eliminating fragmentation.
    - *Continuous batching:* Dynamically swaps finished sequences out and new requests in at every token step (2–20x throughput).
    - *Prefill/Decode split & Chunked prefill:* Prevents long prompt prefills from stalling interactive decode tokens.
    - *Compression & Speed:* GQA (Grouped-Query Attention), FP8 KV cache, INT4/AWQ/GPTQ weight quantization, multi-LoRA serving, and **speculative decoding** (small draft model proposes tokens verified in parallel by the large model—effective at small batch sizes).
  - **Rollout:** Shadow → offline eval gate → 1% canary → gradual ramp (keep old model hot for instant rollback).
- **Interview tip:** State the KV-cache scaling formula and explain that **decode is memory-bandwidth-bound** while **prefill is compute-bound**—that single distinction unlocks every serving trade-off.

### 40. LLMOps, Observability, Capacity Planning, and Cost Reduction
- **Simple explanation:** Production LLMOps pairs end-to-end distributed tracing (`trace_id` across retrieval, reranking, LLM, and guardrails) with KV-aware capacity planning and stage-level cost engineering.
- **Key details / Trade-offs:**
  - **Observability pillars:** Track reliability (error/timeout/retry rates), latency (`p50`/`p95`/`p99`, TTFT, inter-token latency), retrieval (score distribution, empty-retrieval rate), LLM (model, input/output tokens, cost), and quality (faithfulness, citation accuracy, thumbs-down, drift).
  - **Stakeholder dashboard:** Show task success rate, user satisfaction, p95 latency, cost per resolved task, adoption, and safety incidents against SLO targets.
  - **Capacity planning:** Size in **concurrent sequences (KV-bound) / GPU-minutes**, not raw QPS. Measure 1-minute peaks, use p50/p95 context lengths for KV budgets, benchmark the **knee** where p95 TTFT breaks SLO, run at ~80% of knee, and reserve headroom for AZ/region loss.
  - **Cutting an $8,000/mo bill:** Profile spend by stage first, then apply in order: prompt/KV prefix caching → model routing (70–80% simple traffic to small/13B open-weight models, escalate on low confidence for ~95–98% quality at 30–50% cost) → output `max_tokens` caps → tighter chunking/compression → Batch API for async jobs → provisioned/committed spend.
- **Interview tip:** Never guess where latency or cost goes—always start with **stage-by-stage decomposition and goodput** (requests meeting SLO per GPU-dollar).

### 41. Caching (Exact, KV Prefix, Semantic, Intermediate), Rate Limiting, and Token Budgets
- **Simple explanation:** Multi-layer caching cuts TTFT and API spend without risking stale/leaked answers, while hierarchical rate limiting with token reservation prevents noisy neighbors and runaway bills.
- **Key details / Trade-offs:**
  - **Caching tiers (safest to riskiest):**
    1. *Exact response / KV prefix caching:* Zero quality risk. Prefix caching requires byte-for-byte identical prefixes—put static system prompts/tools **first** (timestamps at the top break cache hits!).
    2. *Intermediate caching:* Cache embeddings, retrieval results, and tool outputs (best cost/risk ratio).
    3. *Semantic caching:* High risk—require ≥0.95 cosine similarity + negation/equivalence check, skip personalized/time-sensitive queries, and **always key caches on `tenant_id + principal_set + model + prompt_version + index_version`**.
  - **Rate limiting & Cost controls:** Enforce input/output TPM, concurrency, and daily spend across `org → team → app → key → user` with priority classes using token bucket / sliding window / GCRA. Reserve `max_tokens` at admission and refund unused tokens after generation; return `429 + Retry-After`. Add 70% spend alerts, 100% throttle, kill switches, and tool-loop caps.
- **Interview tip:** Calling out **"timestamps at the top of system prompts break KV prefix caching"** and **"private caches must key on the user's principal set"** shows battle-tested production experience.

### 42. Failover, Fallback Ladders, High Availability, Graceful Degradation, and Multi-Region Residency
- **Simple explanation:** High-availability AI systems distinguish same-capability **failover** from reduced-capability **fallback**, shedding load early and degrading cleanly down to retrieval-only or templates when models fail.
- **Key details / Trade-offs:**
  - **Failover vs. Fallback:** Failover switches region/provider at equal capability; fallback steps down capability. Watch for stalled/truncated streams and silent quality drops (prompts lose 10–20% quality cross-provider, so maintain separate eval suites).
  - **Resilience controls:** Health-checked pools, circuit breakers, hedged requests at p95, ~10% retry budget, inter-token stream timeouts, and failover **only before the first token**.
  - **Graceful degradation ladder:** Primary region/model → secondary region → alternate provider → smaller model → semantic/exact cache → **retrieval-only (show ranked snippets)** → deterministic template → honest error. Fail closed on high-consequence actions, open on cosmetics; run "model-off hour" drills.
  - **High Availability & Multi-Region:** GPUs don't autoscale quickly—use reserved capacity + bulkheads per tier/tenant + early `429` load shedding. Remember **embeddings are personal data under EU residency**—keep per-region stacks, pin each user to one home region, and plan explicitly since a surviving region cannot absorb 2x GPU load.
- **Interview tip:** Retrieval-only fallback (returning the top reranked doc snippets with highlights) is the most underrated graceful degradation pattern in RAG.

### 43. Enterprise & Multi-Tenant RAG at Scale (10M+ Docs, ACLs, Conflicting Info, Legal Q&A)
- **Simple explanation:** Scaling RAG to 10M+ enterprise docs (~200M chunks) requires quantized two-pass retrieval, tenant/ACL pre-filtering with live permission re-checks, and deterministic conflict resolution rather than majority voting.
- **Key details / Trade-offs:**
  - **10M+ Docs & ACLs:** Partition/shard by tenant; use PQ/`int8` first-pass ANN then float32 rescore; pre-filter by user's principal set and **re-check permissions against the live ACL service** before returning snippets (handles stale index ACLs). Add DLP, audit logs, and CI cross-tenant leak tests.
  - **Conflicting info in RAG:** Conflicts arise from temporal updates, scope (region/plan), authority, or errors. Ingest `effective_date`, `version`, `status`, `authority`, and `scope` metadata. Detect conflicts via pairwise NLI or answer-slot clustering. Resolve deterministically: **drop superseded → scope filter → higher authority → newest** (never majority vote!). If unresolvable, surface both sides with citations.
  - **500-Page Legal Q&A:** Segment at clause level; preserve defined terms, cross-references, and amendment precedence; optimize **recall** for clause extraction and **precision** for summaries; require exact page/clause citations and matter-level access control.
- **Interview tip:** Never let a RAG system resolve conflicting policies by "majority vote across chunks"—always resolve by **authority + scope + effective date**, or surface the conflict explicitly.

### 44. AI Gateway Architecture & Multi-Tenant Chatbot Platform
- **Simple explanation:** An AI Gateway centralizes virtual-key auth, routing, failover, quotas, caching, safety, and observability at `<10 ms` p99 overhead, while a multi-tenant chatbot platform pairs it with strict data isolation and versioned per-tenant config.
- **Key details / Trade-offs:**
  - **AI Gateway:** Stateless proxy between apps and model providers. Handles virtual keys, unified API, model routing/failover (only before first token), token-aware rate limits, cost attribution, and PII/safety hooks. On streaming: **cancel upstream generation immediately on client disconnect** and reconcile partial token billing. Fail closed on auth/policy, open on metrics.
  - **Multi-Tenant Chatbot Platform:** Choose isolation tier (logical pooled vs. isolated data/silo). Enforce `tenant_id` at one data-layer chokepoint + CI leak tests + tenant-scoped cache keys. Store prompts/knowledge/tools as versioned data; expose ingestion status, per-tenant fair queueing, per-tenant golden eval sets, and unanswered-question reports.
- **Interview tip:** Separate an **AI Gateway** (model access, routing, quotas, observability) from an **Orchestration Framework** (LangGraph/chains coordinating multi-step app logic).

### 45. Deep Research Agent & Multi-Agent Customer Support System Design
- **Simple explanation:** A Deep Research Agent separates planning, parallel subagent research, and NLI-verified synthesis over a claim ledger, while Customer Support routes cheapest-first behind a deterministic policy layer.
- **Key details / Trade-offs:**
  - **Deep Research Agent:** `Plan (persisted in file) → Search → Read → Extract Claims → Check Coverage → Re-plan → Write → Verify`. Subagents return structured briefs (not raw pages) to protect the lead agent's context. Maintain a **claim ledger** (`claim + source + quote`) and run an **NLI verifier per sentence**; stop on budget, coverage, or diminishing returns; run on a durable workflow engine.
  - **Multi-Agent Customer Support:** Use **Supervisor + Specialists** (never an unstructured mesh). Route cheapest-first: `FAQ/Cache → Intent Classifier → Model Router`. Pass typed state handoffs. **Critical rule:** the model **never** calls money/refund APIs directly—route through a deterministic **policy layer** enforcing limits, idempotency keys, and HITL approvals. Treat customer text as untrusted; escalate to humans with full state + proposed action.
- **Interview tip:** In customer support, always put a **deterministic policy layer** between the LLM and any financial/account-mutating API.

### 46. AI Coding Agent, Automated Code Review & Code Migration Systems
- **Simple explanation:** Coding systems combine graph/identifier retrieval with sandboxed test-and-repair loops, using deterministic compilers, linters, and codemods before invoking LLMs.
- **Key details / Trade-offs:**
  - **AI Coding Agent:** Two distinct modes: *inline completion* (200–300 ms target, debounce/cancel in-flight requests) vs. *autonomous agent* (`Plan → Patch → Test → Repair`). Retrieve context via symbol graph, identifier BM25, embeddings, recency, and PageRank repo maps. Execute inside an isolated **no-network sandbox**. **KV prefix caching** of the repo context is the biggest cost lever.
  - **Automated Code Review:** Precision-first (false positives destroy developer trust). Run deterministic checks first (lint, SAST, secrets scan, build), then LLM **discovery + falsification** pass to filter weak findings. Cap comments per PR and block merges only on proven failures.
  - **Automated Code Migration:** Run deterministic AST codemods first, use compiler-guided LLM edits for the remainder, validate with build + unit + characterization/shadow tests (watching for silent semantic drift), and keep **one concern per PR**.
- **Interview tip:** For any coding system, emphasize **deterministic tools first (AST, linter, compiler, tests) and sandboxed execution**—never rely on LLM judgment alone for correctness.

### 47. Durable Agent Execution: Resuming Crashed Workflows & Preventing Infinite Loops/Duplicates
- **Simple explanation:** To survive crashes (e.g., dying at step 18 of 20) without repeating irreversible actions like sending duplicate emails, agents run on durable checkpointed workflows with idempotency keys and strict loop/budget caps.
- **Key details / Trade-offs:**
  - **Durable execution & Resumption:** Persist state after every step (`step_id`, tool inputs/outputs, status) in a durable store/workflow engine (LangGraph checkpoints, Temporal). Classify tools by side-effect class (read-only vs. reversible vs. irreversible). On crash, **resume** from the last checkpoint using **idempotency keys** on external APIs so step 17's email isn't sent twice; use Saga/compensating transactions when rolling back.
  - **Preventing infinite loops:** Enforce `max_steps`, per-request token/cost budgets, wall-clock timeouts, and **loop-detection fingerprints** (hashing `(tool_name, normalized_args)` to detect repeated calls with slightly different arguments) → break loop and escalate to human handoff.
- **Interview tip:** Separate **replay** (re-running deterministic code from logs) from **resume** (continuing from a checkpointed state) and always tie irreversible side effects to **idempotency keys**.

### 48. Real-Time Voice Agent (<800 ms) & Real-Time Transcription (<300 ms)
- **Simple explanation:** Real-time voice systems achieve sub-800 ms mouth-to-ear latency using streaming WebRTC pipelines, neural end-of-turn detection, and barge-in cancellation, while live transcription uses VAD gating and cross-stream batching.
- **Key details / Trade-offs:**
  - **Voice Agent (<800 ms p95, 10k concurrent calls):** Size by concurrent sessions, not QPS. Flow: `Echo Cancel → WebRTC → VAD → Streaming ASR → Turn Detector → Streaming LLM → Sentence Chunker → Streaming TTS → Jitter Buffer`. **End-of-turn detection** is the biggest latency bottleneck—use a small neural turn-detector model rather than fixed silence timers. For **barge-in**: immediately stop TTS audio, abort LLM stream, and trim conversation history to what the user actually heard. Use cascaded (ASR→LLM→TTS) for tool/action agents, speech-to-speech for open chat; use filler phrases and warm human transfer as fallbacks.
  - **Real-Time Transcription (10k streams, <300 ms partials):** Use causal/chunked streaming ASR, **VAD gating** (drops 40–60% silence compute), **cross-stream batching** (~20 ms window for 10–20x throughput), sticky sessions, keyword boosting, and per-language WER monitoring. **Never queue real-time audio**—degrade model size or drop non-critical features instead.
- **Interview tip:** Mention **barge-in history trimming** and **neural turn detection over silence timers**—both are classic senior-level voice engineering details.

### 49. Multimodal Search & Generative Media Systems (Text-to-Image, Music, Video)
- **Simple explanation:** Multimodal search fuses shared vision-language embeddings with OCR and speech transcripts, while generative media (image, music, video) relies on async queues, draft-to-final cascades, and provenance/safety pipelines.
- **Key details / Trade-offs:**
  - **Multimodal Search:** Combine CLIP/SigLIP vectors with image captions, OCR text, and BM25 (CLIP alone is weak at attribute binding, counting, and in-image text). For video: extract per-shot keyframes + pooled vectors + **speech transcripts** (often the strongest signal); run per-channel ANN → fuse via RRF → rerank.
  - **Text-to-Image:** Cost scales linearly with diffusion steps—use distilled fast drafts + full-step finals, progressive previews, priority lanes + fair queueing, exact-match cache only, prompt/output safety filters, perceptual hashing, and watermarking.
  - **Music & Video Generation:** Music (~400 audio tokens/sec; 2-min song ≈ 48k tokens) uses async jobs, chunked decoding, and voice-clone restrictions. Video uses factorized/windowed attention, sequence parallelism, gang scheduling, flow matching, draft→final cascades, and frame-level safety sampling; measure **GPU-minutes per accepted clip**.
- **Interview tip:** Point out CLIP's blind spots (**counting, attribute binding, and in-image text**) and why pairing it with OCR + captions + BM25 fixes them.

### 50. E-Commerce AI Search (50M Products, 10k QPS) & Real-Time Recommendations
- **Simple explanation:** Large-scale e-commerce search pairs query understanding and hard inventory/shipping constraints with hybrid keyword+dense retrieval and Learning-to-Rank (LTR), while recommendations log serving features to prevent train/serve skew.
- **Key details / Trade-offs:**
  - **E-Commerce Search (50M products, 10k QPS, <200 ms p95):** Optimize conversion with a relevance guardrail. Pipeline: Query understanding (spelling, attributes, intent) → route 60–70% exact/SKU lookups to keyword, descriptive queries to dense → apply hard filters (in-stock, size, shipping) → LTR ranking (relevance, popularity, availability, margin, freshness) → zero-result relaxation ladder. Fix **index-time missing attributes** (biggest failure mode) and support seconds-level price/stock updates.
  - **Real-Time Recommendations:** Multi-stage funnel: `Retrieval → Filtering → Multi-task Ranking → Diversity Re-rank` with strict per-stage timeouts. Log exact **serving features** at inference time to eliminate train/serve skew; use Inverse Propensity Weighting (IPW) for position bias and 1–5% exploration.
- **Interview tip:** In e-commerce, **hard constraints (stock, price, delivery)** and **missing catalog attributes** cause more user pain than embedding quality.

### 51. High-Stakes Domain AI: Fraud Detection, Medical Diagnosis, and Financial Document Processing
- **Simple explanation:** In high-stakes domains, classical models or deterministic rules handle the real-time/regulated decision path while LLMs assist with unstructured evidence, explanations, and extraction under strict auditability.
- **Key details / Trade-offs:**
  - **Fraud Detection:** Keep GBDTs/graph models in the real-time latency path; use LLMs offline/async for unstructured evidence synthesis, investigation narratives, and rule drafting. Handle delayed labels via holdouts and reject inference; measure **PR-AUC in dollars**, SHAP reason codes, and audit trails.
  - **Medical Diagnosis Assistant:** Clinician-in-the-loop decision support only. Cite versioned clinical guidelines, run deterministic safety/contraindication checks, output calibrated probabilities with abstention, evaluate subgroup bias, and roll out in stages.
  - **Financial Document Processing:** Route by **monetary risk** (not model confidence). Enforce four-eyes review on material fields, three-way match, duplicate detection, KYC screening, out-of-band verification for bank-detail changes (BEC prevention), pinned model versions, and immutable audit trails. Models never make final regulated approve/decline decisions.
- **Interview tip:** Never put an LLM in charge of the final regulated approve/decline decision—keep **deterministic rules, monetary-risk routing, and human sign-off** in the loop.

### 52. Text-to-SQL Over Thousands of Tables & Document Extraction Pipelines
- **Simple explanation:** Enterprise Text-to-SQL relies on a semantic layer and query-log mining rather than dumping 1,000 schemas into a prompt, while document extraction pairs OCR/vision with arithmetic/code validation and page-span grounding.
- **Key details / Trade-offs:**
  - **Text-to-SQL (1,000+ tables):** Build a **semantic layer** defining canonical metrics, grains, and valid joins. Use hybrid metadata retrieval + historical query-log mining to select the 5–15 relevant tables. Validate syntax + run `EXPLAIN` to block full table scans, enforce row/time limits, and **execute under the asking user's DB permissions**.
  - **Document Extraction:** Use OCR+layout for templated forms, Vision LLMs for variable layouts. Ground every extracted field to a bounding-box/page span; rebuild tables and run **deterministic code/arithmetic checks** (e.g., line items sum to total); route low-confidence fields to a human review UI.
- **Interview tip:** For Text-to-SQL, executing queries **as the asking user** with `EXPLAIN`-based scan guards prevents both data leaks and accidental warehouse outages.

### 53. Regulated & High-Impact AI: Resume Screening, Dynamic Pricing, and Legal Document Review
- **Simple explanation:** Regulated workflows require legal compliance, causal/bias auditing, and strict human-in-the-loop guardrails so models assist decisions without autonomous discrimination or runaway errors.
- **Key details / Trade-offs:**
  - **Resume Screening (100k/week):** Start with legal framing (Title VII, NYC LL144, EU AI Act). Extract skills and **rank—never auto-reject**. Strip protected and proxy fields; generate evidence-linked component scores; run bias audits (four-fifths rule, name-swap tests); disclose AI use and offer human appeal.
  - **Dynamic Pricing:** Combine global demand forecasting + **causal elasticity** (experiments → instrumental variables → hierarchical pooling) + constrained optimization, serving final prices from a fast KV store. Enforce exploration budgets, change-rate caps, kill switches, no protected-attribute pricing, and **pin price per cart** during checkout.
  - **Legal Document Review:** Clause-level segmentation preserving defined terms, cross-references, and amendment precedence; optimize recall for extraction and precision for summaries; cite exact clause text under matter-level ACLs.
- **Interview tip:** In resume screening and pricing, interviewers test whether you spot **proxy discrimination** and **legal/regulatory constraints** before jumping to model architecture.

### 54. Content Moderation & Live-Stream Moderation at Scale
- **Simple explanation:** Because harmful content is rare (~0.1% prevalence), moderation uses cheap-to-expensive cascades and broadcast delays to maximize precision and minimize viewer-seconds of exposure.
- **Key details / Trade-offs:**
  - **Content Moderation:** At 0.1% prevalence, single-stage classifiers suffer terrible precision. Use a cascade: `Perceptual Hash → Small Classifiers → Large/Multimodal Model → Human Review`. Tune per-policy thresholds, apply graded enforcement, and track true prevalence via random human sampling and appeal overturn rates.
  - **Live-Stream Moderation:** A **10–30 s broadcast delay** turns post-hoc takedown into real-time prevention. Sample frames (1–4 fps), audio, chat, and behavioral signals adaptively; use $k$-of-$n$ frame aggregation with a single-frame fast path for worst harms; apply graded reversible actions. **Human reviewer capacity is the bottleneck**—optimize **viewer-seconds of exposure before action**.
- **Interview tip:** Naming **"viewer-seconds of exposure before action"** and **"base-rate precision at 0.1% prevalence"** shows deep moderation systems intuition.

### 55. Operational AI: On-Device Assistant, Cloud Anomaly Detection & On-Premises Deployment
- **Simple explanation:** Edge, cloud-ops, and on-prem AI systems match model footprint and data residency to hardware limits—using 4-bit quantization on-device, classical stats for anomaly detection, and self-hosted vLLM/Ollama on-prem.
- **Key details / Trade-offs:**
  - **On-Device Assistant:** Hybrid routing (on-device for privacy, offline, zero marginal cost; cloud for long context/fresh facts). A 4-bit 7B model needs ~4 GB RAM, so phones target 1–4B models using `llama.cpp` (GGUF + `mmap`, K-quants, grammar-constrained decoding) and A/B delta model updates.
  - **Cloud Anomaly Detection:** Metrics (robust MAD stats, static thresholds cover ~80%), logs (template extraction), traces (service topology), and deploy/change events. The real problem is **correlating signals into one incident with probable cause**—use LLMs for incident narratives, deploy diffs, and similar-incident lookup, **not** raw time-series detection.
  - **On-Premises Deployment:** Swap frontier APIs for self-hosted open-weight models (`vLLM`, `TGI`, `Ollama`) + local embedding/reranker models; size GPU VRAM/concurrency, enforce air-gapped image/weight scanning, RBAC, local observability, and open-weight license compliance.
- **Interview tip:** For cloud anomaly detection, explicitly state: **"Use classical stats/MAD for detection and LLMs for incident correlation and narrative synthesis."**

### 56. Productivity & Engagement AI: Email Assistant, Meeting Summarizer, Personalized Learning & Prioritized Notifications
- **Simple explanation:** Personal productivity AI balances high-precision extraction and strict privacy boundaries against interruption cost—never auto-sending emails or inventing meeting decisions.
- **Key details / Trade-offs:**
  - **Email Assistant:** Per-user encryption, zero training on user data, delta sync, thread reconstruction via headers, strip quoted history, small triage model, **never auto-send**, and treat email body as untrusted data (prompt-injection guard).
  - **Meeting Summarizer (~7,500 audio-hrs/day):** Batch ASR with diarization (per-participant audio tracks are decisive) → topic segmentation → map-reduce summarization. Action items require **owner + verbatim quote** to prevent invented decisions; enforce recording consent, retention, and attendee-only ACLs.
  - **Personalized Learning:** Loop: `Estimate Mastery (BKT/IRT) → Choose Concept → Teach → Practice → Schedule Review (FSRS/SM-2)`. Use LLMs for item generation, feedback, and Socratic dialogue; measure actual learning gain vs. a control group.
  - **Prioritized Notifications:** Maximize value per interruption ($\text{P(action)} \times \text{value} - \text{interruption cost}$). Batching cuts interruptions 5–10x; keep deterministic override allowlists (2FA, security, on-call); treat user mute as the strongest negative signal and audit suppressed items.
- **Interview tip:** Across all productivity assistants, **never auto-execute external communications** and **anchor extracted action items/decisions to verbatim quotes**.


---

## 📚 GenAI Deep-Dive Reference Links

### 1. AI Evals for Everyone — Free Course (10 Chapters)
> Repo: [AI Evals for Everyone (`aishwaryanr/awesome-generative-ai-guide`)](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/README.md) · [YouTube Playlist](https://www.youtube.com/playlist?list=PLZoalK-hTD4VPIkRXNdSEwcTCt2QUgEPR) · [Certification Quiz](https://ai-evals-course-website-2025.vercel.app/quiz-google.html)

| # | Chapter | Link |
|---|---|---|
| 1 | WTH are AI Evals? | [Chapter 1](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/01_wth_are_ai_evals.md) |
| 2 | Model Evaluations vs Product Evaluations | [Chapter 2](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/02_model_vs_product_evaluations.md) |
| 3 | The Evaluation Framework | [Chapter 3](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/03_evaluation_building_blocks.md) |
| 4 | Building Reference Datasets | [Chapter 4](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/04_building_reference_datasets.md) |
| 5 | How to Build Evaluation Metrics (Code → LLM Judges) | [Chapter 5](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/05_building_evaluation_metrics.md) |
| 6 | Production Challenges | [Chapter 6](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/06_production_challenge.md) |
| 7 | Production Monitoring Strategies | [Chapter 7](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/07_production_monitoring_strategies.md) |
| 8 | The Complete Evaluation Process | [Chapter 8](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/08_evaluation_process.md) |
| 9 | Common Misconceptions & Case Studies | [Chapter 9](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/09_case_studies.md) |
| 10 | Glossary of Terms & Common Pitfalls | [Chapter 10](https://github.com/aishwaryanr/awesome-generative-ai-guide/blob/main/free_courses/ai_evals_for_everyone/chapters/10_common_pitfalls.md) |

### 2. Hands-On Security & Voice Agent Reference Repos
- **Damn Vulnerable AI Agent (DVAA)** — [opena2a-org/damn-vulnerable-ai-agent](https://github.com/opena2a-org/damn-vulnerable-ai-agent): 21 deliberately vulnerable agents over OpenAI-chat, MCP, and A2A covering prompt injection, RAG poisoning, memory injection, MCP path traversal/SSRF/SQLi, and 22 CTF challenges (`docker run -p 127.0.0.1:9000:9000 -p 127.0.0.1:7001-7021:7001-7021 opena2a/dvaa:0.9.2`).
- **STT → LLM → TTS Voice Agent Pipeline** — [piyushgarg-dev/stt-tts-pipeline-cohort](https://github.com/piyushgarg-dev/stt-tts-pipeline-cohort): Browser voice-agent reference implementing `SpeechRecognition` → streamed OpenAI Responses API → sentence chunking → queued `/v1/audio/speech` TTS + Web Audio `AnalyserNode` RMS barge-in interruption.
