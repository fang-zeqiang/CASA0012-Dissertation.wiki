Thanks Zeqiang! 

The draft dissertation framework looks decent - let's discuss this further next week. 

Well done on the progress with the regression analysis - I hope you feel this is moving forward. On your two questions: 

1/ For the equations we've discussed you want OLS. As I understand it, ARIMA is used for time series forecasting, where e.g. Y_it is some function of past values of Y. 

(It could be interesting to estimate an ARIMA model as an extension of your main analysis - to see what kind of trend the dependent variables follow.) 

Two other things: 

Remember that given the clustering in the maps we've discussed, you will want to try OLS, then OLS with standard errors clustered on TTWA, then test for Moran's I and try geographically weighted regression if necessary. 
I can see some very nice graphical output in your notebook, but remember you will also need to export 'publication style' tables. Even if you eventually decide to put these in an appendix rather than the main document. 


2/ The HH Index is usually used to measure concentration using market share. But it's also informative if you build it using industries. E.g. Say there are 100 firms in 5 industries in an economy, so 5 SICs. Industry A = 20/100 firms, B = 30/100, C = 25/100 = D = 5/100, E = 20/100. Then the HH Index is (0.2)^2 + (0.3)^2 + (0.25)^2 + (0.05)^2 + (0.2)^2 = 0.235.
