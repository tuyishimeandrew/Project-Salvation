# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-15 03:41 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |     RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-------:|----------------:|------------------:|-------------:|
| REVERSAL                  |       15 |         20   |          30.64 |          -26.4  |   1.16 |            0.29 |            -15    |       -225   |
| TREND                     |        7 |         71.4 |          62.43 |          -78.79 |   0.79 |            1.98 |             22.08 |        154.6 |
| REV_Z2                    |        6 |          0   |         nan    |          -20.92 | nan    |            0    |            -20.92 |       -125.5 |
| REV_SMART                 |       15 |         20   |          26.44 |          -24.52 |   1.08 |            0.27 |            -14.33 |       -215   |
| REV_NOROLL                |       15 |         20   |          30.64 |          -26.4  |   1.16 |            0.29 |            -15    |       -225   |
| ASIA_BREAKOUT_30_45       |        5 |         80   |          35.45 |          -15.5  |   2.29 |            9.15 |             25.26 |        126.3 |
| BASELINE 50/50 (weighted) |       22 |         36.4 |          25.25 |          -16.94 |   1.49 |            0.85 |             -1.6  |        -35.2 |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -242   |
| TREND               |    146.7 |
| REV_Z2              |   -132.5 |
| REV_SMART           |   -232.1 |
| REV_NOROLL          |   -242   |
| ASIA_BREAKOUT_30_45 |    120.9 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       32 |         53.1 |          34.45 |          -18.55 | 1.86 |            2.1  |              9.6  |        307.3 |
| TREND                     |       21 |         38.1 |          68.31 |          -68.62 | 1    |            0.61 |            -16.45 |       -345.5 |
| REV_Z2                    |       13 |         53.8 |          20.11 |          -14.8  | 1.36 |            1.59 |              4    |         52   |
| REV_SMART                 |       33 |         48.5 |          31.51 |          -20.21 | 1.56 |            1.47 |              4.86 |        160.5 |
| REV_NOROLL                |       32 |         56.2 |          40.82 |          -18.26 | 2.24 |            2.87 |             14.97 |        479.1 |
| ASIA_BREAKOUT_30_45       |       23 |         56.5 |          24.82 |          -18.75 | 1.32 |            1.72 |              5.88 |        135.2 |
| BASELINE 50/50 (weighted) |       53 |         47.2 |          22.64 |          -20.9  | 1.08 |            0.97 |             -0.36 |        -19.1 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    233.3 |
| TREND               |   -393.1 |
| REV_Z2              |     23.6 |
| REV_SMART           |     84.1 |
| REV_NOROLL          |    405.1 |
| ASIA_BREAKOUT_30_45 |     89.4 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 nan   |       34.3 |         34.3 |        34.3 |    nan   |   -13.5 |
| AUDCHF |                 nan   |      nan   |        nan   |       nan   |    nan   |   -13.4 |
| AUDJPY |                 nan   |        8.8 |         72.4 |         8.8 |     29.3 |    62.7 |
| AUDNZD |                 nan   |       -6.2 |         -6.2 |        -6.2 |     -6.2 |   118.8 |
| AUDUSD |                 -14.1 |      -33.1 |        -33.1 |       -33.1 |    -40.5 |    59.1 |
| CADCHF |                 nan   |       46.9 |         46.9 |        50.2 |    nan   |     2.2 |
| CADJPY |                 -64   |      nan   |        nan   |       nan   |    nan   |   -84.3 |
| CHFJPY |                  35.2 |      240.2 |        282.8 |        65.4 |    -65.3 |   149.4 |
| EURAUD |                 nan   |      -20.1 |        -20.1 |       -20.1 |    nan   |    89.2 |
| EURCAD |                   0.9 |       29.9 |         39.7 |        29.9 |     17.1 |  -106.5 |
| EURCHF |                   8.1 |       -9.1 |        -11.6 |        -9.1 |    nan   |   -72   |
| EURGBP |                  -1.1 |        5   |         15.8 |         5   |      5   |   -16.6 |
| EURJPY |                   1.2 |      -46.1 |        -46.1 |       -46.1 |     24.2 |     8.5 |
| EURNZD |                 -10.1 |       24.6 |         24.6 |        24.6 |    nan   |   -92.3 |
| EURUSD |                  88   |      -27.9 |        -27.9 |       -27.9 |    -13.6 |    38.9 |
| GBPAUD |                 nan   |      nan   |        nan   |       nan   |    nan   |    67.3 |
| GBPCAD |                 nan   |       24.8 |         24.8 |        24.8 |     17.1 |   -92   |
| GBPCHF |                 nan   |       -2   |         -2   |        -2   |    nan   |   -65.1 |
| GBPJPY |                  10.6 |      -93.9 |        -93.9 |       -93.9 |    nan   |    48.4 |
| GBPNZD |                  41.4 |       89   |        130   |       102.3 |    nan   |  -154.8 |
| GBPUSD |                  43.6 |      -90.6 |        -90.6 |       -90.6 |    -30.5 |    70.9 |
| NZDCAD |                  30.7 |       21.2 |         27.7 |        17.5 |     27.7 |   -88.6 |
| NZDCHF |                   0   |       15.2 |         15.2 |        30.3 |    nan   |   -57   |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |   -35.9 |
| NZDUSD |                  52.6 |      -23   |        -23   |       -23   |    -23   |    -4.9 |
| USDCAD |                 nan   |       -9.5 |         -9.5 |         0.5 |     -9.8 |  -152.7 |
| USDCHF |                  43.7 |      -40.9 |        -40.9 |       -40.9 |     -8.2 |    94.8 |
| USDJPY |                  -5.3 |      nan   |        nan   |       nan   |    nan   |    48.5 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |      4 |        7 |     17 |         0 |
| REVERSAL            |      0 |      0 |        0 |     44 |         3 |
| REV_NOROLL          |      0 |      0 |        0 |     44 |         3 |
| REV_SMART           |      8 |      1 |        0 |     35 |         4 |
| REV_Z2              |      0 |      0 |        0 |     18 |         1 |
| TREND               |      0 |      0 |        0 |      0 |        28 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                 126.3 |       -225 |         -225 |        -215 |   -125.5 |   154.6 |

## Open 4h positions: 36
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)