Installation instructions for Python (2 and 3), R, Matlab, and for compiling directly from C.

Notes:
- The wrappers for Matlab and Python run using either GCC or MSVC as compiler.
- For use in R, we recommend [Rcatch22](https://github.com/hendersontrent/Rcatch22) on CRAN.
- For use in Julia, we recommend [catch22.jl](https://github.com/brendanjohnharris/Catch22.jl).

## Python

Installation of the Python wrapper differs slightly between Python 2 and 3:

### Python 3

Manual installation through `distutils`

```
python3 setup_P3.py build
python3 setup_P3.py install
```

Or using pip

```
pip install catch22
```

### Python 2

Go to the directory `wrap_Python` and run

```
python setup.py build
python setup.py install
```

or alternatively, using `pip`, go to main directory and run

```
pip install -e wrap_Python
```

### Test Python 2 and 3

To test that the _catch22_ wrapper was installed successfully (NB: replace `python` with `python3` for Python 3), run:

```
$ python testing.py
```

The module is now available under the name `catch22`.
Each feature function can be accessed individually and takes arrays as tuple or lists (not `numpy` arrays).
E.g., for loaded data, `tsData` in Python:

```python
import catch22
catch22.CO_f1ecac(tsData)
```

All features are bundled in the method `catch22_all`, which also accepts `numpy` arrays and gives back a dictionary containing the entries `catch22_all['names']` for feature names and `catch22_all['values']` for feature outputs.

```python
from catch22 import catch22_all
catch22_all(tsData)
```

## R

### Rcatch22

The recommended way to compute catch22 features in R is by using the native R package, Rcatch22, downloadable from CRAN, and available on [the Rcatch22 Github repository](https://github.com/hendersontrent/Rcatch22).

### Manual build

You may also compute catch22 features from R yourself, but note that this R wrapper only runs using GCC and was only tested on OS X. 
This assumes your have `R` installed, the package `Rcpp` is available, and Clang is required.

Copy all `.c`- and `.h`-files from `./C` to `./wrap_R/catch22/src`.
Then go to the directory `./wrap_R` and run the following two lines while replacing `x.y` by the current version number

```
R CMD build catch22
R CMD INSTALL catch22_x.y.tar.gz
```

To test if the installation was successful, navigate to `./wrap_R` in the console and run:

```
$ Rscript testing.R
```

The module is now available in `R` as `catch22`. Single functions can be accessed by their name, all functions are bundelled as `catch22_all` which can be called with a data vector `tsData` as an argument and gives back a data frame with the variables `name` for feature names and `values` for feature outputs:

```
library(catch22)
catch22_out = catch22_all(tsData);
print(catch22_out)
```

## Julia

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
gcc -o run_features main.c CO_AutoCorr.c DN_HistogramMode_10.c DN_HistogramMode_5.c DN_OutlierInclude.c FC_LocalSimple.c IN_AutoMutualInfoStats.c MD_hrv.c PD_PeriodicityWang.c SB_BinaryStats.c SB_CoarseGrain.c SB_MotifThree.c SB_TransitionMatrix.c SC_FluctAnal.c SP_Summaries.c butterworth.c fft.c helper_functions.c histcounts.c splinefit.c stats.c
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
