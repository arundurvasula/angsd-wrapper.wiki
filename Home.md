# Introduction
angsd-wrapper is a project that attempts to streamline analysis in ANGSD with reproducibility and ease of use in mind. angsd-wrapper implements methods in ANGSD such as calculating Tajima's D, Thetas, and (2D) site frequency spectrums.

Each script comes with a number of variables that change how the method is carried out. All variables can be overridden from the default values by setting the variable in the .conf file to the desired value. For example, I can change the minimum base mapping quality to use from the default of 30 to 25 by putting `MIN_MAPQ=25` in the .conf file.

***
# Installation/Usage

ANGSD and ngsPopGen must be compiled before use. Both can be accomplished by changing to the directory and executing make:

    $ cd angsd
    $ make
    $ cd ..
    $ cd ngsPopGen
    $ make

Note, if you try `make test` in ngsPopGen the script will likely fail because it does not have all the directories it expects.

Scripts should be invoked with `bash` and executed from the toplevel directory so the paths are correct. 

    $ bash scripts/ANGSD_SFS.sh scripts/SFS_example.conf


# Methods
Each method included in angsd-wrapper has an in-depth discussion below.

## Site Frequency Spectrum

- Script filename: `scripts/ANGSD_SFS.sh`
- Example conf file: `scripts/sfs_example.conf`
- ANGSD wiki link to method: http://popgen.dk/angsd/index.php/SFS_Estimation

#### Variables

with defaults:
- `DO_SAF` create SFS (default=2)
- `UNIQUE_ONLY` uniquely mapped reads (default=1)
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

no defaults (necessary in .conf):
- `UNIX_USER` this variable fills in absolute paths for the rest of the config file and script. It should match the name of the user's home directory.
- `PROJECT_DIR` absolute path to the location of the analysis folder
- `ANGSD_DIR`=`${PROJECT_DIR}/angsd`
- `ANC_SEQ` the path to the ancestral sequence file
- `REF_SEQ` the path to the reference sequence file
- `TAXON` the name of the data being analyzed. The script will look for files in the data directory with this name. These files include: `${TAXON}_samples.txt` and `${TAXON}_F.txt`. If these files are not present, the script will not work correctly. `${TAXON}_samples.txt` contains a list of paths to BAM files. Check the data folder for an example. `${TAXON}_F.txt` contains inbreeding coefficients for each of these samples. Check the data folder for an example.

## Thetas
Script filename: `ANGSD_Thetas.sh`
(includes Tajima's D)
with defaults:
- `DO_SAF` create SFS (default=2)
- `UNIQUE_ONLY` uniquely mapped reads (default=1)
- `MIN_BASEQUAL` minimum base quality (default=20)
- `BAQ` adjust qscores around indels (as SAMtools) (default=1)
- `MIN_IND` minimum number of individuals needed to use site (default=1)
- `GT_LIKELIHOOD` estimate genotype likelihoods (default=2)
- `MIN_MAPQ` minimum base mapping quality to use (default=30)
- `N_CORES` number of cores to use (default=32)
- `DO_MAJORMINOR` estimate major/minor alleles (default=1)
- `DO_MAF` calculate per site frequencies (default=1)
- `REGIONS` chromosome and region to use (default="1:"). A regions file is also supported, just supply a path to the file for this variable. For example, `REGIONS="${PROJECT_DIR}/data/regions.txt"`. The script will check for the presence of the `/` character in the `REGIONS` variable and use the appropriate flag in ANGSD.
- `OVERRIDE` this variable will redo analyses. Set to false if you want to skip
- `SLIDING_WINDOW` this variable, when set to true will enable sliding window analysis
- `WIN` window size for sliding window analysis
- `STEP` step size for sliding window analysis

no defaults (necessary in .conf):
- `UNIX_USER` this variable fills in absolute paths for the rest of the config file and script. It should match the name of the user's home directory.
- `PROJECT_DIR` absolute path to the location of the analysis folder
- `ANGSD_DIR`=`${PROJECT_DIR}/angsd`
- `ANC_SEQ` the path to the ancestral sequence file
- `REF_SEQ` the path to the reference sequence file
- `TAXON` the name of the data being analyzed. The script will look for files in the data directory with this name. These files include: `${TAXON}_samples.txt` and `${TAXON}_F.txt`. If these files are not present, the script will not work correctly. `${TAXON}_samples.txt` contains a list of paths to BAM files. Check the data folder for an example. `${TAXON}_F.txt` contains inbreeding coefficients for each of these samples. Check the data folder for an example.




## 2D Site Frequency Spectrum
Script filename: `ANGSD_2DSFS.sh`

In development.

## Theta and neutrality test statistic graphing

angsd-wrapper contains a shiny application for graphing thetas and neutrality test statistics. This allows interactive plotting of data generated from angsd in the web browser:
![Interactive Plot of Theta Estimators](http://i.imgur.com/6oFzVap.png)

To use this, you first need a copy of your theta results. If you are using a windowed analysis, you need the *.thetas.gz.pestPG file. If you used a cluster or other remote computer for the analysis, you will need to transfer the file from that computer to your local one. `scp` works well for this. Once you have the file, you can start the shiny application doing the following:

    $ cd scripts/
    $ R
    > library(shiny) # if it's not installed, use install.packages("shiny") first, then run this line
    > runApp("shiny")

A web browser should open and it should look similar to the screenshot above. Initially, it will load the default data included with the package. You can load your data by using the file chooser. If you run into any issues, please submit an Issue on Github.

This application can also graph gene annotations along with theta. You can use the maize chromosome 10 annotation (downloaded from Ensembl) included in the repository as a test file. First, upload the file, then toggle the GFF annotation. Only genes are graphed now, but more features can be added by request. 

Genes are plotted as green with an alpha value of 0.1. This allows you to see where gene annotations overlap. Please make sure you use the correct annotation for your reference genome.