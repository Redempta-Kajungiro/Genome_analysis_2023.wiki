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

# Assembly evaluation
**● QUAST** was used for evaluating the quality of genome assemblies by computing various metrics

**●MUMmerplot** was used for  comparing two aligned assembled genome and reference genome of the similarities between them.

**●Pilon** was used to fix  misassemblies to improve draft assemblies. It attempts to make improvements to the input genome, including: Single base differences, Small Indels, Larger Indels or block substitution events Gap 
## Results
Improved assembly using Pilon
![improved](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/2d1ae140-8188-42a5-94d8-aea0ce649b10)

The improved contigs was much more similar to Canu assembler results

###  What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly?

**N50:** length for which the collection of all contigs of that length or longer covers at least 50% of assembly length.

**N90:** is the contig length such that using longer, or equal length produces 90%of the bases of the assembly.

**Longest contig**: Long contigs are better than short contigs as long contigs give more information about the structure of the genome than short contigs. 

**Completeness:** The assembly must be complete with few regions missing from the assembly 

## How does your assembly compare with the reference assembly? What can have caused the differences?
Artemis ACT revealed synteny between the assembly genome and the reference assembly, there was a big block of homology (red line) shared between genomes.
But also, there was an inversion between the genomes (blue line) showing where the DNA is reverse complemented. Moreover, there were white triangles between the genomes which indicate that genes being inserted or deleted between the genomes.
## Why do you think your assembly is better/worse than the public one?
I conducted two assembly using Canu for long reads from PacBio and Nanopore also I used SPAdes for short reads from Illumina and long reads from Nanopore. The assembly by Canu was better, it resulted into 13 contigs and one contig covering the entire 2775856 Mbp chromosome, which equal to N50.
SPAdes resulted into 19 contigs and N50 equal to 485854bp and L50 equal to 3.
The Canu assembly is similar to the public one, in our assembly we got a chromosomal sequence 2775856 nt while in public one they got chromosomal sequence of 2,765,010 nt 

### MUMmerplot
![mummer](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/464d2596-0832-447b-b670-2e580d48f3df)

The red lines represent synteny segment of conservation between the reference and assembled genome while the blue lines represent inversion between two genomes.

# Annotation
Prokka software was used to annotate features (both protein coding regions and RNA genes, i.e. tRNA, rRNA) present on a sequence. The annotation was visualized using Artemis. 

![prokka_faecium](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/ec1d05ac-52a7-4ef6-ab64-e932a80250d3)

###  What types of features are detected by the software? Which ones are more reliable a priori?

![Features](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/6126b66d-0981-4d11-bb0e-b68e3f246b9c)

 ### How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

![each features](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/c8870cc0-bf9c-41f3-9dff-1ce36ca69918)

The author detected 3217 CDS.
  
Plasmid name | Size (bp) | Accession number
-- | -- | --
Chromosome | 2775856 |  
rep17 | 16563 | AF507977
rep1 | 40010 | AF007787
repUS7 | 14316 | AB206333
repUS15 | 47809 | CP004064
rep29 | 15457 | Aus0085

The author detected 6 plasmids. Using plasmidfinder and Blastn I detected 5 plasmids.

### Why is it more difficult to do the functional annotation in eukaryotic genomes?
Because of the larger size of eukaryotic genomes contain more genes and non-coding regions which includes regulatory elements, such as promoters, enhancers, and non-coding RNAs, which play crucial roles in gene expression regulation.
### How many genes are annotated as ‘hypothetical protein’? Why is that so? 
1410 proteins as were annotated as hypothetical protein. Hypothetical proteins are protein coding genes that have been identified but their characteristics and function are not yet known. 
When a gene is identified but lacks significant similarity to known proteins, or lacks functional annotations based on existing databases, it is annotated as a hypothetical protein.
### How would you tackle that problem?
First search for similarity using BLAST for already known sequence function or search for conserved domain or motif for specific function. For BLAST go for a low E/value and similarity identical above 90 and the query covers all the protein submitted.
Secondly, use different model such as homology model to predict secondary structure of protein, this may give potential ligand binding sites and interaction interfaces.
Lastly, you can conduct laboratory experiments to characterize the hypothetical protein, such as protein expression to determine its interactions with other molecules, and potential roles in cellular processes.
### How can you evaluate the quality of the obtained functional annotation?
Not so good because of many hypothetical proteins, might be experimental errors or poor experiment which have led to the wrong annotation. 

# Homology search
Sequence homology shows us how similar two or more organisms are by comparing them at the gene or protein level.
● Blastn is a local alignment algorithm included in BLAST that allows you to compare a
nucleotide query against a database, or two nucleotide sequences against each
other. It can be used from a single gene to the entire genome.
### How relevant is the output format that you choose?
 The output format depends on your choice regarding specific requirement of the analysis. For example, if you want a fast BLAST, save time or quick overview of top hits.  But also, you can choose different format such FASTA file format for further analysis or you can choose output format that will enable you to have a good view of the results. 
### How do the resulting hits vary when you change the minimum e-value?
The e-value in BLAST represents the expected number of hits with similar or better alignment scores that would occur by chance alone. A lower e-value threshold will produce more more significant hits, highly similarity sequence compared to higher e-value which result into less significant matches. 
### How is the alignment score calculated?
The alignment score in BLAST is calculated using a scoring matrix, such as the BLOSUM matrices, which assign scores to nucleotide or amino acid substitutions based on their frequencies in known alignments. By aligning query sequence against subject sequence positive scores are for matches and negative scores for mismatches and gaps. The alignment score reflects the overall similarity and quality of the alignment between the query and subject sequences.
### How important is the number of threads when you blast against a database, or against a particular sequence?
 Number of threads specify the number of CPUs to be used during the search. 
The number of threads can affect the speed and efficiency of the search. The optimal number of threads to use depends on the computational resources available, how big the database and the query. Using high number of threads accelerate the search by allowing BLAST to distribute the workload across the cores.
## Blast 
I blasted assembled genome against reference genome

## Result

Artemis_ACT

![Homology_search](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/a21857e8-fe07-49b7-9566-0ed42f6f2345)

The red color shows homology
The blue line shows where the DNA is the reverse complimented (an inversion) between two genomes
Synteny – look into region that are shared between genomes look at the big blocks 
White triangles are characteristics of genes being inserted or deleted between the genomes

# Mapping
Aligning reads against a reference can be something you want to do either to determine the reads coverage, to improve or correct an assembly, or to account for differential expression of certain genes. Since we are dealing with bacteria in our project, I used BWA for mapping of RNA Seq reads against the assembled genome.
BWA is a package for mapping low-divergent sequences against a reference genome, as long as they do not contain an exon-intron structure. 

I used samtools flagstat command to  provide statistics on the alignment flags of the reads in the BAM file, including the total number of reads and mapped reads

     `module load bioinfo-tools`
     `module load samtools/1.17`
    `samtools flagstat trim_paired_ERR1797972.bam > ouput`
     #Number of Mapped reads
    `samtools view -F 0x04 -c trim_paired_ERR1797972.bam`

### What percentage of your reads map back to your contigs? Why do you think that is?
 
![mapes](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/711d2a45-e206-42c4-88db-9c6ad129b45c)


reads unmapped:	354055

# Read counting (HTSeq)
After mapping RNA reads to a reference, i counted reads mapped to genes using **HTSeq** for looking at the expression of particular genes and doing a differential expression analysis

### What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

# Differential Expression (DESeq2)

summary of differential gene expression with adjusted p value cut-off at 0.001

![expression summary](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/5acfbf9c-b59b-4edf-9d5d-da8fd41ad09d)

### MA plot

![Rplot01](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/546ca748-9cb0-4d44-9574-0d80f1ef1ac4)

An MA plot with a high number of data points falling above the one threshold on the y-axis would indicate a more significant number of genes being upregulated, while more below −1 would indicate high levels of downregulation in genes.
### If your expression results differ from those in the published article, why could it be?

> sum(res001$padj < 0.001, na.rm=TRUE)

    1983
> sum(res001$padj < 0.001 & abs(res001$log2FoldChange)>2, na.rm=TRUE)

    531
My results showed that 531 gene was significantly expressed between between cultures at (q < 0.001 and a fold
change in expression of >2) while in the published article 860 genes exhibited significantly (q < 0.001 and a fold
change in expression of >2 between cultures grown in BHI versus heat-inactivated serum) different.
The difference could be due to different in tools used for analysis

### What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
### Do you need a normalization step? What would you normalize against? Does DESeq do it?
results function of DESeq automatically performs independent filtering based on the mean of normalized counts for each gene, optimizing the number of genes which will have an adjusted p value below a given FDR cutoff, alpha


### Heatmap with the top 20 genes with the largest difference in expression between the two environments (Human serum and rich medium BHI)

![Rplot03](https://github.com/kagemulo/Genome_analysis_2023/assets/128709763/7e0243bd-1a05-42b4-9cd6-d290910cfb41)

In RNA-seq analysis , purL (HHPPMOJD_02620) gene which plays a role in purine biosynthesis was among the most upregulated gene in E. faecium E745 upon growth in human serum and downregulated in rich medium BHI

### Annotation of those genes in the gff file by prokka

locus_tag | gene | product | GO terms
-- | -- | -- | --
HHPPMOJD_00728 | tuf_1 | Elongation factor Tu | Biological function (polypeptide elongation process of protein   synthesis)
HHPPMOJD_00458 |   | hypothetical protein |  
HHPPMOJD_01310 | fba | Fructose-bisphosphate   aldolase | Biological process (Glycolysis)
HHPPMOJD_00260 | rplJ | 50S ribosomal protein   L10 | Molecular function (Repressor, Ribosomal protein)
HHPPMOJD_01759 | gap_1 | Glyceraldehyde-3-phosphate   dehydrogenase | Biological process (Glycolysis)
HHPPMOJD_00727 | fus | Elongation factor G | Molecular function (translation elongation factor activity)
HHPPMOJD_01573 | folT_1 | Folate transporter   FolT | Biological process (Transport of protein and   molecule)
HHPPMOJD_00750 | secY | Protein translocase   subunit SecY | Biological process (Protein transport)
HHPPMOJD_02990 |   | hypothetical protein |  
HHPPMOJD_01762 | eno | Enolase | Biological process (Glycolysis), Transcription,   Transcription regulation)
HHPPMOJD_00077 | ptsI | Phosphoenolpyruvate-protein   phosphotransferase | Biological process ( Phosphotransferase system)
HHPPMOJD_01555 | dppE | Dipeptide-binding   protein DppE | Dipeptide transport system
HHPPMOJD_02367 | pbp | Beta-lactam-inducible   penicillin-binding protein | Biological process
HHPPMOJD_02146 | argS | Arginine--tRNA ligase | Biological process (Protein biosynthesis)
HHPPMOJD_00757 | rplQ | 50S ribosomal protein   L17 | Molecular function
HHPPMOJD_00259 | rplL | 50S ribosomal protein   L7/L12 | Molecular function
HHPPMOJD_02620 | purL | Phosphoribosylformylglycinamidine   synthase subunit PurL | Biological process (Purine biosynthesis)
HHPPMOJD_01760 | pgk | Phosphoglycerate   kinase | Biological process (Glycolysis)
HHPPMOJD_00624 | rpoB | DNA-directed RNA   polymerase subunit beta | Molecular function (Nucleotidyltransferase, Transferase
HHPPMOJD_00885 | adhE | Aldehyde-alcohol   dehydrogenase | Molecular function (Multifunctional enzyme)


The genes that showed effect on growth of E. faecium in serum included genes that are involved in carbohydrate phosphotransferase system (PTS) (ptsL), protein synthesis (rplL, rplJ) and genes involved in the biosynthesis of purine and pyrimidine nucleotides (purL) and carbohydrate degradation (gap_1, pgk,fba),gene that involves in two metabolic pathways (eno) (conversion of D-2-phosphoglycerate (2PGA) and phosphoenolpyruvate (PEP) in glycolysis and gluconeogenesis).
purL gene which participates in Phosphotransferase system and  plays a role as a major carbohydrate transport system in bacteria was highly expressed in human serum than rich medium BHI



