The following table lists the XMILE and Stella functions that are currently supported by SDEverywhere.
(If you are a Vensim user, refer to the [[Supported Vensim Functions]] page.)

Notes:
* This comprises the full [list of Stella built-in functions](https://iseesystems.com/resources/help/v4/default.htm#08-Reference/07-Builtins/Overview_Builtins.htm%3FTocPath%3DReference%7CBuiltins%2520and%2520Operators%7C_____0) that can be found in the Stella help documentation.
* The list of Stella built-in functions is a superset of the [list of XMILE built-in functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926071) found in the XMILE specification.
* The "C" column shows which functions are supported when C is the code generation target.
* The "JS" column shows which functions are supported when JavaScript is the code generation target.
* If you have a model that uses a function that is not currently supported, contributions are welcome!  Consult with the maintainers on the SDEverywhere [discussion board](https://github.com/climateinteractive/SDEverywhere/discussions) for assistance.
* Refer to the [[Sample Models]] page for more details on sample models included in this repository that are used to validate SDEverywhere's handling of these functions.

| Function        | C   | JS  | Notes |
| --------------- | --- | --- | ----- |
| ***XMILE [Mathematical Functions](https://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926072) (section 3.5.1)*** | | | |
| ABS             | :white_check_mark: | :white_check_mark: |       |
| ARCCOS          | :white_check_mark: | :white_check_mark: |       |
| ARCSIN          | :white_check_mark: | :white_check_mark: |       |
| ARCTAN          | :white_check_mark: | :white_check_mark: |       |
| COS             | :white_check_mark: | :white_check_mark: |       |
| EXP             | :white_check_mark: | :white_check_mark: |       |
| INF             | :x: | :x: |       |
| INT             | :white_check_mark: | :white_check_mark: |       |
| LN              | :white_check_mark: | :white_check_mark: |       |
| LOG10           | :x: | :x: |       |
| MAX             | :white_check_mark: | :white_check_mark: |       |
| MIN             | :white_check_mark: | :white_check_mark: |       |
| PI              | :x: | :x: |       |
| SIN             | :white_check_mark: | :white_check_mark: |       |
| SQRT            | :white_check_mark: | :white_check_mark: |       |
| TAN             | :white_check_mark: | :white_check_mark: |       |
| |
| ***XMILE [Statistical Functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926073) (section 3.5.2)*** | | | |
| EXPRND          | :x: | :x: |       |
| LOGNORMAL       | :x: | :x: |       |
| NORMAL          | :x: | :x: |       |
| POISSON         | :x: | :x: |       |
| RANDOM          | :x: | :x: |       |
| |
| ***XMILE [Delay Functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926074) (section 3.5.3)*** | | | |
| DELAY           | :white_check_mark: | :white_check_mark: |       |
| DELAY1          | :white_check_mark: | :white_check_mark: |       |
| DELAY3          | :white_check_mark: | :white_check_mark: |       |
| DELAYN          | :x: | :x: |       |
| FORCST          | :x: | :x: |       |
| SMTH1           | :white_check_mark: | :white_check_mark: |       |
| SMTH3           | :white_check_mark: | :white_check_mark: |       |
| SMTHN           | :x: | :x: |       |
| TREND           | :white_check_mark: | :white_check_mark: |       |
| |
| ***XMILE [Test Input Functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926075) (section 3.5.4)*** | | | |
| PULSE           | :x: | :x: |       |
| RAMP            | :white_check_mark: | :white_check_mark: |       |
| STEP            | :white_check_mark: | :white_check_mark: |       |
| |
| ***XMILE [Time Functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926076) (section 3.5.5)*** | | | |
| DT              | :white_check_mark: | :white_check_mark: |       |
| STARTTIME       | :white_check_mark: | :white_check_mark: |       |
| STOPTIME        | :white_check_mark: | :white_check_mark: |       |
| TIME            | :white_check_mark: | :white_check_mark: |       |
| |
| ***XMILE [Miscellaneous Functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926077) (section 3.5.6)*** | | | |
| IF THEN ELSE    | :white_check_mark: | :white_check_mark: |       |
| INIT            | :white_check_mark: | :white_check_mark: |       |
| PREVIOUS        | :x: | :x: |       |
| SELF            | :x: | :x: |       |
| |
| ***XMILE [Array Functions](http://docs.oasis-open.org/xmile/xmile/v1.0/os/xmile-v1.0-os.html#_Toc439926082) (section 3.7.1.3)*** | | | |
| MAX(array)      | :x: | :x: |       |
| MEAN(array)     | :x: | :x: |       |
| MIN(array)      | :x: | :x: |       |
| RANK(array)     | :x: | :x: |       |
| SIZE(array)     | :white_check_mark: | :white_check_mark: |       |
| STDDEV(array)   | :x: | :x: |       |
| SUM(array)      | :white_check_mark: | :white_check_mark: |       |
| |
| ***Stella [Built-in Functions](https://iseesystems.com/resources/help/v1-2/Content/08-Reference/07-Builtins/Overview_Builtins.htm)*** | | | |
| AGECOUNT        | :x: | :x: |       |
| ALLOCATE        | :x: | :x: |       |
| ATTRCOUNT       | :x: | :x: |       |
| ATTRMAX         | :x: | :x: |       |
| ATTRMEAN        | :x: | :x: |       |
| ATTRMIN         | :x: | :x: |       |
| ATTRSTDDEV      | :x: | :x: |       |
| BETA            | :x: | :x: |       |
| BINOMIAL        | :x: | :x: |       |
| CAPACITY        | :x: | :x: |       |
| CGROWTH         | :x: | :x: |       |
| CLOCKTIME       | :x: | :x: |       |
| COMBINATIONS    | :x: | :x: |       |
| COSWAVE         | :x: | :x: |       |
| COUNTER         | :x: | :x: |       |
| CTFLOW          | :x: | :x: |       |
| CTMAX           | :x: | :x: |       |
| CTMEAN          | :x: | :x: |       |
| CTMIN           | :x: | :x: |       |
| CTSTDDEV        | :x: | :x: |       |
| CYCLETIME       | :x: | :x: |       |
| DERIVN          | :x: | :x: |       |
| ENDVAL          | :x: | :x: |       |
| EXPBOUND        | :x: | :x: |       |
| FACTORIAL       | :x: | :x: |       |
| FV              | :x: | :x: |       |
| GAMMA           | :x: | :x: |       |
| GAMMALN         | :x: | :x: |       |
| GEOMETRIC       | :x: | :x: |       |
| HISTORY         | :x: | :x: |       |
| INTERPOLATE     | :x: | :x: |       |
| INVNORM         | :x: | :x: |       |
| ISNAN           | :x: | :x: |       |
| LOGISTIC        | :x: | :x: |       |
| LOGISTICBOUNT   | :x: | :x: |       |
| LOOKUP          | :white_check_mark: | :white_check_mark: |       |
| LOOKUPAREA      | :x: | :x: |       |
| LOOKUPINV       | :white_check_mark: | :white_check_mark: |       |
| LOOKUPMAX       | :x: | :x: |       |
| LOOKUPMEAN      | :x: | :x: |       |
| LOOKUPMIN       | :x: | :x: |       |
| LOOKUPRANDOM    | :x: | :x: |       |
| MATRIXINVERT    | :x: | :x: |       |
| MAXSOFT         | :x: | :x: |       |
| MEAN            | :x: | :x: |       |
| MINSOFT         | :x: | :x: |       |
| MLPANN          | :x: | :x: |       |
| MONTECARLO      | :x: | :x: |       |
| NAN             | :x: | :x: |       |
| NEGBINOMIAL     | :x: | :x: |       |
| NORMALCDF       | :x: | :x: |       |
| NORMALPINK      | :x: | :x: |       |
| NPV             | :white_check_mark: | :white_check_mark: |       |
| OSTATE          | :x: | :x: |       |
| PARETO          | :x: | :x: |       |
| PATHSCORE       | :x: | :x: |       |
| PERCENT         | :x: | :x: |       |
| PERCENTILE      | :x: | :x: |       |
| PERMUTATIONS    | :x: | :x: |       |
| PMT             | :x: | :x: |       |
| PROCTIME        | :x: | :x: |       |
| PROD            | :x: | :x: |       |
| PV              | :x: | :x: |       |
| REWORK          | :x: | :x: |       |
| ROOTN           | :x: | :x: |       |
| ROUND           | :x: | :x: |       |
| RUNCOUNT        | :x: | :x: |       |
| RUNCUM          | :x: | :x: |       |
| RUNMAX          | :x: | :x: |       |
| RUNMEAN         | :x: | :x: |       |
| RUNMIN          | :x: | :x: |       |
| SENSIRUNCOUNT   | :x: | :x: |       |
| SHORTESTPATH    | :x: | :x: |       |
| SINWAVE         | :x: | :x: |       |
| SOFTWAREVERSION | :x: | :x: |       |
| SYSTEMCHANGE    | :x: | :x: |       |
| THROUGHPUT      | :x: | :x: |       |
| TRAVERSALCOST   | :x: | :x: |       |
| TRIANGULAR      | :x: | :x: |       |
| UNIFORM         | :x: | :x: |       |
| WEIBULL         | :x: | :x: |       |
