### LSDTM Dependencies ###
Ensure that `fred/fred-phdl2.12.0-isg1.0` and `fred_populations/spew2synthia-1.2.0` modules are available in the working environment
* Run `module avail` on the command-line prompt to see a list of available modules

### How to Install and Run LSDTM ###
1. Clone ([https://github.com/midas-isg/LSDTM.git](https://github.com/midas-isg/LSDTM.git)) or [download the LSDTM Project](https://github.com/midas-isg/LSDTM/archive/master.zip)
2. Determine population ID (for example, 'spew_1.2.0_mng' is the population ID for Mongolia in [Synthia-formatted SPEW v1.2.0](https://github.com/midas-isg/data-format-repository/wiki))
    * Visit [Workflows on Olympus](http://betaweb.rods.pitt.edu/digital-commons-dev/main#workflows) for more assistance
3. Run `[path]/LSDTM/lsdtm.sh -p <synthetic_population_ID> -o <output_directory>`
    * `<synthetic_population_ID>` is the population ID obtained from step 2
    * `<output_directory>` is the directory where output will be generated
    * Visit the [Script Usage Reference](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference) for more details
