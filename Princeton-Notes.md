Princeton debugging notes:

Debugging checkers2d: If the simulation fails to converge, change the return value in the waveform function in plugins/adjoint.py from

return wadj

to

return -wadj

To change to acoustic, replace proc****_vs.bin with all 0's.

In Par_file:
* Change seismotype to 4
* Change the 5th parameter in the nbmodels line to 0

In parameters.py:
* change to MATERIALS="Acoustic"
* change to CHANNELS="p"