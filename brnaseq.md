# brnaseq
## Setup
### GD files
### bowtie2
### trimmomatic
Add this to your shell login script:

    alias trimmomatic='java -jar [path/to/trimmomatic/trimmomatic-0.XX.jar]'

## Running on TACC
### Read Trimming

    gdtools RUNFILE -p -m trimmomatic-PE-unique
    gdtools RUNFILE -p -e brnaseq --options "-j <numthreads>"
