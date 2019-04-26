# Overview
Seisflows has 6 modules: optimize, postprocess, preprocess, solver, system and workflow. These are organized in to directories. They all have a base class in base.py, and with the exception of preprocess and postprocess, they have other files for different configurations. 

Additionally, there is a "tools" directory and a "plugins" directory that contain code used in other parts of the project, including the scripts like plotgll.

## Postprocess
* SMOOTH
* MASK: If MASK is set, then the location of the MASK must be set in the paths.py

## Preprocess
* MISFIT
* BACKPROJECT
* FORMAT
* FLIP_SIGN
* FILTER
  * Bandpass
    * FREQMIN
    * FREQMAX
  * Lowpass
    * FREQ
  * Highpass
    * FREQ
* MUTE 
  * MuteEarlyArrivals
    * MUTE_EARLY_ARRIVALS_SLOPE (must be > 0)
    * MUTE_EARLY_ARRIVALS_CONST
  * MuteLateArrivals
    * MUTE_LATE_ARRIVALS_SLOPE (must be > 0)
    * MUTE_LATE_ARRIVALS_CONST
  * MuteShortOffsets
    * MUTE_SHORT_OFFSETS_DIST (must be > 0)
  * MuteLongOffsets
    * MUTE_LONG_OFFSETS_DIST (must be > 0)
* NORMALIZE
  * NormalizeEventsL1
  * NormalizeEventsL2
  * NormalizeTracesL1
  * NormalizeTracesL2

## Optimize
### base.py
#### Parameters
* LINESEARCH
* PRECOND
* STEPCOUNTMAX
* STEPLENINIT
* STEPLENMAX

#### Path
* OPTIMIZE: (optional) the location of temporary optimizer files. If not specified, $SCRATCH/optimize is used

### LBFGS.py
* LINESEARCH (overwrites base)
* LBFGSMEM
* LBFGSMAX
* LBFGSTHRESH

### NLCG.py
* Linesearch (overwrites base)
* NLCGMAX
* NLCGTHRESH


## Solver parameters
### base.py
#### Paths 
* SCRATCH
* LOCAL
* SOLVER
* SPECFEM_BIN
* SPECFEM_DATA

#### Parameters
* NPROC
* SOLVERIO (defaults to fortran_binary if not set)

### specfem2d.py
Recently, changes have been made so NT, DT and F0 pull data from the Par_file and are now optional. They are now optional in parameters.py, but if they don't match, an assertion fails and seisflows crashes. 
* NT
* DT
* F0
* MULTIPLES, if present and True, sets absorbtop in the Par_file to .false. or vice versa. If it is not set, nothing is changed.

## System
There are numerous system classes.  slurm_sm is used for running on a cluster, and a modified version of that, pvc_sm is for running on the prarieview cluster. Serial and multicore are also useful for debugging. 

### base.py
Base is more of a stub that doesn't read in parameters.

### pvc_sm.py
* TITLE
* WALLTIME
* NTASK (number of tasks)
* NPROC (number of cores per task)
* MPIEXEC (is empty by default)

### muilticore.py
* NTASK
* NPROC
* NPROCMAX (number of available cores)
* NTASKMAX (maximum number of concurrent tasks)

#### Paths 
Multicore, serial and pvc_sm all read in these path variables:
* WORKDIR
* OUTPUT
* SCRATCH
* SYSTEM
* LOCAL

## Workflow
There are several workflows, but the only one currently used is for inversion. 

### base.py
Like system, base does not read in any parameters.
### inversion.py
#### Paths
* SCRATCH
* LOCAL
* FUNC
* GRAD
* HESS
* OPTIMIZE
* DATA
* MODEL_INIT
* OUTPUT

#### Parameters
* BEGIN
* END
* SAVEMODEL
* SAVEGRADIENT
* SAVEKERNELS
* SAVETRACES
* SAVERESIDUALS

