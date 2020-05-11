The aim of this analysis is to compare the levels of gene expression between _Leptospirillum ferriphilum_<sup>T</sup> growing in two different types of cultures: a continuous culture in a Fe<sup>2+</sup>-containing medium and a chalcopyrite-containing bioleaching culture. This question is relevant considering _Leptospirillum ferriphilum_<sup>T</sup>'s potential for biomining. The functional annotation performed in previous steps was required for this analysis, since RNA reads have to be aligned to the annotated genome to infer the gene that generated them and their function. This provides information about which different functions are present and to what extend they are present after counting the number of transcripts for each gene. By comparing _Leptospirillum ferriphilum_<sup>T</sup> in two different types of cultures, we can see the functions that are required for these bacteria to adapt to a specific environment, such as the bioleaching culture, and how these differ from a standard, which, in this case, would be the continuous culture.
# Trimming
Reads were first preprocessed with Trimmomatic because, unlike Canu, the BWA aligner does not perform read preprocessing. The aim of this step was to remove adapters and low quality bases for subsequent analysis. The code was as it follows:

    java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 3_Christel_2017/RNA_raw_data/ERR2036629_1.fastq.gz  3_Christel_2017/RNA_raw_data/ERR2036629_2.fastq.gz ERR2036629_P1.trim.fastq.gz ERR2036629_S1.trim.fastq.gz ERR2036629_P2.trim.fastq.gz ERR2036629_S2.trim.fastq.gz ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10:2:keepBothReads LEADING:3 TRAILING:3 MINLEN:36

This code does the following:
* Remove adapters: ```ILLUMINACLIP:TruSeq3-PE.fa:2:30:10```
* Remove leading and trailing low-quality bases: ```LEADING:3```, ```TRAILING:3```
* Drop reads shorter than 36bp: ```MINLEN:36```
* Set the number of threads: ```-threads```

It takes as an input the forward (```ERR2036629_1.fastq.gz```) and reverse (```ERR2036629_2.fastq.gz```) strand reads and it generates as an output paired (```P1```, ```P2```) and unpaired (```S1```, ```S2```) trimmed reads. These resulting reads were the ones used in subsequent analyses.

# Quality control
FastQC was used to assess quality of trimmed transcripts. Therefore, the output of Trimmomatic was part of the input in this step. Since further analyses are based on RNA reads, it is important to make sure that reads have an adequate quality to be able to draw sound conclusions from these data. FastQC is designed to evaluate quality for high throughput sequence data, such as Illumina reads. It provides several quality metrics, for example, the adapter content, which should be very low after the Trimmomatic step.

The following code was used:

    fastqc 3_Christel_2017/RNA_raw/ERR20* fastqc/* -t 2
* There are two inputs: the folder ```RNA_raw``` contains all the raw reads, whereas the folder ```fastqc```, which also works as the output folder, contains only trimmed paired-end reads, since these are the ones to be used in subsequent analyses.
* ```-t``` sets the number of threads.

The output suggests that reads are low-quality, since they do not comply with all quality criteria. This was expected, considering that it was necessary to add the flag ```StopOnReadQuality``` when running Canu. For example, there were overrepresented sequences in all read files to some extent; in most of them, the results issued an error in FastQC, and the rest showed a warning. Sequence length sections also raise a warning, since all sequences are not of the same length. The following figures illustrate issues with read quality.

![](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/quality_example.png)
<sub><td>**Figure 1.** This image illustrates the per base sequence quality. The x axis represents the position in the read, and the y axis indicates quality. There is a noticeable drop in quality both at the beginning and at the end of the sequence.</td></sub>

Per base sequence quality is reduced at the beginning and at the end of the sequence. The decrease in quality towards the end is common in Illumina sequence, and it is not very high. In the case of the lower quality at the beginning of the read, it only affects the first position. Therefore, we can conclude that the results for this quality measure are acceptable.

![](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/per_base_content.png)
<sub><td>**Figure 2.** This image illustrates per base content. The x axis represents the position in the read and the y axis indicates the percentage of each nucleotide.</td></sub>

**Figure 2** reflects some issues with nucleotide content. It varies throughout the read, but the line that represents every nucleotide should be more or less flat. The first position shows more variation than the others, which supports the quality results that are represented in **Figure 1**.

![](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/GC_content.png)
<sub><td>**Figure 3.** This image illustrates per base GC content. The x axis shows the position in the read and the y axis indicates GC content.</td></sub>

Here, we can see that GC content deviates from the expected distribution. The experimental distribution is slightly shifted towards the end of the read, which may indicate some systematic bias. Data distribution also shows an anomalous distribution, which may be due to contamination or other sources of bias.

![](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/duplicated_sequences.png)
<sub><td>**Figure 4.** This image represents the level of duplication. If duplicated sequences were removed, only around 4% would be kept.</td></sub>

Levels of duplication are very high, and the percentage of sequences remaining after deduplication was around or below 20% for all reads, and in many cases, like in **Figure 4**, it was below 5%. A high level of duplication may indicate enrichment bias, for example, PCR overamplification. When a library is diverse enough, most sequences should be in the left quadrant of the graph, but, as we can see by looking at the blue line, most of them are in the opposite quadrant. The persistence of peaks in the right quadrant of the blue trace indicates that there are a large number of different highly duplicated sequences, which suggests either contamination or a very severe technical duplication.

In general terms, problems with sequence quality should be considered when discussing to what extend results are trustworthy, but, since these reads are the only RNA data available from Christel et al. (2017), they will be used in the following analyses.

# Alignment
Using BWA (Burrows-Wheeler Aligner), reads were aligned to the annotated genome obtained after running Prokka. BWA aligns low-divergent sequences to a reference genome. To do so, the first step is to index the database sequences in FASTA format. In this case, the database contains the reference genome, and hence the input is the assembly obtained after running Canu.

    bwa index assembly/DNA_raw_assembly.contigs.fasta

Once the index has been created, the following command is run for every sample (ERR2036629-ERR2036633). The rest of the samples were discarded, since they are exact duplicates of the samples that have been included in the analysis and, consequently, they do not provide any additional information.

    bwa mem -t 4 assembly/DNA_raw_assembly.contigs.fasta trimmomatic/ERR2036629_P1.trim.fastq.gz trimmomatic/ERR2036629_P2.trim.fastq.gz | samtools sort

* ```mem``` is the BWA algorithm used (BWA-MEM), which is designed for sequences ranging from 70bp-1Mbp. It is also the faster and more accurate out of the three different BWA algorithms.
* ```-t``` sets the number of nodes (four in this case).
* After that, BWA takes trimmed paired-end reads for the forward (```P1```) and reverse (```P2```) strand.
* BWA outputs a BAM file containing the alignment.

Since paired-end data is being used, sorting is needed for the next step, so ```samtools sort``` is used.


# Count

HTSeq takes the output of the previous step as an input and calculates the number of transcripts per CDS. It outputs a table with counts for each feature. After that, there are special counters for those reads that were not counted for any feature. The count alone, however, does not provide information about differential expression, but needs to be further analysed to get a clear representation of the differences between samples.
https://htseq.readthedocs.io/en/release_0.11.1/count.html

This is the code for the count, which takes the BAM output from the BWA alignment as an input, as well as the GFF file obtained after annotation and subsequent removal of the FASTA genomic sequence.

    htseq-count -f bam -r pos -s no -t CDS -i ID ERR2036629.bam prokka/lept.gff > ERR2036629.txt

* ```-f``` specifies the file format of the alignment.
* ```-r``` tells HTSeq how the alignment was sorted, ```pos``` means that it was sorted by position.
* ```-s``` lets the user specify whether the alignment comes only from the forward strand or not.
* ```-t``` is the feature type in the annotation file.
* ```-i``` sets the id attribute in the annotation file.

Output text files were then loaded to Excel and saved in a single CSV file to be analysed in R.

# DeSeq2

DeSeq2 is an R package designed for differential gene expression based on the negative binomial distribution. The code used for this part was based on https://lashlock.github.io/compbio/R_presentation.html (cite properly). DeSeq2 requires two tables as an input: firstly, the aforementioned CSV containing the count of every CDS per sample, with the structure shown in **Table 1**. This file is called ```data_CDS.csv```, since it contains the number of counts per CDS and sample.

| CDS | ERR2036629 | ERR2036630 | ERR2036631 | ERR2036632 | ERR2036633 |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| CDS_1  | 
| CDS_2  | 

<sub><td>**Table 1.** Structure of the CSV file containing the counts for every CDS. Counts occupy the spaces that have been left blank.</td></sub>

Secondly, another CSV file specifying sample type (culture from which the sample was taken) was read. The content of this file is depicted in **Table 2**. This file is called ```metadata.csv```, since it contains sample metadata.

| Sample | Type |
| ------------- | ------------- |
| ERR2036629 | continuous |
| ERR2036630 | continuous |
| ERR2036631 | mineral |
| ERR2036632 | mineral |
| ERR2036633 | continuous |

<sub><td>**Table 2.** Table containing sample ID and sample type. *Continuous* indicates that the sample comes from a biorreactor culture containing Fe, whereas *mineral* refers to the bioleaching culture containing chalcopyrite.</td></sub>

Both data and metadata files were loaded with the ```read.csv()``` function as it follows:

    countData <- read.csv('data_CDS.csv', header = TRUE, sep = ";")

In the case of metadata, the input file was ```metadata.csv``` and the output variable was called ```metaData```, but the rest was exactly the same.

Then, by using data from both input files, a DESeq dataset (dds) was created using the following code:

    dds <- DESeqDataSetFromMatrix(countData=countData, 
                              colData=metaData, 
                              design=~Type, tidy = TRUE)

Differential expression results can be obtained from this by using ```results(dds)```. The output shows the number and percentage of genes that are more expressed (up) or less expressed (down) in mineral culture samples compared to the continuous culture ones.

    out of 2491 with nonzero total read count
    adjusted p-value < 0.1
    LFC > 0 (up)       : 359, 14%
    LFC < 0 (down)     : 368, 15%
    outliers [1]       : 0, 0%
    low counts [2]     : 49, 2%
    (mean count < 3)

We can see that a total of 727 genes (29%) show differential expression between sample types, and for 49 genes (2%), the counts were too low. Out of these 727 genes, the ones for which the differential expression is more significant will be briefly discussed.

![CDS example](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/dif_CDS.png)
<sub><td>**Figure 1.** Plot of gene expression for each condition for those genes with the most significant differences between culture types.</td></sub>

From these example CDS, only the two last have a non-putative function asigned; CMHJGECF_00315 is flagellin and CMHJGECF_01746 is a heavy metal efflux pump. Flagellin is less expressed in the biorreactor culture and, according to Christel et al. (2017), flagellar motility is not relevant in a chemostat reactor, but its function in bioleaching cultures is not discussed. The expression of a heavy metal efflux pump, however, is expected in such a culture, where _Leptospirillum ferriphilum_<sup>T</sup> is exposed to high metal concentrations. The expression of metal resistance systems in _Leptospirillum ferriphilum_<sup>T</sup> when it is growing in a bioleaching culture have been reported in Christel et al. (2017). Since the aim of this work is not to draw conclusions about _Leptospirillum ferriphilum_<sup>T</sup> lifestyle, this will not be discussed in depth. However, it is important to note that, since the genome has been annotated, it is possible to check differences in expression for particular genes and draw relevant biological conclusions.

Regarding general differences for both populations, **Figures 2 and 3** depict variations in gene expression. In **Figure 2**, we can see that genes which are more expressed in the bioleaching culture show higher levels of expression than those which are more expressed under biorreactor conditions. Moreover, those genes with a higher expression for the mineral culture are also more significant overall, thus appearing closer to the upper right corner in **Figure 2**.

![](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/volcano_plot.png)
<sub><td>**Figure 2.** Volcano plot showing the results for the bioleaching culture. Genes that are more expressed in this type of culture are in the right of the plot, whereas genes that are less expressed than in the continuous culture are in the left side of the plot. The y axis is based on the level of significance, where the most significant genes appear higher in the axis.</td></sub>

In **Figure 3**, we can see two differentiated clusters when we plot the samples, one containing mineral culture samples and the other one consisting of biorreactor samples. PC1 explains most of the variance, which in this case represents most of the variation between types of samples, since they are mainly separated in the x axis. PC2 explains less variation, and it separates samples which have been taken from the same type of culture. Therefore, the y axis represents the variation between individual samples. Since PC2 only explains 10%, in contrast to 85% of the variance in PC1, we can conclude that there are more differences between sample types that between individual samples.

![](https://github.com/SentientVirus/Genome-Analysis/blob/master/plots/PCA.png)
<sub><td>**Figure 3.** PCR plot of the five samples. The first dimension, PC1, explains 85% of the variance, whereas PC2 explains 10%.</td></sub>

All of these plots suggest that the kind of culture has a noticeable influence on the genes that are expressed and their levels of expression. _Leptospirillum ferriphilum_<sup>T</sup>'s genome contains specific genes which help these bacteria thrive in bioleaching environments.