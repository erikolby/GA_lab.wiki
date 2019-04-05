## 4/4-2019
During todays lab a shellscript was created for running the Canu program. This program was started on four cores for 18 hours. 
A structure was put up in the UPPMAX home directory where an analysis, data and code folder was created. In the code folder a folder for the raw data was created which contained soft links to the raw data that is initially stored in UPPMAX.   
## 5/4-2019
The result-file from the genome assembly by canu can be found in the file: /home/erol7379/genome_analysis/analyses/01_pac_bio_assembly_outfiles/genome_assembly.report
This [link](https://hcc.unl.edu/docs/guides/running_applications/bioinformatics_tools/alignment_tools/bwa/running_bwa_commands/) was followed to align the Illumina sequences to the references genome. 
After some research it was found out that the Illumina sequences already was trimmed, so the alignment process could be started without first doing the trimming. The align files will later be put into the software Pilon at another day.   
