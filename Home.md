# LSDTM #
## Location-Specific Disease Transmission Models -related scripts ##

### About ###
The LSDTM project is a collection of scripts (named after the primary script, lsdtm.sh) for running the [MIDAS-ISG version of the Public Health Dynamics Laboratory branch of FRED](https://github.com/midas-isg/FRED/tree/SPEW-compatible) on the Olympus cluster of the Pittsburgh Supercomputing Center through Portable Batch System (PBS). Currently, only [Synthia-formatted synthetic populations](https://github.com/midas-isg/data-format-repository/wiki/4-Synthia-File-Formats) are supported.

### LSDTM Dependencies ###
Ensure that fred/fred-phdl2.12.0-isg1.0 and fred_populations/spew2synthia-1.2.0 modules are available in the working environment. 
* Run `module avail` on command-line prompt to see a list of available modules

### How to Load LSDTM ###
1.  Clone or download LSDTM project
2.  Determine population ID ('spew_1.2.0_mng' is the population ID for Mongolia in [Synthia-formatted SPEW v1.2.0](https://github.com/midas-isg/data-format-repository/wiki))
    * Visit [Workflows on Olympus](http://betaweb.rods.pitt.edu/digital-commons-dev/main#workflows) for more assistance
3.  Run `[path]/LSDTM/lsdtm.sh -p <synthetic_population_ID> -o <output_directory>`
