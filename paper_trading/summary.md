# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-18 13:55 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       26 |         30.8 |          23.14 |          -23.95 | 0.97 |            0.43 |             -9.46 |       -246   |
| TREND                     |        7 |         71.4 |          62.43 |          -78.79 | 0.79 |            1.98 |             22.08 |        154.6 |
| REV_Z2                    |        9 |         22.2 |          21.43 |          -19.64 | 1.09 |            0.31 |            -10.51 |        -94.6 |
| REV_SMART                 |       26 |         30.8 |          21.57 |          -24.3  | 0.89 |            0.39 |            -10.19 |       -264.9 |
| REV_NOROLL                |       23 |         34.8 |          24.29 |          -24.54 | 0.99 |            0.53 |             -7.55 |       -173.7 |
| ASIA_BREAKOUT_30_45       |        7 |         71.4 |          37.08 |           -9.68 | 3.83 |            9.57 |             23.72 |        166   |
| BASELINE 50/50 (weighted) |       33 |         39.4 |          19.13 |          -14.72 | 1.3  |            0.84 |             -1.39 |        -45.7 |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -275.6 |
| TREND               |    146.7 |
| REV_Z2              |   -104.6 |
| REV_SMART           |   -294.5 |
| REV_NOROLL          |   -199.8 |
| ASIA_BREAKOUT_30_45 |    157.8 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       49 |         51   |          34.16 |          -17.2  | 1.99 |            2.07 |              9    |        441.2 |
| TREND                     |       21 |         38.1 |          68.31 |          -68.62 | 1    |            0.61 |            -16.45 |       -345.5 |
| REV_Z2                    |       15 |         60   |          21.19 |          -14.8  | 1.43 |            2.15 |              6.79 |        101.9 |
| REV_SMART                 |       50 |         48   |          30.55 |          -18.38 | 1.66 |            1.53 |              5.11 |        255.3 |
| REV_NOROLL                |       47 |         57.4 |          38.83 |          -17.47 | 2.22 |            3    |             14.87 |        699.1 |
| ASIA_BREAKOUT_30_45       |       39 |         43.6 |          26.01 |          -23.39 | 1.11 |            0.86 |             -1.86 |        -72.4 |
| BASELINE 50/50 (weighted) |       70 |         47.1 |          21.22 |          -17.63 | 1.2  |            1.07 |              0.68 |         47.8 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    331.4 |
| TREND               |   -393.1 |
| REV_Z2              |     71.1 |
| REV_SMART           |    143.1 |
| REV_NOROLL          |    593.5 |
| ASIA_BREAKOUT_30_45 |   -155.5 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 nan   |        2   |         20.5 |         2   |    nan   |   -13.5 |
| AUDCHF |                 nan   |      nan   |        nan   |       nan   |    nan   |   -13.4 |
| AUDJPY |                 -31.6 |        1.1 |         64.7 |         1.1 |     29.3 |    62.7 |
| AUDNZD |                 nan   |      -26.3 |        -21.4 |       -26.3 |     -6.2 |   118.8 |
| AUDUSD |                 -14.1 |      -58.6 |        -59   |       -58.6 |    -52.5 |    59.1 |
| CADCHF |                 -32.4 |       46.9 |         46.9 |        50.2 |    nan   |     2.2 |
| CADJPY |                 -64   |      nan   |        nan   |       nan   |    nan   |   -84.3 |
| CHFJPY |                   2.8 |      240.2 |        282.8 |        65.4 |    -65.3 |   149.4 |
| EURAUD |                 nan   |       14.8 |         14.8 |        14.8 |    nan   |    89.2 |
| EURCAD |                   0.9 |       33.8 |         39.7 |        33.8 |     17.1 |  -106.5 |
| EURCHF |                 -23.5 |       -9.1 |        -11.6 |        -9.1 |    nan   |   -72   |
| EURGBP |                  -8   |        1.8 |         65.7 |       -11.5 |     54.9 |   -16.6 |
| EURJPY |                   1.2 |      -33.6 |        -20.1 |       -33.6 |     24.2 |     8.5 |
| EURNZD |                 -10.1 |       24.6 |         24.6 |        24.6 |    nan   |   -92.3 |
| EURUSD |                  88   |      -13.9 |          1   |       -13.9 |      0.4 |    38.9 |
| GBPAUD |                 -32.8 |      -41.3 |        -41.3 |       -41.3 |    nan   |    67.3 |
| GBPCAD |                  65   |       24.8 |         24.8 |        24.8 |     17.1 |   -92   |
| GBPCHF |                 -35.2 |       -2   |         -2   |        -2   |    nan   |   -65.1 |
| GBPJPY |                  53.4 |      -43.8 |        -43.8 |       -43.8 |    nan   |    48.4 |
| GBPNZD |                 -25.8 |      217   |        258   |       204.5 |    nan   |  -154.8 |
| GBPUSD |                  83.3 |      -62.3 |        -62.3 |       -62.3 |     -1.6 |    70.9 |
| NZDCAD |                  16.7 |       21.2 |         27.7 |        17.5 |     27.7 |   -88.6 |
| NZDCHF |                   0   |       24.3 |         24.3 |        39.4 |    nan   |   -57   |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |   -35.9 |
| NZDUSD |                  52.6 |      -38.2 |        -18.4 |       -38.2 |    -23   |    -4.9 |
| USDCAD |                 nan   |       16.2 |          5.9 |        26.2 |     -9.8 |  -152.7 |
| USDCHF |                  12.4 |      -57.8 |        -40.9 |       -57.8 |     -8.2 |    94.8 |
| USDJPY |                  -5.3 |      -31.4 |        nan   |       -60.3 |    nan   |    48.5 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |     13 |       10 |     23 |         0 |
| REVERSAL            |      0 |      0 |        0 |     72 |         3 |
| REV_NOROLL          |      0 |      0 |        0 |     67 |         3 |
| REV_SMART           |     11 |      2 |        0 |     59 |         4 |
| REV_Z2              |      0 |      0 |        0 |     23 |         1 |
| TREND               |      0 |      0 |        0 |      0 |        28 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                   166 |       -246 |       -173.7 |      -264.9 |    -94.6 |   154.6 |

## Open 4h positions: 57
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)