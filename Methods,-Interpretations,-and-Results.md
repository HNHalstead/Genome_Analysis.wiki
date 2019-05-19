# Methods, Interpretations, and Results
##### _More details on running the code listed in steps below can be found in the README.md file contained within each folder_
<br>
<br>

## Analysis Overview
1. Genome assembly of Pac-Bio DNA reads using _Canu_  
2. Vizualization of Illumina DNA sequences with _FastQC_  
3. Trimmimg of Illumina reads using _Trimmomatic_  
4. Mapping Illumina reads to Pac-Bio Assembly:  
  4.1 Using _BWA-MEM_ to map    
  4.2 Converting _SAM_ files to _BAM_ using _SAMtools_  
  4.3 Creating a combined genome assembly from mapping using _Pilon_  
5. Annotation of the combined assembly:    
  5.1 Using _Prokka_ for structural and functional annotation  
  5.2 Synteny comparison Using _Artemis ACT_  
6. RNA Mapping:  
  6.1 For serum RNA using BWA-MEM  
  6.2 For BH RNA using BWA-MEM  
7. Counting RNA reads:  
  7.1 Converting _.gbk_ to _.gtf_ with _gbk2gtf.py_  
  7.2 Counting serum RNA reads using _HTseq-count_  
  7.3 Counting BH RNA reads using _HTseq-count_  
8. Differential expression using _DEseq2_ 

<br>
<br>

 ## 1. Genome assembly of Pac-Bio DNA reads using _Canu_
The first step is to assemble the long Pac-Bio reads of DNA. This will provide most of genome in the correct order.

<br>

##### Canu settings
###### Default settings were used
```
canu -p efaecium_canu_pac -d efaecium_canu_pac genomeSize=3.1m -pacbio-raw *.fastq.gz
```

<br>
<br>

## 2. Vizualization of Illumina DNA sequences with _FastQC_  
Doing an assembly provides most of the layout of the _E. faecium_ E745 genome in question, however there are gaps that still need to be filled. To correct the gaps in our Pac-Bio assembly, Illumina reads will be used. The Illumina reads were checked for quality before continuing.

<br>

Illumina DNA FastQC Commands

##### If FastQC module does'nt load correctly, this step can be done locally

###### Load Modules

```
module load bioinfo-tools

module load java

module load FastQC/0.11.5
```

<br>


Running FastQC
```
fastqc E745-1.L500_SZAXPI015146-56_1_clean.fq.gz

fastqc E745-1.L500_SZAXPI015146-56_2_clean.fq.gz
```

<br>
<br>

## 3. Trimming of Illumina reads using _Trimmomatic_ 
To have the most accurate data, results were "trimmed" out that fell below the thresholds provided below.

<br>

##### Settings for trimmming paired end reads

###### The quality scores are encoded in phred 33, which is a more recent version than the original that Trimmomatic also allows. The Sliding window is defined as 4 bp within a frame and Trimmomatic was set to trim when the average quality within a window fell below 27. Leading and trailing bases were trimmed if their quality was below 3. Adapters were removed from the fastq files using TruSeq3-PE.fa. The adapter remover searched over sections of 16 bp for seed matches while allowing up to 2 mismatches The seeds could then have been expanded to until reaching a score of 30, in which case they are clipped (typically 50-ish bp).

```
trimmomatic PE -phred33 E745-1.L500_SZAXPI015146-56_1_clean.fq.gz E745-1.L500_SZAXPI015146-56_2_clean.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_f_paired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_f_unpaired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_r_paired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_r_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:27 MINLEN:36
```
<br>
<br> 

## 4. Mapping Illumina reads to Pac-Bio Assembly:  
After the Illumina reads were pre-processed, they were ready to be mapped to the Pac-Bio assembly

#### 4.1 Using _BWA-MEM_ to map   
BWA-MEM was used to map the Illumina reads to the Pac-Bio reads.
<br> 

#### 4.2 Converting _SAM_ files to _BAM_ using _SAMtools_  
Due to the large size of the BWA-MEM output, a SAM file, it is costly to store and work with the BWA-MEM's output directly. Therefore, SAM files were converted to their binary equivalent, BAM files.

<br>

#### 4.3 Creating a combined genome assembly from mapping using _Pilon_ 
The mapping the Illumina reads to the Pac-Bio reads just says where the Illumina reads should line up. An additional step is needed to correct the gaped Pac-Bio assembly using _Pilon_. 

<br>
<br> 
## 5. Annotation of the combined assembly:
To fine genes most relevant to _E. faecium_ in BH versus serum, the genes in the genome must be identified or annotated.

<br>
    
#### 5.1 Using _Prokka_ for structural and functional annotation  
Prokka does both structural and function annotations of prokaryotic genomes.
<br>

#### 5.2 Synteny comparison Using _Artemis ACT_ 
To visualize the comparison between the annotated _E. faecium_ E745 genome with the _E. faecium_ reference genome, Artemis ACT was used
<br>
<br>
 
## 6. RNA Mapping:  
RNA is mapped to the assembled genome to show what the RNA reads represent (genes)
<br>

#### 6.1 For serum RNA using BWA-MEM 
RNA reads from serum are mapped for the purpose of differential expression analysis in a later step. 
<br>
#### 6.2 For BH RNA using BWA-MEM 
RNA reads from BH are mapped for the purpose of differential expression analysis in a later step.
<br>
<br>
 
## 7. Counting RNA reads:  
Counting the the RNA reads shows the significance of different genes.

<br>

#### 7.1 Converting _.gbk_ to _.gtf_ with _gbk2gtf.py_  
The .gff files that are often used with HTseq-count was corrupted. However, HTseq-count is able to count RNA reads taken from .gtf files. Therefore the prokka output .gbk files were converted to .gtf files so that they could be used in counting RNA reads
<br>

#### 7.2 Counting serum RNA reads using _HTseq-count_ 
Counting the RNA reads from serum to create counts for the test group.
<br>
 
#### 7.3 Counting BH RNA reads using _HTseq-count_ 
Counting the RNA reads from serum to create counts for the control group.
<br>
<br>


## 8. Differential expression using _DEseq2_ 
DEseq2 does statistical analysis using the gene counts taken from HTseq-count. This is done by setting the RNA taken from BH as the "control" group and setting the RNA taken from serum as the "treatment" group.

<br>
<br>