## Overview
LSDTM is a workflow for running location-specific disease transmission models on the Olympus supercomputer.  The workflow takes a synthetic ecosystem file for a specific location as input and runs a disease transmission model using the provided population.

At the time of this writing, the LSDTM workflow supports [Synthia-formatted synthetic populations](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats), and the [FRED](https://github.com/midas-isg/FRED/tree/SPEW-compatible) disease transmission model.  We plan to support the [PHIL](https://github.com/linktophil) in the near future.

## Executing the Workflow on Olympus
_Pre-requisite:
To use the LSDTM workflow you must have an account on the Olympus Supercomputer.  To request an account, visit the following link: [Olympus Account Request](http://www.epimodels.org/drupal/?q=node/480)._

1. [Log into Olympus](#login)
1. [Select a synthetic population](https://github.com/midas-isg/LSDTM/wiki/LSDTM-User-Guide#select-a-synthetic-population)
1. [Select a disease transmission model](https://github.com/midas-isg/LSDTM/wiki/LSDTM-User-Guide#select-a-disease-transmission-model)
1. [Run LSTDM](https://github.com/midas-isg/LSDTM/wiki/LSDTM-User-Guide#run-lsdtm)
1. [Check the status of the workflow](https://github.com/midas-isg/LSDTM/wiki/LSDTM-User-Guide#check-the-status-of-the-workflow)
1. [View the results of the disease transmission model](https://github.com/midas-isg/LSDTM/wiki/LSDTM-User-Guide#view-the-results-of-the-disease-transmission-model)

<a name="login"></a>
### Logging into Olympus
Log into Olympus by issuing the following command: `ssh -l <username> login.olympus.psc.edu`

### Select a synthetic population
Please refer to [Appendix A: Available SPEW 1.2.0 Populations](https://github.com/midas-isg/LSDTM/wiki/Appendix-A:-Available-SPEW-1.2.0-Populations) for a list of available `SPEW 1.2.0` populations

### Select a disease transmission model
Please refer to [Workflows on Olympus](http://betaweb.rods.pitt.edu/digital-commons-dev/main#workflows) for more assistance

### Run LSDTM
#### To run the lsdtm script via command-line enter: `/mnt/lustre0/data/shared_group_data/syneco/spew2synthia/scripts/lsdtm.sh -p <synthetic_population_ID> -o <output_directory>`
#### The job ID (\<ID>.pbs.olympus.psc.edu) should return if everything is successful.
* `<synthetic_population_ID>` is the ID representing the population. For a list of `SPEW 1.2.0`-supported populations, please visit [Appendix A: Available SPEW 1.2.0 Populations](https://github.com/midas-isg/LSDTM/wiki/Appendix-A:-Available-SPEW-1.2.0-Populations)
* `<output_directory>` is the path to the directory where the output will be generated
* [Usage Reference](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference)
* [A few examples on how to run the workflow on a given population](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#examples)

### Check the status of the workflow
#### From the command-line enter `qstat | grep <username>`and look for the job ID returned from running `LSDTM`
* If it appears it means the job is still running
* If it does not appear then the job has either completed or terminated prematurely and the next step will be to [view the results](https://github.com/midas-isg/LSDTM/wiki/LSDTM-User-Guide#view-the-results-of-the-disease-transmission-model) to learn more.

### View the results of the disease transmission model
#### To view the results of LSDTM:
1. From the command-line `cd` into the output directory that was designated for running `LSDTM`
2. Check for the existence of the files, `fred_spew2synthia.o<job ID>` (generated upon completion), and also the `OUT` directory by running `ls`
    * If `fred_spew2synthia.e<job ID>` also exists it could mean that `FRED` failed; run `tail fred_spew2synthia.e<job ID>` to view the last few lines of the error file.
3. Enter `ls -al OUT` to check for `out1.txt` and possibly `err.txt`
    * If `out1.txt` has valid content the last few lines can be read with `tail OUT/out1.txt`
    * The entire `out1.txt` file can be perused by entering `less OUT/out1.txt` using the `j` and `k` keys to scroll and `q` to quit.

## [Appendix A: Available SPEW 1.2.0 Populations](https://github.com/midas-isg/LSDTM/wiki/Appendix-A:-Available-SPEW-1.2.0-Populations)

## License
LSTDM is released under the _[Apache 2.0](https://raw.githubusercontent.com/midas-isg/LSDTM/master/LICENSE)_ license.

## Contact

## Copyright

## Disclaimer



