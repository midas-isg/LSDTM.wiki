# Usage
`lsdtm.sh [[[-p Synthetic Population ID] [-f|-c|-C|-s] [-o Output Directory]] | [-h Help]]`

## Required Flags ##
#### -p, --population
This flag indicates that the immediate next argument is the Synthetic Population ID

[Example](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#using--p-flag):
`lsdtm.sh -p spew_1.2.0_mng`


## Optional Flags ##
#### -o, --output_directory
This flag indicates that the immediate next argument is the directory where output will be generated

[Example](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#using--o-flag):
`lsdtm.sh -p spew_1.2.0_ind -o fred_output/india_output`

### (US-Only) Convenience Flags ###
#### -f, --fips
This flag indicates that the Synthetic Population ID is a FIPS code

[Example](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#using--f-flag):
`lsdtm.sh -p 42003 -f`

#### -c, --city
This flag indicates that the Synthetic Population ID is a city name

[Example](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#using--c-flag):
`lsdtm.sh -c -p "Pittsburgh PA"`

#### -C, --county
This flag indicates that the Synthetic Population ID is a county name

[Example](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#using--c-flag-1):
`lsdtm.sh -C -p "Washington County, PA"`

#### -s, --state
This flag indicates that the Synthetic Population ID is a state name

[Example](https://github.com/midas-isg/LSDTM/wiki/Script-Usage-Reference#using--s-flag):
`lsdtm.sh -p Texas -s`


## Other Flags ##
#### -h, --help
This flag is used to display usage information for lsdtm.sh

Example:
`lsdtm.sh -h`
> The following is quoted from running `lsdtm.sh -h`
    
    usage: lsdtm.sh [[[-p Synthetic Population ID] [-f|-c|-C|-s] [-o Output Directory]] | [-h Help]]
    
    This script will call a PSC PBS request to run FRED on the provided Synthetic Population ID.
    
    -p, --population
        Synthetic Population ID
    
    -f, --fips
        Override to use FIPS code as Synthetic Population ID
    
    -c, --city
        Override to use city name as Synthetic Population ID
    
    -C, --county
        Override to use county name as Synthetic Population ID
    
    -s, --state
        Override to use state name as Synthetic Population ID
    
    -o, --output_directory
        Directory where the output will be generated
    
    -h, --help
        Display this help information

# Examples
## Using -p flag
A user wishes to run `LSDTM` on Mongolia and write to the current directory
1. The user [looks up the Spew 1.2.0 version of Mongolia on the Digital Commons Olympus Workflows page](http://betaweb.rods.pitt.edu/digital-commons-dev/main#workflows)
2. The user enters `[path]/LSDTM/lsdtm.sh -p spew_1.2.0_mng` on the command-line
3. A message is returned indicating the job ID; in this case `557925.pbs.olympus.psc.edu`
4. If the job has finished successfully the user should see the following output generated in the current directory:
    * `fred_spew2synthia.e557925`
    * `fred_spew2synthia.o557925`
    * `params`
    * `OUT/out1.txt`

## Using -o flag
A user wishes to run `LSDTM` on India and write to `fred_output/india_output`
1. The user [looks up the Spew 1.2.0 version of India on the Digital Commons Olympus Workflows page](http://betaweb.rods.pitt.edu/digital-commons-dev/main#workflows)
2. The user enters `[path]/LSDTM/lsdtm.sh -p spew_1.2.0_ind -o fred_output/india_output` on the command-line
3. A message is returned indicating the job ID; in this case `557926.pbs.olympus.psc.edu`
4. If the job has finished successfully the user should see the following output generated in `fred_output/india_output`:
    * `fred_spew2synthia.e557926`
    * `fred_spew2synthia.o557926`
    * `params`
    * `OUT/out1.txt`

## Using -f flag
A user wishes to run `LSDTM` on FIPS code 42003 and write output to the current directory
1. The user enters `[path]/LSDTM/lsdtm.sh -p 42003 -f` on the command-line
2. A message is returned indicating the job ID; in this case `557927.pbs.olympus.psc.edu`
3. If the job has finished successfully the user should see the following output generated in the current directory:
    * `fred_spew2synthia.e557927`
    * `fred_spew2synthia.o557927`
    * `params`
    * `OUT/out1.txt`

## Using -c flag
A user wishes to run `LSDTM` on the city, "Pittsburgh PA", and write output to the current directory
1. The user enters `[path]/LSDTM/lsdtm.sh -c -p "Pittsburgh PA"` on the command-line
2. A message is returned indicating the job ID; in this case `557928.pbs.olympus.psc.edu`
3. If the job has finished successfully the user should see the following output generated in the current directory:
    * `fred_spew2synthia.e557928`
    * `fred_spew2synthia.o557928`
    * `params`
    * `OUT/out1.txt`

## Using -C flag
A user wishes to run `LSDTM` on the county, "Washington County, PA", and write output to the current directory
1. The user enters `[path]/LSDTM/lsdtm.sh -C -p "Washington County, PA"` on the command-line
2. A message is returned indicating the job ID; in this case `557929.pbs.olympus.psc.edu`
3. If the job has finished successfully the user should see the following output generated in the current directory:
    * `fred_spew2synthia.e557929`
    * `fred_spew2synthia.o557929`
    * `params`
    * `OUT/out1.txt`

## Using -s flag
A user wishes to run `LSDTM` on the state, "Texas", and write output to the current directory
1. The user enters `[path]/LSDTM/lsdtm.sh -p Texas -s"` on the command-line
2. A message is returned indicating the job ID; in this case `557930.pbs.olympus.psc.edu`
3. If the job has finished successfully the user should see the following output generated in the current directory:
    * `fred_spew2synthia.e557930`
    * `fred_spew2synthia.o557930`
    * `params`
    * `OUT/out1.txt`