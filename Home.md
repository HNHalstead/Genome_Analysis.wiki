# Genome_Analysis Motivation
#### A Repository for an Alternative Pipeline as used in _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum*_ for the sake of differential expression and other analysis (Zhang, 2017).

<br/>
<br/>

## About Genome Analysis Wiki Pages

  [Home](https://github.com/HNHalstead/Genome_Analysis/wiki)  :Introduction and overview of investigation and pipeline  

  [Methods and Intermediate Results](https://github.com/HNHalstead/Genome_Analysis/wiki/Methods-and-Intermediate-Results) :Explanation of settings used at each step of analysis and interpretation of intermediate results 

  [Questions Regarding Analysis Tools](https://github.com/HNHalstead/Genome_Analysis/wiki/Questions-Regarding-Analysis-Tools)  :Questions from lab manual answered 

  [Results and Discussion](https://github.com/HNHalstead/Genome_Analysis/wiki/Results-and-Discussion) :Explanation of final tools and outcomes followed by a more in-depth discussion of results

  [References](https://github.com/HNHalstead/Genome_Analysis/wiki/References) :Sources cited in text
 

## Introduction
<br>

![image](https://user-images.githubusercontent.com/47102761/58374947-ac80b600-7f48-11e9-8bcb-287aed7b6a47.png)

<br>

_E. faecium_ are a common commensal bacteria as part of the human microbiome. As with everything, there can be such a thing as having too many _E. faecium_ bacteria. The human body helps to keep the populations of bacteria within the gut microbiome in check, but in individuals with compromised immune systems the population of _E. faecium_ can go un-managed and grow out of control. When this happens, _E. faecium_ becomes pathogenic to the host as it uses up resources and makes its way to sterile locations within the human body. Normally, when a person becomes septic, antibiotics are given to kill off the pathogen.   
 
  
Vancomycin is a common antibiotic that is given to fight off gram-positive bacteria. Vancomycin disrupts the formation of the peptidoglycan wall by preventing the formation of crosslinks between peptidoglycan layers. This makes it an ideal antibiotic as it will not effect the human host as human cells do not have peptidoglycan in their cells. While it is an ideal antibiotic, it has been used so often that finding vancomycin restistant Enterococci (VRE) has become quite common. This is more-so becoming the case for antibiotics in general as they are overused and abused.    
   
Zhang and his team looked to study the essential genes in vancomycin resistant _Enterococci faecium_ to find the genes that are required for growth in human serum. The study compares _E. faecium_ E745 grown in brain-heart infusion (BHI) medium to _E. faecium_ E745 grown in human serum. The BHI medium is nutrient rich and therefore is not a very restrictive environment to grow _E. faecium_ while human serum is not a nutrient rich medium and therefore is more demanding of the bacteria. By seeing the what is more highly expressed in _E. faecium_ grown in human serum than in BHI, the team was able to find the genes essential for growth in human serum (Zhang, 2017).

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
9. Interpretation and Other Analysis**  


**See _Results and Discussion_ page for the interpretation of DEseq2 and other analysis results.

<br>
<br>


### The following schemas contain the workflow of analysis of E.faecium sequencing data to look at the fitness determinants of VRE growth in human serum. These steps are explained in more depth in the _Methods and Intermediate Results_ and _Results and Discussion_ pages.

###### Genome Assembly and Annotation was finished by 12.04.2019, Comparative genomics was finished by 25.04.2019, and RNA mapping was finished by 07.05.2019

<br>
<br>

![image](https://user-images.githubusercontent.com/47102761/57719529-42326080-7680-11e9-8a60-1cda986cbafa.png)
_fig.1 Key for diagrams below_

<br>
<br>

![image](https://user-images.githubusercontent.com/47102761/57718849-aeac6000-767e-11e9-843c-06927be4a67d.png)
_fig.2 Initial steps part 1_
_Genome assembly and annotation_

<br/>
<br/>


![image](https://user-images.githubusercontent.com/47102761/58373010-c27d7f00-7f26-11e9-8e6e-43a256c15d00.png)
_fig.3 Continuation of genome analysis_
_This schema continues from fig.1 so show steps with RNA_

<br/>
<br/>


