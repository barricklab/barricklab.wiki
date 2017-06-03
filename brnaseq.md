# _brnaseq_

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

Then add this shortcut to your shell login script (e.g., `~/.bash.rc`):

    alias trimmomatic="java -jar $HOME/local/trimmomatic/trimmomatic-0.XX.jar"

You must replace XX with the verison of trimmomatic that you downloaded.

Be sure that you reload your shell login script after making these changes.

## Running on TACC

Assume you are running samples from `project`. First, create an output directory, e.g., `$SCRATCH/project`. Now copy GenomeDiff files describing each sample to be analyzed into a folder called `$SCRATCH/project/01_Data`.

From the directory `$SCRATCH/project`, run these commands:

    gdtools RUNFILE -r trim_commands -p -m trimmomatic-PE-unique --options "-threads 1"
    gdtools RUNFILE -r count_commands -p -e brnaseq --options "-j 4"

The -threads and -j options iarethe number of threads to use per process, you can adjust this parameter as you see fit, but you should likewise adjust the wayness (-w) in the following commands to be the number of processors available on a given node (24 on ls5) divided by the number of threads you are requesting.

You now have two files of commands that can be run for the trim and count stages of the analysis.
To run these on TACC create these launcher files:

    launcher_creator.py -j trim_commands -q normal -n branaseq_trim -w 24 -a <allocation> -t 2:00:00 -e <your_email> 
    launcher_creator.py -j count_commands -q normal -n branaseq_count -w 6 -a <allocation> -t 8:00:00 -e <your_email> 

You can run them one-by-one, or set the count command to start after the trim command

    sbatch branaseq_trim.slurm
    sbatch --dependency=afterok:<jobid> branaseq_count.slurm

Where <jobid> is the number obtained after submitting the first batch of commands.
