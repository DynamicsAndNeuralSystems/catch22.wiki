(Analysis credit: [Brendan Harris](https://github.com/brendanjohnharris) using the [_catch22_ Julia package](https://github.com/brendanjohnharris/Catch22.jl)).

Although the selection framework used to generate the _catch22_ feature set included a step to reduce redundancy, it was not designed to generate an independent set of features.

Here we see an example of this, showing the Spearman correlation coefficient between all pairs of features, quantifying the similarity of their outputs across a diverse range of [1000 empirical time series](https://doi.org/10.6084/m9.figshare.5436136.v9):

![](img/catch22_Dependencies_Empirical1000.svg)

- We find a large cluster of features sensitive to the autocorrelation of a time series.
- We also find a small cluster of two highly correlated features, `DN_HistogramMode_5` and `DN_HistogramMode_10`, which measure the mode of the _z_-scored time-series distribution using different numbers of bins.

This dependency structure should be taken in mind when interpreting the results of _catch22_ analyses.
