# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-12-28T13:57:57Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-03-08 → 2026-12-23 (6025 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ✅ batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | 🏆 adaboost            | 0.01890 |    0.00374 | 0.01243 |    0.50880 |  0.00747 |
|      2 | naive_zero (baseline) | 0.01892 |    0.00375 | 0.01240 |    0.00080 |  0.00000 |
|      3 | enet_a0.1_l10.8       | 0.01893 |    0.00377 | 0.01238 |    0.52580 |  0.00000 |
|      4 | ard                   | 0.01893 |    0.00377 | 0.01238 |    0.52580 |  0.00000 |
|      5 | knn_k200              | 0.01893 |    0.00373 | 0.01241 |    0.51860 |  0.03063 |
|      6 | lasso_a0.05           | 0.01893 |    0.00377 | 0.01239 |    0.52580 |  0.00917 |
|      7 | extratrees_d4         | 0.01894 |    0.00374 | 0.01241 |    0.52080 |  0.01325 |
|      8 | extratrees_d8         | 0.01895 |    0.00373 | 0.01242 |    0.51300 |  0.02423 |
|      9 | knn_k100_uniform      | 0.01896 |    0.00372 | 0.01247 |    0.51200 |  0.03465 |
|     10 | knn_k100              | 0.01896 |    0.00371 | 0.01247 |    0.51740 |  0.03482 |
|     11 | ridge_a1000           | 0.01897 |    0.00374 | 0.01243 |    0.51560 |  0.00850 |
|     12 | rf_d4                 | 0.01897 |    0.00374 | 0.01245 |    0.51700 |  0.00169 |
|     13 | bayesian_ridge        | 0.01900 |    0.00374 | 0.01245 |    0.51760 |  0.01359 |
|     14 | enet_a0.1_l10.2       | 0.01900 |    0.00376 | 0.01244 |    0.52260 | -0.01803 |
|     15 | pls_2                 | 0.01903 |    0.00370 | 0.01248 |    0.50320 | -0.00205 |
|     16 | rf_d8                 | 0.01903 |    0.00372 | 0.01250 |    0.50400 |  0.00649 |
|     17 | bagging_tree          | 0.01905 |    0.00372 | 0.01250 |    0.51340 |  0.00363 |
|     18 | sgd_huber             | 0.01905 |    0.00375 | 0.01246 |    0.50520 |  0.01996 |
|     19 | lasso_a0.01           | 0.01907 |    0.00376 | 0.01252 |    0.51220 |  0.01034 |
|     20 | ridge_a100            | 0.01908 |    0.00375 | 0.01253 |    0.51120 |  0.02916 |
|     21 | knn_k50               | 0.01908 |    0.00369 | 0.01258 |    0.52220 |  0.02409 |
|     22 | enet_a0.01_l10.8      | 0.01908 |    0.00376 | 0.01253 |    0.51300 |  0.01468 |
|     23 | lasso_poly2           | 0.01912 |    0.00360 | 0.01261 |    0.50960 |  0.00623 |
|     24 | mlp_large             | 0.01913 |    0.00359 | 0.01272 |    0.50200 |  0.04711 |
|     25 | catboost_d4           | 0.01913 |    0.00364 | 0.01265 |    0.50820 |  0.00035 |
|     26 | enet_a0.01_l10.2      | 0.01914 |    0.00377 | 0.01259 |    0.50780 |  0.02603 |
|     27 | tree_d3               | 0.01915 |    0.00377 | 0.01261 |    0.52780 |  0.03741 |
|     28 | catboost_d4_huber     | 0.01915 |    0.00367 | 0.01263 |    0.50600 |  0.00827 |
|     29 | svr_rbf_c0.1          | 0.01916 |    0.00370 | 0.01260 |    0.50120 |  0.02553 |
|     30 | ridge_a10             | 0.01916 |    0.00378 | 0.01262 |    0.51020 |  0.03467 |
|     31 | lasso_a0.001          | 0.01917 |    0.00378 | 0.01262 |    0.51000 |  0.03210 |
|     32 | ridge_a1              | 0.01918 |    0.00379 | 0.01263 |    0.51020 |  0.03519 |
|     33 | ridge_a0.1            | 0.01918 |    0.00379 | 0.01263 |    0.51080 |  0.03522 |
|     34 | ols                   | 0.01918 |    0.00379 | 0.01264 |    0.51080 |  0.03522 |
|     35 | pls_5                 | 0.01918 |    0.00376 | 0.01266 |    0.50320 |  0.03314 |
|     36 | linear_svr            | 0.01922 |    0.00379 | 0.01257 |    0.51020 |  0.03784 |
|     37 | huber                 | 0.01923 |    0.00377 | 0.01258 |    0.50760 |  0.03248 |
|     38 | catboost_d6           | 0.01923 |    0.00361 | 0.01272 |    0.50420 |  0.00453 |
|     39 | knn_k25               | 0.01924 |    0.00372 | 0.01277 |    0.50100 |  0.01357 |
|     40 | hgb_d3_lr0.03         | 0.01924 |    0.00369 | 0.01273 |    0.50140 |  0.02312 |
|     41 | xgb_d2                | 0.01924 |    0.00372 | 0.01268 |    0.51040 |  0.00624 |
|     42 | hgb_d5_lr0.02         | 0.01925 |    0.00366 | 0.01277 |    0.50960 |  0.02955 |
|     43 | gbr_huber             | 0.01930 |    0.00363 | 0.01270 |    0.52200 |  0.01616 |
|     44 | hgb_d2_lr0.05         | 0.01931 |    0.00370 | 0.01278 |    0.50640 |  0.00615 |
|     45 | lgbm_l7               | 0.01932 |    0.00367 | 0.01276 |    0.50940 |  0.03278 |
|     46 | mlp_medium            | 0.01938 |    0.00356 | 0.01283 |    0.49480 | -0.01532 |
|     47 | ridge_poly2           | 0.01938 |    0.00375 | 0.01278 |    0.49900 |  0.01292 |
|     48 | xgb_d3                | 0.01946 |    0.00373 | 0.01285 |    0.50620 |  0.02018 |
|     49 | tree_d6               | 0.01948 |    0.00376 | 0.01293 |    0.50320 |  0.00182 |
|     50 | xgb_d4                | 0.01960 |    0.00364 | 0.01298 |    0.51120 |  0.02127 |
|     51 | lgbm_l15              | 0.01965 |    0.00358 | 0.01308 |    0.50420 |  0.02352 |
|     52 | svr_rbf_c1            | 0.01970 |    0.00369 | 0.01304 |    0.50080 |  0.02235 |
|     53 | mlp_small             | 0.01972 |    0.00394 | 0.01327 |    0.49760 |  0.00903 |
|     54 | lgbm_l31              | 0.01989 |    0.00356 | 0.01332 |    0.51140 |  0.01568 |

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
