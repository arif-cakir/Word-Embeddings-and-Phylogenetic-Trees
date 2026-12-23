# ProtVec and Word2Vec on bacterial DNA

[Notebook](Word%20Embeddings%20and%20Phylogenetic%20Trees%20Application.ipynb) · [Thesis PDF](Word%20Embeddings%20and%20Phylogenetic%20Trees.pdf) · [Türkçe](docs/README.tr.md)

How closely do trees built from DNA sequences resemble a tree built from taxonomy labels? I compared five embedding-based trees with a reference tree for **51 Acidobacteriota records** from NCBI.

**The label order was closer to the reference for ProtVec than for Word2Vec in this run.** A tanglegram connects matching labels across two trees. Lower entanglement means those labels end up in more similar positions after the branches are reordered.

[![The original tanglegram connects the same 51 records in the taxonomy control on the left and ProtVec 0 on the right.](docs/control-vs-protvec-0.png)](docs/control-vs-protvec-0.png)

*Taxonomy control (left) and ProtVec 0 (right), from the 2024 notebook. [View the corresponding CBOW figure](docs/control-vs-cbow.png).*

| Comparison with the taxonomy control | Entanglement |
| --- | ---: |
| ProtVec 0 | 0.16 |
| ProtVec 1 | 0.19 |
| Word2Vec CBOW | 0.31 |
| Word2Vec Skip-gram | 0.33 |

The original ProtVec 2 comparison reused the ProtVec 0 tree. The updated code selects ProtVec 2 by name. The table includes only the four distinct comparisons in the saved run.

## What I compared

| Tree | Representation |
| --- | --- |
| Taxonomy control | Numeric codes for categories in NCBI lineage records |
| ProtVec 0, 1 and 2 | Three vector outputs from one BioVec model |
| Word2Vec Skip-gram and CBOW | Two Gensim architectures trained separately for each record |

I used Biopython and pandas to work with NCBI records. For each embedding method, I computed cosine similarities with scikit-learn and clustered the rows of that matrix with SciPy’s Ward linkage. I plotted the trees with Matplotlib and compared their leaf order with tanglegrams.

**Interpretation.** The control depends on how the taxonomy categories are numbered. Entanglement measures the arrangement of labels, so these scores cannot establish evolutionary relationships or quantify phylogenetic accuracy.

## Explore the analysis

- **[Notebook](Word%20Embeddings%20and%20Phylogenetic%20Trees%20Application.ipynb)** · Section 5 shows all six trees. Section 6 shows the comparisons and the logged scores.
- **[Thesis](Word%20Embeddings%20and%20Phylogenetic%20Trees.pdf)** · Pages 14–18 describe the experiment. Pages 19–23 compare the trees. The appendix includes the code and figures.

The notebook preserves the outputs from Python 3.9.18. The original NCBI table (`Acidobateriota.tsv`, as spelled in the code) is missing from this repository. You can inspect all six trees without installing anything. A full rerun requires that table, compatible library versions and an NCBI contact address in the `NCBI_EMAIL` environment variable.

## Thesis and earlier work

**Arif Çakır** · Mathematics Engineering, Istanbul Technical University · February 2024

My [earlier study](https://github.com/arif-cakir/GraduationProject) compared how two Word2Vec models grouped five languages. This project added a reference tree and a numerical comparison of leaf order.
