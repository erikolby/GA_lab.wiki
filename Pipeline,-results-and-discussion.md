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
After the indexing of the files these where aligned to the assembled scaffold using the program **Tophat**. See the shellscript with the name [tophat_script.sh](https://github.com/erikolby/GA_lab/blob/master/tophat_script.sh) for how to run this program in a loop over all of the indexed transcript samples.
The created BAM-files ending with 92 (reads from leaf), 93 (reads from root), 96 (reads from stem) and 97 (reads from aril) where then merged and sorted with the software **Samtools**. The commands for how to do this can be seen below: 
```
module load bioinfo-tools
module load samtools
samtools merge merged_tophat_out.bam *.bam
samtools sort merged_tophat_out.bam -o /home/erol7379/genome_analysis/analyses/04_tophat_transcript_mapping/merged_sorted_outfile/merged_sorted_outfile.bam

```
Where the merge command was done in a folder where all of the desired bam files to be merged where located. 
### Assembly
For the assembly of the transcriptome the program **Trinity** was used. This program uses the merged and sorted bam-files that are aligned to the scaffold to try to assemble the transcriptome. Ei. I used a genome guided approach. The Max intron length was set to 10000 bases because this was the max intron length in [this](https://www.cell.com/molecular-plant/pdf/S1674-2052(14)60785-1.pdf) article where they investigated, to Durian, the related species *G. raimondii* (cotton). The software **Transrate** was then used to check the quality of the created transcriptome assembly. Transrate proved to give logical results in form of number of sequences and N50-value, therefore the assembled transcriptome was used in further analyses. 
## Genome Annotation
### Structural Annotation
The pipeline for the structural annotation that was followed was this: 
First running **MAKER** with EST-evidence in the form of the assembled transcriptome. Then train the gene predictor SNAP based on these results. After this run MAKER again but also with the model that SNAP created (in this step I did not use the EST evidence). Then repeat these two steps again, running SNAP again and then MAKER. 
After MAKER has been run three times the gene predictor AUGUSTUS is trained on the result. MAKER is then run with the AUGUSTUS results and the parameter "keep_preds=1" (=1 means that it is turned on). 
In the last step MAKER is run (together with the evidence from SNAP and AUGUSTUS) with the evidence from the gene predictor GeneMark. 
When running MAKER the first time this command was run in order to create all of the control-files for MAKER: 
```
module load bioinfo-tools 
module load maker 
maker -CTL
```
The created control file with the name "maker_opts.ctl" was then modified so that the path to the assembled genome was set as well as the path to the EST-evidence (in the form of the assembled trascriptome) and a specification this was an eukaryote organism. Because there was EST evidence the parameter "est2genome" was set to 1.
MAKER was then run in the same directory as these control files. The bash-script for running MAKER is on this repository called [maker_script.sh](https://github.com/erikolby/GA_lab/blob/master/maker_script.sh) 
The following commands was done in order to train SNAP on the evidence from the MAKER run: 
```
gff3_merge -d name_of_my_assembly_datastore_index.log
maker2zff name_of_my_assembly.all.gff
fathom genome.ann genome.dna -validate > snap_validate_output.txt
fathom genome.ann genome.dna -categorize 1000
fathom uni.ann uni.dna -export 1000 -plus
forge export.ann export.dna
hmm-assembler.pl name_of_my_assembly . > name_of_my_assembly.hmm
```  
The first *gff3_merge* command creates a single GFF3-file that contains all of the current gene predictions from that MAKER-round. The *maker2zff* command creates the *genome.ann* and the *genome.dna* files that contains information of the annotated sequences (introns exons etc).
*fathom* with the flag *-validate* checks if the files have any sequences that have reported an error. In that case these have to be removed. 
*-categorize* breaks the sequence into fragments so there is one gene per sequence. and the number "1000" means that we will have a maximum of that many bases on each side of the genes. 
[*-export*](https://github.com/KorfLab/SNAP) with the flag *-plus* makes the unigenes into plus stranded sequences. The program *forge* is used for parameter estimation. 
*hmm-assembler.pl* builds the hidden markov model that is used in the new round to increase the annotating power of MAKER.
The commands for the gene predictor **AUGUSTUS**: 
```
cp -r /sw/apps/bioinfo/augustus/3.2.3/rackham/config/* config/
chmod -R 0777 species/arabidinopsis/
zff2augustus_gbk.pl > augustus.gbk
perl randomSplit.pl augustus.gbk 100

etraining --species=arabidinopsis augustus.gbk.train
augustus --species=arabidinopsis augustus.gbk.test | tee first_training.out
optimize_augustus.pl --species=arabidinopsis augustus.gbk.train --AUGUSTUS_CONFIG_PATH=/path_to_config_file
```    
Firstly the config folder needed to be added to a place where it could be modified by me in UPPMAX. And the arabidinopsis folder was given the correct permissions with the chmod command. It is this model species that is used as a species during this run, this is because its genome is somewhat similar to the one of Durian. 
*Eraining* trained augustus and after this command the training was evaluated and output from the test was saved to the file "first_training.out". 
*Optimize_augustus.pl* was used to improve the prediction parameters. 
After the optimizing step the training and evaluation step should be repeated and a comparison between this evaluation and the previous one can be done. 
MAKER can then be re-run with the gene predictions from AUGUSTUS. To do this in the MAKER opts control-file the *augustus_species* option first needs to be set to in my case "arabidinopsis". 
**GeneMark** should then be able to run with a command similar to this: 
```
gmes_petap.pl -ES -cores 4 -sequence /path/to/my/assembly.fasta
```      
In the MAKER opts control-file the parameter *gmhmm* can then be set to the path to the HMM file generated from GeneMark. 
In my case running AUGUSTUS and GeneMark was not done because of problems with running the optimze_augustus.pl script timing out. The annotated file from the authors of the article was instead downloaded from NCBI for further analysis. 
### Functional Annotation
For functional annotation the software **eggNOG-mapper** was used for functional annotation of both the downloaded structural annotation and for the faulty annotation that was generated from the MAKER-SNAP rounds. No genes of interest was found this way.   
## RNA Mapping & Expression analysis
### Counting the number of transcripts
To be able to map reads to the annotated scaffold the transcriptome samples (the same four as before) had to be aligned to the assembled scaffold done by the article authors. This was following the same workflow as before indexed using BowTie and then aligned by TopHat. Samtools was then used for sorting the resulting files (this was done on the default by name). The annotated file in gff-format was converted to gtf through the software **Cufflinks**: 
```
module load bioinfo-tools 
module load cufflinks
gffread my.gff3 -T -o my.gtf
```
This was done so the file could be use as an input to the program **htseq-count** which is used to count the number of transcripts that map to a specific annotated gene. See [this](https://github.com/erikolby/GA_lab/blob/master/htseq_count_script.sh) script for further insight in how to run this program.  
### Plotting in R
Plotting of the expression of the different genes was done in R-studio. The package DESeq2 was used for this. A heatmap was constructed and a PCR plot was done for the different tissue-types (aril, stem, fruit and leaf). The highly expressed genes in the different tissues where further investigating by searching for their function at the NCBI website. See [this](https://github.com/erikolby/GA_lab/blob/master/expression_heatmap.R) script for the code of how this was done. 
# Results and Discussion
## Quast
Quast was used for testing the quality of the assembled scaffold. The direct output for running Quast on the assembled scaffold before and after correction with Pilon can be seen below: 
![Quast results](https://github.com/erikolby/GA_lab/blob/master/RESULTS/quast_result.png)
The file "genome_assembly.contigs" is before Pilon and the file "pilon_output" is after. We can see that it is hardly any difference between the two quality runs. We have the same number of contigs and the N50 value is almost identical both times. This could be because Pilon probably works mainly on a base-call level and corrects bases that have been wrongly called, rather then stitches together contigs. 
A plot over the cummulative length of the contigs can be seen below: 
![Plot over cummulative length](https://github.com/erikolby/GA_lab/blob/master/RESULTS/image_over_plot.png)  
This shows that we have very few long contigs that makes up a large amount of the the assembly and a lot of short contigs that together makes up about one third of the assembly. The reason for this assembly to be so fragmented could possibly be due to specific regions containing a lot of repetitive sequences and therefore making it hard for canu to correctly close those regions.  
## QC-analysis of untrimmed/trimmed reads 
The results of the QC-analysis before the trimming can be seen below: 
![Quality before trimming](https://github.com/erikolby/GA_lab/blob/master/RESULTS/per_base_quality.png)
We can see that in the end of the reads the quality score drops somewhat. This happens because at the end of sequencing by synthesis (which is a technique used by Illumina) strands in a cluster have a larger chance of being out of synch, therefore the base call can get unclear and the machine cannot read the base with high enough certainty. 
After trimming the quality score goes up! Which can be seen in the image below: 
![Image after trimming](https://github.com/erikolby/GA_lab/blob/master/RESULTS/per_base_quality_aftertrimming.png)
Now almost all of the bases are on the green quality score level!
## Annotation 
The structural annotation did not work as planned. After running MAKER twice with SNAP and then moving on to AUGUSTUS, AUGUSTUS timed out after 20 hours with 4 cores on the optimization step. Something that I do not understand how it happened. I was advised not to use the gff file derived from MAKER because of its weird size. The picture below shows the size of the gff file: 
![To many lines in the file](https://github.com/erikolby/GA_lab/blob/master/RESULTS/to_many_expressed_seq_match.png) 
The gff-file that was downloaded from NCBI had a total of around 30000 rows. So that the error would not propagate through my pipeline, I continued for this reason on with the downloaded annotation file. 
The functional annotation that was done with eggNOG-mapper on the protein-sequences that I had derived found 932 different proteins. The true number of proteins for this scaffold could be much higher, given how hard it is in eukaryotic organisms to derive the exact protein sequence given an gene (due to splicing of transcripts). 
## Transcriptome assembly quality check 
The output from Transrate gave that my assembled transcriptome had about 11k sequences and a N50 value of about 3kb. This seems like logical results given my eukaryotic organism and therefore I felt confident to continue doing my analysis on this assembly.  
## Expression Analysis
### PCA
A PCA was done over the expression in the different tissues. The result from this can be seen below: 
![Plot over PCA of expression in the different tissue.](https://github.com/erikolby/GA_lab/blob/master/RESULTS/PCA_plot.png) 
We can see that the fruit part of the plant has a larger set of differentially expressed genes compared to the non-fruit parts. This is something that is expected given that morphologically stem and root are more similar. Something that I have not had time to do is to check if the non-fruit part at the top right corner is of leaf type. That so is the case is my hypothesis and that would be something I would check if I had more time.  
### Heatmap
Below can be seen the heatmap over the expression in the different tissues of the plant. It was generated from R with the package DESeq2:
![Heatmap showing the different expression levels for highly expressed genes in different tissues.](https://github.com/erikolby/GA_lab/blob/master/RESULTS/heatmap_image.png)  
Out of these expressed genes the most noteworthy that I found was the one ending with the number 8047. [According to NCBI](https://www.ncbi.nlm.nih.gov/gene/111308047) this gene codes for a methionine-gamma-lyase-like enzyme. This type of enzyme is thought to be involved in the creation of the volatile sulfur compounds that give the Durian fruit its characteristic taste and smell. We can see in the heatmap above that this gene is highly upregulated in the aril (fruit) part of the plant, which concurs with previous findings of that this enzyme is involved in this process. In the article (having the whole genome and not just a single scaffold) they found four of these types of genes, where two of them was similar to the genes found in cotton and two had evolved further. This indicates a gene duplication event in durian that has happened after the divergence of the two species.   

Most of the other genes that where found to be expressed highly only in specific tissue-types where done so out of non, what I found, logical reasons. From what could be derived from NCBI most of the genes coded for enzymes or transcription factors that biologically should be expressed in all of the cells of the plant. A possible reason for this could be that some of the functional annotations found on NCBI could be wrong. Many of these annotations also said that it coded for "like"-function to what was thought so probably there is a lot more interesting to be discovered in the functional annotating part.  


# Discussion 
(Any general thoughts, discussions, speculation, etc that you may have about the
project)
Add some answers to the questions in the LAB-manual!!
