ANSGD 2DSFS calculation. See [ANGSD](http://popgen.dk/angsd/index.php/2d_SFS_Estimation) for full details on this method.

This method is a necessary first step in order to calculate [Fst](https://github.com/arundurvasula/angsd-wrapper/wiki/ngsTools-FST).

To run this method, something like:

```
bash ./scripts/ANGSD_2DSFS.sh ./scripts/2dsfs_allo.symp.conf
```

should be run.

## Input files

#### Scripts
- Script filename: `2D_Site_Frequency_Spectrum.sh`
- example configuration file: `2D_Site_Frequency_Spectrum.conf`

#### Necessary input files
- `${DATA_DIR}/${TAXON1}_samples.txt` bam list
- `${DATA_DIR}/${TAXON1}_F.txt` inbreeding coefficients
- `${DATA_DIR}/${TAXON2}_samples.txt` bam list
- `${DATA_DIR}/${TAXON2}_F.txt` inbreeding coefficients

## Output files
- `${RESULTS_DIR}/${TAXON1}_Intergenic.arg` details of arguments
- `${RESULTS_DIR}/${TAXON1}_Intergenic.saf` site frequency data
- `${RESULTS_DIR}/${TAXON1}_Intergenic.mafs.gz` minor allele frequencies
- `${RESULTS_DIR}/${TAXON1}_Intergenic.saf.pos.gz` position data of the saf file
- `${RESULTS_DIR}/${TAXON2}_Intergenic.arg` details of arguments
- `${RESULTS_DIR}/${TAXON2}_Intergenic.saf` site frequency data
- `${RESULTS_DIR}/${TAXON2}_Intergenic.mafs.gz` minor allele frequencies
- `${RESULTS_DIR}/${TAXON2}_Intergenic.saf.pos.gz` position data of the saf file
- `${RESULTS_DIR}/intersect.${TAXON1}.${TAXON2}_intergenic.txt` overlapping sites of both taxa
- `${RESULTS_DIR}/intersect.${TAXON1}.${TAXON2}_intergenic.txt.bin` binary intersect file
- `${RESULTS_DIR}/intersect.${TAXON1}.${TAXON2}_intergenic.txt.idx` intersect file index
- `${RESULTS_DIR}/${TAXON1}_Intergenic_Conditioned.arg` details of arguments
- `${RESULTS_DIR}/${TAXON1}_Intergenic_Conditioned.saf` site frequency data
- `${RESULTS_DIR}/${TAXON1}_Intergenic_Conditioned.mafs.gz` minor allele frequencies
- `${RESULTS_DIR}/${TAXON1}_Intergenic_Conditioned.saf.pos.gz` position data of the saf file
- `${RESULTS_DIR}/${TAXON2}_Intergenic_Conditioned.arg` details of arguments
- `${RESULTS_DIR}/${TAXON2}_Intergenic_Conditioned.saf` site frequency data
- `${RESULTS_DIR}/${TAXON2}_Intergenic_Conditioned.mafs.gz` minor allele frequencies
- `${RESULTS_DIR}/${TAXON2}_Intergenic_Conditioned.saf.pos.gz` position data of the saf file
- `${RESULTS_DIR}/2DSFS_Intergenic.${TAXON1}.${TAXON2}.sfs` 2DSFS results

The `2DSFS_Intergenic.*.sfs` file will contain the 2DSFS results in matrix form. Files labeled as `Conditioned` are the results of the second SFS calculation conditioned on sites in the intersect file. The intersect file is needed for Fst analysis.

## Mandatory 2D_Site_Frequency_Spectrum.conf variables

- `TAXON1` first taxon name
- `TAXON2` second taxon name
- `TAXON_LIST1` filename of first taxon bam list
- `TAXON_LIST2` filename of second taxon bam list
- `TAXON_INBREEDING1` filename of first taxon inbreeding coefficients
- `TAXON_INBREEDING2` filename of second taxon inbreeding coefficients
- `REGIONS` either in the format of `chromosome:` for a single chromosome or a filename of a list of regions in this format

## Optional 2D_Site_Frequency_Spectrum.conf variables

- `DO_SAF` creates SFS (default=2)
- `UNIQUE_ONLY` uniquely mapped reads (default=0)
- `MIN_BASEQUAL`minimum base quality (default=20)
- `BAQ` adjust Q scores around indels (default=1)
- `MIN_IND1` minimum number of individuals in TAXON1 needed to use this site (default=1)
- `MIN_IND2` minimum number of individuals in TAXON2 needed to use this site (default=1)
- `GT_LIKELIHOOD` estimate genotype likelihoods (default=2)
- `MIN_MAPQ` minimum base mapping quality (default=30)
- `N_CORES` number of cores to use (default=16) make sure to adjust this according to what your computer or cluster allows. This may need to be adjusted depending on the memory requirements of your data
- `DO_MAJORMINOR` estimate major/minor alleles (default=1)
- `DO_MAF` calculate per site frequencies (default=1)
- `OVERRIDE` if true, will recalculate files that already exist (default=false)