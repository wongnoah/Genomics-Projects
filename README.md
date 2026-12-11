# Genomics Projects

A collection of short bioinformatics projects I built to learn the field and because I enjoy it. Each one works through a real analysis from raw data to a result, using standard open-source tools on Linux.

These are learning projects, not publications. Datasets are small or public, results are meant to show that I understand the method, and I note limitations in each write-up. If you spot a mistake or have a suggestion, I'd welcome an issue or message.

**About me:** I'm Noah Wong, a University of Waterloo graduate (BSc Honours Biology, Bioinformatics option), based in Ontario, Canada. My interests are genomics, structural bioinformatics, and machine learning for biology.
Contact: [noahwong138@gmail.com](mailto:noahwong138@gmail.com)

---

## Projects

The projects are divided into a series of tasks. Each task has its own folder with a short write-up, the exact commands used, and the results.

<!-- Update the links below as folders are added. Keep "TBD" until a folder exists. -->

- [Task 1 - Learning the Linux command line and command-line BLAST](command-line-blast/)
- [Task 2 - Genome assembly](genome-assembly/)
- TBD - Task 3 - Genome annotation
- TBD - Task 4: Comparative genomics: synteny comparison of genomes
- TBD - Task 5: Comparative genomics: gene set comparison between two genomes
- Task 6 - Resequencing: variant calling from NGS data
- TBD - Task 7: Transcriptomics and detection of differentially expressed genes
- TBD - Task 8: 16S rRNA amplicon sequencing analysis using Kraken2 and Bracken
- [Structural bioinformatics - CYP1A1 vs CYP3A4: validation, superposition, and pocket geometry (course paper, revised)](structural-bioinformatics/)
- TBD - ChIP-seq data analysis
- TBD - GWAS
- TBD - Metagenomics: taxonomic and functional profiling
- TBD - Bacterial isolate genomics: antimicrobial resistance and typing
- TBD - Reproducible variant-calling workflow (Nextflow or Snakemake) benchmarked against a truth set
- TBD - Single-cell RNA-seq analysis of a public dataset
- TBD - Sequencing QC metrics database and dashboard (SQL with R or Python)
- TBD - Molecular dynamics of CYP1A1 and CYP3A4
- TBD - Benchmarking AI structure-prediction models on CYP-ligand complexes
- TBD - Small Python bioinformatics package with tests and continuous integration

---

## Requirements and software installation

### Operating system

The main requirement is a Linux-based environment such as Ubuntu. Any of these works:

- **A remote Linux server** that you have been given access to. If you have this, you are set.
- **A Linux virtual machine** on your own computer (for example with VirtualBox).
- **Windows Subsystem for Linux (WSL2)** if you use Windows.
- **A cloud virtual machine**, such as Google Compute Engine. Google offers [free credits](https://cloud.google.com/free/) for new accounts.

I recommend a current Ubuntu LTS release. Older releases such as Ubuntu 18.04 have reached end of life.

These projects were initially completed through a university-provided remote server. To make the workflows reproducible outside that server, I also created a local environment setup for WSL2 and macOS. See [set up the projects locally](setup/README.md) for the Windows and macOS instructions.

### Command-line and graphical tools

Most tools are text-based and run directly in the shell. A few are graphical (for example Tablet, Artemis, and FastQC) and are easiest to install on your own computer.

Each task folder lists its detailed software requirements at the top. If you would rather install everything in advance, these are the main graphical and analysis tools:

- [Tablet](https://ics.hutton.ac.uk/tablet/) - viewing read alignments
- [Artemis and ACT](http://sanger-pathogens.github.io/Artemis/Artemis/) - genome annotation and comparison viewers
- [Bandage](http://rrwick.github.io/Bandage/) - visualizing assembly graphs
- [R](https://www.r-project.org/) - statistics and plotting

Command-line tools are easiest to install with [conda or mamba](https://bioconda.github.io/) (Bioconda channel). Environment files are included in each task folder where applicable.

---

## How each task folder is organized

- `README.md` - the question, data source, methods, results, and limitations
- `commands.sh` or a workflow file - the exact commands so the analysis can be repeated
- `results/` - key figures and tables (large raw data files are not stored here)

Data are either public (with accession numbers given in each write-up) or supplied through coursework. Course-supplied data and answer keys are not redistributed in this repository.

---

## Acknowledgements

The task structure follows the University of Waterloo teaching materials from the [Doxey Lab "Learn Genomics in Linux" course](https://github.com/doxeylab/learn-genomics-in-linux). The write-ups, code, and any interpretation in this repository are my own. Credit for the original course design belongs to its authors.
