Welcome to the eFISHent wiki!

## Installation

eFISHent can easily be installed using the bioconda-distributed package. To install conda/anaconda you can follow the installation procedure [here](https://www.anaconda.com/products/distribution). Then, in a new/custom environment ([described here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)) install eFISHent using:
```bash
conda install -c bioconda efishent
```

**Alternatively**, to get the nightly build you can directly install eFISHent from this repository. Only do this in case the latest bioconda release isn't yet up to date.
```bash
# Install other conda based dependencies
conda install -c bioconda bowtie jellyfish blast entrez-direct

# Clone the repository
git clone https://github.com/BBQuercus/eFISHent.git
cd eFISHent/

# Install development version
pip install -e .
```

## Usage

### Index building
While there is only one main workflow, the slightly more time intensive index creation step can be run ahead of time. Indexes are unique to each reference genome and can be created using:
```bash
eFISHent\
    --reference-genome <path to genome fasta file>\
    --build-indices True
```

### Passing gene sequence
The actual probe creating workflow will then not only require the reference genome but also the sequence against which probes should be designed. Probes can be passed in one of three ways:
* `--sequence-file` - Path to a fasta file containing the gene sequence
* `--ensembl-id` (& `--organism-name`) - Ensembl ID of gene of interest. Will be downloaded from Entrez. The organism name can also be passed to avoid some wonky organism gene's that have similar names, but isn't required.
* `--gene-name` & `--organism-name` - Instead of ensembl ID, both gene and organism name can be provided. The sequence will also be downloaded from Entrez.

### Run options for optimization
There are two ways in which the final set of probe candidates that passed filtering can be assigned/selected:
* "Greedy" - uses the next best possibility in line starting with the first probe. This has a time complexity of O(n) with n being the number of candidates. Therefore, even with very loosely set parameters and a lot of candidates, this will still be very fast. This is the default option.
* "Optimal" - uses a mathematical optimization model to yield highest coverage (number of nucleotides bound to a gene). This has a time complexity of O(n**2) meaning the more probes there are the exponentially slower it will get. Despite breaking the problem into chunks, this might be restrictively slow. However, you can set a time limit to stop the optimization process after a given amount of seconds. The resultant probes will be the best ones found so far.

### Off-target count table
To minimize the effect of off-targets, you can employ one of two strategies:
* Off-target minimization - using the maximum off-target flag, you can specify the maximum number of off-target bindings in the genome. By default this is set to zero meaning there aren't any known off-targets. However, for shorter or more repetitive genes, this might pose an issue which is why you can also use...
* Off-target weighting - if off-targets are unavoidable, you can provide three parameters to select how high their expression is allowed to get:
    * `--reference-annotation` - a GTF genome annotation file to know which genes correspond to which genomic loci
    * `--encode-count-table` - a `csv` or `tsv` file with any normalized RNA-seq count table format (FPKM, FPKM, TPM, etc.) as well as the encode ID matching the entries in the GTF file
    * `--max-expression-percentage` - the percentage of genes to be excluded sorted based on expression level (using the provided count table)

If you don't have your own RNA-seq dataset, you can download available datasets (make sure you're not using raw, but only normalized counts!) at [Gene expression omnibus](https://www-ncbi-nlm-nih-gov.ezproxy.u-pec.fr). Search for `RNA-seq` and the name of your organism/cell line. For example, searching for `drosophila melanogaster` will lead to [this](https://www-ncbi-nlm-nih-gov.ezproxy.u-pec.fr/geo/query/acc.cgi?acc=GSE206632) page where the "GSE206632_DESeq2_Results_RNAseq.csv.gz" file could be provided.

### General filtering parameters
There are a bunch of parameters that can be set to adjust filtering steps:
* `--min-length` & `--max-length` -
* `--min-tm` & `--max-tm` -
* `--min-gc` & `--max-gc` -
* `--formamide-concentration` - 
* `--na-concentration` - 
* `--kmer-length` & `--max-kmers` - 
* `--max-deltag` - 

### Full example


## FAQ

## 