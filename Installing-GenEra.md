# Installation

`GenEra` can be installed using [Conda](#conda-installation). Alternatively, `GenEra` can also be installed using [Docker or Singularity](#docker-installation).


## Conda and mamba installation

GenEra can be installed with [conda](https://docs.conda.io/en/latest/ "conda") using the following commands:

```console
conda create -n genera
conda activate genera
conda install -c conda-forge -c bioconda genera
```
Alternatively, the user can install GenEra using [mamba](https://github.com/mamba-org/mamba "mamba") or [micromamba](https://mamba.readthedocs.io/en/latest/user_guide/micromamba.html "micromamba") (**recommended**):

```console
micromamba create -n genera
micromamba activate genera
micromamba install -c conda-forge -c bioconda genera
```

> [!NOTE]  
> Double-check that the latest version of `diamond` is installed. If not, run `conda update -c bioconda -c conda-forge diamond`

Once you finished, you can test whether genEra was installed correctly by running:

```console
wget https://github.com/josuebarrera/GenEra/raw/refs/heads/main/test_files.zip
unzip test_files.zip
bash test_installation.sh -i test_files
```

If all the tests appear as PASSED, then you are ready to use the software!

## Docker and Singularity installation

A [Docker image](https://hub.docker.com/r/josuebarrera/genera "docker image") can be pulled using the following command:

```console
docker pull josuebarrera/genera
```
GenEra can then be used through Docker by running the following command: 
```console
docker run --rm -v $(pwd):/working-dir -w /working-dir josuebarrera/genera genEra -q [query_sequences.fasta] -t [query_taxid] -b [path/to/nr] -d [path/to/taxdump]
```
Alternatively, the image can be converted to `.sif` format to run GenEra with Singularity: 
```console
singularity exec /path/to/genera_latest.sif genEra -q [query_sequences.fasta] -t [query_taxid] -b [path/to/nr] -d [path/to/taxdump]
```
