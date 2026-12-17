# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-17 09:54 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       23 |         34.8 |          23.14 |          -23.92 | 0.97 |            0.52 |             -7.55 |       -173.7 |
| TREND                     |        7 |         71.4 |          62.43 |          -78.79 | 0.79 |            1.98 |             22.08 |        154.6 |
| REV_Z2                    |        9 |         22.2 |          21.43 |          -19.64 | 1.09 |            0.31 |            -10.51 |        -94.6 |
| REV_SMART                 |       23 |         34.8 |          21.57 |          -22.42 | 0.96 |            0.51 |             -7.12 |       -163.7 |
| REV_NOROLL                |       20 |         30   |          26.81 |          -24.54 | 1.09 |            0.47 |             -9.14 |       -182.7 |
| ASIA_BREAKOUT_30_45       |        7 |         71.4 |          37.08 |           -9.68 | 3.83 |            9.57 |             23.72 |        166   |
| BASELINE 50/50 (weighted) |       30 |         43.3 |          19.13 |          -15.19 | 1.26 |            0.96 |             -0.32 |         -9.5 |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -200   |
| TREND               |    146.7 |
| REV_Z2              |   -104.6 |
| REV_SMART           |   -190   |
| REV_NOROLL          |   -205.5 |
| ASIA_BREAKOUT_30_45 |    157.8 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       43 |         48.8 |          33.31 |          -15.7  | 2.12 |            2.02 |              8.23 |        354   |
| TREND                     |       21 |         38.1 |          68.31 |          -68.62 | 1    |            0.61 |            -16.45 |       -345.5 |
| REV_Z2                    |       14 |         57.1 |          21.82 |          -14.8  | 1.47 |            1.97 |              6.13 |         85.8 |
| REV_SMART                 |       44 |         45.5 |          30.9  |          -17.12 | 1.81 |            1.5  |              4.71 |        207.2 |
| REV_NOROLL                |       41 |         53.7 |          39.46 |          -16.22 | 2.43 |            2.82 |             13.66 |        560   |
| ASIA_BREAKOUT_30_45       |       32 |         53.1 |          26.01 |          -20.45 | 1.27 |            1.44 |              4.23 |        135.5 |
| BASELINE 50/50 (weighted) |       64 |         45.3 |          21.48 |          -17.68 | 1.22 |            1.01 |              0.07 |          4.2 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    258.6 |
| TREND               |   -393.1 |
| REV_Z2              |     56.2 |
| REV_SMART           |    109.4 |
| REV_NOROLL          |    468.2 |
| ASIA_BREAKOUT_30_45 |     68.9 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 nan   |       27.9 |         20.5 |        27.9 |    nan   |   -13.5 |
| AUDCHF |                 nan   |      nan   |        nan   |       nan   |    nan   |   -13.4 |
| AUDJPY |                 -31.6 |        1.1 |         64.7 |         1.1 |     29.3 |    62.7 |
| AUDNZD |                 nan   |      -27.5 |        -22.6 |       -27.5 |     -6.2 |   118.8 |
| AUDUSD |                 -14.1 |      -34.6 |        -34.6 |       -34.6 |    -52.5 |    59.1 |
| CADCHF |                 nan   |       46.9 |         46.9 |        50.2 |    nan   |     2.2 |
| CADJPY |                 -64   |      nan   |        nan   |       nan   |    nan   |   -84.3 |
| CHFJPY |                  35.2 |      240.2 |        282.8 |        65.4 |    -65.3 |   149.4 |
| EURAUD |                 nan   |       14.8 |         14.8 |        14.8 |    nan   |    89.2 |
| EURCAD |                   0.9 |       33.8 |         39.7 |        33.8 |     17.1 |  -106.5 |
| EURCHF |                   8.1 |       -9.1 |        -11.6 |        -9.1 |    nan   |   -72   |
| EURGBP |                  -8   |      -14.3 |         49.6 |       -14.3 |     38.8 |   -16.6 |
| EURJPY |                   1.2 |      -33.6 |        -46.1 |       -33.6 |     24.2 |     8.5 |
| EURNZD |                 -10.1 |       24.6 |         24.6 |        24.6 |    nan   |   -92.3 |
| EURUSD |                  88   |      -13.9 |        -27.9 |       -13.9 |      0.4 |    38.9 |
| GBPAUD |                 -32.8 |      nan   |        nan   |       nan   |    nan   |    67.3 |
| GBPCAD |                  65   |       24.8 |         24.8 |        24.8 |     17.1 |   -92   |
| GBPCHF |                  -2.6 |       -2   |         -2   |        -2   |    nan   |   -65.1 |
| GBPJPY |                  53.4 |      -43.8 |        -43.8 |       -43.8 |    nan   |    48.4 |
| GBPNZD |                   7.8 |       89   |        130   |       102.3 |    nan   |  -154.8 |
| GBPUSD |                  83.3 |      -62.3 |        -62.3 |       -62.3 |     -1.6 |    70.9 |
| NZDCAD |                  30.7 |       21.2 |         27.7 |        17.5 |     27.7 |   -88.6 |
| NZDCHF |                   0   |       15.2 |         15.2 |        30.3 |    nan   |   -57   |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |   -35.9 |
| NZDUSD |                  52.6 |      -38.2 |        -23   |       -38.2 |    -23   |    -4.9 |
| USDCAD |                 nan   |       16.2 |          5.9 |        26.2 |     -9.8 |  -152.7 |
| USDCHF |                  43.7 |      -40.9 |        -40.9 |       -40.9 |     -8.2 |    94.8 |
| USDJPY |                  -5.3 |      nan   |        nan   |       nan   |    nan   |    48.5 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |      7 |       10 |     22 |         0 |
| REVERSAL            |      0 |      0 |        0 |     63 |         3 |
| REV_NOROLL          |      0 |      0 |        0 |     58 |         3 |
| REV_SMART           |      8 |      1 |        0 |     54 |         4 |
| REV_Z2              |      0 |      0 |        0 |     22 |         1 |
| TREND               |      0 |      0 |        0 |      0 |        28 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                   166 |     -173.7 |       -182.7 |      -163.7 |    -94.6 |   154.6 |

## Open 4h positions: 31
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)