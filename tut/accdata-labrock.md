
# Accessing Data 

## The data was deposited into GEO

In the paper "Profiling human breast epithelial cells using single cell RNA sequencing identifies cell diversity", Nguyen et al., Nature Comms, 2018, the authors have a section that says:

"**Data availability**. The authors declare that all data supporting the findings of this study are available within the article and its supplementary information files or from the corresponding author upon reasonable request. All RNAseq data quantified data matrices along with their associated meta data have been deposited in the GEO database under accession code GSE113197."

## Gene Expression Omnibus (GEO)

- https://www.ncbi.nlm.nih.gov/geo/
- GEO is a public functional genomics data repository supporting MIAME-compliant data submissions. Array- and sequence-based data are accepted. Tools are provided to help users query and download experiments and **_curated_** gene expression profiles.
  - Getting Started
    - How to Construct a Query (https://www.ncbi.nlm.nih.gov/geo/info/qqtutorial.html)
    - How to Download Data (https://www.ncbi.nlm.nih.gov/geo/info/download.html)

## Sequence Read Archive (SRA) 

- https://www.ncbi.nlm.nih.gov/sra
- The SRA 
  - Makes biological sequence data available to the research community to enhance reproducibility and allow for new discoveries by comparing data sets. 
  - Stores raw sequencing data and alignment information from high-throughput sequencing platforms, including 
    - Roche 454 GS System®, Illumina Genome Analyzer®, Applied Biosystems SOLiD System®, Helicos Heliscope®, Complete Genomics®, and Pacific Biosciences SMRT®
- The SRA Download Guide (https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/)
  - Download sequence data files using SRA Toolkit (https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/#download-sequence-data-files-usi)
    - [SRA Toolkit Github](https://github.com/ncbi/sra-tools)
    - [SRA Toolkit Docs](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc)


## Which data should we download?

Data from [Umbrella BioProject Accession Number PRJNA450409 and ID 450372](https://www.ncbi.nlm.nih.gov/bioproject/450372) for individuals 1, 2, & 3.

- Click on the number next to "SRA Experiments" & you will see the following:

GSM3096956: L4_I1_LUM_H12; Homo sapiens; RNA-Seq
1 ILLUMINA (Illumina HiSeq 2500) run: 1.9M spots, 371.8M bases, 198.6Mb downloads
Accession: SRX3941239

- GSM3096956 is one cell from individual 1
- there are 1.9M spots, a spot is a read
- a read is 100 nucleotides long 
- our sequencing has paired end reads, so there is a read1 and read2
- use the SRX... number in fastq-dump (see below)



The data from these three individuals have their own SubProject BioProject Accession Numbers, see table below.

| SubProject BioProject accession # | SubProject Title                                                             |
|------------------------|-------------------------------------------------------------------------------------|
| PRJNA450410            | Single Cell RNA sequencing of Adult Human Breast Epithelial Cells [Individual 4..7] |
| PRJNA450412            | Single Cell RNA sequencing of Adult Human Breast Epithelial Cells [C1_Individual_3] |
| PRJNA450371            | Single Cell RNA sequencing of Adult Human Breast Epithelial Cells [C1_Individual_2] |
| PRJNA450372            | Single Cell RNA sequencing of Adult Human Breast Epithelial Cells [C1_Individual_1] |

* this table was genereated with [Tables Generator](https://www.tablesgenerator.com/markdown_tables)

### What is a BioProject?

- A BioProject is a collection of biological data related to a single initiative, originating from a single organization or from a consortium. A BioProject record provides users a single place to find links to the diverse data types generated for that project. ([reference](https://www.ncbi.nlm.nih.gov/bioproject))
- One published paper can be an Umbrella project (aka SuperSeries) composed of SubSeries (or SubProjects) of BioProjects
- BioProject accession numbers always start with PRJNA (PRJNAxxxxxx)

### What should the data look like?

Each SubProject BioProject will have hundreds of thousands of files. Each file is a pair of short reads (strings) of DNA sequence with quality scores for each base (nucleotide).

You can see what they look like by going here: https://trace.ncbi.nlm.nih.gov/Traces/sra/?run=SRR7008752
- The tabs that should be selected (from the top of the page 1st) are:
  - Browse
    - Run Browser
      - Reads
        - Also, check the box "quality scores"

(Would someone please take a screenshot of this page and insert it here? Thank yo!)

### What is the file type/extension we want?

- **.fastq** 

- History: FASTA is a DNA and protein sequence alignment software package first described by David J. Lipman and William R. Pearson in 1985. Its legacy is the FASTA format which is now ubiquitous in bioinformatics. FASTA was for fast-all, FASTQ stands for fast-quality. FASTA files hold a string of nucleotides. FASTQ files hold a string of nucleotides with a quality score for each nucleotide.

### Big data warning

Start small, the average size of the fastq files in this set is ~ 500 mb. 

### Download fastq quickstart 

Install
```
conda install -c bioconda sra-tools 
```

Print 5 reads from one cell
```
fastq-dump -X 1 -Z --split-files -I SRX3941239
```

- -X upper limit of spots
- -Z stdout (spit out to terminal)
- --split-files splits the reads into read1 and read2 
- -I labels reads as 1.1 and 1.2
 