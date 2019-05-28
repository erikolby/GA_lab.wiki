This section of the wiki describes what pipeline that was used, what results that where achieved and a discussion about these.
Things to include: our goals/hypotheses (where shall I put this?, enough with ProjectPlan?) 
# Pipeline 
(A section for each analysis you run (quality control, assembly, RNA mapping, etc)
with explanations on methods you are using, the results you got, a short discussion
about them, etc)

This section describes the different steps that have been done in this analysis. You will find everything in the order that it was done. *eg.* The pipeline starts with genome assembly, after the genome assembly we have the transcriptome assembly etc. 

## Genome Assembly 
### Assembly 
For the genome assembly the program **Canu** was used. For the script running this program, see the code section for the shellscript ["canu_genome_assembly.sh"](https://github.com/erikolby/GA_lab/blob/master/canu_genome_assembly.sh). 
Canu works by assembeling (in our case) PacBio-reads into contigs that represents our assembled genome (in this case only the assembly of scaffold 10). 

### Correction of the assembly 
For corrections of this assembly Illumina paired end reads was used. These had already been trimmed so no trimming was done on these sequences. Before the assembly could be corrected, the Illumina reads had to be aligned to the assembled scaffold. This was done with the program **BWA**. Before an aligning could be done the assembly first needed to be indexed. For this the following commands was used:
```
module load bioinfo-tools
module load bwa/0.7.8
bwa index -a bwtsw input_reference.fasta index_prefix 
``` 
Where the option bwtsw was used because of the large genome size of Durian. 
A shell-script was then used for the alignment. This script can be found [here](https://github.com/erikolby/GA_lab/blob/master/bwa_mem_align.sh). 
BWA generates a SAM-file as output which is a file format describing the sequence alignment. **Samtools** was then used to convert this SAM-file into the smaller format of BAM which is easier to work with. The file was then sorted and indexed. For this the following commands was used: 
```
module load bioinfo-tools
module load samtools 
samtools view -S -b bwa_alignment.sam > bwa_alignment.bam
samtools sort bwa_alignment.bam -o bwa_alignment.sorted.bam
samtools index -b bwa_alignment.sorted.bam
```
The program **Pilon** was then used for the correction of the assembly. Pilon uses the sorted and indexed alignment file of the Illumina reads as new evidence to correct the previously assembled scaffold. The script that was used to run Pilon can be found [here](https://github.com/erikolby/GA_lab/blob/master/pilon_run_script.sh). 
### Evaluation of the assembly quality 
The online tool [Quast](http://quast.bioinf.spbau.ru/) was used to do a quality assessment of the assembled genome. This was proved to be very fragmented, but the N50 value still had a reasonable amount of about 460 000. For more results and graphs see the result section. 
A quality assessment of the genome assembly from the article was also done because this was used in some of the further analyses. The result from this proved to be a lot better then the result from the self assembled genome with no fragmentation of the scaffold and one big contig.
  
## Transcriptome Assembly 
### Trimming Illumina-reads
Trimming of the transcriptome Illumina reads was done for one sample (only the sample SRR6040095 that was untrimmed). The software trimmomatic was used for this. The command that was run can be seen below: 
```
java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE /home/erol7379/genome_analysis/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz /home/erol7379/genome_analysis/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.2.fastq.gz /home/erol7379/genome_analysis/analyses/03_trascript_trimming/forward_paired.fq.gz /home/erol7379/genome_analysis/analyses/03_trascript_trimming/forward_unpaired.fq.gz /home/erol7379/genome_analysis/analyses/03_trascript_trimming/reverse_paired.fq.gz /home/erol7379/genome_analysis/analyses/03_trascript_trimming/reverse_unpaired.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```
Where the parameter "LEADING" means that the program cuts bases of the beginning of the read if below a threshold, "TRAILING" has the same function but acts on the end of the read. "SLIDINGWINDOW" analyses the read in a window-fashion, where if the average quality in the window goes below a threshold the part of the read is removed. "MINLEN" removes the read if it is shorter then the specified length.    
### Quality assessment of trimmed reads 
An assessment of the quality before and after the trimming of the reads was done with the program **FastQC** where the command used for this can be seen below:
```
module load bioinfo-tools
module load fastqc
fastqc /home/erol7379/genome_analysis/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.2.fastq.gz /home/erol7379/genome_analysis/data/raw_data/transcriptome/trimmed/

``` 
This proved to give an increase in the mean quality score in the bases at the end of the reads (it is normal for bases in the end of a read to have a lower quality score). See the result section for further results and discussion around these results.
### Pre-Assembly Work  
The trimmed Illumina reads was indexed using the program **Bowtie**. This program was executed using the following commands: 
```
module load bioinfo-tools 
module load bowtie2
bowtie2-build pilon_output.fasta bowtie_output_index
``` 
After the indexing of the files these where aligned to the assembled scaffold using the program **Tophat**. See the shellscript with the name tophat_script.sh for how to run this program in a loop over all of the indexed transcript samples.
These where then merged and sorted bam files blabla... 
### Assembly
Trinity and transrate for assembly quality assessment. 
## Genome Annotation

## RNA Mapping & Expression analysis


# Results 
Here I will write my results! Quast, QCanalysis, Annotation, transcriptome mapping etc. 
# Discussion 
(Any general thoughts, discussions, speculation, etc that you may have about the
project)
