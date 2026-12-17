# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-17 02:28 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |     RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-------:|----------------:|------------------:|-------------:|
| REVERSAL                  |       18 |         22.2 |          26.83 |          -24.54 |   1.09 |            0.31 |            -13.13 |       -236.3 |
| TREND                     |        7 |         71.4 |          62.43 |          -78.79 |   0.79 |            1.98 |             22.08 |        154.6 |
| REV_Z2                    |        7 |          0   |         nan    |          -19.64 | nan    |            0    |            -19.64 |       -137.5 |
| REV_SMART                 |       18 |         22.2 |          23.68 |          -22.93 |   1.03 |            0.3  |            -12.57 |       -226.3 |
| REV_NOROLL                |       18 |         22.2 |          26.83 |          -24.54 |   1.09 |            0.31 |            -13.13 |       -236.3 |
| ASIA_BREAKOUT_30_45       |        7 |         71.4 |          37.08 |           -9.68 |   3.83 |            9.57 |             23.72 |        166   |
| BASELINE 50/50 (weighted) |       25 |         36   |          23.3  |          -15.66 |   1.49 |            0.84 |             -1.63 |        -40.8 |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -256.9 |
| TREND               |    146.7 |
| REV_Z2              |   -145.6 |
| REV_SMART           |   -246.9 |
| REV_NOROLL          |   -256.9 |
| ASIA_BREAKOUT_30_45 |    157.8 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       40 |         45   |          35.17 |          -15.7  | 2.24 |            1.83 |              7.19 |        287.5 |
| TREND                     |       21 |         38.1 |          68.31 |          -68.62 | 1    |            0.61 |            -16.45 |       -345.5 |
| REV_Z2                    |       14 |         57.1 |          21.82 |          -14.8  | 1.47 |            1.97 |              6.13 |         85.8 |
| REV_SMART                 |       41 |         41.5 |          32.44 |          -17.12 | 1.9  |            1.34 |              3.43 |        140.7 |
| REV_NOROLL                |       40 |         52.5 |          38.95 |          -16.22 | 2.4  |            2.65 |             12.75 |        509.9 |
| ASIA_BREAKOUT_30_45       |       32 |         53.1 |          26.01 |          -20.45 | 1.27 |            1.44 |              4.23 |        135.5 |
| BASELINE 50/50 (weighted) |       61 |         42.6 |          22.68 |          -17.68 | 1.28 |            0.95 |             -0.48 |        -29   |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    197.9 |
| TREND               |   -393.1 |
| REV_Z2              |     56.2 |
| REV_SMART           |     48.7 |
| REV_NOROLL          |    420.3 |
| ASIA_BREAKOUT_30_45 |     68.9 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| AUDCAD |                 nan   |       27.9 |         20.5 |        27.9 |    nan   |   -13.5 |
| AUDCHF |                 nan   |      nan   |        nan   |       nan   |    nan   |   -13.4 |
| AUDJPY |                 -31.6 |        1.1 |         64.7 |         1.1 |     29.3 |    62.7 |
| AUDNZD |                 nan   |      -27.5 |        -22.6 |       -27.5 |     -6.2 |   118.8 |
| AUDUSD |                 -14.1 |      -59.2 |        -59.2 |       -59.2 |    -52.5 |    59.1 |
| CADCHF |                 nan   |       46.9 |         46.9 |        50.2 |    nan   |     2.2 |
| CADJPY |                 -64   |      nan   |        nan   |       nan   |    nan   |   -84.3 |
| CHFJPY |                  35.2 |      240.2 |        282.8 |        65.4 |    -65.3 |   149.4 |
| EURAUD |                 nan   |       14.8 |         14.8 |        14.8 |    nan   |    89.2 |
| EURCAD |                   0.9 |       29.9 |         39.7 |        29.9 |     17.1 |  -106.5 |
| EURCHF |                   8.1 |       -9.1 |        -11.6 |        -9.1 |    nan   |   -72   |
| EURGBP |                  -8   |      -14.3 |         49.6 |       -14.3 |     38.8 |   -16.6 |
| EURJPY |                   1.2 |      -46.1 |        -46.1 |       -46.1 |     24.2 |     8.5 |
| EURNZD |                 -10.1 |       24.6 |         24.6 |        24.6 |    nan   |   -92.3 |
| EURUSD |                  88   |      -27.9 |        -27.9 |       -27.9 |    -13.6 |    38.9 |
| GBPAUD |                 -32.8 |      nan   |        nan   |       nan   |    nan   |    67.3 |
| GBPCAD |                  65   |       24.8 |         24.8 |        24.8 |     17.1 |   -92   |
| GBPCHF |                  -2.6 |       -2   |         -2   |        -2   |    nan   |   -65.1 |
| GBPJPY |                  53.4 |      -93.9 |        -93.9 |       -93.9 |    nan   |    48.4 |
| GBPNZD |                   7.8 |       89   |        130   |       102.3 |    nan   |  -154.8 |
| GBPUSD |                  83.3 |      -91.2 |        -91.2 |       -91.2 |    -30.5 |    70.9 |
| NZDCAD |                  30.7 |       21.2 |         27.7 |        17.5 |     27.7 |   -88.6 |
| NZDCHF |                   0   |       15.2 |         15.2 |        30.3 |    nan   |   -57   |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |   -35.9 |
| NZDUSD |                  52.6 |      -23   |        -23   |       -23   |    -23   |    -4.9 |
| USDCAD |                 nan   |        5.9 |          5.9 |        15.9 |     -9.8 |  -152.7 |
| USDCHF |                  43.7 |      -40.9 |        -40.9 |       -40.9 |     -8.2 |    94.8 |
| USDJPY |                  -5.3 |      nan   |        nan   |       nan   |    nan   |    48.5 |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |   WEEKEND |
|:--------------------|-------:|-------:|---------:|-------:|----------:|
| ASIA_BREAKOUT_30_45 |      0 |      7 |       10 |     22 |         0 |
| REVERSAL            |      0 |      0 |        0 |     55 |         3 |
| REV_NOROLL          |      0 |      0 |        0 |     55 |         3 |
| REV_SMART           |      8 |      1 |        0 |     46 |         4 |
| REV_Z2              |      0 |      0 |        0 |     20 |         1 |
| TREND               |      0 |      0 |        0 |      0 |        28 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |   TREND |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|--------:|
| 2026-12 |                   166 |     -236.3 |       -236.3 |      -226.3 |   -137.5 |   154.6 |

## Open 4h positions: 49
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)