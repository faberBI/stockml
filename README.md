# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-12-14T22:01:07Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-02-25 → 2026-12-11 (6020 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ✅ batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | 🏆 adaboost            | 0.01882 |    0.00358 | 0.01239 |    0.51320 |  0.00354 |
|      2 | naive_zero (baseline) | 0.01883 |    0.00362 | 0.01236 |    0.00080 |  0.00000 |
|      3 | enet_a0.1_l10.8       | 0.01885 |    0.00365 | 0.01234 |    0.52980 |  0.00000 |
|      4 | ard                   | 0.01885 |    0.00365 | 0.01234 |    0.52980 |  0.00000 |
|      5 | lasso_a0.05           | 0.01885 |    0.00365 | 0.01235 |    0.52980 |  0.00782 |
|      6 | knn_k200              | 0.01885 |    0.00360 | 0.01236 |    0.51820 |  0.02593 |
|      7 | extratrees_d4         | 0.01885 |    0.00361 | 0.01237 |    0.51840 |  0.01346 |
|      8 | rf_d4                 | 0.01886 |    0.00360 | 0.01239 |    0.51980 |  0.01107 |
|      9 | extratrees_d8         | 0.01886 |    0.00361 | 0.01238 |    0.51140 |  0.01641 |
|     10 | knn_k100_uniform      | 0.01887 |    0.00358 | 0.01242 |    0.50980 |  0.03153 |
|     11 | knn_k100              | 0.01887 |    0.00357 | 0.01242 |    0.51640 |  0.03159 |
|     12 | ridge_a1000           | 0.01888 |    0.00363 | 0.01238 |    0.51060 |  0.00330 |
|     13 | bayesian_ridge        | 0.01889 |    0.00363 | 0.01239 |    0.51040 |  0.00736 |
|     14 | enet_a0.1_l10.2       | 0.01889 |    0.00365 | 0.01237 |    0.52400 | -0.01549 |
|     15 | bagging_tree          | 0.01891 |    0.00360 | 0.01243 |    0.51160 |  0.00913 |
|     16 | rf_d8                 | 0.01891 |    0.00360 | 0.01244 |    0.50380 |  0.01917 |
|     17 | pls_2                 | 0.01891 |    0.00361 | 0.01242 |    0.50280 | -0.00121 |
|     18 | sgd_huber             | 0.01894 |    0.00363 | 0.01241 |    0.50660 |  0.02253 |
|     19 | lasso_a0.01           | 0.01894 |    0.00365 | 0.01243 |    0.51300 |  0.00650 |
|     20 | tree_d3               | 0.01894 |    0.00362 | 0.01250 |    0.53120 |  0.02180 |
|     21 | enet_a0.01_l10.8      | 0.01896 |    0.00366 | 0.01244 |    0.51000 |  0.00964 |
|     22 | catboost_d4           | 0.01897 |    0.00348 | 0.01256 |    0.50320 |  0.00443 |
|     23 | ridge_a100            | 0.01897 |    0.00365 | 0.01246 |    0.50600 |  0.02340 |
|     24 | lasso_poly2           | 0.01898 |    0.00349 | 0.01253 |    0.50760 |  0.00732 |
|     25 | knn_k50               | 0.01898 |    0.00355 | 0.01252 |    0.51500 |  0.01995 |
|     26 | catboost_d4_huber     | 0.01901 |    0.00351 | 0.01253 |    0.50700 |  0.01486 |
|     27 | enet_a0.01_l10.2      | 0.01902 |    0.00366 | 0.01250 |    0.50840 |  0.02028 |
|     28 | svr_rbf_c0.1          | 0.01903 |    0.00356 | 0.01251 |    0.50260 |  0.02826 |
|     29 | mlp_large             | 0.01903 |    0.00356 | 0.01266 |    0.50960 |  0.04319 |
|     30 | xgb_d2                | 0.01904 |    0.00360 | 0.01255 |    0.50880 |  0.00835 |
|     31 | lasso_a0.001          | 0.01904 |    0.00367 | 0.01252 |    0.50600 |  0.02667 |
|     32 | ridge_a10             | 0.01905 |    0.00367 | 0.01253 |    0.50680 |  0.02753 |
|     33 | pls_5                 | 0.01905 |    0.00366 | 0.01256 |    0.49820 |  0.02688 |
|     34 | ridge_a1              | 0.01906 |    0.00367 | 0.01254 |    0.50560 |  0.02790 |
|     35 | ridge_a0.1            | 0.01906 |    0.00367 | 0.01254 |    0.50540 |  0.02796 |
|     36 | ols                   | 0.01906 |    0.00367 | 0.01254 |    0.50540 |  0.02799 |
|     37 | catboost_d6           | 0.01907 |    0.00344 | 0.01265 |    0.50140 | -0.00168 |
|     38 | linear_svr            | 0.01907 |    0.00365 | 0.01248 |    0.51020 |  0.04115 |
|     39 | huber                 | 0.01909 |    0.00364 | 0.01248 |    0.51060 |  0.03168 |
|     40 | hgb_d3_lr0.03         | 0.01909 |    0.00351 | 0.01266 |    0.50660 |  0.01695 |
|     41 | mlp_small             | 0.01913 |    0.00341 | 0.01280 |    0.49700 |  0.01099 |
|     42 | knn_k25               | 0.01913 |    0.00355 | 0.01270 |    0.50360 |  0.01797 |
|     43 | hgb_d5_lr0.02         | 0.01915 |    0.00349 | 0.01271 |    0.50140 |  0.01983 |
|     44 | mlp_medium            | 0.01916 |    0.00351 | 0.01269 |    0.49540 |  0.00769 |
|     45 | tree_d6               | 0.01916 |    0.00368 | 0.01271 |    0.52000 |  0.01144 |
|     46 | lgbm_l7               | 0.01917 |    0.00350 | 0.01269 |    0.50140 |  0.02444 |
|     47 | hgb_d2_lr0.05         | 0.01919 |    0.00355 | 0.01268 |    0.51140 |  0.00703 |
|     48 | ridge_poly2           | 0.01928 |    0.00364 | 0.01272 |    0.49960 |  0.00975 |
|     49 | xgb_d3                | 0.01932 |    0.00357 | 0.01273 |    0.50800 |  0.00588 |
|     50 | gbr_huber             | 0.01932 |    0.00350 | 0.01267 |    0.51240 |  0.00651 |
|     51 | xgb_d4                | 0.01943 |    0.00349 | 0.01289 |    0.50140 |  0.00826 |
|     52 | svr_rbf_c1            | 0.01951 |    0.00352 | 0.01291 |    0.50380 |  0.02080 |
|     53 | lgbm_l15              | 0.01954 |    0.00341 | 0.01302 |    0.50700 |  0.01104 |
|     54 | lgbm_l31              | 0.01970 |    0.00336 | 0.01323 |    0.50440 |  0.01771 |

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
