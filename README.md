![Dimitris Bechrakis, Business Analytics & Pricing](assets/profile-banner.png)

### Business Analyst · pricing, experimentation and machine learning in production

Business Analyst in Sales Ancillary at **Etraveli Group** · BSc Statistics (AUEB) · MSc Data Science in progress (ACG) · Athens · [LinkedIn](https://www.linkedin.com/in/dimitrisbechrakis/) · [Email](mailto:bechrakisd@gmail.com)

I take a commercial question, answer it with data, and ship the answer as a tested service, not a notebook. Each featured project runs live and reports what did not work next to what did.

**How I use AI:** the ideas are mine. I am not a programmer, so AI helps me a lot with the implementation and the code.

## Featured projects

### ✈️ [Missed-Connection Protection Pricing](https://github.com/dbechrakis/missed-connection-pricing)

[![Demo: chance of a missed connection, claim cost, price and the offer decision](https://raw.githubusercontent.com/dbechrakis/missed-connection-pricing/main/docs/portfolio-overview.jpg)](https://dbechrakis.github.io/missed-connection-pricing/)

**What should a travel agency charge to protect a flight connection, and when should it refuse to sell?** Prices built from 8.1 million real US flights were tested on 37.1 million connections the model had never seen: for every 100 the agency planned to pay out in claims, it paid 93. Every prediction and its pass rule were written down before the result was read, and the failures are published too.

[Live demo](https://dbechrakis.github.io/missed-connection-pricing/) · [Live API](https://missed-connection-api.orangepond-baf85580.germanywestcentral.azurecontainerapps.io/docs) · [Decision memo](https://github.com/dbechrakis/missed-connection-pricing/blob/main/docs/decision-memo.md)

### 🏨 [Hotel Cancellation Risk](https://github.com/dbechrakis/hotel-booking-cancellation-ml)

[![Demo page scoring a booking: 37% chance of cancelling, 7 of 20 doors lit](https://raw.githubusercontent.com/dbechrakis/hotel-booking-cancellation-ml/main/site/preview.png)](https://dbechrakis.github.io/hotel-booking-cancellation-ml/)

**Which bookings should a hotel call before they cancel?** The review list catches 66% of cancellations on bookings the model never saw. Calibrated probabilities turn a score into a staffing plan. In a replay, the drift monitor raised its alarm months before the outcomes showed the lower recall, and the write-up says how much of that drift is only the dataset ending.

[Try it](https://dbechrakis.github.io/hotel-booking-cancellation-ml/) · [Full app](https://dbechrakis-hotel-cancellation.streamlit.app/) (may need a minute to wake up) · [Live API](https://hotel-cancellation-api.orangepond-baf85580.germanywestcentral.azurecontainerapps.io/docs) · [Business analysis case](https://github.com/dbechrakis/hotel-booking-cancellation-ml/blob/main/docs/business-analysis-case.md)

### ⛽ [Greek Fuel Price & Margin Monitor](https://github.com/dbechrakis/greek-fuel-price-monitor)

[![Map of the 51 Greek prefectures coloured by the price of unleaded 95](https://raw.githubusercontent.com/dbechrakis/greek-fuel-price-monitor/main/docs/fuel-page.png)](https://dbechrakis.github.io/greek-fuel-price-monitor/)

**Where in Greece do fuel retailers keep margins high?** Daily pump prices for every prefecture, rebuilt from the Ministry's PDF bulletins back to 2017, with a daily job that loads the new ones. It flags six prefecture and fuel pairs with persistently high margins and forecasts prices a week ahead.

[Price map](https://dbechrakis.github.io/greek-fuel-price-monitor/) · [Live API](https://fuel-forecast-api.orangepond-baf85580.germanywestcentral.azurecontainerapps.io/health)

## More work

| Project | In one line |
|---|---|
| [Air Fare Elasticity](https://github.com/dbechrakis/air-fare-elasticity) | How many passengers a route loses when its fare goes up. When Spirit Airlines shut down, its routes got 10% dearer. Predictions for the next two quarters are already written. [See the evidence](https://dbechrakis.github.io/air-fare-elasticity/) |
| [Uplift Analyzer](https://github.com/dbechrakis/uplift-analyzer) | Did the ad cause the visits? Incrementality on 13.98M users, with an LLM that explains but never computes |
| [AAPL Forecasting](https://github.com/dbechrakis/aapl-forecasting-backtest) | No model beats the random walk on returns, but the size of the next move is forecastable |
| [Superstore Profitability](https://github.com/dbechrakis/superstore-shipping-region-analysis) | Why one region earns half the margin of another, in SQL, Python and Power BI |
| [Steam Review Intelligence](https://github.com/dbechrakis/steam-reviews-nlp-rag) | Semantic search and cited answers over 41,170 player reviews |
| [whatchanged](https://github.com/dbechrakis/whatchanged) | A Python package that says which segment explains a change in a metric |
| [A/B Test Auditor](https://github.com/dbechrakis/ab-test-auditor) | A skill for AI agents that checks an A/B test before anyone reads its result |
| [AI Match Analyst](https://github.com/dbechrakis/match-analyst) | Football reports written by a local language model, with every number checked by code. [Try the check](https://dbechrakis.github.io/match-analyst/) |
| [Movie Analytics Pipeline](https://github.com/dbechrakis/movie-analytics-data-pipeline) | Picking films by revenue makes the typical return look 78% better. TMDB API, PostgreSQL and tested dbt models. [See the gap](https://dbechrakis.github.io/movie-analytics-data-pipeline/) |
| [E-commerce Funnel & Retention](https://github.com/dbechrakis/ecommerce-funnel-retention) | An online shop's purchase rate halved after 19 December, and 65% of the fall is one step. 4.3M events in BigQuery and dbt. [Explore the funnel](https://dbechrakis.github.io/ecommerce-funnel-retention/) |
| [N-BEATS on M4](https://github.com/dbechrakis/m4-nbeats-forecasting) | When deep learning beats classic forecasting, on 53,000 series, with 95% prediction intervals |

## Toolkit

**Analysis:** SQL, Python, pandas, Power BI · **At work:** Qlik Sense, Looker, Excel · **Statistics & ML:** experiment design, causal inference, forecasting, scikit-learn, PyTorch · **Production:** FastAPI, Docker, Azure, Databricks, MLflow, GitHub Actions, dbt, BigQuery
