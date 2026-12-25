# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-25 22:57 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       27 |         29.6 |          23.14 |          -23.25 | 1    |            0.42 |             -9.5  |       -256.6 |
| TREND                     |       17 |         70.6 |          58.42 |          -62.23 | 0.94 |            2.25 |             22.93 |        389.8 |
| REV_Z2                    |       11 |         27.3 |          31.92 |          -17.37 | 1.84 |            0.69 |             -3.93 |        -43.2 |
| REV_SMART                 |       27 |         29.6 |          21.57 |          -23.58 | 0.91 |            0.39 |            -10.2  |       -275.5 |
| REV_NOROLL                |       26 |         38.5 |          27.25 |          -23.66 | 1.15 |            0.72 |             -4.08 |       -106.1 |
| ASIA_BREAKOUT_30_45       |        8 |         75   |          31.38 |           -9.68 | 3.24 |            9.72 |             21.11 |        168.9 |
| BASELINE 50/50 (weighted) |       44 |         45.5 |          22.15 |          -15.69 | 1.41 |            1.18 |              1.51 |         66.6 |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -287.6 |
| TREND               |    370.2 |
| REV_Z2              |    -55.2 |
| REV_SMART           |   -306.5 |
| REV_NOROLL          |   -135.8 |
| ASIA_BREAKOUT_30_45 |    159.3 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       61 |         49.2 |          31.33 |          -20.8  | 1.51 |            1.46 |              4.84 |        295.2 |
| TREND                     |       56 |         46.4 |          62.94 |          -60.71 | 1.04 |            0.9  |             -3.3  |       -184.9 |
| REV_Z2                    |       20 |         50   |          19.41 |          -16.72 | 1.16 |            1.16 |              1.35 |         26.9 |
| REV_SMART                 |       62 |         46.8 |          28.26 |          -21.76 | 1.3  |            1.14 |              1.63 |        101.2 |
| REV_NOROLL                |       59 |         54.2 |          35.33 |          -21.54 | 1.64 |            1.94 |              9.31 |        549   |
| ASIA_BREAKOUT_30_45       |       48 |         43.8 |          24.56 |          -24.14 | 1.02 |            0.79 |             -2.83 |       -136   |
| BASELINE 50/50 (weighted) |      117 |         47.9 |          23    |          -20.21 | 1.14 |            1.04 |              0.47 |         55.2 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    156.8 |
| TREND               |   -314.5 |
| REV_Z2              |    -16.5 |
| REV_SMART           |    -39.6 |
| REV_NOROLL          |    414.8 |
| ASIA_BREAKOUT_30_45 |   -239.7 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 nan   |        9.5 |         23.9 |         9.5 |      3.4 |     1.3 |
| AUDCHF |                   8   |      nan   |        nan   |       nan   |    nan   |   -12.4 |
| AUDJPY |                 -31.6 |        1.1 |         64.7 |         1.1 |     29.3 |   111   |
| AUDNZD |                 -38.7 |      -26.3 |        -21.4 |       -26.3 |     -6.2 |   167.3 |
| AUDUSD |                 -14.1 |      -58.6 |        -59   |       -58.6 |    -54   |    52.1 |
| CADCHF |                 -32.4 |       46.9 |         46.9 |        50.2 |    nan   |     9.6 |
| CADJPY |                 -96   |      nan   |        nan   |       nan   |    nan   |   -96.9 |
| CHFJPY |                   2.8 |      240.2 |        282.8 |        65.4 |    -65.3 |   218.3 |
| EURAUD |                  42.8 |      -43.6 |        -43.6 |       -43.6 |    nan   |   -61.2 |
| EURCAD |                   5.7 |       42.9 |         48.8 |        42.9 |     17.1 |    42.1 |
| EURCHF |                 -23.5 |       -9.1 |        -11.6 |        -9.1 |    nan   |  -109.1 |
| EURGBP |                  10.1 |       20.6 |         84.5 |         7.3 |     53.5 |   -25.3 |
| EURJPY |                   1.2 |      -33.6 |        -20.1 |       -33.6 |     24.2 |   136   |
| EURNZD |                 -43.1 |      -63.7 |        -63.7 |       -71.8 |    -24.8 |   157.9 |
| EURUSD |                  88   |      -13.9 |          1   |       -13.9 |      0.4 |   138.4 |
| GBPAUD |                 -32.8 |      -48.6 |        -48.6 |       -48.6 |     -7.3 |  -119.8 |
| GBPCAD |                  65   |       24.8 |         24.8 |        24.8 |     17.1 |    92.8 |
| GBPCHF |                 -35.2 |       25   |         25   |        25   |    nan   |  -164.1 |
| GBPJPY |                  53.4 |      -43.8 |        -43.8 |       -43.8 |    nan   |  -132.3 |
| GBPNZD |                 -59.4 |      172.1 |        213.1 |       159.6 |    -44.9 |  -214.5 |
| GBPUSD |                  86.2 |      -62.3 |        -62.3 |       -62.3 |     -1.6 |   200.4 |
| NZDCAD |                  16.7 |       11.7 |         18.2 |         8   |     27.7 |  -115.5 |
| NZDCHF |                   0   |       24.3 |         24.3 |        39.4 |    nan   |   -39.1 |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |   -31   |
| NZDUSD |                  52.6 |      -48.8 |        -29   |       -48.8 |    -23   |   -33.2 |
| USDCAD |                 nan   |       16.2 |          5.9 |        26.2 |     -9.8 |  -182.9 |
| USDCHF |                  12.4 |      -57.8 |        -15.6 |       -57.8 |     -8.2 |   141.1 |
| USDJPY |                  -5.3 |      -31.4 |         52.9 |       -60.3 |     52.9 |    73.9 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |     17 |       11 |     28 |         0 |
| REVERSAL            |      0 |      0 |        0 |     76 |        12 |
| REV_NOROLL          |      0 |      0 |        0 |     72 |        13 |
| REV_SMART           |     12 |      3 |        0 |     62 |        12 |
| REV_Z2              |      0 |      0 |        0 |     24 |         7 |
| TREND               |      0 |      0 |        0 |      0 |        73 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                 168.9 |     -256.6 |       -106.1 |      -275.5 |    -43.2 |   389.8 |

## Open 4h positions: 11
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)