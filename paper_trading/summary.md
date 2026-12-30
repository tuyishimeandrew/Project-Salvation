# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-30 06:33 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       29 |         31   |          20.96 |          -23.02 | 0.91 |            0.41 |             -9.37 |       -271.7 |
| TREND                     |       21 |         61.9 |          60.18 |          -48.08 | 1.25 |            2.03 |             18.94 |        397.8 |
| REV_Z2                    |       11 |         27.3 |          31.92 |          -17.37 | 1.84 |            0.69 |             -3.93 |        -43.2 |
| REV_SMART                 |       29 |         31   |          19.56 |          -23.33 | 0.84 |            0.38 |            -10.02 |       -290.6 |
| REV_NOROLL                |       28 |         39.3 |          25.09 |          -23.37 | 1.07 |            0.69 |             -4.33 |       -121.2 |
| ASIA_BREAKOUT_30_45       |        8 |         75   |          31.38 |           -9.68 | 3.24 |            9.72 |             21.11 |        168.9 |
| BASELINE 50/50 (weighted) |       50 |         44   |          22.07 |          -15.09 | 1.46 |            1.15 |              1.26 |         63   |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -304.5 |
| TREND               |    374.1 |
| REV_Z2              |    -55.2 |
| REV_SMART           |   -323.4 |
| REV_NOROLL          |   -152.7 |
| ASIA_BREAKOUT_30_45 |    159.3 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       68 |         47.1 |          30.09 |          -18.98 | 1.59 |            1.41 |              4.11 |        279.7 |
| TREND                     |       63 |         42.9 |          62.73 |          -62.17 | 1.01 |            0.76 |             -8.64 |       -544.4 |
| REV_Z2                    |       21 |         47.6 |          19.41 |          -16.57 | 1.17 |            1.06 |              0.56 |         11.8 |
| REV_SMART                 |       69 |         44.9 |          27.17 |          -19.91 | 1.36 |            1.11 |              1.24 |         85.7 |
| REV_NOROLL                |       66 |         51.5 |          33.93 |          -19.38 | 1.75 |            1.86 |              8.08 |        533.5 |
| ASIA_BREAKOUT_30_45       |       62 |         37.1 |          22.92 |          -24    | 0.95 |            0.56 |             -6.6  |       -409.1 |
| BASELINE 50/50 (weighted) |      131 |         45   |          22.51 |          -20.29 | 1.11 |            0.91 |             -1.01 |       -132.4 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    126.9 |
| TREND               |   -687.2 |
| REV_Z2              |    -33.6 |
| REV_SMART           |    -69.5 |
| REV_NOROLL          |    384.9 |
| ASIA_BREAKOUT_30_45 |   -545.4 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 -32   |        8.5 |         22.9 |         8.5 |      3.4 |     1.3 |
| AUDCHF |                   1.9 |      nan   |        nan   |       nan   |    nan   |   -12.4 |
| AUDJPY |                 -31.6 |        1.1 |         64.7 |         1.1 |     29.3 |    22.8 |
| AUDNZD |                 -38.7 |      -26.3 |        -21.4 |       -26.3 |     -6.2 |   167.3 |
| AUDUSD |                 -40.9 |      -58.6 |        -59   |       -58.6 |    -54   |    52.1 |
| CADCHF |                 -44.3 |       46.9 |         46.9 |        50.2 |    nan   |     9.6 |
| CADJPY |                 -96   |      -15.1 |        -15.1 |       -15.1 |    -15.1 |   -39.6 |
| CHFJPY |                   2.8 |      237.6 |        280.2 |        62.8 |    -65.3 |    74.3 |
| EURAUD |                  10.6 |      -59.4 |        -59.4 |       -59.4 |    nan   |   -61.2 |
| EURCAD |                   5.7 |       42.9 |         48.8 |        42.9 |     17.1 |    42.1 |
| EURCHF |                 -20.7 |       -9.1 |        -11.6 |        -9.1 |    nan   |  -151.7 |
| EURGBP |                  10.1 |       20.6 |         84.5 |         7.3 |     53.5 |   -32.2 |
| EURJPY |                   1.2 |      -22.2 |         -8.7 |       -22.2 |     24.2 |   136   |
| EURNZD |                 -76.1 |      -63.7 |        -63.7 |       -71.8 |    -24.8 |   157.9 |
| EURUSD |                  88   |      -13.9 |          1   |       -13.9 |      0.4 |   118.2 |
| GBPAUD |                 -65.6 |      -48.6 |        -48.6 |       -48.6 |     -7.3 |  -119.8 |
| GBPCAD |                  32.2 |       24.8 |         24.8 |        24.8 |     17.1 |    92.8 |
| GBPCHF |                 -26.8 |       25   |         25   |        25   |    nan   |  -164.1 |
| GBPJPY |                  53.4 |      -32.2 |        -32.2 |       -32.2 |    nan   |  -192.5 |
| GBPNZD |                 -93   |      172.1 |        213.1 |       159.6 |    -44.9 |  -214.5 |
| GBPUSD |                  86.2 |      -62.3 |        -62.3 |       -62.3 |     -1.6 |   180.5 |
| NZDCAD |                  -2.4 |       11.7 |         18.2 |         8   |     27.7 |  -115.5 |
| NZDCHF |                  -9.8 |       24.3 |         24.3 |        39.4 |    nan   |   -39.1 |
| NZDJPY |                 nan   |      -59.2 |        -59.2 |       -59.2 |      3.1 |  -105.9 |
| NZDUSD |                  38.6 |      -48.8 |        -29   |       -48.8 |    -23   |   -33.2 |
| USDCAD |                 nan   |       16.2 |          5.9 |        26.2 |     -9.8 |  -182.9 |
| USDCHF |                  12.4 |      -57.8 |        -15.6 |       -57.8 |     -8.2 |   107.8 |
| USDJPY |                  -5.3 |      -46.5 |         37.8 |       -75.4 |     52.9 |   155.3 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |     23 |       11 |     36 |         0 |
| REVERSAL            |      0 |      0 |        0 |     85 |        12 |
| REV_NOROLL          |      0 |      0 |        0 |     81 |        13 |
| REV_SMART           |     12 |      3 |        0 |     71 |        12 |
| REV_Z2              |      0 |      0 |        0 |     25 |         7 |
| TREND               |      0 |      0 |        0 |      4 |        80 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                 168.9 |     -271.7 |       -121.2 |      -290.6 |    -43.2 |   397.8 |

## Open 4h positions: 31
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)