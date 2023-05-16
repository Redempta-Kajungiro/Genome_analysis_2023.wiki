# **Reads quality control**

I used FASTQC to check the quality of DNA reads from Illumina

## **How is the quality of your data?**


### **Base quality**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/a4b8d0e1-7138-45e2-9192-6da889282c7d)

The quality score was above 28 phred quality score, indicating a better base call. In addition to that, all the base sequence was in the background of the graph which means a very good quality score (green). 

### **Base Contents **

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/879bb377-2592-404f-adb4-20dba017ce95)



There was no difference between the four bases. We had same proportion of each of the four bases and was constant over the length of the read with T-A and C-G, the lines are parallel with each other.

### **Sequence Duplication Levels**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/cbcb7f2f-74b6-488c-b555-40caabf88745)

The reads had a low % of duplication. A low level of duplication may indicate a very high level of coverage of the target sequence.

### **Sequence GC content**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/898d07b2-e110-4b23-92b3-5e58c18b28f0)

Compared to theoretical distribution, GC count per read followed a normal distribution indicating a uniform GC content for all reads.

### **Sequence length distribution**

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/1e103aaa-d59b-4b07-a99e-721bd88ccbbd)

# **Reads preprocessing**

Most sequencing technologies produce reads that have deteriorating quality towards the 3’-end and some towards the 5’-end. Another factor which can affect sequencing reads is the presence of sequencing adapters in the datasets.
I used Trimmomatic to trim each read individually down to the good quality part to keep the bad part from interfering with downstream applications.

I then run FASTQC after trimming.

![image](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/f85de31c-f03c-43ae-91e4-d98000f4a9d8)

The quality passed except for Sequence Length Distribution got warning 

320 reads have been discarded after trimming

The data were already trimmed and all the reads had length ranging from 89 to 90. After trimming now we have reads of different length ranging from 53 to 90. This is not good for the downstream analysis. Reads should have uniform length and not widely varying lengths as this will negatively impact assembles, mapping, and other downstream analyses

Trimmomatic uses sliding windows along with quality and length thresholds to determine when quality is sufficiently low to trim the 3’-end of
reads and also determines when the quality is sufficiently high enough to trim the 5’-end of reads. It will also discard reads based upon a length threshold.

SLIDINGWINDOW: Performs a sliding window trimming approach. It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold.

LEADING: Cut bases off the start of a read, if below a threshold quality 

TRAILING: Cut bases off the end of a read, if below a threshold quality

# **DNA assembly**

 I used Canu assembler for long-reads (Nanopore + PacBio)
  module load bioinfo-tools canu/2.2
     #Assembling nanopore and pacbio using Canu
     canu \
     -p faecium -d faecium-mix_canu \
     -pacbio ${INPUT_PACBIO}/*.subreads.fastq.gz \
      maxThreads=4 \
      genomeSize=3.4m \
      useGrid=false \
      -nanopore ${INPUT_NANOPORE}/E745_all.fasta.gz

I then used Spades for hybrid assemblies (combining short and long reads, i.e. Illumina + Nanopore)
  #SPADES assembly pacbio or nanopore and illumina eads for gap closure and repeat resolution
   spades.py -1 ${INPUT_ILLUMINA}/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz -2 ${INPUT_ILLUMINA}/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
    --nanopore ${INPUT_NANOPORE}/E745_all.fasta.gz \
    -o ${OUTPUT_FILE}/spades_output



## **Results**

### Canu
![canu](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/8e2fc3ea-ab64-49ec-b5e7-75409dfcc0c2)

### SPAdes

![SPAdes](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/e561a7aa-67ec-4eee-85eb-247e96a5dc5f)

### How many contigs do you expect? How many do you obtain?
In the paper they got 15 contigs. I obtained 13 contigs. 
### What is the difference between a ‘contig’ and a ‘unitig’?
A unitig is a group of true overlapping fragments from overlapping sections of the genome (non-repetitive) that together make a common sequence and do not overlap fragments that conflict the common sequence.
A contig is a contiguous sequence of ordered unitigs and do not have gaps.

### What is the difference between a ‘contig’ and a ‘scaffold’?

A contig is a contiguous sequence of ordered unitigs and do not have gaps.
A scaffold contains sets of contigs that are ordered and oriented using mates pair         information. A scaffold is continuous with gaps due to missing sequence.
### What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
K-mers are nucleotides in a DNA sequence of length k. The size of k-mers to use should be large enough allowing the k-mer to map uniquely to the genome.
### Benefits of small kmer
•	With smaller k-mers size lower memory is required for storing and manipulating k-mer frequency information.
•	As one k-mer represents a node in the graph while overlaps between k-mers of length k-1 represents the edges that connect the nodes.
•	 During assembly a lower k-mer size will decrease the amount of edges stored in the graph thus decrease the amount of space required to store DNA sequence
### Problems of small kmer
•	Using small k-mer size may cause ambiguities during genome assembly because may not be able to uniquely map repetitive regions in the genome. This results in many unrelated sequences composed of the same k-mers.
###  Benefits of a big k-mer
•	With big k-mer there is the chance of avoiding the problem of repeats, since big k-mers are less prone to random matches. 
•	But also, big k-mers generate different fragments for exiting variants and this is likely to span larger structural variations such as insertions, deletions and chromosome rearrangements in the genome, which increases assembly size. 
### Problems of a big k-mer
•	More memory is required for big k-mers to store and process k-mer frequency information, especially when dealing with large genomes or datasets.

### Some assemblers can include a read-correction step before doing the assembly.
### What is this step doing?
The correction step will improve the accuracy of bases in reads by first comparing to the reference genome and detect errors such base-calling errors and then error correction using error correction algorithm. 
### How different do different assemblers perform for the same data?
Canu assembler performed better than Spades assembler. 
Canu resulted into 13 contigs and N50 = 2775856, while Spades resulted into 19 contigs and N50= 485854. 
Based on contiguity long contigs are better than short contigs 



