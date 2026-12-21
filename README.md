# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-12-21T12:40:35Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-03-02 → 2026-12-17 (6025 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ⚠️ NON batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | naive_zero (baseline) | 0.01885 |    0.00358 | 0.01236 |    0.00080 |  0.00000 |
|      2 | 🏆 adaboost            | 0.01885 |    0.00358 | 0.01239 |    0.50060 |  0.00383 |
|      3 | knn_k200              | 0.01886 |    0.00356 | 0.01236 |    0.52020 |  0.02988 |
|      4 | enet_a0.1_l10.8       | 0.01886 |    0.00361 | 0.01234 |    0.52860 |  0.00000 |
|      5 | lasso_a0.05           | 0.01886 |    0.00361 | 0.01234 |    0.52860 |  0.00000 |
|      6 | ard                   | 0.01886 |    0.00361 | 0.01234 |    0.52860 |  0.00000 |
|      7 | extratrees_d4         | 0.01886 |    0.00358 | 0.01236 |    0.51820 |  0.02089 |
|      8 | knn_k100_uniform      | 0.01887 |    0.00355 | 0.01240 |    0.51440 |  0.03750 |
|      9 | knn_k100              | 0.01887 |    0.00354 | 0.01241 |    0.51660 |  0.03771 |
|     10 | extratrees_d8         | 0.01887 |    0.00357 | 0.01238 |    0.51260 |  0.02150 |
|     11 | mlp_large             | 0.01887 |    0.00346 | 0.01250 |    0.51040 |  0.05923 |
|     12 | rf_d4                 | 0.01888 |    0.00357 | 0.01238 |    0.51800 |  0.00932 |
|     13 | ridge_a1000           | 0.01888 |    0.00359 | 0.01237 |    0.51180 |  0.00742 |
|     14 | bagging_tree          | 0.01889 |    0.00354 | 0.01240 |    0.52100 |  0.02779 |
|     15 | bayesian_ridge        | 0.01889 |    0.00359 | 0.01238 |    0.51380 |  0.01194 |
|     16 | enet_a0.1_l10.2       | 0.01889 |    0.00361 | 0.01237 |    0.52320 | -0.01231 |
|     17 | pls_2                 | 0.01892 |    0.00356 | 0.01241 |    0.50280 |  0.00249 |
|     18 | rf_d8                 | 0.01893 |    0.00356 | 0.01243 |    0.50620 |  0.01574 |
|     19 | lasso_a0.01           | 0.01894 |    0.00360 | 0.01243 |    0.51420 |  0.01246 |
|     20 | sgd_huber             | 0.01895 |    0.00359 | 0.01241 |    0.50580 |  0.02310 |
|     21 | enet_a0.01_l10.8      | 0.01896 |    0.00361 | 0.01244 |    0.51120 |  0.01524 |
|     22 | ridge_a100            | 0.01897 |    0.00360 | 0.01245 |    0.51040 |  0.02820 |
|     23 | knn_k50               | 0.01898 |    0.00351 | 0.01250 |    0.51660 |  0.02350 |
|     24 | lasso_poly2           | 0.01899 |    0.00344 | 0.01253 |    0.50820 |  0.00938 |
|     25 | enet_a0.01_l10.2      | 0.01901 |    0.00361 | 0.01249 |    0.51200 |  0.02545 |
|     26 | tree_d3               | 0.01902 |    0.00364 | 0.01252 |    0.52860 |  0.01036 |
|     27 | catboost_d4           | 0.01903 |    0.00351 | 0.01256 |    0.50280 |  0.00676 |
|     28 | lasso_a0.001          | 0.01904 |    0.00361 | 0.01251 |    0.50960 |  0.03165 |
|     29 | ridge_a10             | 0.01904 |    0.00361 | 0.01251 |    0.50540 |  0.03251 |
|     30 | catboost_d4_huber     | 0.01905 |    0.00349 | 0.01256 |    0.50700 |  0.00820 |
|     31 | ridge_a1              | 0.01905 |    0.00361 | 0.01253 |    0.50580 |  0.03282 |
|     32 | pls_5                 | 0.01905 |    0.00360 | 0.01255 |    0.50220 |  0.03167 |
|     33 | ridge_a0.1            | 0.01905 |    0.00361 | 0.01253 |    0.50500 |  0.03280 |
|     34 | ols                   | 0.01905 |    0.00361 | 0.01253 |    0.50500 |  0.03279 |
|     35 | svr_rbf_c0.1          | 0.01906 |    0.00353 | 0.01252 |    0.50120 |  0.03158 |
|     36 | xgb_d2                | 0.01908 |    0.00354 | 0.01256 |    0.51420 |  0.01547 |
|     37 | huber                 | 0.01910 |    0.00360 | 0.01248 |    0.51040 |  0.03478 |
|     38 | catboost_d6           | 0.01910 |    0.00342 | 0.01264 |    0.50300 |  0.00461 |
|     39 | mlp_small             | 0.01911 |    0.00339 | 0.01273 |    0.51140 |  0.02916 |
|     40 | linear_svr            | 0.01911 |    0.00362 | 0.01249 |    0.51120 |  0.04053 |
|     41 | hgb_d3_lr0.03         | 0.01911 |    0.00349 | 0.01261 |    0.50800 |  0.01088 |
|     42 | knn_k25               | 0.01915 |    0.00351 | 0.01269 |    0.50560 |  0.01648 |
|     43 | hgb_d2_lr0.05         | 0.01917 |    0.00354 | 0.01266 |    0.51120 |  0.01011 |
|     44 | lgbm_l7               | 0.01919 |    0.00347 | 0.01267 |    0.51500 |  0.02870 |
|     45 | mlp_medium            | 0.01919 |    0.00353 | 0.01272 |    0.51220 |  0.00358 |
|     46 | tree_d6               | 0.01920 |    0.00371 | 0.01270 |    0.52500 |  0.01279 |
|     47 | hgb_d5_lr0.02         | 0.01922 |    0.00347 | 0.01270 |    0.50960 |  0.02107 |
|     48 | gbr_huber             | 0.01926 |    0.00352 | 0.01262 |    0.52020 |  0.02799 |
|     49 | xgb_d3                | 0.01926 |    0.00347 | 0.01272 |    0.50600 |  0.02013 |
|     50 | ridge_poly2           | 0.01928 |    0.00361 | 0.01272 |    0.49900 |  0.01086 |
|     51 | xgb_d4                | 0.01952 |    0.00345 | 0.01292 |    0.50440 |  0.01249 |
|     52 | svr_rbf_c1            | 0.01955 |    0.00349 | 0.01293 |    0.50800 |  0.02318 |
|     53 | lgbm_l15              | 0.01957 |    0.00343 | 0.01299 |    0.50760 |  0.02218 |
|     54 | lgbm_l31              | 0.01975 |    0.00339 | 0.01319 |    0.50720 |  0.02197 |

<!-- LEADERBOARD:END -->

## Architettura

```
 ┌──────────── GitHub Actions ─────────────┐
 │ weekly-train.yml (cron lunedì 05:00 UTC)│
 │   yfinance → features → 5 modelli       │
 │   walk-forward CV → leaderboard         │
 │   commit: artifacts/ + README + LB.md   │
 └───────────────┬─────────────────────────┘
                 │ workflow_run
 ┌───────────────▼─────────────────────────┐
 │ cd.yml: CI gate → docker build → GHCR   │
 │         → deploy hook (Render/Railway)  │
 └───────────────┬─────────────────────────┘
                 ▼
   FastAPI (best_model.joblib)  ◄── HTTP ──  Streamlit app
```

## Problema ML
Previsione del **log-return a 1 giorno** con un modello *pooled* su più ticker (feature scale-free:
momentum, volatilità, RSI, distanza dalle medie, range, volume z-score).
Validazione **walk-forward per date** con gap di 1 giorno (niente leakage). Vince il modello con RMSE
più basso; in classifica c'è anche una baseline `naive_zero` per capire se il modello aggiunge valore.

| Modello | Perché |
|---|---|
| Ridge | baseline lineare regolarizzata |
| Random Forest | non-linearità, robusto |
| HistGradientBoosting | boosting veloce stile LightGBM |
| KNN | approccio per analogia |
| MLP | rete neurale piccola |

## Avvio locale
```bash
make install      # pip install -e ".[api,app,dev]"
make train        # scarica dati, allena, scrive artifacts/ e leaderboard
make api          # http://localhost:8000/docs
make app          # http://localhost:8501
# oppure tutto in container
make up
```

## Endpoint API
| Metodo | Path | Descrizione |
|---|---|---|
| GET | `/health` | stato + modello caricato |
| GET | `/leaderboard` | classifica completa (JSON) |
| GET | `/model` | metadati del modello in produzione |
| GET | `/predict/{ticker}` | previsione t+1 + storico prezzi |

## Configurazione
Variabili d'ambiente (o *Repository variables* in GitHub): `STOCKML_TICKERS`, `STOCKML_PERIOD`,
`STOCKML_N_SPLITS`. Secrets opzionali per il deploy: `DEPLOY_HOOK_API`, `DEPLOY_HOOK_APP`.

> ⚠️ Progetto didattico, non è una consulenza finanziaria.
