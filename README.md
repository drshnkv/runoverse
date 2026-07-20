# RunoVerse

**A digital explorer for Finnic runosong (oral poetry) corpora.**

Explore 439,746 lemmas from roughly 294,000 Finnish and Estonian runosong texts — with
dictionary annotations, AI translations, similarity analysis, and 70+ analytical tools.

**[runoverse.org](https://runoverse.org/)**

---

## Key Statistics

| Metric | Value |
|--------|-------|
| Lemmas | 439,746 |
| Unique wordforms | 1,480,455 |
| Poems in the deployed index | 292,092 |
| Verse lines | 4.32 million |
| Annotated tokens | 15.3 million |
| Collection places | 803 |
| Folklore collectors | 7,368 |
| Dictionary matches | 64,399 lemmas matched against 5 dictionaries |

## Source Corpora

Four corpora, roughly 294,000 source texts in total. The deployed index holds 292,092
poems; the small difference is deduplication and dropped records.

- **SKVR** (*Suomen Kansan Vanhat Runot*) — 89,247 Finnish poems, Finnish Literature Society
- **ERAB** (*Eesti Regilaulude Andmebaas*) — 108,969 Estonian poems, Estonian Folklore Archives
- **JR** (*Julkaisemattomat Runot*) — 85,585 unpublished Finnish poems
- **KR** (*Kirjalliset Runot*) — 10,544 literary Kalevala-metre poems, 1658–1866, a comparative
  corpus for the oral material (Kalevala, Kanteletar, Kalevipoeg and smaller works)

## Features

### Lexicon & Dictionary

- **Lexicon Search** — faceted search across 439,746 lemmas with morphological annotations
- **Poem Reader** — read poems with word-level glosses, English translations, POS tags, and
  dictionary entries
- **Verse Concordance** — full-text search across 2.9 million unique verse lines, with
  geographic attestation and cross-lingual results
- **Dictionary Coverage** — lemma coverage measured against nine Estonian and Finnish
  dictionaries (EKSS, EMS, Idamurre, ERLA, VMS, Seto; SMS, KKS, VKS)
- **Cognate Explorer** — 4,985 Estonian–Finnish cognate pairs with network visualization
- **Sound Correspondences** — 307 Estonian–Finnish phonological patterns derived from
  4,618 cognate pairs

### Similarity Analysis

Ten base algorithms, fused with reciprocal-rank fusion (RRF):

- **Poem-level (5):** TF-IDF on lemmas, wordform Jaccard, translation pivot, verse-sequence
  alignment, and GloVe-300d semantic cosine
- **Verse-level (5):** Jaccard, TF-IDF, translation pivot, character bigram, and
  sentence-embedding cosine
- **Verse Network** — interactive multi-hop graph of verse similarity
- **Formulaic verse clustering** with geographic distribution analysis
- **Cross-Lingual Song Type Bridge** — 59,722 Estonian–Finnish song-type pairs, derived from
  9,018 cross-lingual verse clusters

### Cultural & Geographic Analysis

- **Emotional Geography** — choropleth maps of 38 emotion families across 803 places
- **Treasure Legends** — about 6,200 Estonian *varandusemuistendid* across 93 motif types
- **Kalevala Metre Scansion** — prosodic analysis of 2,341,617 Finnish verses using FinMeter
- **Song Type Explorer** — runosong types with geographic maps and co-occurrence analysis
- **Collector Explorer** — profiles of the 7,368 collectors who gathered the material

### Research Tools

- **Semantic Explorer** — 339,000+ annotated wordforms across three layers: 25 thesaurus
  domains, 26 emotion categories, and 32 named-entity categories
- **Thompson Motif Index** — 46,230 international folklore motifs linked to runosong tradition
- **ATU Tale Type Index** — 2,247 folk tale types cross-referenced with runosong
- **Parallelism Explorer** — semantic parallelism in consecutive verse pairs

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Estonian morphology | EstNLTK 1.7.4 |
| Finnish morphology | Omorfi, Voikko, Stanza |
| AI annotations | DeepSeek-R1 (about 290,000 poems, 99% of the corpus) |
| Verse sentence embeddings | LaBSE, with paraphrase-multilingual-mpnet-base-v2 for comparison |
| Poem semantic embeddings | GloVe-300d with SIF weighting |
| Named-entity recognition | GLiNER (bi-encoder) |
| Sentiment and emotion | GoEmotions, NRC EmoLex, DepecheMood |
| Domain classification | SetFit (MiniLM) |
| Finnish metre | FinMeter 2.0.1 |
| Compound analysis | EstNLTK, libvoikko, uralicNLP |
| Frontend | Vanilla JS, Leaflet, D3.js, Chart.js |

## How to Cite

```
Veskis, K. (2026). RunoVerse: A Digital Explorer for Finnic Runosong Corpora
(Version 1.0) [Web application]. Estonian Folklore Archives of the Estonian Literary Museum.
https://runoverse.org/
```

**BibTeX:**
```bibtex
@misc{veskis2026runoverse,
  author = {Veskis, Kaarel},
  title = {{RunoVerse}: A Digital Explorer for Finnic Runosong Corpora},
  year = {2026},
  publisher = {Estonian Folklore Archives of the Estonian Literary Museum},
  url = {https://runoverse.org/},
  note = {Version 1.0}
}
```

## Data Sources

- [SKVR](https://skvr.fi/) — Finnish Literature Society
- [ERAB](https://www.folklore.ee/regilaul/) — Estonian Folklore Archives of the Estonian
  Literary Museum
- JR — Julkaisemattomat Runot, Finnish Literature Society
- [KR](https://github.com/sks190/KR) — Kirjalliset Runot, Finnish Literature Society and
  University of Helsinki (CC BY 4.0)
- Dictionary data from EKSS, EMS, Idamurre, ERLA, VMS, Seto, SMS, KKS and VKS

## Author

**Kaarel Veskis**
Estonian Folklore Archives of the Estonian Literary Museum / University of Tartu

## License

The RunoVerse web application code is proprietary. The underlying corpus data is subject to
the terms of the respective source archives (SKVR, JR, KR, ERAB).
