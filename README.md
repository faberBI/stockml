# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-11-23T15:44:04Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-02-03 → 2026-11-20 (6025 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ⚠️ NON batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | naive_zero (baseline) | 0.01833 |    0.00319 | 0.01225 |    0.00080 |  0.00000 |
|      2 | 🏆 enet_a0.1_l10.8     | 0.01835 |    0.00324 | 0.01223 |    0.53300 |  0.00000 |
|      3 | ard                   | 0.01835 |    0.00324 | 0.01223 |    0.53300 |  0.00000 |
|      4 | knn_k200              | 0.01835 |    0.00317 | 0.01226 |    0.52220 |  0.02811 |
|      5 | extratrees_d4         | 0.01836 |    0.00321 | 0.01226 |    0.52220 |  0.01772 |
|      6 | knn_k100_uniform      | 0.01837 |    0.00315 | 0.01230 |    0.50980 |  0.03766 |
|      7 | extratrees_d8         | 0.01837 |    0.00320 | 0.01227 |    0.51940 |  0.01762 |
|      8 | lasso_a0.05           | 0.01837 |    0.00325 | 0.01224 |    0.53300 |  0.01069 |
|      9 | knn_k100              | 0.01837 |    0.00314 | 0.01231 |    0.51780 |  0.03640 |
|     10 | rf_d4                 | 0.01840 |    0.00321 | 0.01231 |    0.52040 |  0.00699 |
|     11 | sgd_huber             | 0.01840 |    0.00326 | 0.01228 |    0.51300 |  0.04449 |
|     12 | ridge_a1000           | 0.01840 |    0.00326 | 0.01228 |    0.51140 |  0.00816 |
|     13 | adaboost              | 0.01841 |    0.00320 | 0.01230 |    0.51100 |  0.00493 |
|     14 | enet_a0.1_l10.2       | 0.01844 |    0.00329 | 0.01228 |    0.52400 |  0.01414 |
|     15 | rf_d8                 | 0.01844 |    0.00321 | 0.01236 |    0.50740 |  0.01217 |
|     16 | bagging_tree          | 0.01845 |    0.00320 | 0.01236 |    0.51860 |  0.01093 |
|     17 | bayesian_ridge        | 0.01845 |    0.00329 | 0.01231 |    0.50880 |  0.01339 |
|     18 | svr_rbf_c0.1          | 0.01845 |    0.00315 | 0.01236 |    0.51480 |  0.03952 |
|     19 | mlp_large             | 0.01847 |    0.00320 | 0.01245 |    0.50580 |  0.05141 |
|     20 | pls_2                 | 0.01847 |    0.00327 | 0.01233 |    0.50380 | -0.00303 |
|     21 | knn_k50               | 0.01849 |    0.00311 | 0.01240 |    0.51100 |  0.02352 |
|     22 | linear_svr            | 0.01851 |    0.00336 | 0.01233 |    0.51800 |  0.05562 |
|     23 | ridge_a100            | 0.01854 |    0.00335 | 0.01239 |    0.51000 |  0.02757 |
|     24 | lasso_a0.01           | 0.01854 |    0.00336 | 0.01236 |    0.51140 |  0.01828 |
|     25 | catboost_d4_huber     | 0.01855 |    0.00319 | 0.01244 |    0.51380 |  0.00885 |
|     26 | enet_a0.01_l10.8      | 0.01856 |    0.00336 | 0.01238 |    0.50940 |  0.01954 |
|     27 | tree_d3               | 0.01857 |    0.00327 | 0.01250 |    0.52760 |  0.00423 |
|     28 | xgb_d2                | 0.01858 |    0.00319 | 0.01246 |    0.51380 |  0.01428 |
|     29 | catboost_d4           | 0.01861 |    0.00318 | 0.01249 |    0.51160 |  0.01115 |
|     30 | huber                 | 0.01861 |    0.00341 | 0.01238 |    0.51520 |  0.04617 |
|     31 | enet_a0.01_l10.2      | 0.01864 |    0.00343 | 0.01245 |    0.51520 |  0.02719 |
|     32 | pls_5                 | 0.01866 |    0.00342 | 0.01251 |    0.50540 |  0.02716 |
|     33 | ridge_a10             | 0.01866 |    0.00345 | 0.01247 |    0.51180 |  0.03395 |
|     34 | lasso_a0.001          | 0.01867 |    0.00346 | 0.01247 |    0.51300 |  0.03266 |
|     35 | ridge_a1              | 0.01868 |    0.00347 | 0.01249 |    0.50960 |  0.03495 |
|     36 | knn_k25               | 0.01869 |    0.00312 | 0.01258 |    0.50700 |  0.02025 |
|     37 | ridge_a0.1            | 0.01869 |    0.00347 | 0.01249 |    0.50940 |  0.03498 |
|     38 | ols                   | 0.01869 |    0.00348 | 0.01249 |    0.50940 |  0.03501 |
|     39 | catboost_d6           | 0.01869 |    0.00316 | 0.01257 |    0.50680 |  0.00573 |
|     40 | gbr_huber             | 0.01872 |    0.00313 | 0.01254 |    0.51400 |  0.01861 |
|     41 | hgb_d3_lr0.03         | 0.01873 |    0.00320 | 0.01262 |    0.50460 |  0.00687 |
|     42 | lasso_poly2           | 0.01874 |    0.00329 | 0.01250 |    0.50720 |  0.01453 |
|     43 | mlp_medium            | 0.01875 |    0.00336 | 0.01256 |    0.49980 | -0.00429 |
|     44 | hgb_d2_lr0.05         | 0.01876 |    0.00320 | 0.01264 |    0.50660 |  0.00743 |
|     45 | mlp_small             | 0.01876 |    0.00302 | 0.01274 |    0.50820 |  0.02257 |
|     46 | hgb_d5_lr0.02         | 0.01876 |    0.00312 | 0.01264 |    0.50620 |  0.01257 |
|     47 | tree_d6               | 0.01878 |    0.00315 | 0.01267 |    0.50960 | -0.00532 |
|     48 | lgbm_l7               | 0.01885 |    0.00319 | 0.01270 |    0.50640 |  0.01334 |
|     49 | xgb_d3                | 0.01886 |    0.00321 | 0.01268 |    0.51180 |  0.01586 |
|     50 | svr_rbf_c1            | 0.01896 |    0.00302 | 0.01276 |    0.51080 |  0.02678 |
|     51 | ridge_poly2           | 0.01901 |    0.00332 | 0.01266 |    0.50400 |  0.01912 |
|     52 | xgb_d4                | 0.01907 |    0.00335 | 0.01285 |    0.50000 |  0.00945 |
|     53 | lgbm_l15              | 0.01916 |    0.00312 | 0.01300 |    0.50560 |  0.01815 |
|     54 | lgbm_l31              | 0.01940 |    0.00295 | 0.01324 |    0.50480 |  0.01188 |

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
