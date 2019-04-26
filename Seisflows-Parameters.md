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
* NORMALIZE
* FILTER
* FLIP_SIGN
* FORMAT[
            'Bandpass',
            'Lowpass',
            'Highpass']
* * FREQMIN
* * FREQMAX
* *  FREQ
* MUTE ['MuteEarlyArrivals',
        'MuteLateArrivals',
        'MuteShortOffsets',
        'MuteLongOffsets']
* MUTE_EARLY_ARRIVALS_SLOPE
* MUTE_EARLY_ARRIVALS_CONST
* MUTE_LATE_ARRIVALS_SLOPE
* MUTE_LATE_ARRIVALS_CONST
* MUTE_SHORT_OFFSETS_DIST
* MUTE_LONG_OFFSETS_DIST

## Solver parameters

## System parameters

## Workflow parameters
