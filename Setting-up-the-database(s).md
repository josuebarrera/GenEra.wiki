# Setting up the database(s)

Here are the instructions for setting up the query databases for using `GenEra` with [`DIAMOND`](https://github.com/bbuchfink/diamond "DIAMOND") and/or with [`Foldseek`](https://github.com/steineggerlab/foldseek "Foldseek").

## DIAMOND database setup

The latest versions of `diamond` (>= v2.1.14) are able to handle BLAST-formatted databases. Thus, the easiest way to download them is by using the script `update_blastdb.pl` available with the installation of `BLAST+`:
```console
update_blastdb.pl --source ncbi --decompress nr
```
NOTE: If the `nr` is too heavy for your available storage space, you can also download alternative database from the NCBI (e.g., `refseq_protein`, `swissprot`). Consider that `genEra` may estimate younger gene ages when using smaller databases. 

Then download the taxonomy dump from the NCBI:
```console
wget -N ftp.ncbi.nlm.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.tar.gz
mkdir -p taxdump && tar zxf new_taxdump.tar.gz -C ./taxdump
```

## Foldseek database setup

Foldseek uses 3D structure predictions in PDB format as input. So first make sure that you have structural predictions for each protein of your query species. This can be done using tools such as [AlphaFold](https://github.com/deepmind/alphafold "AlphaFold") or [OmegaFold](https://github.com/HeliXonProtein/OmegaFold "OmegaFold"). for example:
```console
omegafold query_sequences.fasta output_directory 
```
The folding prediction of each protein should be stored on independent PDB files within a single directory. Make sure all the PDB files are uncompressed before running the analysis! 

Once you have that, use Foldseek to download the AlphaFold database (warning: this database is huge):
```console
foldseek databases Alphafold/UniProt alphafoldDB tmp 
```
Finally, download the taxonomy dump from the NCBI:
```console
wget -N ftp.ncbi.nlm.nih.gov/pub/taxonomy/new_taxdump/new_taxdump.tar.gz
mkdir -p taxdump && tar zxf new_taxdump.tar.gz -C ./taxdump
```

Congrats, you should now have all the necessary databases to run `genEra`!