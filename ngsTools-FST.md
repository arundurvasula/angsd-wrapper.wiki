A method for calculating Fst has been added from the ngsTools PopGen [repository](https://github.com/mfumagalli/ngsPopGen). Please see the tutorial page [here](https://github.com/mfumagalli/ngsTools/blob/master/TUTORIAL.md) for details on the method, or the [paper](http://www.ncbi.nlm.nih.gov/pubmed/23979584).

## Before running this script

**Note: This is a piggybacked method**

Make sure you have run 2DSFS, the output of which will be used as input for this one i.e. you should run something like:

```
bash ./scripts/ANGSD_2DSFS.sh ./scripts/2dsfs_allo.symp.conf
bash ./scripts/NGS_FST.sh ./scripts/ngsFST_allo.symp.conf
```

in order to get FST results. See the [method page](https://github.com/arundurvasula/angsd-wrapper/wiki/2D-Site-Frequency-Spectrum) for details on running 2DSFS.

## Input files

#### Scripts
- Script filename: `Fst.sh`
- example config file: `Fst.conf`
- R script converter: `SFS_to_FST.R` (should be in the scripts dir and will be automatically called)

#### Necessary input files
- `${RESULTS_DIR}/${TAXON1}_Intergenic_Conditioned` output from 2DSFS
- `${RESULTS_DIR}/${TAXON2}_Intergenic_Conditioned` output from 2DSFS
- `${RESULTS_DIR}/intersect.${TAXON1}.${TAXON2}_intergenic.txt` output from 2DSFS
- `${RESULTS_DIR}/2DSFS_Intergenic.${TAXON1}.${TAXON2}.sfs` output from 2DSFS
- `${DATA_DIR}/${TAXON1}_samples.txt` bam list
- `${DATA_DIR}/${TAXON2}_samples.txt` bam list
- `${DATA_DIR}/${TAXON1}_F.txt` inbreeding coefficients
- `${DATA_DIR}/${TAXON1}_F.txt` inbreeding coefficients

## Output files
- `${RESULTS_DIR}/{TAXON1}.${TAXON2}.fst` fst results
- `${RESULTS_DIR}/2DSFS_Intergenic.${TAXON1}.${TAXON2}.converted.sfs` intermediate file

The *.converted.sfs outfile is a file format conversion to make the ANGSD 2DSFS prior compatible with the NGS FST script. The *.fst outfile will contain results in a tab-delimited file with columns "A, AB, f, FST, Pvar; where A is the expectation of genetic variance between populations, AB is the expectation of the total genetic variance, f is the correcting factor for the ratio of expectations, FST is the per-site FST value, Pvar is the probability for the site of being variable" ([mfumagalli](https://github.com/mfumagalli/ngsPopGen)). There are no headers in the *.fst outfile.

## Mandatory Fst.conf Variables

- `TAXON1`
- `TAXON2`

**make sure to keep note of these as the order matters in the outfiles**

## Optional Fst.conf Variables

- `DO_SAF` creates SFS (default=2)
- `UNIQUE_ONLY` uniquely mapped reads (default=0)
- `MIN_BASEQUAL` minimum base quality (default=20)
- `BAQ` adjust Q scores around indels (default=1)
- `MIN_IND1` minimum number of individuals in `TAXON1` needed to use this site (default=1)
- `MIN_IND2` minimum number of individuals in `TAXON2` needed to use this site (default=1)
- `GT_LIKELIHOOD` estimate genotype likelihoods (default=2)
- `MIN_MAPQ` minimum base mapping quality (default=30)
- `N_CORES` number of cores to use (default=16) **make sure to adjust this according to what your computer or cluster allows. This may need to be adjusted depending on the memory requirements of your data**
- `DO_MAJORMINOR` estimate major/minor alleles (default=1)
- `DO_MAF` calculate per site frequencies (default=1)
- `BLOCK_SIZE` number of sites in each chunk (default=20000) **this is also a memory-dependent parameter**