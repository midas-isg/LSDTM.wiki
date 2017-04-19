# LSDTM #
## Location-Specific Disease Transmission Models -related scripts ##

### About ###
LSDTM is a collection of scripts for running the MIDAS-ISG version of the Public Health Dynamics Laboratory branch of FRED on a computing cluster through Portable Batch System (PBS). Currently, only Synthia-formatted synthetic populations are supported.

### How to Run LSDTM ###
1.  Clone or download LSDTM project
2.  Ensure fred/fred-phdl2.12.0-isg1.0 and fred_populations/spew2synthia-1.2.0 modules are available in working environment (`module avail`)
3.  Determine population ID ('spew_1.2.0_mng' is the population ID for Mongolia in Synthia-formatted SPEW v1.2.0)
4.  Run `[path]/LSDTM/lsdtm.sh -p <synthetic_population_ID> -o <output_directory>`