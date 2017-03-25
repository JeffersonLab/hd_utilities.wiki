Using MCwrapper assumes you have a working build of sim-recon, hdgeant, amptools, or access to a working build. It is recommended to use either the build-scripts provided by Mark I. or hdpm provided by Nathan S.

Currently, to run MCwrapper you must clone the hd_utilities folder and set the environment variable "MCWRAPPER_CENTRAL" to be the full path to the folder containing gluex_mc.py. Once this is done, you need to supply a config file for the wrapper. An example of such a configuration file can be found in $MCWRAPPER_CENTRAL/examples. Simply, fill out the required parameters and you are ready to run. To run: $MCWRAPPER_CENTRAL/gluex_mc.py /the/config/file/for/mcwrapper [Run number] [number of events]. A -h option is available for all of the command line options, but you may look below for a detailed description of both the configuration file and command line arguments.

The philosophy of options is that the configuration file for the wrapper itself should contain parameters that are rarely modified over the course of an analysis (e.g. the geant version).  The command line arguments (which swif jobs should respect) are usually frequently changing variables (eg number of events).  Currently there is no parity between the configuration file and command line options.

***
**MC.config**

_CUSTOM_MAKEMC_ 
By default the wrapper will use the MakeMC.csh which is responsible for the actual production of MC.  If this parameter is set to another script the wrapper will use it instead.  This is useful for users developing new generators or making changes to the programs being used and still wish to produce MC in this framework.

_CUSTOM_GCONTROL_ 
The intention is that Gcontrol.in can become a standard template file for Geant to use.  If there is a card that is needed for an analysis and Gcontrol.in does not use it then a user can make a copy of Gcontrol, make the appropriate modifications and tell the wrapper to use this file instead.

_DATA_OUTPUT_BASE_DIR_
This is simply where the output will go.  The wrapper will produce many subfolders to hold the output.  This directory, and all of the subfolders, will be created if they don't exist.

_GENERATOR_ 
This is the generator you wish to use.  Currently on genr8, genEtaRegge, gen_2pi_amp, and gen_pi0 are supported.  If a user wishes to use this frame work for other generators they may contact Thomas Britton or attempt to customize their own copy of MakeMC.csh to include support.

_GENERATOR_CONFIG_ 
All generators are expected to have a configuration file necessary for proper generation.  In, every case there have been slight modifications to the style of these files.  This modification is necessary to provide hooks for the wrapper to do as much of the work as possible.  That being said the file you have sitting around will probably work, just without the generalizations MCwrapper can provide.  The one exception are the configuration files for "amptools" style generators which should now have an addtional blank line (#    ) placed at the very top.  For your convenience example files for all supported generators have been provided in the Generators folder.

[optional] _eBEAM_ENERGY_
This parameter can be commented out (in which case default values will be used) and represents the electron beam energy of the generator in GeV

[optional] _COHERENT_PEAK_ 
This parameter can be commented out (in which case default values will be used) and represents the position of the coherent peak in GeV

[optional] _GEN_MIN_ENERGY_
This parameter can be commented out (in which case default values will be used) and represents the minimum photon energy in GeV

[optional] _GEN_MAX_ENERGY_
This parameter can be commented out (in which case default values will be used) and represents the maximum photon energy in GeV

_GEANT_VERSION_
Which geant version the wrapper should use.  Note: This wrapper does not set hdgeant4 up if needed and assumes that your environment is configured to use hdgeant4.

_#BKG_FOLD_ 
I know you want to uncomment this....don't!  This represents a hook for the new mcsmear and should be usable soon.

_NCORES_ 
This is the number of threads multi-threaded steps should use.

                   ===EVERYTHING BELOW FOR SWIF ONLY===
[optional] _VERBOSE_
This is used to print out the command given to SWIF and is useful for some debugging.

_WORKFLOW_NAME_
The workflow name swif will use.  It will be created if it doesn't exist.  It will use the same workflow if it does.

_PROJECT_
There should be no need to change this from "gluex", but is left here if needed for future book keeping. See: [sciComp Projects](http://scicomp.jlab.org/scicomp/#/projects) for more info.

_TRACK_
There should be no need to change this from "simulation", but is left here if needed for future book keeping. See: [sciComp Tracks](https://scicomp.jlab.org/docs/batch_job_tracks) for more info.

_ENVIRONMENT_FILE_
This is the full path (including file) that will be sourced when running a swif job. If you use the build-scripts method in which an xml file is needed as input it is suggested to make a simple script that sources the appropriate file with the appropriate xml and reference that file here.  Note: currently only c shell is allowed.  A bash compatible version is planned.

_DISK_
This is the maximum disk space the each job requires.

_RAM_
This is the maximum amount of ram each job requires.

_TIMELIMIT_
This is the maximum walltime for each job

_OS_
Specifies what OS the job will be submitted to.  This can be either centos7 or centos65.

***
**Command Line Arguments**

For now call gluex_MC.py -h for help.  More to come here soon. 
