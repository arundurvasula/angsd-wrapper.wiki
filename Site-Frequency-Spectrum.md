# Site Frequency Spectrum

- Script filename: `scripts/Site_Frequency_Spectrum.sh`
- Configuration file file: `scripts/Site_Frequency_Spectrum.conf`
- Official documentation for method: http://popgen.dk/angsd/index.php/SFS_Estimation

## Input files

- `scripts/Site_Frequency_Spectrum.sh`
- `scripts/Site_Frequency_Spectrum.conf`
- `data/${TAXON}_samples.txt`
- `data/${TAXON}_F.txt`

## Output files

- `results/${TAXON}_DerivedSFS`
- `results/${TAXON}_SFSOut.beagle.gz`
- `results/${TAXON}_SFSOut.mafs.gz`
- `results/${TAXON}_SFSOut.saf`
- `results/${TAXON}_SFSOut.arg`
- `results/${TAXON}_SFSOut.saf.pos.gz`

## Mandatory Variables in `Site_Frequency_Spectrum.conf`

- `TAXON`

## Optional Variables in `Site_Frequency_Spectrum.conf`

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
