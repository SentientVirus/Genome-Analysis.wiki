Once that the genome assembly step has been completed, it is important to do functional annotation, especially in this case, since _Leptospirillum ferriphilum_<sup>T</sup>'s interest resides in its potential for biomining. Although the genome sequence contains information about the metabolism of this bacterium, this information is implicit. Therefore, functions need to be inferred from the sequence. The software of choice for annotation was Prokka.

    prokka assembly/DNA_raw_assembly.contigs.fasta --outdir prokka --prefix DNA_annotated --force --addgenes --genus Leptospirillum --species ferriphilum --strain DSM_14647 --gram negative --usegenus --proteins Leptospirillum


