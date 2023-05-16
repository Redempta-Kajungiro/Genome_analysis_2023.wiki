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

I then used Spades for hybrid assemblies (combining short and long reads, i.e. Illumina + Nanopore)

## **Results**

### Canu

All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

Assembly                     faecium.contigs
# contigs (>= 0 bp)          13             
# contigs (>= 1000 bp)       13             
# contigs (>= 5000 bp)       12             
# contigs (>= 10000 bp)      11             
# contigs (>= 25000 bp)      6              
# contigs (>= 50000 bp)      3              
Total length (>= 0 bp)       3179422        
Total length (>= 1000 bp)    3179422        
Total length (>= 5000 bp)    3175915        
Total length (>= 10000 bp)   3168876        
Total length (>= 25000 bp)   3083119        
Total length (>= 50000 bp)   2962638        
# contigs                    13             
Largest contig               2775856        
Total length                 3179422        
Reference length             2919198        
GC (%)                       37.78          
Reference GC (%)             37.88          
N50                          2775856        
NG50                         2775856        
N75                          2775856        
NG75                         2775856        
L50                          1              
LG50                         1              
L75                          1              
LG75                         1              
# misassemblies              190            
# misassembled contigs       1              
Misassembled contigs length  2775856        
# local misassemblies        37             
# scaffold gap ext. mis.     0              
# scaffold gap loc. mis.     0              
# unaligned mis. contigs     6              
# unaligned contigs          5 + 8 part     
Unaligned length             580864         
Genome fraction (%)          84.982         
Duplication ratio            1.047          
# N's per 100 kbp            0.00           
# mismatches per 100 kbp     392.86         
# indels per 100 kbp         24.63          
Largest alignment            137651         
Total aligned length         2596655        
NA50                         24553          
NGA50                        28323          
NA75                         4043           
NGA75                        10360          
LA50                         32             
LGA50                        28             
LA75                         92             
LGA75                        66             








