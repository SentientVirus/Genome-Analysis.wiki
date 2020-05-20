Once that the genome assembly step has been completed, it is important to do functional annotation, especially in this case, since _Leptospirillum ferriphilum_<sup>T</sup>'s interest resides in its potential for biomining. Although the genome sequence contains information about the metabolism of this bacterium, this information is implicit. Therefore, functions need to be inferred from the sequence. The software of choice for annotation was Prokka.

    prokka assembly/DNA_corrected2.fasta --outdir prokka --prefix DNA_annotated --force --addgenes --genus Leptospirillum --species ferriphilum --strain DSM_14647 --gram negative --usegenus --protein Lept.fasta

* First, the path to the input file, which is the longest contig from the assembly from the previous step, is specified.
* ```--outdir``` sets the name of the output directory; in this case, it is named ```prokka```.
* ```--prefix``` indicates the prefix for the output files containing the annotation that will be saved in the output directory.
* ```--force``` makes the code overwrite the output directory if it already exists.
* ```--addgenes``` adds gene features for each CDS in the sequence.
* ```--genus```, ```--species``` and ```--strain``` specify that the genome is from _Leptospirillum ferriphilum_<sup>T</sup>.
* ```--gram``` lets the user specify whether the bacterium is Gram positive or negative; in this case, it is Gram negative.
* ```--usegenus``` allows the use of genus-specific BLAST databases.
* ```--proteins``` sets the FASTA file to be used as first priority for annotation. Here, [_Leptospirillum ferriphillum_ ML-04's proteins](https://www.uniprot.org/proteomes/UP000006177) are used.

Based on the longest contig, Prokka found a total of 2545 CDS and 2600 genes, which is similar to the estimation made by Quast during quality assessment, which calculated 2612 genes. Prokka also identified 111 signal peptides, 48 tRNA genes and 6 rRNA genes. These numbers are relatively close to the ones obtained by Christel et al. (2017), where the total number of genes was 2541, 2486 of which are protein coding. The total number of hypothetical proteins was 354 in the output genome, which is below the value for the reference, probably because the reference annotation is from a very close organism (a different strain of the same species). However, the correctness of functional annotation for these proteins that would otherwise be labelled as hypothetical depends on the reliability of the reference annotation from _Leptospirillum ferriphilum_ ML-04.

# eggNOG-mapper

After running annotation in Prokka, the .ffn output file of this initial annotation was used as an input for eggNOG-mapper in order to confirm the correctness of Prokka protein assignments. 