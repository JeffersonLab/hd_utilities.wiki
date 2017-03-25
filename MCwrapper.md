Using MCwrapper assumes you have a working build of sim-recon, hdgeant, amptools, or access to a working build. It is recommended to use either the build-scripts provided by Mark I. or hdpm provided by Nathan S.

Currently, to run MCwrapper you must clone the hd_utilities folder and set the environment variable "MCWRAPPER_CENTRAL" to be the full path to the folder containing gluex_mc.py. Once this is done, you need to supply a config file for the wrapper. An example of such a configuration file can be found in $MCWRAPPER_CENTRAL/examples. Simply, fill out the required parameters and you are ready to run. To run: $MCWRAPPER_CENTRAL/gluex_mc.py /the/config/file/for/mcwrapper [Run number] [number of events]. A -h option is available for all of the command line options, but you may look below for a detailed description of both the configuration file and command line arguments.

The philosophy of options is that the configuration file for the wrapper itself should contain parameters that are rarely modified over the course of an analysis (e.g. the geant version).  The command line arguments (which swif jobs should respect) are usually frequently changing variables (eg number of events).  Currently there is no parity between the configuration file 
***
**MC.config**
The configuration file ignores commented out lines (#) and blank lines.  The order of the lines does not matter nor does the number of blank spaces between the parameter name, the equal sign, and the parameter setting.
#THESE TWO ARE OPTIONAL IF THE STANDARD RUNNING DOESN'T SUIT YOUR NEEDS
#CUSTOM_MAKEMC=use-this-script-instead
#CUSTOM_GCONTROL=use-this-Gcontrol-instead
#========================================================================

# OUTPUT DATA LOCATION
DATA_OUTPUT_BASE_DIR=OUTPUT-LOCATION#your desired output location


GENERATOR=generator-to-use
GENERATOR_CONFIG=config file for generator

#common parameters for generators
eBEAM_ENERGY=12
COHERENT_PEAK=9
GEN_MIN_ENERGY=4
GEN_MAX_ENERGY=12

GEANT_VERSION=4
#BKG_FOLD=bg.hddm:1.8 #hook for future mcmear developments 

#====================================================================================
#EVERYTHING BELOW FOR SWIF ONLY
# PROJECT INFO
#VERBOSE=True
WORKFLOW_NAME=WORKFLOW-NAME #SWIF workflow name
PROJECT = gluex          # http://scicomp.jlab.org/scicomp/#/projects
TRACK= simulation     	   # https://scicomp.jlab.org/docs/batch_job_tracks

#environment file location
ENVIRONMENT_FILE=your-environment-files#change this to your own environment file

# RESOURCES for swif jobs
NCORES=4               # Number of CPU cores
DISK=5GB            # Max Disk usage
RAM=5GB            # Max RAM usage
TIMELIMIT=300minutes      # Max walltime
OS=centos7 # Specify CentOS65 machines
