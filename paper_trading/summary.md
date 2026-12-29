# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-29 01:56 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       28 |         32.1 |          20.96 |          -23.25 | 0.9  |            0.43 |             -9.04 |       -253.1 |
| TREND                     |       21 |         61.9 |          60.18 |          -48.08 | 1.25 |            2.03 |             18.94 |        397.8 |
| REV_Z2                    |       11 |         27.3 |          31.92 |          -17.37 | 1.84 |            0.69 |             -3.93 |        -43.2 |
| REV_SMART                 |       28 |         32.1 |          19.56 |          -23.58 | 0.83 |            0.39 |             -9.72 |       -272   |
| REV_NOROLL                |       27 |         40.7 |          25.09 |          -23.66 | 1.06 |            0.73 |             -3.8  |       -102.6 |
| ASIA_BREAKOUT_30_45       |        8 |         75   |          31.38 |           -9.68 | 3.24 |            9.72 |             21.11 |        168.9 |
| BASELINE 50/50 (weighted) |       49 |         44.9 |          22.07 |          -15.3  | 1.44 |            1.18 |              1.48 |         72.3 |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -285   |
| TREND               |    374.1 |
| REV_Z2              |    -55.2 |
| REV_SMART           |   -303.9 |
| REV_NOROLL          |   -133.2 |
| ASIA_BREAKOUT_30_45 |    159.3 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       63 |         50.8 |          30.09 |          -20.8  | 1.45 |            1.49 |              5.05 |        318.2 |
| TREND                     |       63 |         42.9 |          62.73 |          -62.17 | 1.01 |            0.76 |             -8.64 |       -544.4 |
| REV_Z2                    |       20 |         50   |          19.41 |          -16.72 | 1.16 |            1.16 |              1.35 |         26.9 |
| REV_SMART                 |       64 |         48.4 |          27.17 |          -21.76 | 1.25 |            1.17 |              1.94 |        124.2 |
| REV_NOROLL                |       61 |         55.7 |          33.93 |          -21.54 | 1.58 |            1.98 |              9.38 |        572   |
| ASIA_BREAKOUT_30_45       |       57 |         36.8 |          24.56 |          -25.23 | 0.97 |            0.57 |             -6.89 |       -392.5 |
| BASELINE 50/50 (weighted) |      126 |         46.8 |          22.51 |          -21.51 | 1.05 |            0.92 |             -0.9  |       -113.1 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    176.2 |
| TREND               |   -687.2 |
| REV_Z2              |    -16.5 |
| REV_SMART           |    -20.2 |
| REV_NOROLL          |    434.2 |
| ASIA_BREAKOUT_30_45 |   -517.6 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 -32   |        9.5 |         23.9 |         9.5 |      3.4 |     1.3 |
| AUDCHF |                   8   |      nan   |        nan   |       nan   |    nan   |   -12.4 |
| AUDJPY |                 -31.6 |        1.1 |         64.7 |         1.1 |     29.3 |    22.8 |
| AUDNZD |                 -38.7 |      -26.3 |        -21.4 |       -26.3 |     -6.2 |   167.3 |
| AUDUSD |                 -40.9 |      -58.6 |        -59   |       -58.6 |    -54   |    52.1 |
| CADCHF |                 -32.4 |       46.9 |         46.9 |        50.2 |    nan   |     9.6 |
| CADJPY |                 -96   |      nan   |        nan   |       nan   |    nan   |   -39.6 |
| CHFJPY |                   2.8 |      240.2 |        282.8 |        65.4 |    -65.3 |    74.3 |
| EURAUD |                  10.6 |      -43.6 |        -43.6 |       -43.6 |    nan   |   -61.2 |
| EURCAD |                   5.7 |       42.9 |         48.8 |        42.9 |     17.1 |    42.1 |
| EURCHF |                 -23.5 |       -9.1 |        -11.6 |        -9.1 |    nan   |  -151.7 |
| EURGBP |                  10.1 |       20.6 |         84.5 |         7.3 |     53.5 |   -32.2 |
| EURJPY |                   1.2 |      -22.2 |         -8.7 |       -22.2 |     24.2 |   136   |
| EURNZD |                 -76.1 |      -63.7 |        -63.7 |       -71.8 |    -24.8 |   157.9 |
| EURUSD |                  88   |      -13.9 |          1   |       -13.9 |      0.4 |   118.2 |
| GBPAUD |                 -65.6 |      -48.6 |        -48.6 |       -48.6 |     -7.3 |  -119.8 |
| GBPCAD |                  32.2 |       24.8 |         24.8 |        24.8 |     17.1 |    92.8 |
| GBPCHF |                 -35.2 |       25   |         25   |        25   |    nan   |  -164.1 |
| GBPJPY |                  53.4 |      -32.2 |        -32.2 |       -32.2 |    nan   |  -192.5 |
| GBPNZD |                 -93   |      172.1 |        213.1 |       159.6 |    -44.9 |  -214.5 |
| GBPUSD |                  86.2 |      -62.3 |        -62.3 |       -62.3 |     -1.6 |   180.5 |
| NZDCAD |                  -2.4 |       11.7 |         18.2 |         8   |     27.7 |  -115.5 |
| NZDCHF |                   0   |       24.3 |         24.3 |        39.4 |    nan   |   -39.1 |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |  -105.9 |
| NZDUSD |                  38.6 |      -48.8 |        -29   |       -48.8 |    -23   |   -33.2 |
| USDCAD |                 nan   |       16.2 |          5.9 |        26.2 |     -9.8 |  -182.9 |
| USDCHF |                  12.4 |      -57.8 |        -15.6 |       -57.8 |     -8.2 |   107.8 |
| USDJPY |                  -5.3 |      -27.9 |         56.4 |       -56.8 |     52.9 |   155.3 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |     23 |       11 |     31 |         0 |
| REVERSAL            |      0 |      0 |        0 |     79 |        12 |
| REV_NOROLL          |      0 |      0 |        0 |     75 |        13 |
| REV_SMART           |     12 |      3 |        0 |     65 |        12 |
| REV_Z2              |      0 |      0 |        0 |     24 |         7 |
| TREND               |      0 |      0 |        0 |      4 |        80 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                 168.9 |     -253.1 |       -102.6 |        -272 |    -43.2 |   397.8 |

## Open 4h positions: 37
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)