Clone specfem and seisflows into the same directory:

git clone https://github.com/geodynamics/specfem2d

in the same directory you clone seisflows in to, and seisflows will see reference it. Otherwise the relative paths paths.py in each example/project will need to be changed.

Princeton debugging notes:

Debugging checkers2d:
If the simulation fails to converge, change the return value in the waveform function in plugins/adjoint.py from 

return wadj

to

return -wadj


