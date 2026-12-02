# RAG Design Optimization

Optimized RAG design — systematic taxonomy, ingestion, retrieval, generation, evaluation, and domain-specific RAG designs. Korean / English toggle included.

- Live page (GitHub Pages): https://jeonck.github.io/rag-design-optimization/
- Source page: `index.html` (exported from the RAG design guide)

## Contents

- Core conclusion: Advanced RAG as the production default, other approaches as conditional upgrades
- Taxonomy of 12 RAG approaches with a cost/latency ladder
- Ingestion optimization: selective / lazy parsing (LandingAI ADE Classify pattern), layout parsing, 7 chunking strategies
- Retrieval optimization: hybrid dense+sparse + RRF, reranking, query expansion / HyDE, ACL/tenant filtering first, top-k tuning, context compression
- Generation optimization: citation contract, refusal at 4 points, thinking-mode toggle, small vs large LLM routing
- Evaluation: RAGAS, Recall@k, golden datasets, Barnett's 7 failure points
- Domain designs: CTI, legal, medical, enterprise mixed PDFs, code / developer docs, construction / field docs
- On-prem stack: Qdrant + BGE-M3 + BGE reranker-v2-m3 + Qwen3-32B via vLLM + TEI + Kubernetes, with 7 known pitfalls
- Decision framework: checklist, decision tool by query type, domain decision table, 3-phase build order
- Unverified / open questions and sources

## Note

Benchmark numbers in the page are attributed to their sources with scope and caveats. No end-to-end benchmark was found for the exact on-prem stack combination (Qdrant + BGE-M3 + bge-reranker-v2-m3 + Qwen3-32B); the golden set is the way to establish its numbers.
