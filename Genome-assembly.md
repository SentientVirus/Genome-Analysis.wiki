Since the genome assembly was required to complete the next steps of the project, it was the first batch job to be run. The input for the assembly were raw DNA reads obtained from PacBio sequencing, so the assembler Canu was used. No previous read correction was needed because Canu itself can perform read preprocessing if it is set. The kind of input data (raw PacBio reads) was therefore specified to Canu. It was also important that Canu did not stop on read quality, since there were some problems with data quality that would have interrupted the alignment if done otherwise. An approximate genome size was also specified by searching for _Leptospirillum ferriphilum_<sup>T</sup> information, since its genome has already been assembled in the reference paper. All of this can be seen in the code below:

    canu maxThreads=2 -d assembly -p DNA_raw_assembly genomeSize=2.5m stopOnReadQuality=false -pacbio-raw 3_Christel_2017/DNA_raw_data/*

Here there is a detailed explanation of the code:

* ```maxThreads``` sets the maximum number of threads (nodes) that Canu will use. In this case, we only need two threads, though a higher number could be used for a faster assembly.
* ```-d``` specifies the output directory. In this case, it is called ```assembly```.
* ```-p``` indicates the prefix of the output files. Here, the prefix is ```DNA_raw_assembly```. This means that the name of all the output files will start with this prefix.
* As its name suggests, ```genomeSize``` is a parameter containing the approximated value of the genome size. Since we are working with _Leptospirillum ferriphilum_<sup>T</sup>, the genome size is above 2.4 Mbp, so a value of 2.5 Mbp (```2.5m```) was used [Reference 1, to be added]. The resulting genome size value for _Leptospirillum ferriphilum_<sup>T</sup> in Christel et al. (2017) would perhaps be more precise; however, since they used the >2.4 Mbp as a reference, it was also used in this case with the aim of getting a more similar result.

# Result

As it was previously stated, Canu performed read preprocessing on input data. During read trimming, more than 95% of the reads were excluded; however, those reads covered only around 1.5% of the total length, so it did not raise concerns regarding the final quality of the alignment. Of the remaining reads, around 90% were trimmed, probably because they had adapter sequences attached from previous experimental steps.

The final output of the assembly step consisted of 7 contigs, the longest of which had a length of 2567031bp. This represents around 96% of the total assembled length and it is close to the value obtained for the longest contig in Christel et al. (2017), which was 2569357bp long. However, the output contig obtained after the Canu assembly is slightly shorter. If, according to Christel et al.(2017), we consider that _Leptospirillum ferriphilum_<sup>T</sup> genome is 2569357bp long, the longest contig contains 99.9% of the total length.

# Quality assessment
After assembling the genome, some quality control is necessary to make sure that results reflect reality and are accurate enough to draw biological conclusions. In this case, Quast was run on the output of the assembly for quality control. The code was as it follows:

    quast.py -o QUAST_evaluation -R 3_Christel_2017/reference/OBMB01.fasta --gene-finding -t 2 assembly/DNA_raw_assembly.contigs.fasta

* ```-o``` indicates the output directory. In this case, it is called ```QUAST_evaluation```.
* ```-R``` specifies the reference to which our output genome is compared. In this case, it was the _Leptospirillum ferriphilum_<sup>T</sup> genome obtained by Christel et al. (2017).
* ```--gene-finding``` takes into account that the output genome is not annotated, so that QUAST computes the number of genes.
* ```-t``` sets the number of threads to be used. Two threads were used to run this quality assessment.
* Lastly, the path to the output genome from the assembly step is specified.

Only two out of the seven contigs aligned to the reference genome; however, these two were labeled as missassembled, probably because the alignment to the reference genome was not perfect. The remaining five contigs did not align to the reference, probably because they are shorter, less reliable sequences than the longest contig, so it is unlikely that these contigs contained relevant information and they can be excluded from later analyses.

Regarding the rest of the quality metrics, the results are rather good. For instance, the unaligned length is only of 66928bp, even though all contigs were labeled either as missassembled or unaligned. This supports what was previously stated, the first contig covers most of the genome length and little information is lost by excluding the 5 unaligned ones. Furthermore, the two contigs labeled as missassembled seem to have aligned well to the reference, with a mismatch ratio of 0.08 per 100kbp. The GC content is also quite similar in the output genome and the reference, and there seem to be few and very short indels (155 indels with a length of 157bp).

It should be noted that, with the ```--gene-finding``` flag, Quast estimated the number of genes. This estimation will be further discussed in the annotation step.