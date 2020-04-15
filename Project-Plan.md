**What is the aim of your project? What question(s) do you want to answer with your**
**research?**

The aim of this project is to follow a similar methodology to the one used in Christel et al. (2017) paper and re-evaluate their biological conclusions. This means that the aim is to provide the complete genome of _Leptospirillum ferriphilum_ DSM 14647<sup>T</sup> (_Leptospirillum ferriphilum_<sup>T</sup>), assess genetic differences to closely related species and check whether there are differences in gene expression for _Leptospirillum ferriphilum_<sup>T</sup> when it is growing in a culture with ferrous ion as a substrate and when it is growing in bioleaching cultures, since these bacteria have potential biomining applications.

**What type of analyses will you perform in order to answer these questions? And in**
**which order? Which softwares will you use? Are there any time bottlenecks? If so,**
**can you identify any analyses that will require longer times?**

In order to complete these analyses, it is necessary to perform genome assembly. The resulting genome has to be annotated so that relevant metabolic genes are identified. Genome assembly is the main bottleneck, as well as the first step of the project, since an annotated genome is needed to do the synteny comparison and the study of gene expression, and this is the step with the longest running time. In order to perform DNA assembly, PacBio and Canu are the method and program of choice, respectively. After that, it is necessary to check the quality of the assembly. Quast will be used for assembly evaluation. It is important to annotate the genome as well. In this case, the softwares of choice is Prokka. Once that this is done, the genome can be compared to a closely related one. Lastly, a differential gene expression assay can be run for samples growing in different culture types. To do this comparison, BWA aligner will be used to align RNA reads to the genome. First, reads have to be pre-processed (this was not a separate step for DNA assembly because Canu included read pre-processing). The software of choice for read pre-processing is Trimmomatic, whereas Htseq will be used for differential expression analysis.
* In the genome assembly step, the input is DNA raw data from _Leptospirillum ferriphilum_<sup>T</sup>, obtained by using PacBio sequencing. The assembly outputs DNA contigs in FASTA format. We also get more files: a report of the assembly, error files, etc. Although we use raw data as an input, preprocessing is not necessary because the assembler, Canu, can proccess the reads.
* When we check the quality of the assembly, we use the contig output from the DNA assembly as an input. As a result, we get a report containing scores and graphs for several quality measures.
* To annotate the genome, we also use the output from the assembly as an input. As an output, we get the annotated genome in different formats.
* For the differential expression analysis, there is a preproccessing step with Trimmomatic where the input are raw RNA reads and the output are trimmed paired and unpaired reads. After that, the input for BWA are both the trimmed RNA reads and the genome assembly, and the output is the alignment of both.
* Lastly, the inputs for Htseq are two different RNA-genome alignments for bacteria growing in two different types of cultures and the output is the differential gene expression between the two.

**What is the time frame for your project? Can you define some time checkpoints for**
**when you should have finished certain analyses? When do you need to have finished**
**running all the softwares so you can start to analyze the data?**

The project started at 24/3 and should be completed at 20/5. That means that there are 8 weeks to complete the project. Ideally, the basic steps of the project described above should be completed by the beginning of may, so that the rest of the time can be used to include further analyses. Important deadlines are included below:
* 30/3 - Project planning
* 17/4 - Genome assembly and annotation
* 29/4 - Comparative genomics
* 8/5 - RNA mapping  
If additional analyses are carried out, they should be done no later than the deadline for RNA mapping.

**What types of data will you be handling? How much space do you need in order to**
**store the data? (You might not know that in advance, but pay attention to this as you**
**work and manage your available space!)**
**How will you organize your data? (see “Project Organization”)**

DNA and RNAseq data will be used, as well as text data for annotation. Metadata generated after every analysis will be kept as well in spreadsheet format, with one sample per row and one variable per column. Data and metadata will also be saved in plain text files when it is possible to do so. Data and code will be separated: code and some small datafiles will be uploaded to GitHub, whereas big data files will be kept apart and compressed. Files will start by a number that indicates the order in which they were created.

**Note:** Questions in bold will be removed for later versions of the project plan.