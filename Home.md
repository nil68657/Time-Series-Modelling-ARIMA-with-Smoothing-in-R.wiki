Welcome to the Time-Series-Modelling-ARIMA-with-Smoothing-in-R wiki!

# Time-Series-Modelling-ARIMA-with-Smoothing-in-R
Time Series Modelling ARIMA with Single, Holt's and Winter's Smoothing in R

ARIMA models provide another approach to time series forecasting. Exponential smoothing and ARIMA models are the two most widely-used approaches to time series forecasting, and provide complementary approaches to the problem. 
While exponential smoothing models were based on a description of trend and seasonality in the data, ARIMA models aim to describe the autocorrelations in the data.

**Autoregressive models**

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



**Moving average models**

Rather than use past values of the forecast variable in a regression, a moving average model uses past forecast errors in a regression-like model.

yt=c+et+θ1et−1+θ2et−2+⋯+θqet−q,
yt=c+et+θ1et−1+θ2et−2+⋯+θqet−q,

where etet is white noise. We refer to this as an MA(qq) model. Of course, we do not observe the values of etet, so it is not really regression in the usual sense.

Notice that each value of ytyt can be thought of as a weighted moving average of the past few forecast errors. However, moving average models should not be confused with moving average smoothing we discussed in Chapter 6. A moving average model is used for forecasting future values while moving average smoothing is used for estimating the trend-cycle of past values.

Figure 8.6: Two examples of data from moving average models with different parameters. Left: MA(1) with yt=20+et+0.8et-1. Right: MA(2) with yt=et-et-1+0.8et-2. In both cases, et is normally distributed white noise with mean zero and variance one.

Figure 8.6 shows some data from an MA(1) model and an MA(2) model. Changing the parameters θ1,…,θqθ1,…,θq results in different time series patterns. As with autoregressive models, the variance of the error term etet will only change the scale of the series, not the patterns.

It is possible to write any stationary AR(pp) model as an MA(∞∞) model. For example, using repeated substitution, we can demonstrate this for an AR(1) model :
yt=ϕ1yt−1+et=ϕ1(ϕ1yt−2+et−1)+et=ϕ21yt−2+ϕ1et−1+et=ϕ31yt−3+ϕ21et−2+ϕ1et−1+etetc.
yt=ϕ1yt−1+et=ϕ1(ϕ1yt−2+et−1)+et=ϕ12yt−2+ϕ1et−1+et=ϕ13yt−3+ϕ12et−2+ϕ1et−1+etetc.

Provided −1<ϕ1<1−1<ϕ1<1, the value of ϕk1ϕ1k will get smaller as kk gets larger. So eventually we obtain

yt=et+ϕ1et−1+ϕ21et−2+ϕ31et−3+⋯,
yt=et+ϕ1et−1+ϕ12et−2+ϕ13et−3+⋯,

an MA(∞∞) process.

The reverse result holds if we impose some constraints on the MA parameters. Then the MA model is called “invertible”. That is, that we can write any invertible MA(qq) process as an AR(∞∞) process.

Invertible models are not simply to enable us to convert from MA models to AR models. They also have some mathematical properties that make them easier to use in practice.

The invertibility constraints are similar to the stationarity constraints.

    For an MA(1) model:   −1<θ1<1−1<θ1<1.
    For an MA(2) model:   −1<θ2<1−1<θ2<1,   θ2+θ1>−1θ2+θ1>−1,   θ1−θ2<1θ1−θ2<1.

More complicated conditions hold for q≥3q≥3. Again, R will take care of these constraints when estimating the models.



