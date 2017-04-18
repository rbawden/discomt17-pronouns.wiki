# Baseline systems (KenLM)

## en-de


## de-en



## en-fr

Confusion matrix:

              ce  elle  elles   il   ils  cela    on  OTHER <-- classified as
          +------------------------------------------------+ -SUM-
      ce  |   57     0     0     7     0     1     0     7 |    72
    elle  |    3    12     0     6     0     2     0     2 |    25
    elles |    5     3     0     8     0     2     1     6 |    25
      il  |    6     2     0    43     0     3     5     3 |    62
     ils  |    9     6     0    27     0     1    10    19 |    72
    cela  |    2     2     0     6     0    13     1    11 |    35
      on  |    0     0     0     2     0     0     5     2 |     9
    OTHER |   18     3     0     4     0     0     1   119 |   145
          +------------------------------------------------+
      -SUM-   100    28     0   103     0    22    23   169 

Accuracy (calculated for the above confusion matrix) = 249/445 = 55.96%

    Results for the individual labels:
         ce  :    P =    57/  100 =  57.00%     R =    57/   72 =  79.17%     F1 =  66.28%
       elle  :    P =    12/   28 =  42.86%     R =    12/   25 =  48.00%     F1 =  45.28%
       elles :    P =     0/    0 =   0.00%     R =     0/   25 =   0.00%     F1 =   0.00%
         il  :    P =    43/  103 =  41.75%     R =    43/   62 =  69.35%     F1 =  52.12%
        ils  :    P =     0/    0 =   0.00%     R =     0/   72 =   0.00%     F1 =   0.00%
       cela  :    P =    13/   22 =  59.09%     R =    13/   35 =  37.14%     F1 =  45.61%
         on  :    P =     5/   23 =  21.74%     R =     5/    9 =  55.56%     F1 =  31.25%
       OTHER :    P =   119/  169 =  70.41%     R =   119/  145 =  82.07%     F1 =  75.80%

Micro-averaged result:
P =   249/  445 =  55.96%     R =   249/  445 =  55.96%     F1 =  55.96%

MACRO-averaged result:
P =  36.61%	R =  46.41%	F1 =  39.54%



<<< II. OFFICIAL SCORE >>>

MACRO-averaged R:  46.41%


## es-en