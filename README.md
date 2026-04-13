# RunoVerse

**A digital explorer for Finnic runosong (oral poetry) corpora.**

Explore 439,746 lemmas from 292,092 Finnish and Estonian runosong poems — with dictionary annotations, AI translations, similarity analysis, and 70+ analytical tools.

**[runoverse.org](https://runoverse.org/)**

---

## Key Statistics

| Metric | Value |
|--------|-------|
| Lemmas | 439,746 |
| Poems | 292,092 |
| Verse lines | 4.29 million |
| Wordform annotations | 15.3 million |
| Cognate pairs | 5,729 |
| Dictionary entries | 64,399 from 5 dictionaries |
| Treasure legends | 6,196 |
| Collection places | 803 |

## Source Corpora

- **SKVR** (*Suomen Kansan Vanhat Runot*) — 88,691 Finnish poems from the Finnish Literature Society
- **JR** (*Julkaisemattomat Runot*) — 103,158 unpublished Finnish poems
- **ERAB** (*Eesti Regilaulude Andmebaas*) — 100,243 Estonian poems from the Estonian Folklore Archives

## Features

### Lexicon & Dictionary

- **Lexicon Search** — faceted search across 439,746 lemmas with morphological annotations
- **Poem Reader** — read poems with word-level glosses, English translations, POS tags, and dictionary entries
- **Dictionary Explorer** — browse 64,000+ entries across 5 Estonian dialect dictionaries (EKSS, EMS, Idamurre, Seto, Moistatuste)
- **Cognate Explorer** — 5,729 Estonian-Finnish cognate pairs with network visualization

### Similarity Analysis (7 algorithms)

- **Poem-level:** TF-IDF cosine, Jaccard overlap, translation-pivot, sequence alignment, semantic embedding — with RRF fusion
- **Verse-level:** Jaccard, TF-IDF, translation, character bigram — with RRF fusion
- **Formulaic verse clustering** with geographic distribution analysis

### Cultural & Geographic Analysis

- **Emotional Geography** — choropleth maps of 36 emotion families across 803 places
- **Treasure Legends** — 6,196 Estonian *varandusemuistendid* across 93 motif types
- **Kalevala Meter Scansion** — prosodic analysis of 2.34M Finnish verses using FinMeter
- **Character Constellation** — force-directed network of runosong characters
- **Cross-Lingual Song Bridge** — 28,128 ET-FI verse pairs revealing shared heritage

### Research Tools

- **Semantic Explorer** — 704K+ annotated wordforms across 56 categories (GLiNER, GoEmotions, SetFit, NRC EmoLex, DepecheMood)
- **Thompson Motif Index** — 46,230 international folklore motifs linked to runosong tradition
- **ATU Tale Type Index** — 2,247 folk tale types cross-referenced with runosong
- **Sound Correspondences** — 324 ET-FI phonological patterns from 5,151 cognate pairs
- **Parallelism Explorer** — semantic parallelism in consecutive verse pairs

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Estonian morphology | EstNLTK 1.7.4 |
| Finnish morphology | Omorfi, Voikko, Stanza |
| AI annotations | DeepSeek-R1 (165K poems) |
| Semantic embeddings | GloVe-300d IDF-weighted |
| NER | GLiNER (bi-encoder) |
| Sentiment | GoEmotions, NRC EmoLex, DepecheMood |
| Domain classification | SetFit (MiniLM) |
| Finnish meter | FinMeter |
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
- [ERAB](https://www.folklore.ee/regilaul/) — Estonian Folklore Archives, Estonian Folklore Archives of the Estonian Literary Museum
- Dictionary data from EKSS, EMS, Idamurre, Seto, and Moistatuste dictionaries

## Author

**Kaarel Veskis**
Estonian Folklore Archives of the Estonian Literary Museum / University of Tartu

## License

The RunoVerse web application code is proprietary. The underlying corpus data is subject to the terms of the respective source archives (SKVR, JR, ERAB).
