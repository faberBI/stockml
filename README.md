# 📈 StockML Pipeline

![CI](https://github.com/faberBI/stockml/actions/workflows/ci.yml/badge.svg)
![Weekly training](https://github.com/faberBI/stockml/actions/workflows/weekly-train.yml/badge.svg)

Pipeline end-to-end: **Yahoo Finance → >50 modelli ML → leaderboard → modello migliore → FastAPI → Streamlit**,
con retraining settimanale e CI/CD su GitHub Actions.

## 🏁 Leaderboard (aggiornata automaticamente ogni settimana)

<!-- LEADERBOARD:START -->
**Ultimo training:** `2026-11-16T13:24:38Z` · **Ticker:** SPY, QQQ, AAPL, MSFT, NVDA · **Dati:** 2022-01-26 → 2026-11-12 (6025 righe)

Metrica di selezione: **RMSE** (walk-forward CV, 5 fold). Il vincitore ⚠️ NON batte la baseline naive.

|   rank | model                 |    rmse |   rmse_std |     mae |   hit_rate |       ic |
|-------:|:----------------------|--------:|-----------:|--------:|-----------:|---------:|
|      1 | naive_zero (baseline) | 0.01842 |    0.00189 | 0.01221 |    0.00080 |  0.00000 |
|      2 | 🏆 knn_k200            | 0.01842 |    0.00198 | 0.01222 |    0.51820 |  0.03338 |
|      3 | knn_k100              | 0.01843 |    0.00195 | 0.01227 |    0.51660 |  0.03530 |
|      4 | knn_k100_uniform      | 0.01844 |    0.00195 | 0.01226 |    0.51540 |  0.03565 |
|      5 | extratrees_d4         | 0.01845 |    0.00201 | 0.01222 |    0.52400 |  0.02131 |
|      6 | ard                   | 0.01845 |    0.00197 | 0.01219 |    0.53340 |  0.00000 |
|      7 | extratrees_d8         | 0.01846 |    0.00201 | 0.01224 |    0.51780 |  0.01977 |
|      8 | enet_a0.1_l10.8       | 0.01846 |    0.00198 | 0.01220 |    0.53340 |  0.01215 |
|      9 | rf_d4                 | 0.01847 |    0.00208 | 0.01227 |    0.52100 |  0.01237 |
|     10 | adaboost              | 0.01850 |    0.00195 | 0.01225 |    0.51120 |  0.00232 |
|     11 | sgd_huber             | 0.01850 |    0.00199 | 0.01223 |    0.51120 |  0.04502 |
|     12 | svr_rbf_c0.1          | 0.01850 |    0.00192 | 0.01230 |    0.51540 |  0.04408 |
|     13 | bagging_tree          | 0.01851 |    0.00208 | 0.01231 |    0.52040 |  0.02816 |
|     14 | lasso_a0.05           | 0.01851 |    0.00203 | 0.01222 |    0.53360 |  0.01262 |
|     15 | rf_d8                 | 0.01852 |    0.00208 | 0.01234 |    0.51120 |  0.01609 |
|     16 | ridge_a1000           | 0.01853 |    0.00208 | 0.01225 |    0.52020 |  0.01979 |
|     17 | knn_k50               | 0.01854 |    0.00200 | 0.01237 |    0.50780 |  0.02050 |
|     18 | mlp_large             | 0.01857 |    0.00214 | 0.01239 |    0.50940 |  0.03562 |
|     19 | catboost_d4_huber     | 0.01859 |    0.00207 | 0.01238 |    0.51500 |  0.01850 |
|     20 | enet_a0.1_l10.2       | 0.01860 |    0.00212 | 0.01226 |    0.53020 |  0.02966 |
|     21 | bayesian_ridge        | 0.01861 |    0.00217 | 0.01229 |    0.51400 |  0.02588 |
|     22 | catboost_d4           | 0.01862 |    0.00215 | 0.01243 |    0.50400 |  0.00892 |
|     23 | tree_d3               | 0.01864 |    0.00211 | 0.01245 |    0.52920 | -0.00458 |
|     24 | pls_2                 | 0.01864 |    0.00217 | 0.01232 |    0.50740 |  0.01150 |
|     25 | xgb_d2                | 0.01865 |    0.00218 | 0.01246 |    0.51300 |  0.01177 |
|     26 | knn_k25               | 0.01869 |    0.00204 | 0.01254 |    0.50860 |  0.02282 |
|     27 | gbr_huber             | 0.01869 |    0.00221 | 0.01243 |    0.51640 |  0.02335 |
|     28 | catboost_d6           | 0.01870 |    0.00217 | 0.01252 |    0.50320 |  0.01274 |
|     29 | ridge_a100            | 0.01870 |    0.00228 | 0.01237 |    0.51700 |  0.03789 |
|     30 | lasso_a0.01           | 0.01873 |    0.00230 | 0.01235 |    0.51820 |  0.02634 |
|     31 | enet_a0.01_l10.8      | 0.01875 |    0.00233 | 0.01237 |    0.51420 |  0.02889 |
|     32 | linear_svr            | 0.01876 |    0.00229 | 0.01234 |    0.52200 |  0.05189 |
|     33 | hgb_d3_lr0.03         | 0.01876 |    0.00213 | 0.01254 |    0.51060 |  0.01749 |
|     34 | hgb_d5_lr0.02         | 0.01881 |    0.00209 | 0.01258 |    0.50640 |  0.01983 |
|     35 | enet_a0.01_l10.2      | 0.01882 |    0.00242 | 0.01243 |    0.51480 |  0.03443 |
|     36 | mlp_small             | 0.01882 |    0.00204 | 0.01267 |    0.49900 |  0.01682 |
|     37 | hgb_d2_lr0.05         | 0.01882 |    0.00220 | 0.01261 |    0.51260 |  0.01155 |
|     38 | pls_5                 | 0.01882 |    0.00242 | 0.01247 |    0.50980 |  0.03285 |
|     39 | mlp_medium            | 0.01883 |    0.00223 | 0.01257 |    0.50520 |  0.01272 |
|     40 | ridge_a10             | 0.01884 |    0.00245 | 0.01245 |    0.51320 |  0.04377 |
|     41 | lgbm_l7               | 0.01884 |    0.00212 | 0.01261 |    0.50700 |  0.01568 |
|     42 | huber                 | 0.01885 |    0.00242 | 0.01239 |    0.52440 |  0.04997 |
|     43 | tree_d6               | 0.01885 |    0.00198 | 0.01267 |    0.51020 |  0.00027 |
|     44 | lasso_a0.001          | 0.01885 |    0.00248 | 0.01245 |    0.51560 |  0.04090 |
|     45 | ridge_a1              | 0.01886 |    0.00249 | 0.01246 |    0.51300 |  0.04465 |
|     46 | ridge_a0.1            | 0.01886 |    0.00250 | 0.01246 |    0.51240 |  0.04467 |
|     47 | ols                   | 0.01887 |    0.00250 | 0.01246 |    0.51260 |  0.04470 |
|     48 | xgb_d3                | 0.01887 |    0.00212 | 0.01265 |    0.51140 |  0.02588 |
|     49 | svr_rbf_c1            | 0.01896 |    0.00197 | 0.01271 |    0.51440 |  0.03383 |
|     50 | lasso_poly2           | 0.01896 |    0.00260 | 0.01251 |    0.51580 |  0.01359 |
|     51 | xgb_d4                | 0.01900 |    0.00220 | 0.01278 |    0.51240 |  0.02622 |
|     52 | lgbm_l15              | 0.01915 |    0.00200 | 0.01291 |    0.50140 |  0.01756 |
|     53 | ridge_poly2           | 0.01922 |    0.00270 | 0.01269 |    0.50240 |  0.01896 |
|     54 | lgbm_l31              | 0.01937 |    0.00189 | 0.01316 |    0.50020 |  0.01229 |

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
