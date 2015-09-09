ANSGD SFS calculation. See [ANGSD](http://popgen.dk/angsd/index.php/SFS_Estimation) for full details on this method.

This method is a necessary first step in order to calculate [Thetas](https://github.com/arundurvasula/angsd-wrapper/wiki/Thetas).

To use this method, you would run:

```
bash ./scripts/SFS.sh ./scripts/SFS_TAXON.conf
```

with the proper taxon name filled in.

- Script filename: `scripts/SFS.sh`
- Configuration file file: `scripts/SFS_TAXON.conf`
- Official documentation for method: http://popgen.dk/angsd/index.php/SFS_Estimation

## Input files

- `scripts/SFS.sh`
- `scripts/SFS_TAXON.conf`
- `data/TAXON_samples.txt`
- `data/TAXON_F.txt`

## Output files

- `results/TAXON_DerivedSFS`
- `results/TAXON_SFSOut.beagle.gz`
- `results/TAXON_SFSOut.mafs.gz`
- `results/TAXON_SFSOut.saf`
- `results/TAXON_SFSOut.arg`
- `results/TAXON_SFSOut.saf.pos.gz`

## Mandatory `SFS_TAXON.conf` Variables

- `TAXON`

## Optional `SFS_TAXON.conf` Variables

with defaults:
- `DO_SAF` create SFS (default=2)
- `UNIQUE_ONLY` uniquely mapped reads (default=0)
- `MIN_BASEQUAL` minimum base quality (default=20)
- `BAQ` adjust qscores around indels (as SAMtools) (default=1)
- `MIN_IND` minimum number of individuals needed to use site (default=1)
- `GT_LIKELIHOOD` estimate genotype likelihoods (default=2)
- `MIN_MAPQ` minimum base mapping quality to use (default=30)
- `N_CORES` number of cores to use (default=32)
- `DO_MAJORMINOR` estimate major/minor alleles (default=1)
- `DO_MAF` calculate per site frequencies (default=1)
- `REGIONS` chromosome and region to use (default="1:")
- `OVERRIDE` this variable will redo analyses. Set to false if you want to skip
