# Project plan 
This section describes the project plan. What will be done and how it will be done in the given time frame. 
# Overview of the project  
Should include: 
* Goals  
* Type of sample  
* Type of data 
*	Conclusions of the study

This project will reproduce the study described in the article *“The draft genome of tropical fruit durian Durio zibethinus”* made by Teh *et al.* 2017.
The goal in this study was to aquire more genetic knowledge about the famous durian fruit. The understanding of the underlying genomics and transcriptomics of the fruit is of great importance due to the major economical role it plays in China and parts of Southeast Asia. The results from this study is of value when trying to understand the function and the agronomy of this fruit.

In the context of this project, the goal is to get biologically interpretable results that hopefully is similiair to the results that Teh *et al.* got.  

for the genome assembly PacBio reads together with illumina reads will be used. The samples for this was taken from the stems of the durian fruit. The transcription analysis was made from Illumina reads of RNA samples taken from fruit arils, root, stem and leaves.  

# Which analyses / softwares
## Genome Assembly
### Canu
[Canu](https://canu.readthedocs.io/en/latest/) is a software used for whole genome assembly of noisy, long-read, single molecule sequences (good for data coming from PacBio).  

### Pilon
The software [Pilon](https://github.com/broadinstitute/pilon/wiki) uses short reads, in our case Illumina, to improve the assembly. It improves the assembly in many ways. Click the Pilon link for more information from their wiki. 

### MUMmer 
[MUMmer](http://mummer.sourceforge.net/manual/) is used for the evaluation of the assembly quality. The MUMmer plot should be extracted. The analysis is done with the output from the softwares nucmer and promer. 

## Transcriptome Assembly 
### Trinity 


# Time frame 
The time frame that will be used is seen below. The checkpoints are the deadlines of when these task have to be done. If a checkpoint is reached earlier then the specified date the work for completing the next checkpoint will be started. 
## Checkpoint 1, 4/4 - Project planning
Before this checkpoint a first draft of the project plan is going to be created. 

## Checkpoint 2, 12/4 - Genome Assembly.  
The program **Canu** will be used for genome assembly - 17 hours - 4 cores.
### Correcting the assembly using Illumina reads.
**Pilon** will be used for this - 30 min - 2 cores.
### Evaluation of the assembly quality. 
**MUMmer** can be used for the evaluation of the assembly quality. - 5 min - 1 core. 

## Checkpoint 3, 24/4 - Transcriptome Assembly.
**Trinity** will be used for the transcriptome assembly - 5.5 hours - 4 cores. 
### Trimming and quality checks of RNA reads. 
**FastQC** will be used for the Reads Quality Control and will be run before and after the trimming of the RNA reads.
**Trimmomatic** used for the pre-processing of the reads. 
 
## Checkpoint 4, 2/5 - Genome Annotation.
### Structural and functional annotation.
**Maker2** will be used for the annotation - 12 hours for the first rount, 4 cores. - 6 hours for the second round. 
### DNA mapping 
**BWA** will be used for the mapping of the DNA. - 1 hour - 2 cores. 

## Checkpoint 5, 2/7 - RNA mapping. 
**Tophat** will be used for the RNA mapping. - 5 hours - 2 cores. 
### Differential expression analyses. 
**Deseq2** will be used for this. 

# Data management plan
My plan is to keep the source-files of the data in a compressed format and with their original name in a folder data/raw_data. the trimmed data will also be in their original form in data/trimmed_data. There will be references to these datafiles with other names in the analysis subfolders. All of the analysis-folders will be namned beginning with a number depending on when they are done so that the structure will be easy to follow. The code will be kept in a separate folder as well, with an active version control via GitHub. 

# Author
* **Erik Olby** - *Owner of this repository and student at the genome analysis course.* 