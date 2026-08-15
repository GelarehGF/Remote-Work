# Mapping the Structure of the Remote and Hybrid Work Literature

[![DOI](https://zenodo.org/badge/1279605570.svg)](https://doi.org/10.5281/zenodo.21940683)

This repository contains the computational workflow for a systematic review of
recent remote and hybrid work research. The study represents scientific papers
with document embeddings, constructs a semantic similarity network, detects
thematic communities, identifies structurally bridging papers, maps
psychosocial constructs, and examines the co-presence of benefit and risk
framings. A separate codebook-based analysis measures which employee- and
organization-level outcomes the literature engages.

The repository is shared in support of transparent peer review and
computational reproducibility. Author names and identifying citation metadata
are intentionally withheld during manuscript review.

## Research questions

The analytical workflow addresses four questions:

1. What thematic communities structure the remote and hybrid work literature?
2. Which papers occupy bridging positions between those communities?
3. Where are important psychosocial constructs located within the field's
   conceptual structure?
4. To what extent do individual papers engage benefit and risk framings
   simultaneously?

The outcome-coding extension asks an additional descriptive question: which
outcomes receive attention, and at what organizational level?

## Analytical design

The workflow combines several established approaches:

- **Scientific-document representation.** Titles and early full-text content
  are represented using SPECTER embeddings, a transformer model developed for
  scientific-document similarity [1].
- **Semantic network construction.** Papers are connected through a cosine
  *k*-nearest-neighbour graph.
- **Community detection.** The graph is partitioned with the Leiden algorithm,
  which improves the connectedness of communities identified through modularity
  optimization [2,3].
- **Bridging analysis.** Betweenness centrality is used to identify papers that
  connect otherwise separated regions of the literature [4].
- **Construct mapping.** Psychosocial concepts are represented as nodes in a
  co-occurrence network, with positive pointwise mutual information used to
  retain associations occurring above chance [5].
- **Benefit-risk co-presence.** Predefined lexical anchors are evaluated at
  multiple thresholds. These indicators represent thematic engagement rather
  than sentiment, endorsement, or causal effects [6,7].
- **Outcome engagement.** A deterministic codebook records whether outcome
  terminology is present in each paper. Presence is not interpreted as evidence
  that an outcome was empirically measured.

## Corpus status

The manuscript-facing results were produced from the final screened corpus of
**387 papers**. Two additional metaverse-focused records present in an
intermediate 389-paper index were excluded during final scope reconciliation.
The manuscript's reported community sizes, prevalence estimates, and outcome
coverage statistics correspond to the 387-paper analysis.

> **Repository reconciliation note:** the manifest currently checked into this
> branch still contains the intermediate 389-paper index. Until it is replaced
> by the final screened manifest and the pipeline defaults are updated, a fresh
> run of this branch will not reproduce the manuscript-facing 387-paper results.

Source PDFs are copyrighted and are not distributed in this repository. The
index preserves the required filename alignment so authorized users can run the
workflow against their local source collection.

## Repository structure

```text
.
├── main.py                     # command-line entry point
├── data/
│   └── corpus_index.csv         # ordered manifest (see reconciliation note)
├── src/remote_work/
│   ├── embeddings.py           # document-embedding stage
│   └── pipeline.py             # workflow orchestration
├── scripts/                    # RQ analyses, coding, and figures
├── tests/                      # preflight and alignment checks
└── outputs/                    # generated artifacts (not committed)
```

## Installation

Python 3.10-3.13 is supported.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

The embedding stage downloads the selected model on first use and can require
substantial time and memory.

## Running the workflow

Run the full analysis with an authorized local folder containing the indexed
PDFs:

```bash
python main.py run-all --pdf-dir "/absolute/path/to/pdfs"
```

Inspect the execution plan without running expensive stages:

```bash
python main.py run-all --pdf-dir "/absolute/path/to/pdfs" --dry-run
```

Individual stages can also be run separately:

```bash
python main.py prepare      --pdf-dir /path/to/pdfs
python main.py embed        --pdf-dir /path/to/pdfs
python main.py communities  --pdf-dir /path/to/pdfs
python main.py constructs   --pdf-dir /path/to/pdfs
python main.py prevalence   --pdf-dir /path/to/pdfs
python main.py outcomes     --pdf-dir /path/to/pdfs
python main.py jdr          --pdf-dir /path/to/pdfs
python main.py figures      --pdf-dir /path/to/pdfs
```

SPECTER is the manuscript's primary representation. MPNet is available as an
optional exploratory representation:

```bash
python main.py embed --model mpnet --pdf-dir /path/to/pdfs
```

## Main outputs

- `rq1_analysis/communities.csv`: paper-level community assignments
- `rq1_analysis/centrality.csv`: paper-network centrality measures
- `rq3_constructs/`: construct-network nodes, edges, and centralities
- `rq4_prevalence/`: per-paper benefit-risk co-presence and threshold analyses
- `outcome_coding.csv`: codebook-based outcome-engagement indicators
- `outcome_figures/` and `outcome_networks/`: generated visual summaries

Generated files retain the ordering of `corpus_index.csv`. Embedding arrays and
downstream tables must not be combined across corpus versions unless filename
alignment has been verified explicitly.

## Interpretation and reproducibility boundaries

This workflow maps the structure and vocabulary of a literature; it does not
estimate the causal effects of remote work. Community assignments depend on
network construction and partition choices. Lexical presence measures do not
capture negation, evaluative stance, study quality, or whether a construct was
operationalized as a measured variable.

The historical embedding-generation program was not preserved. The current
embedding module is a documented reconstruction using the indexed PDFs,
normalized embeddings, and explicit row-alignment checks; it should not be
interpreted as byte-identical to an unavailable historical implementation.

## Tests

```bash
PYTHONPATH=src python -m unittest discover -s tests
```

The current tests verify corpus-index uniqueness, source-file availability, and
index copying. Analytical regression tests should be run whenever network
weights, construct definitions, or corpus membership change.

## Peer-review citation

To protect author anonymity, the recommended citation is temporarily limited
to the project title and archived DOI:

> *Mapping the Structure of the Remote and Hybrid Work Literature: Computational
> Review Code and Data*. Zenodo. https://doi.org/10.5281/zenodo.21940683

Full author and affiliation metadata will be restored after peer review.

## Methodological references

1. Cohan A, Feldman S, Beltagy I, Downey D, Weld DS. SPECTER:
   document-level representation learning using citation-informed transformers.
   *Proceedings of ACL*. 2020:2270-2282.
   https://doi.org/10.18653/v1/2020.acl-main.207
2. Traag VA, Waltman L, van Eck NJ. From Louvain to Leiden: guaranteeing
   well-connected communities. *Scientific Reports*. 2019;9:5233.
   https://doi.org/10.1038/s41598-019-41695-z
3. Newman MEJ, Girvan M. Finding and evaluating community structure in
   networks. *Physical Review E*. 2004;69:026113.
   https://doi.org/10.1103/PhysRevE.69.026113
4. Freeman LC. A set of measures of centrality based on betweenness.
   *Sociometry*. 1977;40(1):35-41. https://doi.org/10.2307/3033543
5. Church KW, Hanks P. Word association norms, mutual information, and
   lexicography. *Computational Linguistics*. 1990;16(1):22-29.
6. Grimmer J, Stewart BM. Text as data: the promise and pitfalls of automatic
   content analysis methods for political texts. *Political Analysis*.
   2013;21(3):267-297. https://doi.org/10.1093/pan/mps028
7. Bestvater SE, Monroe BL. Sentiment is not stance: target-aware opinion
   classification for political text analysis. *Political Analysis*.
   2023;31(2):235-256. https://doi.org/10.1017/pan.2022.10
