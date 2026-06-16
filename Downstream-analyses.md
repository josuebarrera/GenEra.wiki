# Using `GenEra` output

### Genomic studies

`GenEra` can be used for Genomic studies, such as looking at signatures of novelty and conservation along chromosomes (see [Manley et al., 2023](https://academic.oup.com/g3journal/article/13/6/jkad077/7097621)). Furthermore, the gene age maps ('phylomaps') themselves can inform signatures of molecular novelty during the evolutionary history of given organisms (see [Barrera-Redondo et al., 2023](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02895-z)).

'Phylomaps' made using GenEra or from previous studies using other tools have been assembled [here](https://github.com/HajkD/published_phylomaps).

### Transcriptomic studies

The [`myTAI`](https://github.com/HajkD/myTAI) package aims to provide a standard tool for Evolutionary Transcriptomics studies and relies on gene age estimate tables as input. The output of `GenEra` can easily be used for the gene age estimate tables for `myTAI`.

```r
# [TAXID] is used in place for the species of interest
[TAXID].data <-readr::read_tsv("[TAXID]_gene_ages.tsv")
[TAXID].PhyloMap <- 
  dplyr::select(
    [TAXID].data,
    Phylostratum = rank,
    GeneID = `#gene`
  )

# Then `myTAI::MatchMap()` can be used to create the PES object for downstream analysis, 
# given that the user has a gene expression matrix, i.e. `[TAXID].ExpressionMatrix`

[TAXID].PES <- 
  myTAI::MatchMap(
    [TAXID].PhyloMap, 
    [TAXID].ExpressionMatrix, 
    remove.duplicates = FALSE, 
    accumulate = NULL)

# To plot the TAI pattern

myTAI::PlotSignature(
  tidyr::drop_na([TAXID].PES))
```

### Annotating lineage-restricted genes

While older genes are easy to annotate due to their shared homology with model organisms, it is hard to assess the function of lineage-restricted genes, which by definition lack homology to other organisms. While you cannot annotate these genes in a "standard" way (e.g., BLAST against Swissprot or GO/KEGG enrichment analyses), there are still a couple of ways to infer their biological processes:

* Lineage-restricted genes often evolve through fast substitution rates, leading to processes such as [neofunctionalization](https://www.nature.com/articles/nrg3053) or [homology detection failure](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3000862). While these genes might be unique at the sequence level, they often retain the structural characteristics (i.e., protein domains) that make them functional. Therefore, you could use tools such as [InterProScan](https://www.ebi.ac.uk/interpro/search/sequence/) or [HMMER](https://www.ebi.ac.uk/Tools/hmmer/search/hmmscan) to find protein domains that could help you assess their function. You may also find [__de novo__ evolved genes](https://elifesciences.org/articles/53500) within your dataset, wich will likely lack any recognizable protein domains. However, __de novo__ genes have a [tendency to evolve transmembrane domains](https://www.nature.com/articles/s41467-020-14500-z), which you might find using those same tools.
* Another way to infer the structural features of these proteins is to search for structural similarity. For this, you can use tools such as [AlphaFold](https://alphafoldserver.com/) or [ESMFold](https://www.tamarind.bio/tools/esmfold) to predict the protein structure of your genes, and then search for strcutural similarity against Uniprot using [Foldseek](https://search.foldseek.com/search).
* Finally, [gene co-expression network analyses can be used to establish potential functional associations](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1010832) between lineage-restricted genes and older genes within the same transcriptional module. You can use [WGCNA](https://fuzzyatelin.github.io/bioanth-stats/module-F21-Group1/module-F21-Group1.html) alongside several RNAseq libraries to infer transcriptional modules, and assess the function of each module by doing a [GO enrichment analysis](https://geneontology.org/docs/go-enrichment-analysis/). If your lineage-restricted gene of interest is highly connected to other genes whose functions are known, this can give you a reasonable idea of its putative biological function.