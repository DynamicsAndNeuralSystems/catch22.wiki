Installation instructions (and for compiling directly from C).

- For use in Python, we recommend [pycatch22](https://github.com/DynamicsAndNeuralSystems/pycatch22) on [pip](https://pypi.org/project/pycatch22/).
- For use in R, we recommend [Rcatch22](https://github.com/hendersontrent/Rcatch22) on CRAN.
- For use in Julia, we recommend [catch22.jl](https://github.com/brendanjohnharris/Catch22.jl).

Notes:
- The wrappers for Matlab and Python run using either GCC or MSVC as compiler.

## Python: `pycatch22`

[pycatch22](https://github.com/DynamicsAndNeuralSystems/pycatch22) is on [pip](https://pypi.org/project/pycatch22/).
Installation is:

```
pip install pycatch22
```

Example usage:

```python
import pycatch22
tsData = [1,2,4,3] # (or load more interesting data!)
pycatch22.CO_f1ecac(tsData)
```

## R: `Rcatch22`

The native R package, `Rcatch22`, is downloadable from CRAN and on [the Rcatch22 GitHub repository](https://github.com/hendersontrent/Rcatch22). Installation in R:

```R
install.packages("Rcatch22")
```

Example usage:

```R
library(Rcatch22)
catch22_out <- catch22_all(tsData)
```

## Julia: `Catch22.jl`

Julia users can use [this Julia package](https://github.com/brendanjohnharris/Catch22.jl) to evaluate the _catch22_ feature set.

## Matlab

Go to the `wrap_Matlab` directory and call `mexAll` from within Matlab.
Include the folder in your Matlab path to use the package.

To test, navigate to the `wrap_Matlab` directory from within Matlab and run:

```
testing
```

All feature can be called individually, e.g., `catch22_CO_f1ecac`.
Alternatively, all features are bundeled in a function `catch22_all` which returns an array of feature outputs and, as a second output, a cell array of feature names.
With loaded data `tsData`:

```
[vals, names] = catch22_all(data);
```

## Raw C

### Compilation

#### OS X

```
gcc -o run_features main.c CO_AutoCorr.c DN_HistogramMode_10.c DN_HistogramMode_5.c DN_OutlierInclude.c FC_LocalSimple.c IN_AutoMutualInfoStats.c MD_hrv.c PD_PeriodicityWang.c SB_BinaryStats.c SB_CoarseGrain.c SB_MotifThree.c SB_TransitionMatrix.c SC_FluctAnal.c SP_Summaries.c DN_Mean.c DN_Spread_Std.c butterworth.c fft.c helper_functions.c histcounts.c splinefit.c stats.c
```

#### Ubuntu

As for OS X but with `-lm` switch in from of every source-file name.

### Usage

#### Single files

The compiled `run_features` program only takes one time series at a time. Usage is `./run_features <infile> <outfile>` in the terminal, where specifying `<outfile>` is optional, it prints to `stdout` by default.

#### Multiple files

For multiple time series, put them – one file for each – into a folder `timeSeries` and call `./runAllTS.sh`.
The output will be written into a folder `featureOutput`.
Change the permissions of `runAllTS.sh` to executable by calling `chmod 755 runAllTS.sh`.

#### Output format

Each line of the output corresponds to one feature; the three comma-separated entries per line correspond to feature value, feature name and feature execution time in milliseconds.
For example:
```
0.29910714285714, CO_Embed2_Basic_tau.incircle_1, 0.341000
0.57589285714286, CO_Embed2_Basic_tau.incircle_2, 0.296000
...
```

### Testing

Sample outputs for the time series `test.txt` and `test2.txt` are provided as `test_output.txt` and `test2_output.txt`.
The first two entries per line should always be the same.
The third one (execution time) will be different.
