# Decomposing Economic Time Series

## Objective
I broke U.S. retail sales and real GDP into their trend, seasonal, and irregular parts, tested GDP for stationarity, and looked for structural breaks in GDP growth.

## Methodology
- Pulled two series from FRED with fredapi: U.S. retail sales, not seasonally adjusted (RSXFSN, 322 months from January 2000), and quarterly real GDP (GDPC1, from 1990).
- Ran a classical multiplicative decomposition on retail sales, since the seasonal swings grow as sales rise.
- Ran an STL decomposition on log retail sales with robust=True, so outliers are downweighted and the seasonal pattern can change over time.
- Tested GDP for stationarity with the ADF and KPSS tests in levels and again after first-differencing, using a 2x2 decision table at the 5% level.
- Used the PELT algorithm from ruptures with the rbf cost model and a penalty of 1 to find structural breaks in quarterly GDP growth, and compared the results at penalties of 0.5 and 2.
- Wrote a function, seasonal_index(), that rebuilds the classical seasonal factors with pandas by dividing the series by its centred 12-month trend, averaging the ratios for each calendar month, and rescaling them to average 1.

## Key Findings
- December has the highest seasonal factor at 1.1465, putting December sales about 14.65% above trend because of holiday shopping, while February is the lowest month at 0.8885.
- The STL residual standard deviation was 0.0236 on the log scale, compared with 0.0204 for the classical decomposition, because the robust STL trend stays smooth through the COVID-19 shock and pushes that shock into the residual.
- GDP in levels was non-stationary, so the 2x2 table said to difference it, and after first-differencing it was stationary, which makes GDP integrated of order 1.
- PELT found four structural breaks in GDP growth at 1991-04-01, 2000-01-01, 2020-01-01, and 2021-04-01, matching the end of the early 1990s recession, the end of the dot-com boom, the start of COVID-19, and the end of the reopening rebound. A penalty of 0.5 found 14 breaks and a penalty of 2 found none, which shows how the penalty trades sensitivity against false alarms.
- My seasonal_index() function matched the library's factors and showed December's factor falling from 1.1637 in 2000 to 2009 to 1.1274 in 2015 to 2024, so the holiday spike in retail sales has become smaller over time.
