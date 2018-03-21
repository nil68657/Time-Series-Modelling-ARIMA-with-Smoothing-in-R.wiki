Welcome to the Time-Series-Modelling-ARIMA-with-Smoothing-in-R wiki!

# Time-Series-Modelling-ARIMA-with-Smoothing-in-R
Time Series Modelling ARIMA with Single, Holt's and Winter's Smoothing in R

ARIMA models provide another approach to time series forecasting. Exponential smoothing and ARIMA models are the two most widely-used approaches to time series forecasting, and provide complementary approaches to the problem. 
While exponential smoothing models were based on a description of trend and seasonality in the data, ARIMA models aim to describe the autocorrelations in the data.

Autoregressive models

In a multiple regression model, we forecast the variable of interest using a linear combination of predictors. In an autoregression model, we forecast the variable of interest using a linear combination of past values of the variable. The term autoregression indicates that it is a regression of the variable against itself.

Thus an autoregressive model of order pp can be written as

yt=c+ϕ1yt−1+ϕ2yt−2+⋯+ϕpyt−p+et,
yt=c+ϕ1yt−1+ϕ2yt−2+⋯+ϕpyt−p+et,

where cc is a constant and etet is white noise. This is like a multiple regression but with lagged values of ytyt as predictors. We refer to this as an AR(pp) model.

Autoregressive models are remarkably flexible at handling a wide range of different time series patterns. The two series in Figure 8.5 show series from an AR(1) model and an AR(2) model. Changing the parameters ϕ1,…,ϕpϕ1,…,ϕp results in different time series patterns. The variance of the error term etet will only change the scale of the series, not the patterns.

For an AR(1) model:
![](https://www.otexts.org/sites/default/files/fpp/images/arp.png)

    When ϕ1=0ϕ1=0, ytyt is equivalent to white noise.
    When ϕ1=1ϕ1=1 and c=0c=0, ytyt is equivalent to a random walk.
    When ϕ1=1ϕ1=1 and c≠0c≠0, ytyt is equivalent to a random walk with drift
    When ϕ1<0ϕ1<0, ytyt tends to oscillate between positive and negative values.

We normally restrict autoregressive models to stationary data, and then some constraints on the values of the parameters are required.

    For an AR(1) model:   −1<ϕ1<1−1<ϕ1<1.
    For an AR(2) model:   −1<ϕ2<1−1<ϕ2<1,   ϕ1+ϕ2<1ϕ1+ϕ2<1,   ϕ2−ϕ1<1ϕ2−ϕ1<1.

When p≥3p≥3 the restrictions are much more complicated. R takes care of these restrictions when estimating a model.


