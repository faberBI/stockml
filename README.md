# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-12-07T16:42:56Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-02-16 → 2026-12-04 (6025 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ✅ batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | 🏆 adaboost            | 0.01878 |    0.00354 | 0.01239 |    0.48720 |  0.01063 |
|      2 | naive_zero (baseline) | 0.01881 |    0.00358 | 0.01235 |    0.00080 |  0.00000 |
|      3 | knn_k200              | 0.01881 |    0.00356 | 0.01236 |    0.51520 |  0.02533 |
|      4 | knn_k100_uniform      | 0.01882 |    0.00354 | 0.01240 |    0.51060 |  0.03756 |
|      5 | knn_k100              | 0.01882 |    0.00353 | 0.01241 |    0.51460 |  0.03535 |
|      6 | enet_a0.1_l10.8       | 0.01882 |    0.00361 | 0.01233 |    0.53360 |  0.00000 |
|      7 | ard                   | 0.01882 |    0.00361 | 0.01233 |    0.53360 |  0.00000 |
|      8 | extratrees_d4         | 0.01882 |    0.00357 | 0.01236 |    0.52040 |  0.01444 |
|      9 | lasso_a0.05           | 0.01882 |    0.00361 | 0.01233 |    0.53360 |  0.01125 |
|     10 | extratrees_d8         | 0.01883 |    0.00357 | 0.01237 |    0.51360 |  0.01324 |
|     11 | ridge_a1000           | 0.01884 |    0.00358 | 0.01236 |    0.51480 |  0.00823 |
|     12 | mlp_large             | 0.01885 |    0.00349 | 0.01248 |    0.50480 |  0.03886 |
|     13 | bayesian_ridge        | 0.01885 |    0.00358 | 0.01237 |    0.51360 |  0.01545 |
|     14 | enet_a0.1_l10.2       | 0.01886 |    0.00361 | 0.01236 |    0.51960 | -0.00910 |
|     15 | rf_d4                 | 0.01886 |    0.00357 | 0.01241 |    0.52120 |  0.00391 |
|     16 | pls_2                 | 0.01888 |    0.00356 | 0.01240 |    0.50520 | -0.00156 |
|     17 | sgd_huber             | 0.01889 |    0.00360 | 0.01239 |    0.50860 |  0.03253 |
|     18 | bagging_tree          | 0.01890 |    0.00353 | 0.01246 |    0.51740 |  0.01026 |
|     19 | lasso_a0.01           | 0.01891 |    0.00361 | 0.01241 |    0.51540 |  0.01171 |
|     20 | rf_d8                 | 0.01891 |    0.00356 | 0.01247 |    0.50600 |  0.00474 |
|     21 | enet_a0.01_l10.8      | 0.01892 |    0.00361 | 0.01243 |    0.51100 |  0.01459 |
|     22 | ridge_a100            | 0.01892 |    0.00359 | 0.01244 |    0.51220 |  0.03089 |
|     23 | knn_k50               | 0.01892 |    0.00350 | 0.01251 |    0.51320 |  0.02127 |
|     24 | lasso_poly2           | 0.01896 |    0.00345 | 0.01255 |    0.50780 |  0.01163 |
|     25 | enet_a0.01_l10.2      | 0.01897 |    0.00361 | 0.01248 |    0.51120 |  0.02978 |
|     26 | svr_rbf_c0.1          | 0.01897 |    0.00352 | 0.01249 |    0.50960 |  0.03251 |
|     27 | catboost_d4           | 0.01898 |    0.00349 | 0.01256 |    0.50340 |  0.00483 |
|     28 | ridge_a10             | 0.01899 |    0.00360 | 0.01249 |    0.51080 |  0.03599 |
|     29 | lasso_a0.001          | 0.01899 |    0.00361 | 0.01249 |    0.51000 |  0.03342 |
|     30 | linear_svr            | 0.01899 |    0.00360 | 0.01244 |    0.51580 |  0.04923 |
|     31 | ridge_a1              | 0.01900 |    0.00361 | 0.01250 |    0.51100 |  0.03649 |
|     32 | ridge_a0.1            | 0.01900 |    0.00361 | 0.01250 |    0.51140 |  0.03657 |
|     33 | ols                   | 0.01900 |    0.00361 | 0.01250 |    0.51140 |  0.03659 |
|     34 | pls_5                 | 0.01901 |    0.00360 | 0.01254 |    0.50120 |  0.02907 |
|     35 | catboost_d4_huber     | 0.01901 |    0.00355 | 0.01255 |    0.51200 |  0.00905 |
|     36 | xgb_d2                | 0.01902 |    0.00354 | 0.01260 |    0.51540 |  0.01349 |
|     37 | huber                 | 0.01902 |    0.00358 | 0.01244 |    0.51360 |  0.04180 |
|     38 | catboost_d6           | 0.01905 |    0.00348 | 0.01264 |    0.50620 |  0.00402 |
|     39 | tree_d3               | 0.01906 |    0.00363 | 0.01262 |    0.52920 | -0.00270 |
|     40 | mlp_small             | 0.01907 |    0.00338 | 0.01274 |    0.50900 |  0.03465 |
|     41 | mlp_medium            | 0.01908 |    0.00349 | 0.01263 |    0.50140 |  0.00576 |
|     42 | knn_k25               | 0.01910 |    0.00349 | 0.01270 |    0.50200 |  0.01275 |
|     43 | hgb_d3_lr0.03         | 0.01913 |    0.00347 | 0.01271 |    0.50020 |  0.00443 |
|     44 | hgb_d5_lr0.02         | 0.01916 |    0.00342 | 0.01273 |    0.50500 |  0.00776 |
|     45 | gbr_huber             | 0.01918 |    0.00346 | 0.01265 |    0.51640 |  0.00781 |
|     46 | hgb_d2_lr0.05         | 0.01918 |    0.00353 | 0.01273 |    0.50820 |  0.00487 |
|     47 | tree_d6               | 0.01919 |    0.00365 | 0.01272 |    0.51860 | -0.02150 |
|     48 | ridge_poly2           | 0.01919 |    0.00349 | 0.01272 |    0.50240 |  0.01864 |
|     49 | xgb_d3                | 0.01925 |    0.00351 | 0.01278 |    0.51040 |  0.01370 |
|     50 | lgbm_l7               | 0.01926 |    0.00349 | 0.01277 |    0.51240 |  0.01629 |
|     51 | xgb_d4                | 0.01937 |    0.00344 | 0.01287 |    0.50880 |  0.02160 |
|     52 | svr_rbf_c1            | 0.01943 |    0.00344 | 0.01287 |    0.50960 |  0.02685 |
|     53 | lgbm_l15              | 0.01956 |    0.00336 | 0.01302 |    0.51140 |  0.01991 |
|     54 | lgbm_l31              | 0.01975 |    0.00332 | 0.01325 |    0.50880 |  0.01325 |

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
