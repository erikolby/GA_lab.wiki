## 4/4-2019
During todays lab a shellscript was created for running the Canu program. This program was started on four cores for 18 hours. 
A structure was put up in the UPPMAX home directory where an analysis, data and code folder was created. In the code folder a folder for the raw data was created which contained soft links to the raw data that is initially stored in UPPMAX.   
## 5/4-2019
The result-file from the genome assembly by canu can be found in the file: /home/erol7379/genome_analysis/analyses/01_pac_bio_assembly_outfiles/genome_assembly.report
This [link](https://hcc.unl.edu/docs/guides/running_applications/bioinformatics_tools/alignment_tools/bwa/running_bwa_commands/) was followed to align the Illumina sequences to the references genome. 
After some research it was found out that the Illumina sequences already was trimmed, so the alignment process could be started without first doing the trimming. The align files will later be put into the software Pilon at another day.   
## 11/4-19
The SAM files from the BWA program was made into BAM files by the samtools program. The same program was then used for ordering and indexing of the files which was something that needed to be done before running Pilon. [These](https://www.biostars.org/p/316805/) Instructions was followed for the ordering (sorting) and indexing. Pilon was run with a bash-script that can be found in this repository. 
No evaluation of the assembly was done because this did not fit our dataset. 
After this, the work on the transcriptomic-part started. The program Trimmomatic was run on the untrimmed Illumina reads. The bash code for this can be seen in this repository.   
## 12/4-19
The trimmed Illumina reads was indexed using the program Bowtie. How this program was executed can be seen in the code section of this repository under bowtie_fastQC_bash.txt. After Bowtie was done these indexed files was used to run the program TopHat. TopHat was run with a loop shell script that can be seen under the code tab in this repository. FastQC analysis was also done on the trimmed sequence, before and after the trimming to notice the difference.   
## 24/4-19
Trinity was set up to run the result of TopHat. The maximum intron size was set to 10 kbp as the same has been done for 
G. raimondii (cotton) in [this](https://www.cell.com/molecular-plant/pdf/S1674-2052(14)60785-1.pdf) study. 
A script was written for sorting the bam files from TopHat. There was not enough time to run Trinity, but a script was written, an output folder still needs to be specified in this. 
## 25/4-19
Trinity was run with the script that can be seen in this repository under code with the name trinity_script.sh. 
The memory was not sufficient to run the script so data from the analysis repository was deleted. The unsorted bam files from the output of TopHat was also removed. 
## 2/5-19
After many tries of running Trinity and getting the same problem a merging of the bam files was done and a sorting of this merged file so that Trinity could be run on a single file. The commands for this can be found in the file "merge_sorted_commands.txt". This can reduce the memory usage and make it runnable on UPPMAX. Several test-tries of trinity have been done where 16gb of free space was not sufficient for running the program. 
The new batch-script for running Trinity was sent and can be found in the script trinity_script_merged_file.sh. 
## 7/5-19
This also proved to fail. All of the other files that are needed for further analysis was put into my local computer and the files at UPPMAX was deleted to save space. All the large files that where left was needed for this trinity analysis. Still the same memory error occurred with 19gb of free space. The batch script was updated with the flag --full_cleanup so that the run would not take up so much space.  
## 13/5-19
For Trinity to work, not all RNA-read-files was merged. The scaffolds that where used was the ones ending with 92 (reads from leaf), 93 (reads from root), 96 (reads from stem) and 97 (reads from aril). These files was merged and sorted in the same way as described 2/5. Trinity was run on this sorted file for 5 hours with 4 cores. When this is done a Maker pipeline will be run on the resulting files. 
## 14/5-19
Maker was run on the Pilon-output fasta file and the Trinity-output fasta file. This was done according to [this](https://reslp.github.io/blog/My-MAKER-Pipeline/) pipeline. See "maker_script.sh" for the commands of this run. This was done with 4 cores over 15 hours. 
## 21/5-19 
After evaluating the quality of the assembly from the tool [quast](http://quast.bioinf.spbau.ru/) it was seen that the quality of the assembled genome was bad (it was fragmented into 646 pieces). This made the annotation of genes very hard where maker could not find any genes. (after running maker and training the gene predictor SNAP on the result 0 genes where found after two iterations). To counter these problems the scaffold used in maker was not the one that we assembled, but [the scaffold](https://www.ncbi.nlm.nih.gov/nuccore/NSDW01000010.1?report=fasta) that Yang et al. assembled in their study. Also protein evidence was used to further the predicting power of this maker pipline. The protein evidence that was used was from the durian related species [G. arboreum](https://www.ncbi.nlm.nih.gov/protein/?term=g.arboreum) which was picked for its relatively small proteom compared to other related species. Maker was run again for 20 hours with 4 cores with these new files. The Trinity transcriptome assembly was still used in these analyses.     
## 22/5-19
After this maker round 904 genes was found, 904 OKs, 258 warnings. A second run of maker was sbatched that used the gene predictor SNAP which had been trained on the result acquired from the previous maker run. This was done for 20 hours with 4 cores. This was completed and another SNAP round was trained and maker was run on this model again. 699 genes was found, 699 OKs and 60 warnings. The results from this was again run in maker. This took about 15 seconds.  
## 23/5-19
Augustus was trained according to the commands found in the document augustus_training.txt. The config file for augustus was moved from the module folder to a folder where we have permissions to change the config file. The commands for doing this is also in the augustus_training.txt file. The script optimize_augustus.pl was used to improve the prediction parameters. This was sbatched with 4 cores for 20 hours.      