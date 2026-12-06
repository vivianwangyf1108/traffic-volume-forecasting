# Traffic Volume Forecasting with Machine Learning and LSTM

**Team project | Big Data Analytics | NYCU | Academic year 114, semester 1**

> **Project showcase:** This repository documents prior coursework. Original source code is no longer available; this is not a runnable implementation. All numerical results are historical, as reported in the original project summary.

## Project overview

This project used traffic and weather observations to predict traffic volume one hour ahead on the US I-94 highway. The focus was on comparing forecasting methods and investigating whether a smaller feature set could improve prediction performance.

## Dataset and methodology

**Dataset:** UCI Metro Interstate Traffic Volume, approximately 48,204 traffic and weather records.

1. Clean missing values and anomalies; derive time features, including hour, weekday and month.
2. Apply cyclical encoding and normalization.
3. Use multiple linear regression and random forest to explore relationships and feature importance.
4. Build LSTM models using the previous 24 hours of observations to predict next-hour traffic volume.
5. Compare the full feature set with four smaller feature sets using MAE and R².

![Forecasting workflow](figures/methodology.png)

The documented LSTM architecture was LSTM(64) → Dropout(0.2) → LSTM(32) → Dropout(0.2) → Dense(1).

## Reported experimental results

| Model | Feature set | Features | MAE | R² | Reported MAE improvement |
|---|---|---:|---:|---:|---:|
| Full | All features | 73 | 243.62 | 0.9666 | — |
| Model 1 | Traffic, temperature, hour, weekday | 6 | 243.75 | 0.9663 | -0.05% |
| Model 2 | Model 1 + month | 8 | 243.66 | 0.9664 | -0.02% |
| Model 3 | Model 1 + cloud coverage | 7 | 234.17 | 0.9679 | 3.88% |
| Model 4 | Model 3 + month | 9 | 237.36 | 0.9671 | 2.57% |

![LSTM feature-set comparison](figures/results.png)

### Random forest feature importance

| Feature | Reported relative importance |
|---|---:|
| hour | 0.83 |
| day_of_week | 0.11 |
| temp | 0.04 |
| month | 0.011 |
| clouds_all | 0.007 |
| rain_1h | 0.003 |
| is_clear | 0.001 |
| snow_1h | 0.0002 |
| holiday | 0.00002 |

Values are transcribed as reported and may not sum exactly to one due to rounding.

## Key findings

- Time-related features dominated reported random forest feature importance.
- Model 3 used seven inputs instead of 73 and achieved the lowest reported MAE (234.17) and highest reported R² (0.9679) among the LSTM configurations.
- Adding cloud coverage improved performance relative to Model 1, whereas adding month did not improve Model 3.

## My involvement and learning

I participated in this team project and gained experience in data preparation, feature engineering, time-series modeling and experimental interpretation. The reported results are team outcomes.

## Additional limitations

The archived summary does not include numerical regression and random forest forecasting scores, original prediction arrays or the exact train/test splitting procedure. Therefore, the table and chart show only the documented LSTM comparison; temporal leakage and reproducibility have not been independently checked.

## Project status

- Project summary by: Yen-Fen Wang.
- Figures are newly redrawn from documented methods and reported results; no new experiment was performed.
- No original code, raw data, model weights or training logs are included. Results have not been independently reproduced.
- Team results are presented as collaborative work. Individual task ownership is not specified in the available summary.
