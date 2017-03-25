Welcome to the hd_utilities wiki!  Come for the MCwrapper, stay for the other stuff:

Using MCwrapper assumes you have a working build of sim-recon, hdgeant, amptools, or access to a working build.  It is recommended to use either the build-scripts provided by Mark I. or hdpm provided by Nathan S.

Currently, to run MCwrapper you must clone the hd_utilities folder and set the environment variable "MCWRAPPER_CENTRAL" to be the full path to the folder containing gluex_mc.py.  Once this is done, you need to supply a config file for the wrapper.  An example of such a config file can be found in $MCWRAPPER_CENTRAL/examples.  Simply, fill out the required parameters and you are ready to run.  To run: $MCWRAPPER_CENTRAL/gluex_mc.py /the/config/file/for/mcwrapper [Run number] [number of events].  A -h option is available for all of the command line options, but you may look below for a detailed description of both the config file and command line arguments.

(trust me...it's coming) 
