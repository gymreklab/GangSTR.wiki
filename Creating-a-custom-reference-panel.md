This page explains the steps required for creating a custom reference panel for any reference genome. These steps can be modified and run from `scripts/create_ref_panel`. 
Steps:
```
1_run_TRF.sh

```

# Creating raw reference panel with [Tandem Repeats Finder (TRF)](https://tandem.bu.edu/trf/trf.html)
The first step is to use [TRF](https://tandem.bu.edu/trf/trf.html) to create a raw reference. After installing TRF on your system, use `1_run_TRF.sh` script to create raw reference panel. Input arguments:


* `REF=PATH/TO/CHROM/SEPARATED/REF/`: Directory containing chromosome-separated reference genome. (`chr1.fa chr2.fa chr3.fa etc.`)
* `OUT=PATH/TO/OUT.bed`: Output raw reference panel `bed` file
* `TRF=trf`: Path to TRF executable (if trf is not added to path)
* `THREADS=4`: Number of threads
* `MAX_CHR_NUM=22`: Maximum numbered chromosome (human:22, mouse:19)
* `NON_NUM_CHRS="X,Y"`: Non-numbered chromosomes (chromosomes)
* `TMP=PATH/TO/TMP/`: Path to folder to store temp files

