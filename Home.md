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
Each method included in angsd-wrapper has an in-depth on its respective page.