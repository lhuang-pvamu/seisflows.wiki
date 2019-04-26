# Overview
Seisflows has 6 modules: optimize, postprocess, preprocess, solver, system and workflow. These are organized in to directories. They all have a base class in base.py, and with the exception of preprocess and postprocess, they have other files for different configurations.

## Optimize parameters
### Base
* LINESEARCH
* PRECOND
* STEPCOUNTMAX
* STEPLENINIT
* STEPLENMAX
* OPTIMIZE

### LBFGS
* LINESEARCH (overwrites base)
* LBFGSMEM
* LBFGSMAX
* LBFGSTHRESH

### NLCG
* Linesearch (overwrites base)
* NLCGMAX
* NLCGTHRESH


## Postprocess parameters
* SMOOTH
* MASK

## Preprocess parameters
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

## Solver parameters
### Paths
* SCRATCH
* LOCAL
* SOLVER
### Parameters
* NPROC
## System parameters

## Workflow parameters
