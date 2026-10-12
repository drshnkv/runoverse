# RunoVerse

**A suite of tools for exploring Finnic runosong (runolaulu, regilaul).**

Explore roughly 290,000 runosong poems from four Finnic corpora (SKVR, KR, JR, ERAB) and the
439,746 lemmas in them — with dictionary annotations, AI translations, similarity analysis, and
more than 30 interconnected tools.

**[runoverse.org](https://runoverse.org/)**

---

## Key Statistics

| Metric | Value |
|--------|-------|
| Lemmas | 439,746 |
| Unique wordforms | 1,480,455 |
| Poems in the deployed index | 292,089 |
| Verse lines | 4.32 million |
| Annotated tokens | 15.3 million |
| Collection places | 803 |
| Folklore collectors | 7,368 |
| Dictionaries | 9 (EMS, EKSS, IMS, ERLA, VMS, Seto; SMS, KKS, VKS) |

## Source Corpora

Four corpora, 294,367 source texts in total. The deployed index holds 292,089 poems; the
small difference is deduplication and dropped records. Alongside Estonian and Finnish, the
corpora carry songs in Karelian, Olonets, Ludic, Votic and Izhorian, Seto songs, and traces of
Veps and Sami.

- **SKVR** (*Suomen Kansan Vanhat Runot*) — 89,247 poems, Finnish Literature Society
  (Finnish, Karelian, Ingrian, Votic)
- **KR** (*Kirjalliset Runot*) — 10,544 literary Kalevala-metre poems, 1658–1866, a comparative
  corpus for the oral material (Kalevala, Kanteletar, Kalevipoeg and smaller works; Finnish,
  Karelian, Estonian)
- **JR** (*Julkaisemattomat Runot*) — 85,607 unpublished poems from the Finnish Literature
  Society's folklore archives (Finnish, Karelian, Ingrian, Votic, Ludic, Veps)
- **ERAB** (*Eesti Regilaulude Andmebaas*) — 108,969 poems, Estonian Folklore Archives
  (Estonian, including Seto; some Ingrian Finnish songs)

## Features

### Lexicon & Dictionary

- **Lexicon Search** — faceted search across 439,746 lemmas with morphological annotations
- **Poem Reader** — read poems with word-level glosses, English translations, POS tags, and
  dictionary entries
- **Verse Concordance** — full-text search across 2.9 million unique verse lines, with
  geographic attestation and cross-corpus results
- **Dictionary Coverage** — lemma coverage measured against nine Estonian and Finnish
  dictionaries (EKSS, EMS, IMS, ERLA, VMS, Seto; SMS, KKS, VKS)
- **Cognate Explorer** — 4,748 Estonian–Finnish cognate pairs with network visualization
- **Sound Correspondences** — 301 Estonian–Finnish phonological patterns derived from
  4,478 cognate pairs

### Similarity Analysis

Ten base algorithms; the five verse-level ones are also fused into a single poem ranking with
reciprocal-rank fusion (RRF):

- **Poem-level (5):** TF-IDF on lemmas, wordform Jaccard, translation pivot, verse-sequence
  alignment, and GloVe-300d semantic cosine
- **Verse-level (5):** Jaccard, TF-IDF, translation pivot, character bigram, and
  sentence-embedding cosine
- **Verse Network** — interactive multi-hop graph of verse similarity
- **Formulaic verse clustering** with geographic distribution analysis
- **Cross-Corpus Song Type Bridge** — about 53,000 pairs of song types from different corpora
  that share verse material

### Cultural & Geographic Analysis

- **Emotional Geography** — choropleth maps of 38 emotion families across 845 places
- **Treasure Legends** — 6,195 Estonian *varandusemuistendid* across 93 motif types
- **Verse Prosody** — metrical analysis of 2.34 million verses from SKVR, KR and JR using
  FinMeter 2.0.1
- **Song Type Explorer** — runosong types with geographic maps and co-occurrence analysis
- **Collector Explorer** — profiles of the 7,368 collectors who gathered the material

### Research Tools

- **Semantic Explorer** — 339,000+ annotated wordforms across three layers: 25 thesaurus
  domains, 26 emotion categories, and 26 named-entity categories
- **Thompson Motif Index** — 46,230 international folklore motifs linked to the runosong corpora
- **ATU Tale Type Index** — 2,247 folk tale types cross-referenced with the Estonian treasure
  legends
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
- [KR](https://github.com/sks190/KR) — Kirjalliset Runot, Finnish Literature Society and
  University of Helsinki (CC BY 4.0)
- JR — Julkaisemattomat Runot, Finnish Literature Society
- [ERAB](https://www.folklore.ee/regilaul/) — Estonian Folklore Archives of the Estonian
  Literary Museum
- Dictionary data from EKSS, EMS, IMS, ERLA, VMS, Seto, SMS, KKS and VKS

## Author

**Kaarel Veskis**
Estonian Folklore Archives of the Estonian Literary Museum / University of Tartu

## License

The RunoVerse web application code is proprietary. The underlying corpus data is subject to
the terms of the respective source archives (SKVR, KR, JR, ERAB).
