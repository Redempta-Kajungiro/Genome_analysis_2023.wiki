# paper_!

# Aim of the project 
To identify the genes that contribute to the growth of E. faecium in human blood by transcriptome profiling (RNA-seq) and high throughput transposon mutant library sequencing approach (Tn-seq)
# Questions to be answered in the research 
Does E. faecium E745 gene express more in rich medium or in human serum?
What are the essential genes that contribute to survival and growth of E. faecium E745 in human serum? 
# Analyses to be performed to answer the questions
![image](https://user-images.githubusercontent.com/128709763/228521078-a612cfbc-7598-48c3-b404-9dd14a712cb5.png)
# #Time plan

Day | Hours | Process | Status | Data Type | Software | Estimated Time
-- | -- | -- | -- | -- | -- | --
23/03 | 2 | Seminar | completed | -- | -- | 2h
29/03 | --- | Project Planning | completed | -- | Github | 5h
5/4 | 4 | Reads quality control | completed | Illumina, Nanopore, PacBio | FastQC | 15 min
5/4 | 4 | Reads preprocessing | completed | Illumina, Nanopore, PacBio | Trimmomatic | 50 min per file (1 core)
6/4-7/4 | 24 | DNA assembly | completed | PacBio + Nanopore   Illumina + PacBio Illumina +   Nanopore | Canu       Spades           Spades | 5 h (1 core)       2 h (1 core)           2 h (1 core)
9/4 | 2 | Assembly evaluation | completed | Assembled   genome | Quast       MUMmerplot       Busco | 15 min (1 core)   5 min (1 core)   30 min (2 cores)
9/4 | 30min | Genome    Annotation | completed | Assembled   genome | Prokka | 10 min (1 core)
10/4 | 2 | Mapping reads | completed | RNA-Seq Reads + Assembled   Genome       Tn-Seq Raw reads + Assembled   genome | BWA                           Bowtie | paired end reads): ~ 40 min (1 core)               single reads): < 20 min (1 core)
10/4 | 8 | Differential   Expression   Read Counting   Compare reads. | completed | Paired end reads   single reads | Htseq               Deseq2   (R library) | ~ 2-7 h (1 core)       < 10 min (1 core)
11/4 | 1 | Gene identification of from Tn-Seq data | completed | Tn-Seq reads | Transit   (Python package) | 1 h
11/4 | 30 min | Genome Visualization | completed | --- | Integrative genomics viewer (IGV | 30min

# Data Management plan
![Capture](https://user-images.githubusercontent.com/128709763/228559881-65ea286d-1971-4666-b5ef-92802600b760.PNG)



