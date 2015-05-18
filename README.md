avnSpectrometer
===============
This git repository will house fpga model files and control scripts for the AVN spectrometer.
Files relating to the AVN spectrometer

# Control Files
Final working versions of the control files are located in the `controlFiles/workingFrozen` directory, along with documentation for them. The scripts in the `controlFiles` root directory are there for archiving purposes and are not considered deployable.

####Example script (deprecated)
An example script lives in
controlFiles/avnSpectrometer.py
This is called as follows: 
python avnSpectrometer.py catseye -b 'spectro_2012_oct_29.bof'

The arguments are 
1) roachName = 'catseye'
2) bof file= 'spectro_2012_oct_29.bof'


