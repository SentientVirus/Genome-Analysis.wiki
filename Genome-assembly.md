Since the genome assembly was required to complete the next steps of the project, it was the first batch job to be run. The input for the assembly were raw DNA reads obtained from PacBio sequencing, so the assembler Canu was used. No previous read correction was needed because Canu itself can do read preprocessing if specified. The kind of input data (raw PacBio reads) was therefore specified to Canu. It was also important to tell Canu not to stop on read quality, since there were some problems with data quality that have interrupted the alignment if done otherwise. An approximate genome size was also specified by searching for _Leptospirillum ferriphilum_<sup>T</sup> information, since its genome has already been assembled in the reference paper. All of this can be seen in the code below:

    canu maxThreads=2 -d assembly -p DNA_raw_assembly genomeSize=2.5m stopOnReadQuality=false -pacbio-raw 3_Christel_2017/DNA_raw_data/*

Here there is a detailed explanation of the code:

* ```maxThreads``` sets the maximum number of threads (nodes) that Canu will use. In this case, we only need two threads, though a higher number could be used for a faster assembly.
* ```-d``` specifies the output directory. In this case, it is called ```assembly```.
* ```-p``` indicates the prefix of the output files. Here, the prefix is ```DNA_raw_assembly```. This means that the name of all the output files will start with this prefix.
* As its name suggests, ```genomeSize``` is a parameter containing the approximated value of the genome size. Since we are working with _Leptospirillum ferriphilum_<sup>T</sup>, the genome size is above 2.4 Mbp, so a value of 2.5 Mbp (```2.5m```) was used [Reference: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4769503/].