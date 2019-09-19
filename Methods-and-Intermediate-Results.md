
### _*More details on running the code listed in steps below can be found in the README.md file contained within each folder_

<br>
<br>

## Analysis Overview
1. Genome assembly of Pac-Bio DNA reads using _Canu_  
2. Vizualization of Illumina DNA sequences with _FastQC_  
3. Trimming of Illumina reads using _Trimmomatic_  
4. Mapping Illumina reads to Pac-Bio Assembly:  
  4.1 Using _BWA-MEM_ to map    
  4.2 Converting _SAM_ files to _BAM_ using _SAMtools_  
  4.3 Creating a combined genome assembly from mapping using _Pilon_    
  4.4 QUAST 
5. Annotation of the combined assembly:    
  5.1 Using _Prokka_ for structural and functional annotation  
  5.2 Using _eggNog-Mapper_ for functional annotation  
  5.3 _Artemis ART_ and _ACT_ used for Visualization and Synteny
6. RNA Mapping:  
  6.1 For serum RNA using BWA-MEM and converted to to BAM using SAMtools 
  6.2 For BHI RNA using BWA-MEM and converted to to BAM using SAMtools 
7. Counting RNA reads:  
  7.1 Converting _.gbk_ to _.gtf_ with _gbk2gtf.py_  
  7.2 Counting serum RNA reads using _HTseq-count_  
  7.3 Counting BHI RNA reads using _HTseq-count_  
8. Differential expression using _DEseq2_   
9. Interpretation and Other Analysis*  


* See _Results and Discussion_ page for the interpretation of DEseq2 and other analysis results.

<br>
<br>

 ## 1. Genome assembly of Pac-Bio DNA reads using _Canu_
The first step is to assemble the long Pac-Bio reads of DNA. This will provide most of genome in the correct order.

<br>

##### Canu settings
###### Default settings were used for Canu (Koren, 2017).
```
canu -p efaecium_canu_pac -d efaecium_canu_pac genomeSize=3.1m -pacbio-raw *.fastq.gz
```

<br>
<br>

## 2. Vizualization of Illumina DNA sequences with _FastQC_  
Doing an assembly provides most of the layout of the _E. faecium_ E745 genome in question, however there are gaps that still need to be filled. To correct the gaps in our Pac-Bio assembly, Illumina reads will be used. The Illumina reads were checked for quality before continuing.

<br>

Illumina DNA FastQC Commands

##### If FastQC module does'nt load correctly, this step can be done locally (Andrews, 2017).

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

![image](https://user-images.githubusercontent.com/47102761/58172718-99948a00-7c99-11e9-8d78-fbf08aec86e9.png)
###### Example of one of the files before being trimmed to a quality threshold.


<br>
<br>

## 3. Trimming of Illumina reads using _Trimmomatic_ 
To have the most accurate data, results were "trimmed" out that fell below the thresholds provided below.

<br>

##### Settings for trimmming paired end reads

###### The quality scores are encoded in phred 33, which is a more recent version than the original that Trimmomatic also allows. The Sliding window is defined as 4 bp within a frame and Trimmomatic was set to trim when the average quality within a window fell below 27. Leading and trailing bases were trimmed if their quality was below 3. Adapters were removed from the fastq files using TruSeq3-PE.fa. The adapter remover searched over sections of 16 bp for seed matches while allowing up to 2 mismatches The seeds could then have been expanded to until reaching a score of 30, in which case they are clipped (typically 50-ish bp) (Lohse, 2014).

```
trimmomatic PE -phred33 E745-1.L500_SZAXPI015146-56_1_clean.fq.gz E745-1.L500_SZAXPI015146-56_2_clean.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_f_paired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_f_unpaired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_r_paired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_r_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:27 MINLEN:36
```
<br>
<br>

![image](https://user-images.githubusercontent.com/47102761/58173186-fe041900-7c9a-11e9-94e9-80f5473d020c.png)    

###### The same sequence as was in the previous image of created with FASTqc is here after being processed by Trimmomtatic. The initial image showed that the sequence was of decent quality, but for the sake of demonstrating Trimmomatic, a decently low threshold was set for a quality score of 27. The difference between images reflects this on the left hand side of where the later parts of the sequence drops in quality.

<br>
<br> 

## 4. Mapping Illumina reads to Pac-Bio Assembly:  
After the Illumina reads were pre-processed, they were ready to be mapped to the Pac-Bio assembly.

<br>

#### 4.1 Using _BWA-MEM_ to map   
BWA-MEM was used to map the Illumina reads to the Pac-Bio reads.

<br>

##### Settings for BWA-MEM Genome alignment
###### First the fasta contigs are indexed to create a collection of files that will be used to create the alignment by BWA. The -M flag is used to reinforce the idea that longer hits are prioritized in the alignment (Li H, 2009).
```
bwa index -p efaecium_illum_pac_map efaecium_canu_pac.contigs.fasta
bwa mem -M efaecium_canu_pac.contigs.fasta E745-1.L500_SZAXPI015146-56_clean_trim_f_paired.fq.gz E745-1.L500_SZAXPI015146-56_clean_trim_r_paired.fq.gz > aln-illumina_to_pac.sam
```

<br>

#### 4.2 Converting _SAM_ files to _BAM_ using _SAMtools_  
Due to the large size of the BWA-MEM output, a SAM file, it is costly to store and work with the BWA-MEM's output directly. Therefore, SAM files were converted to their binary equivalent, BAM files. SAMtools sort takes the random order os sequence alignments and corrects them to more accurately reflect the order of the alignments in the genome. SAMtools index takes a sorted file and indexed the genome such that alignments which overlap at specific regions can be more quickly extracted. This is particularly helpful for genome viewers (Li H, 2009).


##### Settings for SAMtools
###### SAMtools view is the tools that converts the large _.sam_ file to a smaller _.bam_ file. 

```
samtools view -bS aln-illumina_to_pac.sam > aln-illumina_to_pac.bam
samtools sort aln-illumina_to_pac.sam > aln-illumina_to_pac.bam
samtools index aln-illumina_to_pac.bam
```

<br>

#### 4.3 Creating a combined genome assembly from mapping using _Pilon_ 
The mapping of Illumina reads to the Pac-Bio reads just says where the Illumina reads should line up. An additional step is needed to correct the gaped Pac-Bio assembly using _Pilon_. 


##### Settings for Pilon
###### The default settings for Pilon were already the desired settings such as using paired-end fragments (Walker, 2014).
```
pilon --genome efaecium_canu_pac.contigs.fasta --frags aln-illumina_to_pac.bam --outdir combined_alignment --output combined_alignment
```

<br>


4.4 QUAST 
Quast visualizes the results of the assembly such that it can be compared to the reference.

##### Settings for QUAST
###### The settings for quast are very simple in that they just indicate which gene is the reference in in the visual analysis (Gurevich, 2013).

```
python quast.py e_faecium_ref_seq.fasta -r combined_alignment.fasta -o quast_results_comb_to_ref
```

![image](https://user-images.githubusercontent.com/47102761/58158523-ea48ba80-7c7a-11e9-8da4-8fc08516cd92.png)
###### The GC content fits within the spectrum of _E. faecium_ E.745 as this results shows 37.79 and the range of _E. faecium_ is in general around 38~  (Zhong, 2017). The length of the genome in the original experiment was 2,765,010 nucleotides, but in this analysis the length of the genome was 2,773,702 nucleotides (Zhang 2017). This difference are likely from a difference in settings used in the different steps hither to this one. Since the original paper did not publish these, this is only speculation.



<br>
<br> 

## 5. Annotation of the combined assembly:
To find genes most relevant to _E. faecium_ E745 in BHI versus serum, the genes in the genome must be identified or annotated.

<br>
    
#### 5.1 Using _Prokka_ for structural and functional annotation  
Prokka does both structural and function annotations of prokaryotic genomes.


##### Settings for Prokka
###### Prokka is a convenient tool to use when applicable as is was specifically designed to work for prokaryotic annotations. Therefore in this instance, special settings were not needed as the annotation tools itself was specific to the needs of annotating the _E. faecium_ E745 genome (Seemann, 2014). 
```
prokka --outdir prokka_combined_align --prefix e_faecium_combined_align_annot combined_alignment.fasta
```

<br>


#### 5.2 _Artemis ART_ and _ACT_ used for Visualization and Synteny
To visualize the comparison between the annotated _E. faecium_ E745 genome with the _E. faecium_ reference genome, Artemis ACT was used. Artemis ART was used to visualize the functional and structural annotations of E. faecium

##### Settings for Synteny Comparison
###### First a blast database is made such that the our genome assembly could have a file to compare to. Then a file was made specifically to be viewed in Artemis ACT. The -outfmt flag was used to format the output as tabular, which was formatting option 6 (Carver, 2015). 
```
makeblastdb -in e_faecium_ref_seq.fasta -dbtype 'nucl' -out db/ref_db -parse_sequids
blastn -db e_faecium_ref_seq.fasta -query combined_alignment.fasta -outfmt 6 > e_faecium_vs_ref.act
```
###### Artemis Act is run simply by the command "act". The user then controls what is being displayed in the user interface box.
```
act
```

<br>

![image](https://user-images.githubusercontent.com/47102761/58253407-b0ee7880-7d68-11e9-9e3b-d99cae588a22.png)
###### This image is zoomed far out to show the general result of synteny comparison between the alignment done as processed in the experiment vs the reference genome for _E. faecium_. The red regions represent areas of similarity between the genomes where the sequences are present in the same orientation. The blue regions are representative of inversions between the sequences.

<br>

##### Settings for Functional and Structural Visualization from Prokka Using Artemis Art
###### Artemis Act is run simply by the command "art". The user then controls what is being displayed in the user interface box (Carver, 2015). 


```
art
```
<br>
<br>

![image](https://user-images.githubusercontent.com/47102761/58254197-80a7d980-7d6a-11e9-87b0-ea6269195028.png)
###### Visualization of the structural and functional annotation by prokka. 
<br>
<br>

#### 5.3 Using _eggNog-Mapper_ for functional annotation
An additional annotator was used to create an input file for a pathway mapper.

##### Settings for eggNog-Mapper
###### The web-tool was used according to the settings below.
![image](https://user-images.githubusercontent.com/47102761/58257611-82c16680-7d71-11e9-953e-d6e5189aa9f2.png)

<br>
<br>

![image](https://user-images.githubusercontent.com/47102761/58274191-a5b04280-7d92-11e9-9026-5b0bd96859de.png)
eggNog-Mapper output gene names, likely functions, e-scores, kegg numbers, etc.

<br>
##### Results of this will be discussed further in the _Results and Discussion_ page.

<br>
<br>

## 6. RNA Mapping:  
RNA is mapped to the assembled genome to show what the RNA reads represent, genes.

<br>

#### 6.1 For serum RNA using BWA-MEM and converted to to BAM using SAMtools
RNA reads from serum are mapped for the purpose of differential expression analysis in a later step. 

##### Settings for serum RNA using BWA-MEM and SAMtools
###### The code below was run three times for the three runs of RNA. Although only one run was included below, the settings were the same for the three runs of serum RNA. The file _sbatch_script_6.1_rna_serum_map_bwa.sh_ contains the code to process all 3 runs of serum RNA. 
Using BWA-MEM, the fasta contigs are indexed to create a collection of files that will be used to create the alignment by BWA. The -M flag is used to reinforce the idea that longer hits are prioritized in the alignment. The output of BWA-MEM, a SAM file, was then piped into SAMtools.
During file conversion of large SAM files to smaller BAM, default settings were used to sort the alignments within the file by the leftmost coordinates (Li H, 2009).
```
bwa index -p efaecium_rna_serum_map_ERR1797969 /home/hoha8653/GenomeAnalysis/genome_soft/map_illu_pac/combined_alignment/combined_alignment.fasta
bwa mem -M efaecium_rna_serum_map_ERR1797969 trim_paired_ERR1797969_pass_1.fastq.gz trim_paired_ERR1797969_pass_2.fastq.gz | samtools sort -o output_rna_serum_map_ERR1797969.bam
```

<br>

####  6.2 For BHIRNA using BWA-MEM and converted to to BAM using SAMtools
RNA reads from BHI are mapped for the purpose of differential expression analysis in a later step.

##### Settings for BHI RNA using BWA-MEM and SAMtools
###### The code below was run three times for the three runs of RNA. Although only one run was included below, the settings were the same for the three runs of BHI RNA. The file _sbatch_script_6.1_rna_bh_map_bwa.sh_ contains the code to process all 3 runs of BHI RNA. 
Using BWA-MEM, the fasta contigs are indexed to create a collection of files that will be used to create the alignment by BWA. The -M flag is used to reinforce the idea that longer hits are prioritized in the alignment. The output of BWA-MEM, a SAM file, was then piped into SAMtools.
During file conversion of large SAM files to smaller BAM, default settings were used to sort the alignments within the file by the leftmost coordinates (Li H, 2009).

```
bwa index -p efaecium_rna_bh_map_ERR1797972 /home/hoha8653/GenomeAnalysis/genome_soft/map_illu_pac/combined_alignment/combined_alignment.fasta
bwa mem -M efaecium_rna_bh_map_ERR1797972 trim_paired_ERR1797972_pass_1.fastq.gz trim_paired_ERR1797972_pass_2.fastq.gz | samtools sort -o output_rna_bh_map_ERR1797972.bam
```

<br>
<br>
 
## 7. Counting RNA reads:  
Counting the the RNA reads shows the significance of different genes.

<br>

#### 7.1 Converting _.gbk_ to _.gtf_ with _gbk2gtf.py_  
The .gff files that are often used with HTseq-count was corrupted. However, HTseq-count is able to count RNA reads taken from .gtf files. Therefore the prokka output .gbk files were converted to .gtf files so that they could be used in counting RNA reads.


##### gbk2gtf.py Settings
###### This script is a simple tool that only converts a .gbk file to a .gtf file so no special settings were used (Pryszcz).

```
cat e_faecium_combined_align_annot.gbk | 7.1_gb2gtf.py > e_faecium_combined_align_annot.gtf
```

<br>

#### 7.2 Counting serum RNA reads using _HTseq-count_ 
Counting the RNA reads from serum to create counts for the test group.


##### Settings for HTseq-count with serum RNA reads
###### The code below was run three times for the three runs of serum RNA. Although only one run was included below, the settings were the same for the three runs of serum RNA. The file _sbatch_script_7.2_rna_serum_htseq_count.sh_ contains the code to process all 3 runs of serum RNA. SAMtools view was used enable BAM files to be directly used by HTseq-count, however HTseq-count still requires this to be specified after the flag --format. The flag --type CDS indicates that HTseq-count is to count the coding sequences (Pyl, 2015).

```
samtools view output_rna_serum_map_ERR1797969.bam | htseq-count --format bam --type CDS  output_rna_serum_map_ERR1797969.bam /home/hoha8653/GenomeAnalysis/genome_soft/map_illu_pac/combined_alignment/prokka_combined_align/e_faecium_combined_align_annot.gtf > rna_serum_ERR1797969_counts.txt
```

<br>
 
#### 7.3 Counting BHI RNA reads using _HTseq-count_ 
Counting the RNA reads from serum to create counts for the control group.


##### Settings for HTseq-count with BHI RNA reads
###### The code below was run three times for the three runs of BHI RNA. Although only one run was included below, the settings were the same for the three runs of BHI RNA. The file _sbatch_script_7.3_rna_bh_htseq_count.sh_ contains the code to process all 3 runs of BHI RNA. SAMtools view was used enable BAM files to be directly used by HTseq-count, however HTseq-count still requires this to be specified after the flag --format. The flag --type CDS indicates that HTseq-count is to count the coding sequences (Pyl, 2015).

 
```
samtools view output_rna_bh_map_ERR1797972.bam | htseq-count --format bam --type CDS  output_rna_bh_map_ERR1797972.bam /home/hoha8653/GenomeAnalysis/genome_soft/map_illu_pac/combined_alignment/prokka_combined_align/e_faecium_combined_align_annot.gtf > rna_bh_ERR1797972_counts.txt
```

<br>
<br>


## 8. Differential expression using _DEseq2_ 
DEseq2 does statistical analysis using the gene counts taken from HTseq-count. The input data is not yet normalized as DEseq2 normalizes data upon it being read in with DEseq2. Outliers are also removed during the initialization of the data.


##### Settings for DEseq2
###### Differential expression was done by setting the RNA taken from BHI as the "control" group and setting the RNA taken from serum as the "treatment" group in DEseq2 (Love, 2014).
 

```
directory <- "C:/Users/holly/OneDrive/Documents/GitHub/Genome_Analysis/6_RNA_mapping/output"

#sampleFiles <- grep("count",list.files(directory),value=TRUE)

sampleFiles<-c('rna_bh_ERR1797972_counts.txt', 'rna_bh_ERR1797973_counts.txt', 'rna_bh_ERR1797974_counts.txt', 'rna_serum_ERR1797969_counts.txt', 'rna_serum_ERR1797970_counts.txt', 'rna_serum_ERR1797971_counts.txt')
sampleCondition<- c('control', 'control', 'control', 't1', 't2', 't3')
#sampleCondition <- sub("(.*count.txt).*","\\1",sampleFiles)
sampleTable <- data.frame(sampleName = sampleFiles,
                          fileName = sampleFiles,
                          condition = sampleCondition)
```
###### First a data frame was created in the format required by DEseq2. The BHI RNA count files were set as the "control" files and the serum are considered the treatment.
<br>

```
ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                       directory = directory,
                                       design= ~ condition)
```

###### The data was then read in as a DESeq dataset (dds) from a HTseq-Count file.

<br>

```   
dds<-DESeq(ddsHTSeq)
keep <- rowSums(counts(dds)) >= 10
dds <- dds[keep,]
```
###### The data set was reduced to just genes with counts of 10 or greater as less would make it harder to interpret fold changes as being significant.

<br>


### The final results, the results from DEseq-2, can be seen on the _Results and Discussion_ page.


<br>
<br>