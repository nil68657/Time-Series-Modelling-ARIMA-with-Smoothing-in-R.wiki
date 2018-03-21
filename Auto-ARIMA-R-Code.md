How does auto.arima() work ?

The auto.arima() function in R uses a variation of the Hyndman and Khandakar algorithm which combines unit root tests, minimization of the AICc and MLE to obtain an ARIMA model. The algorithm follows these steps.
Hyndman-Khandakar algorithm for automatic ARIMA modelling

    The number of differences dd is determined using repeated KPSS tests.

    The values of pp and qq are then chosen by minimizing the AICc after differencing the data dd times. Rather than considering every possible combination of pp and qq, the algorithm uses a stepwise search to traverse the model space.

    (a) The best model (with smallest AICc) is selected from the following four:

    ARIMA(2,d,2),
    ARIMA(0,d,0),
    ARIMA(1,d,0),
    ARIMA(0,d,1).

    If d=0d=0 then the constant cc is included; if d≥1d≥1 then the constant cc is set to zero. This is called the "current model".

    (b) Variations on the current model are considered:
        vary pp and/or qq from the current model by ±1±1;
        include/exclude cc from the current model.

    The best model considered so far (either the current model, or one of these variations) becomes the new current model.

    (c) Repeat Step 2(b) until no lower AICc can be found.

Choosing your own model

If you want to choose the model yourself, use the Arima() function in R. For example, to fit the ARIMA(0,0,3) model to the US consumption data, the following commands can be used.
R code
fit <- Arima(usconsumption[,1], order=c(0,0,3))

There is another function arima() in R which also fits an ARIMA model. However, it does not allow for the constant cc unless d=0d=0, and it does not return everything required for the forecast() function. Finally, it does not allow the estimated model to be applied to new data (which is useful for checking forecast accuracy). Consequently, it is recommended that you use Arima() instead.
Modelling procedure

When fitting an ARIMA model to a set of time series data, the following procedure provides a useful general approach.

    Plot the data. Identify any unusual observations.
    If necessary, transform the data (using a Box-Cox transformation) to stabilize the variance.
    If the data are non-stationary: take first differences of the data until the data are stationary.
    Examine the ACF/PACF: Is an AR(pp) or MA(qq) model appropriate?
    Try your chosen model(s), and use the AICc to search for a better model.
    Check the residuals from your chosen model by plotting the ACF of the residuals, and doing a portmanteau test of the residuals. If they do not look like white noise, try a modified model.
    Once the residuals look like white noise, calculate forecasts.

The automated algorithm only takes care of steps 3–5. So even if you use it, you will still need to take care of the other steps yourself.

The process is summarized in Figure 8.10.
![](https://www.otexts.org/sites/default/files/resize/fpp/images/Figure-8-10-570x752.png)