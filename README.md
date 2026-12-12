# Upgrade Briefing

> Cited upgrade briefings for AndroidX libraries: what breaks, what's deprecated and what's new between your pinned version and the latest.

![Status](https://img.shields.io/badge/status-in%20progress%20(step%206%2F9)-orange) ![Python](https://img.shields.io/badge/python-3.12-blue) ![uv](https://img.shields.io/badge/built%20with-uv-purple)

Upgrading an AndroidX library means reading months of release notes to find what matters for *your* version range. Upgrade Briefing reads your `gradle/libs.versions.toml` and writes a short briefing per library, with every claim linked to the release-notes entry it came from.

<!-- DEMO: record a terminal GIF of `briefing gradle/libs.versions.toml` once the CLI ships (step 7) and save it as docs/demo.gif -->
<!-- ![Demo](docs/demo.gif) -->

## How it works

```mermaid
flowchart TB
    subgraph ingest["Ingest (offline, once)"]
        direction LR
        A["AndroidX<br/>release notes"] --> B["entries.jsonl<br/>591 releases"] --> C["Section chunks"] --> D["Label bullets<br/>breaking · deprecated<br/>new · fix"] --> E[("Weaviate<br/>BM25 + vectors")]
    end
    subgraph query["Query (per project)"]
        direction LR
        F["libs.versions.toml"] --> G["library, from, to"] --> H["Hybrid search<br/>+ version filter"] --> I["Rerank<br/>bge-reranker"] --> J["Cited LLM briefing"]
    end
    ingest -. "search index" .-> query
    classDef store fill:#1f6feb,stroke:#1f6feb,color:#fff
    classDef out fill:#238636,stroke:#238636,color:#fff
    class E store
    class J out
```

| Stage | Technique |
|---|---|
| Retrieval | BM25 + `bge-base-en-v1.5`, hybrid search in Weaviate, filtered to the version range |
| Reranking | `bge-reranker-base` cross-encoder |
| Classification | Keyword rules + LLM fallback (breaking / deprecated / new / fix) |
| Generation | Groq LLM, citations checked against retrieved chunks |
| Evaluation | Hand-labelled golden set, Recall@k / MRR, ablation tables |

## Results so far

Measured on a 30-question hand-labelled golden set ([full tables](eval/results/)):

| Retrieval config | Recall@5 (test) | MRR | Wrong-version hits |
|---|---|---|---|
| BM25 | 0.63 | 0.56 | 48% |
| Dense | 0.68 | 0.64 | 39% |
| Hybrid + version filter | 0.83 | 0.80 | 0% |
| **Hybrid + filter + rerank** | **0.89** | **0.84** | **0%** |

Classification (68 labelled bullets, test split): rules alone reach 0.79 macro-F1; the hybrid rules + LLM approach reaches 0.91 while sending only 37% of bullets to the LLM.

## Run it

```bash
uv sync
cp .env.example .env             # add your Groq key
uv run briefing-scrape           # fetch release notes -> data/entries.jsonl
uv run briefing-index            # chunk, embed and index in Weaviate
uv run briefing-eval-retrieval   # reproduce the ablation table
uv run pytest
```

## Roadmap

- [x] Scrape 591 releases (Room, Navigation, Lifecycle, Paging, WorkManager)
- [x] Golden set, chunking and indexing, retrieval ablation, classification
- [ ] Briefing generation with checked citations
- [ ] CLI over `libs.versions.toml`
- [ ] Full evaluation, tracing (Arize Phoenix) and cost per briefing

## Data and license

Release notes © Google, used under the [Android Developers content license](https://developer.android.com/license) (CC BY 4.0).

Built by [Daniel Ogunleye](https://www.linkedin.com/in/daniel-ayodeji/).
