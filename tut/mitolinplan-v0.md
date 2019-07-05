
# Mitolin plan and current status

## Version summary

We are calling this pipeline version zero (v0).

Data science is very different from software engineering, so we don't know when we will officially declare a switch to version 1 or what the basis will be for that switch.  

V0 will involve the following main data processing steps

1. Data Pre-processing (alignment & annotation)
2. Somatic SNVs + Indels (variant calling - mitochondria)
3. vcf2fasta
4. Machine Learning (heirarchical clustering)

## 1. Data Pre-processing

Data pre-processing takes us from fastq files to aligned and annotated bam/sam files. There are 6 gatk tools to perform the required steps. Descriptions of the actions are below with tool names and links in parentheses.

For more details, see gatk Best Practices: [Data pre-processing for variant discovery](https://software.broadinstitute.org/gatk/best-practices/workflow?id=11165)

1. Make uBAM ([FastqToSam](https://broadinstitute.github.io/picard/command-line-overview.html#FastqToSam))
2. Align fastq to reference ([bwa](http://bio-bwa.sourceforge.net/) mem)
3. Merge alignment with uBAM ([MergeBamAlignment](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/picard_sam_MergeBamAlignment.php))
4. Mark duplicates & sort ([MarkDuplicatesSpark](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_hellbender_tools_spark_transforms_markduplicates_MarkDuplicatesSpark.php))
5. Recalibrate base quality scores ([BaseRecalibrator](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_hellbender_tools_walkers_bqsr_BaseRecalibrator.php))
generates a table
6. Apply recalibration ([ApplyBQSR](https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_hellbender_tools_walkers_bqsr_ApplyBQSR.php)) 
7. Generate graphs that compare Base Quality Scores before & after recalibration ([AnalyzeCovariates](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.7.0/org_broadinstitute_hellbender_tools_walkers_bqsr_AnalyzeCovariates.php))

### Example

For an example script, see "A gatk3 pipeline (fastq2vcf)", in the "Examples" section below


## 2. Somatic SNVs + Indels (variant calling - mitochondria options)

Somatic short variant discovery takes us from the aligned and annotated bam/sam files generated in pre-processing to variant call files (.vcf). 

For details, see gatk Best Practices: [Somatic short variant discovery (SNVs + Indels)](https://software.broadinstitute.org/gatk/best-practices/workflow?id=11146)

Be sure to choose the options relevant for mitochondrial DNA. 

### Example

For an example script, see "A gatk3 pipeline (fastq2vcf)", in the "Examples" section below


## 3. vcf2fasta

There are a number of packages that compress the data within a vcf file into a fasta file. The two front runners were: 

1. gatk FastaAlternateReferenceMaker (FARM)
2. htslib bcftools consensus

We decided use gatk's FARM first, since we are doing everything else with gatk in v0. The first run through was on a laptop. We are currently developing a script to perform FARM on multiple vcf files.

- DCL tutorial on using gatk FARM: [vcf2fasta.md](https://github.com/deepcelllineage/overview/wiki/vcf2fasta)
- 'Lab' notebook entry from the first attempts and successful implimentation of FARM: [20190613-farm-on-osxlaptop.md](https://github.com/deepcelllineage/mitolin/blob/master/nb/20190613-farm-on-osxlaptop.md)
- Notebook entry for running FARM on multiple vcf files: [20190617-farm-on-hpc.md](https://github.com/deepcelllineage/mitolin/blob/master/nb/20190617-farm-on-hpc.md)


## 4. Machine Learning (heirarchical clustering)

In the first instance, we plan to run mitochondria fasta files through scikitlearn dendogram to make a mitochondrial lineage tree (heirarchical clustering) and seaborn to show heatmaps of the differences between cells.

For more information, please see:

- DCL tutorial [ml.md](https://github.com/deepcelllineage/overview/wiki/ml)


## Examples

### A gatk3 pipeline (fastq2vcf)

The tools in steps 1 & 2 (above) are in the gatk4 library. Kerrigan Blake (PhD student, Lawson Lab) generously gave us a bash script that she used to run a variant call pipeline in early 2018(?) using gatk3. 

Kerrigan's script, with a couple changes is here: 
[mitolin/src/20190502-KB-gatk3-fastq2vcf.sh](https://github.com/deepcelllineage/mitolin/blob/master/src/20190502-KB-gatk3-fastq2vcf.sh)

The major differences between Kerrigan's script and the one linked above are:

1. A reduction in the quality score cut-off, from 40 to 20 and
2. A panel of normals variant call file was not used

You can view, download, and inspect 4 sets of files that were generated using this script from [Google Drive](https://drive.google.com/drive/folders/1umkYwhqOr6kp-nZyNr2WIp_S5ZLRU-NW?usp=sharing).

