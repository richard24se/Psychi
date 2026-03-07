# Time Series Forecasting 📈

> Predicción de series temporales con ML.

---

## Modelos

| Modelo | Tipo | Uso |
|--------|------|-----|
| ARIMA | Estadístico | Univariate, small data |
| Prophet | Estadístico | Business forecasting |
| LSTM | Deep Learning | Complex patterns |
| Transformer | Deep Learning | State-of-the-art |
| XGBoost | ML | Tabular features |

---

## Prophet (Meta)

```python
from prophet import Prophet

model = Prophet(
    yearly_seasonality=True,
    weekly_seasonality=True,
    daily_seasonality=False,
)
model.add_country_holidays(country_name='PE')
model.fit(df[['ds', 'y']])

future = model.make_future_dataframe(periods=365)
forecast = model.predict(future)
model.plot(forecast)
```

---

## Conceptos Relacionados

- [[Data Preprocessing for ML]] - Preprocessing
- [[Feature Engineering]] - Feature eng
- [[Time Series Databases]] - Time series DBs

---

*"The best way to predict the future is to forecast it."*
