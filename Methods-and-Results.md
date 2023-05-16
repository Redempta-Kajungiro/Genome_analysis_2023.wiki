**Reads quality control**

I used FASTQC to check the quality of DNA reads from Illumina

**How is the quality of your data?**


**Base quality**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/a4b8d0e1-7138-45e2-9192-6da889282c7d)

The quality score was above 28 phred quality score, indicating a better base call. In addition to that, all the base sequence was in the background of the graph which means a very good quality score (green). 

**Base Contents **

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/879bb377-2592-404f-adb4-20dba017ce95)

There was no difference between the four bases. We had same proportion of each of the four bases and was constant over the length of the read with T-A and C-G, the lines are parallel with each other.

**Sequence Duplication Levels**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/cbcb7f2f-74b6-488c-b555-40caabf88745)

The reads had a low % of duplication. A low level of duplication may indicate a very high level of coverage of the target sequence.

**Sequence GC content**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/898d07b2-e110-4b23-92b3-5e58c18b28f0)

Compared to theoretical distribution, GC count per read followed a normal distribution indicating a uniform GC content for all reads

**Reads preprocessing**

Most sequencing technologies produce reads that have deteriorating quality towards the 3’-end and some towards the 5’-end. Another factor which can affect sequencing reads is the presence of sequencing adapters in the datasets.
I used Trimmomatic to trim each read individually down to the good quality part to keep the bad part from interfering with downstream applications.
` #!/bin/bash
#SBATCH -A uppmax2023-2-8
#SBATCH -M snowy
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 01:00:00
#SBATCH -J trim_job
#SBATCH  --mail-user redempta-athanas.kajungiro.4152@student.uu.se
#SBATCH  --mail-type=ALL

#Define variable
INPUT_DIR=/home/redeath/Genome_analysis_2023/data/genomics_data/raw_data/illumina
OUTPUT_DIR=/home/redeath/Genome_analysis_2023/analyses/Quality_check_DNA/Illumina/trimmed_Tr

#Load module
module load bioinfo-tools
module load trimmomatic/0.39
module load FastQC/0.11.9
#Read Quality Control

#Trim data
trimmomatic PE -phred33 \
-threads 2 \
$INPUT_DIR/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz \
$INPUT_DIR/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
$OUTPUT_DIR/E745-1.L500_SZAXPI015146-56_1_trimmed_R1.fastq \
$OUTPUT_DIR/E745-1.L500_SZAXPI015146-56_1_trimmed_U1.fastq \
$OUTPUT_DIR/E745-1.L500_SZAXPI015146-56_2_trimmed_R2.fastq \
$OUTPUT_DIR/E745-1.L500_SZAXPI015146-56_2_trimmed_U2.fastq \
ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.39/rackham/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:20 TRAILING:20 SLIDINGWINDOW:4:15 MINLEN:36 \

##Run fastqc again on the filtered reads using FASTQC
fastqc $OUTPUT_DIR/E745-1.L500_SZAXPI015146-56_1_trimmed_R1.fastq $OUTPUT_DIR/E745-1.L500_SZAXPI015146-56_2_trimmed_R2.fastq
                                                                                   `
