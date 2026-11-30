# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-11-30T16:39:02Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-02-09 → 2026-11-27 (6025 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ⚠️ NON batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | naive_zero (baseline) | 0.01846 |    0.00334 | 0.01230 |    0.00080 |  0.00000 |
|      2 | 🏆 enet_a0.1_l10.8     | 0.01848 |    0.00339 | 0.01229 |    0.53060 |  0.00000 |
|      3 | ard                   | 0.01848 |    0.00339 | 0.01229 |    0.53060 |  0.00000 |
|      4 | lasso_a0.05           | 0.01849 |    0.00339 | 0.01229 |    0.53060 |  0.01123 |
|      5 | knn_k200              | 0.01851 |    0.00332 | 0.01233 |    0.51740 |  0.02034 |
|      6 | extratrees_d4         | 0.01851 |    0.00335 | 0.01232 |    0.52020 |  0.00896 |
|      7 | extratrees_d8         | 0.01852 |    0.00333 | 0.01234 |    0.51920 |  0.01154 |
|      8 | knn_k100_uniform      | 0.01854 |    0.00331 | 0.01238 |    0.50660 |  0.02876 |
|      9 | knn_k100              | 0.01855 |    0.00330 | 0.01239 |    0.51360 |  0.02712 |
|     10 | ridge_a1000           | 0.01855 |    0.00338 | 0.01234 |    0.50440 |  0.00042 |
|     11 | rf_d4                 | 0.01855 |    0.00331 | 0.01236 |    0.51600 |  0.00155 |
|     12 | sgd_huber             | 0.01855 |    0.00339 | 0.01235 |    0.50800 |  0.02895 |
|     13 | enet_a0.1_l10.2       | 0.01856 |    0.00341 | 0.01234 |    0.51560 |  0.00213 |
|     14 | bayesian_ridge        | 0.01858 |    0.00338 | 0.01236 |    0.50620 |  0.00624 |
|     15 | rf_d8                 | 0.01860 |    0.00331 | 0.01242 |    0.50800 |  0.00383 |
|     16 | pls_2                 | 0.01861 |    0.00336 | 0.01238 |    0.49980 | -0.01152 |
|     17 | svr_rbf_c0.1          | 0.01862 |    0.00329 | 0.01244 |    0.51000 |  0.02540 |
|     18 | linear_svr            | 0.01862 |    0.00344 | 0.01238 |    0.51180 |  0.05059 |
|     19 | bagging_tree          | 0.01863 |    0.00331 | 0.01243 |    0.50500 |  0.00273 |
|     20 | lasso_a0.01           | 0.01865 |    0.00343 | 0.01241 |    0.50580 |  0.00763 |
|     21 | adaboost              | 0.01866 |    0.00337 | 0.01237 |    0.50420 | -0.00764 |
|     22 | knn_k50               | 0.01866 |    0.00327 | 0.01247 |    0.50920 |  0.01887 |
|     23 | ridge_a100            | 0.01866 |    0.00342 | 0.01243 |    0.51180 |  0.01864 |
|     24 | enet_a0.01_l10.8      | 0.01867 |    0.00343 | 0.01243 |    0.50740 |  0.00936 |
|     25 | huber                 | 0.01870 |    0.00346 | 0.01241 |    0.51560 |  0.03863 |
|     26 | enet_a0.01_l10.2      | 0.01873 |    0.00345 | 0.01248 |    0.50740 |  0.01936 |
|     27 | catboost_d4_huber     | 0.01873 |    0.00334 | 0.01252 |    0.50640 |  0.00666 |
|     28 | tree_d3               | 0.01873 |    0.00329 | 0.01256 |    0.52580 | -0.00557 |
|     29 | ridge_a10             | 0.01875 |    0.00347 | 0.01250 |    0.50920 |  0.02520 |
|     30 | lasso_a0.001          | 0.01876 |    0.00348 | 0.01250 |    0.50760 |  0.02318 |
|     31 | ridge_a1              | 0.01877 |    0.00348 | 0.01251 |    0.51120 |  0.02624 |
|     32 | ridge_a0.1            | 0.01877 |    0.00348 | 0.01251 |    0.51140 |  0.02637 |
|     33 | ols                   | 0.01877 |    0.00348 | 0.01251 |    0.51120 |  0.02638 |
|     34 | catboost_d4           | 0.01879 |    0.00329 | 0.01256 |    0.50320 | -0.00160 |
|     35 | pls_5                 | 0.01879 |    0.00346 | 0.01255 |    0.50220 |  0.01583 |
|     36 | mlp_large             | 0.01880 |    0.00337 | 0.01261 |    0.50020 |  0.02521 |
|     37 | catboost_d6           | 0.01884 |    0.00324 | 0.01261 |    0.50920 |  0.00287 |
|     38 | xgb_d2                | 0.01885 |    0.00334 | 0.01255 |    0.51760 |  0.01095 |
|     39 | knn_k25               | 0.01887 |    0.00327 | 0.01267 |    0.50260 |  0.01136 |
|     40 | hgb_d3_lr0.03         | 0.01889 |    0.00328 | 0.01269 |    0.50840 |  0.01007 |
|     41 | tree_d6               | 0.01891 |    0.00319 | 0.01277 |    0.50340 | -0.00788 |
|     42 | hgb_d2_lr0.05         | 0.01892 |    0.00329 | 0.01268 |    0.50540 | -0.00226 |
|     43 | lasso_poly2           | 0.01894 |    0.00346 | 0.01259 |    0.50320 |  0.00863 |
|     44 | hgb_d5_lr0.02         | 0.01894 |    0.00324 | 0.01272 |    0.50020 |  0.00147 |
|     45 | lgbm_l7               | 0.01900 |    0.00323 | 0.01275 |    0.50020 |  0.00448 |
|     46 | mlp_small             | 0.01902 |    0.00335 | 0.01288 |    0.50780 |  0.02667 |
|     47 | mlp_medium            | 0.01902 |    0.00334 | 0.01272 |    0.49360 | -0.01385 |
|     48 | gbr_huber             | 0.01902 |    0.00330 | 0.01264 |    0.51540 |  0.00497 |
|     49 | ridge_poly2           | 0.01908 |    0.00338 | 0.01270 |    0.49880 |  0.01111 |
|     50 | xgb_d3                | 0.01910 |    0.00331 | 0.01272 |    0.51080 |  0.00948 |
|     51 | svr_rbf_c1            | 0.01913 |    0.00320 | 0.01286 |    0.50400 |  0.01651 |
|     52 | lgbm_l15              | 0.01936 |    0.00319 | 0.01309 |    0.49680 |  0.00055 |
|     53 | xgb_d4                | 0.01937 |    0.00331 | 0.01294 |    0.50020 |  0.00396 |
|     54 | lgbm_l31              | 0.01954 |    0.00315 | 0.01328 |    0.50060 |  0.00891 |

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
