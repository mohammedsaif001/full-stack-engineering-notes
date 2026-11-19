# GenAI, RAG, Agents & AI System Design — Interview Questions & Notes

> Consolidated from `scratchpad/Interview-Prep/01_GenAI_RAG_Agents/` and technical Instagram carousels.
> Full 2026 GitHub guide (`azam123/awesome-ai-engineer`, 3,269 lines): see [01-genai-github-2026-guide.md](./01-genai-github-2026-guide.md).

---

## 1. GenAI Engineer Interview Answers (1.5 YOE, Fintech) — Himanshu Tiwari (`@cactuss.ai`)
Source: https://docs.google.com/document/d/1nV229AiEovADgL8k6n8D-BS55STa8Deo/mobilebasic (saved 25 Nov 2026)

### Round 1: Online Assessment (90 min) — 2 coding, 1 SQL, 15 MCQs (cutoff: both coding + ~70% MCQ)
- **Top-k docs by cosine similarity (no vector lib):** score with cosine (guard zero vectors); min-heap of size k → `O(n·d)` scoring + `O(n log k)` selection. Scale: pre-normalize (cosine = dot product), matrix multiply + partial selection, ANN (HNSW/IVF) for large collections.
- **Merge overlapping text spans:** sort by start, merge in one pass; clarify if touching spans merge; edge cases: empty, single, nested, unsorted.
- **SQL: top 3 users per day by LLM request count + avg latency:** aggregate by day+user, rank within day with a window function. `ROW_NUMBER` = exactly 3/day; `RANK`/`DENSE_RANK` can return more on ties — ask which is wanted.
- **MCQ topics:** softmax temperature (`logits / T`; low T sharper, high T flatter, `T→0` ≈ greedy; doesn't change top token). Imbalanced metrics (accuracy misleading; use precision, recall, F1, PR-AUC). KV caching (stores past keys/values; memory grows with seq length, layers, batch; GQA, quantized KV, PagedAttention reduce it).

### Round 2: RAG Deep Dive (60 min)
- **End-to-end pipeline:** offline: ingest → clean → chunk with overlap → metadata (source, date, permissions) → embed → vector + keyword index. Online: optional query rewrite → hybrid retrieval → cross-encoder rerank → answer restricted to context with citations. Plus eval set, logging, monitoring.
- **Validating chunk size/overlap:** eval set of real questions with known passages; test sizes/overlaps measuring recall@k and faithfulness; prefer structure-following boundaries.
- **Dense retrieval fails on exact codes (SKUs):** embeddings capture meaning not strings → hybrid (BM25 + dense via RRF) + exact-match metadata filters.
- **Bi-encoder vs cross-encoder:** bi = separate embeddings, fast, less precise; cross = pairwise, accurate, slow. Retrieve ~50, rerank to ~5; control latency via fewer candidates, smaller rerankers, batching, caching.
- **Preventing hallucination when context lacks answer:** answer-only-from-context + say when absent; retrieval score threshold to abstain; require citations mapped to chunks; low temperature; include unanswerable questions in eval.

### Round 3: LLM Evaluation System Design (75 min)
- **Eval pipeline for support RAG:** golden set from real tickets (expected answers + source docs); evaluate retrieval and generation separately; run on every prompt/model/index change; monitor thumbs-down/escalations in prod and feed failures back.
- **LLM-as-judge reliability:** position bias (run both orders, count consistent wins); verbosity bias (rubric says length irrelevant); human agreement (label 100–200, measure agreement/Cohen's kappa; trust judge only if close to human–human agreement).
- **Definitions:** faithfulness (claims supported by context); answer relevance; context precision (share of relevant retrieved chunks and their rank).
- **Is +2 pts on 200 questions real?** Probably not (4 questions, SE ≈ 3 pts at ~70%). Use paired tests (paired bootstrap / McNemar), check CIs, grow the eval set.

### Round 4: Hiring Manager + HR (40 min) — sample answers, replace with your own
- Failure story via STAR (e.g., stale index → incremental re-indexing, last-updated metadata, stale-doc eval cases, show source/date).
- Why GenAI over classical ML: not either-or; GenAI for unstructured data; interest in reliability engineering.
- 2-year goal: own GenAI systems end to end; mentor on eval and RAG.
- Notice/salary: exact days, ask about buyout; research band, give a range.

---

## 2. RAG Follow-up Questions
Source: https://docs.google.com/document/d/1X2U8Ai7nyVla2vO6L67V8CeCsGDJgBUVmiyFeUHgrdk/mobilebasic (saved 29 Oct 2026)

1. **Chunking — "chunks too small, answers lose context":** split on structure (headings/paragraphs/sentences) with 10–20% overlap; attach section/doc metadata; parent-child (retrieve small, pass parent).
2. **Retrieval — "top-5 all irrelevant":** check similarity scores; low = embedding fit / noisy chunks; high but wrong = query–chunk phrasing mismatch → query rewriting/expansion, HyDE; confirm metric matches the embedding model.
3. **Embeddings — "changed embedding model":** re-embed and re-index everything (vectors not comparable); recheck chunk size, metric, dimensions; blue-green index migration.
4. **Freshness — "doc updated an hour ago":** batch indexing = freshness gap; event-driven re-indexing (webhooks/CDC); live API/DB for pricing/inventory; timestamp chunks, filter by recency.
5. **Hallucination — "context has no answer":** prompt to abstain; grounding check or retrieval-score threshold to skip generation.
6. **Reranking — "fast but wrong":** retrieve top 20–50, rerank with cross-encoder.
7. **Hybrid search — "keyword finds it, vector doesn't":** vectors miss IDs/codes/acronyms; BM25 + vector in parallel, merge with RRF.
8. **Citations:** attribute to chunks (doc, section, link); inline markers; entailment check per claim.
9. **Multi-doc:** top-k dominated by one doc → MMR for diversity; multi-hop → iterative/agentic retrieval.
10. **Eval:** retrieval (precision/recall@k, MRR) and generation (faithfulness, relevance) separately; LLM-as-judge or RAGAS.
11. **Scale 10 → 10M docs:** brute-force kNN breaks first → ANN (HNSW/IVF); then embedding throughput, metadata filtering, precision (rerank + hybrid mandatory).
12. **When RAG is wrong:** exact lookups → DB/API; small KB → prompt; entity relationships → knowledge graph; strict compliance → templates.

---

## 3. RAG & Vector Databases with Postgres — Roadside Coder Notes
Source: https://notes.roadsidecoder.com/notes/rag-vector-database (saved 24 Nov 2026)

- **Project:** "chat with your docs" on Supabase (Postgres + pgvector, Edge Functions) + Google Gemini. Enable with `create extension if not exists vector`.
- **What RAG is:** retrieve → augment → generate ("open-book exam"). Fine-tuning changes *how* a model writes; RAG changes *what it knows*.
- **Embeddings:** fixed-length vectors; same model for docs and queries; `gemini-embedding-2` at 768 dims (pgvector HNSW max 2,000 dims).
- **Distance:** `<=>` cosine, `<->` Euclidean, `<#>` negative inner product; similarity = 1 − cosine distance; order by the raw operator so the index is used.
- **Chunking recipe:** split on markdown headings, ~1,000 chars, ~150-char overlap.
- **Knowledge base:** tables `documents` and `document_chunks (embedding vector(768))`; grant only needed ops to `anon`; never expose secret keys (`VITE_` vars are public). Edge Functions `embed` and `ingest` (insert doc → chunk → batch embed → bulk insert; `on delete cascade`).
- **Semantic search:** `match_chunks(query_vector, threshold, count)`; good scores ~0.6–0.75 for this model (tune per model).
- **Chat with citations:** number chunks, answer only from context, cite `[1]`, say "I don't know based on your documents"; `security invoker` functions so RLS applies.
- **Hybrid search:** generated `tsvector` + GIN index + `websearch_to_tsquery`; RRF score = `Σ 1/(k + rank)`, `k = 50`; single `hybrid_search` SQL function.
- **Multi-tenant RLS:** `owner_id uuid default auth.uid()`, policies per table; pitfalls: `security definer` and secret keys bypass RLS.
- **Indexes:** HNSW (better recall, default, works on empty tables) vs IVFFlat (faster build, needs data, tune `lists`); `hnsw.ef_search`; mismatched operator class silently falls back to a sequential scan.
- **Auto-embeddings:** trigger clears embedding + queues job (pgmq); `pg_cron` every 10 s calls `embed-worker`; visibility timeout = retries; secrets in Vault.
- **Agentic RAG:** model plans and calls `search_docs` / `list_documents` in a loop (cap 6 steps); slower/costlier, so classic RAG stays default.
- **pgvector vs dedicated DBs:** pgvector fine to low millions of vectors; Pinecone/Qdrant/Weaviate for hundreds of millions or independent scaling.
- **Further study:** cross-encoder reranking, RAG eval (faithfulness, context precision/recall, Ragas), PDF parsing, GraphRAG.

---

## 4. AI System Design — 46 Questions (Detailed)
Source: https://docs.google.com/document/d/1crx7jy8VHVOt7Gwl7ZALPzW7_lFUBoU0/mobilebasic (saved 21 Oct 2026)
Each answer follows: Targets → The flow → What matters most → When it breaks → Say this.

- **Q1 Real-time voice agent:** <800 ms p95 mouth-to-ear, 10k concurrent calls (size by sessions not QPS). Echo cancel → WebRTC → VAD → streaming ASR → turn detector → LLM → sentence chunker → streaming TTS → jitter buffer. End-of-turn detection is the biggest latency cost (small turn model, not silence timers). Barge-in: stop audio, abort stream, trim history to what was heard. Cascaded for action agents, speech-to-speech for open chat. Fallbacks: filler phrases, warm transfer to human.
- **Q2 ChatGPT training → serving:** data (filter, dedup, decontaminate, tokenize) → pretraining (data/tensor/pipeline/sequence parallelism, 40–55% MFU) → post-training (SFT, reward model, PPO+KL or DPO, reasoning RL, safety) → serving (quantization, paged KV, continuous batching, prefill/decode split). KV cache = 2 × layers × kv_heads × head_dim × bytes × seq_len; concurrency, not FLOPs, is the limit. Rollout: shadow → eval gate → 1% canary → ramp, old model hot.
- **Q3 RAG (chat with docs):** 100k docs, <2 s p95, cited. Layout-aware parsing; chunk by structure (300–600 tokens); parent-child; contextual summaries; dense + BM25 with RRF; cross-encoder rerank; citation per claim; refuse on low confidence; evaluate search/groundedness/citations separately (fix recall first). Embedding change = migration (dual-write, backfill, alias swap).
- **Q4 Enterprise RAG, 10M docs + per-user permissions:** ~200M chunks; PQ/int8 first pass then rescore; partition by tenant, pre-filter, re-check with live permission service; cache keys must include principal set; audit logs, quotas, DLP, CI test for cross-user leaks.
- **Q5 Memory for personal assistant:** working, episodic, semantic, procedural. Selective writes with source quote, dedup, per-field conflict rules. Always-injected profile + retrieved episodes. Precision over recall. Deletion must cover records, derived text, embeddings, caches, backups.
- **Q6 Deep research agent:** plan → search → read → extract claims → coverage → re-plan → write → verify. Plan in a file; subagents return structured briefs; claim ledger with source + quote; NLI verifier per sentence; stop on budget/no new info/coverage; durable workflow engine, idempotent tools.
- **Q7 Multi-agent customer support:** supervisor + specialists (not a mesh); route cheapest first (FAQ/cache → intent classifier → model router); typed state handoffs; model never calls money API directly (policy layer: limits, idempotency, approvals); customer text = untrusted; escalate with state + proposed action.
- **Q8 On-device assistant:** hybrid routing (device for privacy/offline/zero cost; cloud for long context/fresh facts). 4-bit 7B ≈ 4 GB; phones fit 1–4B. Decode is bandwidth-bound, prefill compute-bound. llama.cpp: GGUF+mmap, K-quants, grammar-constrained decoding. Delta updates with A/B slots.
- **Q9 Multimodal search:** CLIP/SigLIP shared space + captions, OCR, BM25. CLIP weak on attribute binding, counting, in-image text. Video: per-shot keyframes + pooled vector; speech transcripts often strongest; per-channel ANN → fuse (RRF) → rerank.
- **Q10 LLM inference platform:** continuous batching (2–20x); PagedAttention; chunked prefill or split pools; speculative decoding (small batch only), fp8 KV, multi-LoRA, TP within node; interactive vs batch tiers; measure goodput; autoscale on KV utilization and queue wait.
- **Q11 LLM eval platform:** assertions → reference answers → model judge → human calibration → live A/B. Judge controls: pairwise, swapped order, length control, no self-judging, kappa > ~0.6. CIs, paired samples, multiple-comparison correction. Canary suites for silent provider changes.
- **Q12 Text-to-image:** cost linear in steps (distilled drafts, full finals); queue-based; progressive previews; priority lanes + fair queueing; prompt + output filtering, perceptual hashing, provenance, watermarks; exact-match cache only.
- **Q13 Music generation:** ~400 tokens/sec audio (2-min song ≈ 48k tokens); async jobs, chunked decoding, cheap preview; provenance registry, fingerprinting, voice-clone restrictions, watermarking.
- **Q14 Video generation:** factorized/windowed attention + sequence parallelism; gang scheduling; recaptioning, flow matching; draft → final cascade; GPU-minutes per accepted clip; frame-level safety sampling.
- **Q15 AI coding agent:** inline completion (200–300 ms, debounce/cancel) vs autonomous agent; retrieval via symbol graph, identifier BM25, embeddings, recency, PageRank repo map; plan → patch → test → repair; sandbox, no network; prefix caching = biggest cost lever.
- **Q16 Code review system:** precision first; deterministic checks (lint, SAST, secrets, build) before model; structured findings; discovery then falsification; caps per PR; block only on proven failures.
- **Q17 Content moderation:** at 0.1% prevalence precision is low → cascade (hash → small classifiers → large model → human); per-policy thresholds; graded enforcement; prevalence via human sampling, appeal overturn rate.
- **Q18 Real-time recommendations:** retrieval → filtering → multi-task ranking → diversity re-rank; log serving features (train/serve skew), inverse propensity weighting, 1–5% exploration; multiple objectives; per-stage timeouts.
- **Q19 Email assistant:** per-user encryption, no training on user data; delta sync, thread via headers, strip quoted history; small triage model; never auto-send; email content = data (prompt-injection guard).
- **Q20 Medical diagnosis assistant:** clinician-in-the-loop decision support; cite versioned guidelines; deterministic safety checks; calibrated probabilities + abstention; subgroup bias evaluation; staged rollout.
- **Q21 Fraud detection with LLMs:** trees/graph models in real-time path; LLMs for unstructured evidence, investigation, rule drafting; delayed labels (holdouts, reject inference); PR-AUC in money; reason codes, SHAP, audit trails.
- **Q22 Document extraction:** OCR+layout for templated, vision models for variable; every value grounded to a page span; rebuild tables and check arithmetic; code-based validation; per-field confidence + review UI.
- **Q23 Text-to-SQL over thousands of tables:** semantic layer (metrics, grains, joins); hybrid metadata retrieval, query-log mining; validate + EXPLAIN, block full scans, row/time limits; run as the asking user.
- **Q24 Personalized learning:** estimate → choose → teach → practice → schedule; BKT/IRT, FSRS/SM-2; LLM for items, feedback, Socratic dialogue; measure learning gain vs control.
- **Q25 Automated code migration:** deterministic codemods first, model for the rest (compiler-guided); compile + tests + characterization/shadow tests; watch silent semantic drift; one concern per PR.
- **Q26 Legal document review:** clause-level segmentation; defined terms, cross-refs, amendment precedence; recall for extraction, precision for summaries; cite exact clause text; matter-level access control.
- **Q27 Latency vs quality:** TTFT, inter-token latency, total time; most cuts trade completeness/style not correctness; free wins first (streaming, caching, batching), then output caps. Cascade (70–80% to a small model, escalate on low confidence; ~95–98% quality at 30–50% cost) — escalation detection must be cheap (router confidence, logprobs, small verifier, agreement of cheap samples); deadline propagation (stages take cheaper paths when time is short); stream first token + show progress; targets: autocomplete 200 ms, chat 1 s TTFT, research 10 min.
- **Q28 Caching:** exact response (no risk), prompt/KV prefix (no risk; byte-for-byte, static first, timestamps at top break it; cuts TTFT and input cost), semantic (risky: ≥0.95 threshold + equivalence check, scope by tenant/locale/plan, skip personalized/time-sensitive), intermediate (embeddings, retrieval, tool results — best cost/risk). Version model/prompt/index in keys; private-data caches must key on principal set.
- **Q29 Rate limiting & cost:** limit input/output TPM, concurrency, daily spend; reserve `max_tokens` at admission and refund; token bucket / sliding window / GCRA; local buckets + reconciliation; hierarchy org→team→app→key→user with priority classes; 429 + Retry-After, backoff with jitter. Cost levers: prompt caching → routing → output caps → smaller context → batch API → provisioned → committed spend. Alerts at 70%, throttle at 100%, kill switches, tool-loop caps.
- **Q30 Failover vs fallback:** failover = same capability elsewhere; fallback = reduced capability. Watch stalled/truncated streams and silent quality drops. Health-checked pools, circuit breakers, hedged requests at p95, retry budget ~10%. Cross-provider prompts lose 10–20% → separate eval suites. Inter-token timeouts; idempotency keys. Ladder: region → provider → smaller model → cache → retrieval-only → template → honest error. Game days.
- **Q31 High availability:** SLOs for availability, latency and quality (canary score). GPUs don't autoscale → reserved + cross-region + smaller fallback. Bulkheads per tier/tenant/model; shed early (429) instead of unbounded queues; KV cache disposable, replicate conversation state, snapshot vector indexes; canaries with auto-rollback, pinned models.
- **Q32 Graceful degradation:** usable state with zero model; classify features (product/enhancement/convenience/gate); ladder down to retrieval-only (underrated) and templates; label degraded UI; fail closed on consequence, open on cosmetics; queue async work; precompute hot content; feature flag per rung + "model-off hour" drills.
- **Q33 Multi-region:** data residency first, then GPU availability, availability, latency. Embeddings = personal data (EU) → per-region stacks. Residency pinning overrides geo; one home region per user; surviving region can't absorb 2x GPU load → pick active-active / standby / degraded model explicitly.
- **Q34 E-commerce AI search:** 50M products, 10k QPS, 200 ms p95; optimize conversion with relevance guard. Query understanding (spelling, attributes, intent). 60–70% exact lookups → keyword; dense for descriptive. Filters (stock, shipping, size) are hard constraints. Index-time attribute filling (most failures = missing attributes). LTR with relevance/popularity/availability/margin/freshness; zero-result relaxation ladder; seconds-level price/stock updates.
- **Q35 AI gateway:** auth (virtual keys), routing + failover, quota, cost attribution, caching, safety, observability, unified API. Streaming: cancel upstream on client disconnect; failover only before first token; reconcile billing. `<10 ms` p99 overhead; policy as versioned config; stateless, fail open on metrics, closed on auth/policy.
- **Q36 RAG with conflicting info:** temporal, scope, authority, genuine error. Ingest metadata (effective date, version, status, authority, scope). Detect via pairwise NLI / answer-slot clustering (dedupe first). Resolve: drop superseded → scope filter → higher authority → newest; never majority vote. Unresolvable → show both. Track silent-wrong-pick rate.
- **Q37 Capacity planning:** unit = concurrent sequences (KV-bound) / sessions / GPU-minutes. Measure 1-min peaks; split traffic regimes; p50/p95 context for KV budget; benchmark the knee where p95 TTFT breaks SLO; ~80% of knee; size for instance/AZ/region loss; cheaper levers first (prefix-cache hits, shorter outputs, smaller models, fp8 KV, chunked prefill).
- **Q38 Multi-tenant chatbot platform:** isolation tiers (logical / pooled compute + isolated data / silo). Enforce `tenant_id` at one data-layer chokepoint + CI cross-tenant test + tenant in cache keys. Config as versioned data; per-tenant limits and fair queueing; visible ingestion status; prompts/knowledge/tools cover ~95%; per-tenant golden sets; unanswered-question reports.
- **Q39 Meeting summarizer:** ~7,500 audio-hours/day; batch ASR with diarization (per-participant tracks are decisive); map-reduce summaries over topic segments; action items need owner + quote; guard against invented decisions; consent, retention, attendee-only access.
- **Q40 Prioritized notifications:** maximize value per interruption; decide whether/when/how; score P(action) × value vs interruption cost; batching cuts interruptions 5–10x; deterministic override list (security, on-call, 2FA); mute = strongest signal; audit suppressed items.
- **Q41 Cloud anomaly detection:** metrics (robust stats/MAD, static thresholds for ~80%), logs (template extraction), traces (topology), change events. Real problem = correlation into one incident with probable cause. LLM for narratives, deploy diffs, similar incidents — not detection.
- **Q42 Financial document processing:** audit trail, model risk docs, four-eyes on material fields, pinned versions. Route by monetary risk, not confidence. Out-of-band verification for bank-detail changes (BEC). Three-way match, duplicate detection; KYC screening. Models never make final regulated approve/decline.
- **Q43 Dynamic pricing:** demand forecasting (global model), causal elasticity (experiments → IV → hierarchical pooling), constrained optimization, serving from KV store. Exploration budget; guardrails (validators, change-rate limits, kill switch, no protected-attribute pricing, price pinned per cart).
- **Q44 Resume screening (100k/week):** legal framing first (Title VII, NYC LL144, EU AI Act). Rank and extract, never auto-reject. Remove protected/proxy fields; evidence-linked component scores; bias audits (four-fifths rule, name-swap tests); disclose and offer human appeal.
- **Q45 Real-time transcription:** 10k streams, partials <300 ms; causal/chunked models; VAD gating (40–60% silence); cross-stream batching (~20 ms window, 10–20x throughput); sticky sessions; never queue real-time audio — degrade instead; keyword boosting; per-language WER.
- **Q46 Live-stream moderation:** 10–30 s broadcast delay turns takedown into prevention; taps: frames (1–4 fps), audio, chat, behaviour; adaptive sampling; k-of-n aggregation with single-frame fast path for worst harms; graded reversible actions; reviewer capacity is the bottleneck; metric = viewer-seconds of exposure before action.

---

## 5. LinkedIn & Notion Guides (GenAI / Agents / Projects)

### LinkedIn: "Cracked 8 of 12 AI/ML & GenAI interviews" (Vivek Krishnamoorthy)
Source: https://lnkd.in/p/e8yysn9v (saved 10 Nov 2026)
- **Not asked:** certifications; tool trivia (how to create a skill.md, commands vs skills).
- **Asked:** (1) system design for real business problems; (2) agentic AI scenarios — multi-agent collaboration, workflow orchestration, human-in-the-loop, autonomous pipelines; (3) end-to-end agents in LangGraph — state management, agent coordination, memory, error recovery; (4) whiteboard design — architecture, security, scalability, feedback loops, observability, failure handling; (5) cloud architecture for AI — service choices, deploying agents, scaling GenAI workloads.
- **Takeaway:** "System design is the new DSA for AI/GenAI interviews." Build a working solution to a real problem first, then improve architecture, security, monitoring, cloud readiness.

### LinkedIn: AI Engineer Interview Guide (Mohammad Azam Shaikh)
Source: https://lnkd.in/p/gyDEM9Gy (saved 24 Nov 2026)
- Covers RAG, LLMs, embeddings, vector DBs, reranking, agentic AI, AI security, FastAPI, system design, ML concepts and coding → full guide saved in [01-genai-github-2026-guide.md](./01-genai-github-2026-guide.md).

### Claude Agent Teams (Notion guide)
Source: https://www.notion.so/Claude-Agent-Teams-303e8d6bd13780a9be44e0e73a9fc138 (saved 28 Mar 2026)
- **What:** Claude Code's multi-agent orchestration — several agents work in parallel, message each other directly and share a task list. Enable via settings env `"CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"`.
- **Single agent vs sub-agents vs agent teams:** sequential vs parallel vs parallel; no communication vs via files/orchestrator vs direct messaging; manual handoffs vs shared task list with automatic dependency blocking.
- **Common roles:** Builder, Validator, Research, Coordinator, Documentation, Testing.
- **Cost & pitfalls:** total ≈ agents × tokens × model price + ~10% orchestration overhead. Give disjoint file scopes; mark dependencies BLOCKED; builders self-validate.

### Step-by-Step AI Project Plan (shivaniaistack, Notion)
Source: https://shivaniaistack.notion.site/Step-by-Step-Project-Plan-4091339614c880099948c6e63c15b0f6 (saved 31 Oct 2026)
- **Project 1: Semantic cache for an FAQ bot** — `sentence-transformers` + FAISS/Chroma (prod: Redis + RedisVL SemanticCache), threshold sweep 0.75→0.95, negation guard, TTL.
- **Project 2: LLM-as-judge evaluation** — agreement on X/30, swapping answer order changed Y verdicts, judging both orders raised agreement to Z/30.
- **Project 3: Prompt-injection test for your own RAG bot** — 10 poisoned docs, spotlighting (`<document>` tags), input/output checks, least privilege.
