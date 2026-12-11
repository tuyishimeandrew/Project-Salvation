# Project Salvation - FX paper trading

Start: 2026-12-07 UTC | updated: 2026-12-11 18:14 UTC
All figures NET of costs (pips). CORE = researched pairs; EXTENDED = added pairs with assumed costs.
Full decision log: logs/last_run.txt, logs/run_log_YYYY-MM.txt, logs/decisions.csv

## CORE - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |     RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-------:|----------------:|------------------:|-------------:|
| REVERSAL                  |        9 |         22.2 |          42.25 |          -30.08 |   1.4  |            0.4  |            -14    |       -126   |
| REV_Z2                    |        6 |          0   |         nan    |          -20.92 | nan    |            0    |            -20.92 |       -125.5 |
| REV_SMART                 |        9 |         22.2 |          35.95 |          -26.85 |   1.34 |            0.38 |            -12.9  |       -116.1 |
| REV_NOROLL                |        9 |         22.2 |          42.25 |          -30.08 |   1.4  |            0.4  |            -14    |       -126   |
| ASIA_BREAKOUT_30_45       |        5 |         80   |          35.45 |          -15.5  |   2.29 |            9.15 |             25.26 |        126.3 |
| BASELINE 50/50 (weighted) |        9 |         22.2 |          21.12 |          -15.04 |   1.4  |            0.4  |             -7    |        -63   |

## CORE - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |   -136.4 |
| REV_Z2              |   -132.5 |
| REV_SMART           |   -126.5 |
| REV_NOROLL          |   -136.4 |
| ASIA_BREAKOUT_30_45 |    120.9 |

## EXTENDED - by sleeve

| sleeve                    |   trades |   win_rate_% |   avg_win_pips |   avg_loss_pips |   RR |   profit_factor |   expectancy_pips |   total_pips |
|:--------------------------|---------:|-------------:|---------------:|----------------:|-----:|----------------:|------------------:|-------------:|
| REVERSAL                  |       32 |         53.1 |          34.45 |          -18.55 | 1.86 |            2.1  |              9.6  |        307.3 |
| REV_Z2                    |       12 |         58.3 |          20.11 |          -10.86 | 1.85 |            2.59 |              7.21 |         86.5 |
| REV_SMART                 |       32 |         50   |          31.51 |          -19.32 | 1.63 |            1.63 |              6.09 |        195   |
| REV_NOROLL                |       32 |         56.2 |          40.82 |          -18.26 | 2.24 |            2.87 |             14.97 |        479.1 |
| ASIA_BREAKOUT_30_45       |       20 |         65   |          24.82 |          -13.13 | 1.89 |            3.51 |             11.54 |        230.8 |
| BASELINE 50/50 (weighted) |       32 |         53.1 |          17.22 |           -9.28 | 1.86 |            2.1  |              4.8  |        153.6 |

## EXTENDED - total net pips at 2x costs

| sleeve              |   net_2x |
|:--------------------|---------:|
| REVERSAL            |    233.3 |
| REV_Z2              |     60.5 |
| REV_SMART           |    121   |
| REV_NOROLL          |    405.1 |
| ASIA_BREAKOUT_30_45 |    190.6 |

## Total net pips by pair

| pair   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |
|:-------|----------------------:|-----------:|-------------:|------------:|---------:|
| AUDCAD |                 nan   |       34.3 |         34.3 |        34.3 |    nan   |
| AUDJPY |                 nan   |        8.8 |         72.4 |         8.8 |     29.3 |
| AUDNZD |                 nan   |       -6.2 |         -6.2 |        -6.2 |     -6.2 |
| AUDUSD |                 -14.1 |      -40.5 |        -40.5 |       -40.5 |    -40.5 |
| CADCHF |                 nan   |       46.9 |         46.9 |        50.2 |    nan   |
| CADJPY |                 -32   |      nan   |        nan   |       nan   |    nan   |
| CHFJPY |                  35.2 |      240.2 |        282.8 |        99.9 |    -30.8 |
| EURAUD |                 nan   |      -20.1 |        -20.1 |       -20.1 |    nan   |
| EURCAD |                   0.9 |       29.9 |         39.7 |        29.9 |     17.1 |
| EURCHF |                   8.1 |       -9.1 |        -11.6 |        -9.1 |    nan   |
| EURGBP |                  -1.1 |        5   |         15.8 |         5   |      5   |
| EURJPY |                  32.6 |      -46.1 |        -46.1 |       -46.1 |     24.2 |
| EURNZD |                 -10.1 |       24.6 |         24.6 |        24.6 |    nan   |
| EURUSD |                  88   |      -14.4 |        -14.4 |       -14.4 |    -13.6 |
| GBPCAD |                 nan   |       24.8 |         24.8 |        24.8 |     17.1 |
| GBPCHF |                 nan   |       -2   |         -2   |        -2   |    nan   |
| GBPJPY |                  42.8 |      -93.9 |        -93.9 |       -93.9 |    nan   |
| GBPNZD |                  41.4 |       89   |        130   |       102.3 |    nan   |
| GBPUSD |                  43.6 |      -30.5 |        -30.5 |       -30.5 |    -30.5 |
| NZDCAD |                  30.7 |       21.2 |         27.7 |        17.5 |     27.7 |
| NZDCHF |                   0   |       15.2 |         15.2 |        30.3 |    nan   |
| NZDJPY |                 nan   |      -55.2 |        -55.2 |       -55.2 |      3.1 |
| NZDUSD |                  52.6 |      -23   |        -23   |       -23   |    -23   |
| USDCAD |                 nan   |       -9.5 |         -9.5 |         0.5 |     -9.8 |
| USDCHF |                  43.7 |       -8.2 |         -8.2 |        -8.2 |     -8.2 |
| USDJPY |                  -5.3 |      nan   |        nan   |       nan   |    nan   |

## Exit reasons

| sleeve              |   MEAN |   STOP |   TARGET |   TIME |
|:--------------------|-------:|-------:|---------:|-------:|
| ASIA_BREAKOUT_30_45 |      0 |      1 |        7 |     17 |
| REVERSAL            |      0 |      0 |        0 |     41 |
| REV_NOROLL          |      0 |      0 |        0 |     41 |
| REV_SMART           |      8 |      1 |        0 |     32 |
| REV_Z2              |      0 |      0 |        0 |     18 |

## Net pips by month (CORE)

| month   |   ASIA_BREAKOUT_30_45 |   REVERSAL |   REV_NOROLL |   REV_SMART |   REV_Z2 |
|:--------|----------------------:|-----------:|-------------:|------------:|---------:|
| 2026-12 |                 126.3 |       -126 |         -126 |      -116.1 |   -125.5 |

## Open 4h positions: 39
(Asia breakout trades are recorded once each day completes, after 15:15 UTC.)