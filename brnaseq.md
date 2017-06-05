## Prerequisites

You need these programs installed and in your path to run _brnaseq_
* _brnaseq_ script
* _bowtie2_ 2.2.6 or later
* _htseq_ 0.6.1p1 or later
* _breseq_ 0.31 or later
* _trimmomatic_ 0.36 or later

Obtain _brnaseq_ by cloning this repository. Then add the resulting folder containing _brnaseq_ to your `$PATH`.

On TACC, you can load _bowtie2_ and _htseq_ from modules, for example:

    module load htseq
    module load bowtie/2.2.6

Download the latest version of _breseq_ from the [GitHub repository](https://github.com/barricklab/breseq/releases).

Download the latest binary version from the [Trimmomatic site](http://www.usadellab.org/cms/?page=trimmomatic). Unzip the download and copy/rename the entire folder to `$HOME/local/trimmomatic`.

We need to add a shortcut to invoke `trimmomatic` using just that as the command name, instead of the complicated java invokation. To do this, crrea
    
    #!/bin/bash
    java -jar $HOME/local/trimmomatic/trimmomatic-0.XX.jar $@

You must use the path to your install (and replace XX with the version of trimmomatic that is there).

Make the `trimmomatic` script executable (e.g., `chmod 755 trimmomatic`) and add the path where you put this script into your shell login script (e.g., `~/.bash.rc`).


Be sure that you reload your shell login script after making these changes.

## GenomeDiff files

You need a GenomeDiff file that contains metadata describing the proper references file, read files, and adaptor files to be used. It should look something like this:

    #=GENOME_DIFF 1.0
    #=AUTHOR	Sally sequencer
    #=REFSEQ	
    https://raw.githubusercontent.com/barricklab/LTEE/9dc575a2aa1780dd92f4220ceccc36045d0a9b36/reference/REL606.gbk
    #=ADAPTSEQ	BarrickLab-Private:genomes/adapters/illumina_truseq_6bp_dual_barcode_PE_v2.fasta
    #=READSEQ	BarrickLab-Private:path/Project_X/this_sample_L004_R1_001.fastq.gz  
    #=READSEQ	BarrickLab-Private:path/Project_X/this_sample_L004_R2_001.fastq.gz

REFSEQ, ADAPTSEQ, and READSEQ are paths, with some functionality for looking at web/server locations. You can look for other examples in the lab's dcamp repository.

## Running on TACC

Assume you are running samples from `project`. First, create an output directory, e.g., `$SCRATCH/project`. Now copy GenomeDiff files describing each sample to be analyzed into a folder called `$SCRATCH/project/01_Data`.

From the directory `$SCRATCH/project`, run these commands:

    gdtools RUNFILE -r trim_commands -p -m trimmomatic-PE-unique --options "-threads 1"
    gdtools RUNFILE -r count_commands -p -e brnaseq --options "-j 1"

The -threads and -j options iarethe number of threads to use per process, you can adjust this parameter as you see fit, but you should likewise adjust the wayness (-w) in the following commands to be the number of processors available on a given node (24 on ls5) divided by the number of threads you are requesting.

You now have two files of commands that can be run for the trim and count stages of the analysis.
To run these on TACC create these launcher files:

    launcher_creator.py -j trim_commands -q normal -n branaseq_trim -a <allocation> -t 2:00:00 -e <your_email> 
    launcher_creator.py -j count_commands -q normal -n branaseq_count -a <allocation> -t 8:00:00 -e <your_email> 

You can run them one-by-one, or set the count command to start after the trim command

    sbatch branaseq_trim.slurm
    sbatch --dependency=afterok:<jobid> branaseq_count.slurm

Where `<jobid>` is the number obtained after submitting the first batch of commands.

## Finishing

You can put together all of the output into one file suitable for input into DESeq by running this command after all jobs have finished.

    brnaseq FINISH

## Notes
1. The order of read file pairs in the GenomeDiff file matters. Normally R1 in a pair should be before R2, but if you attached adaptors such that R2 instead of R1 corresponds to the original RNA strand, then you can change the order of the pairs in the GenomeDiff file and things will be properly reversed throughout the pathway.