The following table lists the Vensim functions that are currently supported by SDEverywhere.
(If you are a Stella user, refer to the [[Supported XMILE and Stella Functions]] page.)

Notes:
* This is a subset of the full [list of Vensim functions](https://www.vensim.com/documentation/22300.html) that can be found in the Vensim help documentation.
* The "C" column shows which functions are supported when C is the code generation target.
* The "JS" column shows which functions are supported when JavaScript is the code generation target.
* If you have a model that uses a function that is not currently supported, contributions are welcome!  Consult with the maintainers on the SDEverywhere [discussion board](https://github.com/climateinteractive/SDEverywhere/discussions) for assistance.
* Refer to the [[Sample Models]] page for more details on sample models included in this repository that are used to validate SDEverywhere's handling of these functions.

| Function | C | JS | Notes |
| -------- | - | -- | ----- |
| [ABS](https://www.vensim.com/documentation/fn_abs.html) | :white_check_mark: | :white_check_mark:
| [ACTIVE INITIAL](https://www.vensim.com/documentation/fn_active_initial.html) | :white_check_mark: | :white_check_mark:
| [ALLOCATE AVAILABLE](https://www.vensim.com/documentation/fn_allocate_available.html) | :white_check_mark: | :x: | See [caveats](https://github.com/climateinteractive/SDEverywhere/issues/100#issuecomment-908599586) for SDEverywhere's implementation of this function.
| [ALLOCATE BY PRIORITY](https://www.vensim.com/documentation/fn_allocate_by_priority.html) | :white_check_mark: | :x:
| [ARCCOS](https://www.vensim.com/documentation/fn_arccos.html) | :white_check_mark: | :white_check_mark:
| [ARCSIN](https://www.vensim.com/documentation/fn_arcsin.html) | :white_check_mark: | :white_check_mark:
| [ARCTAN](https://www.vensim.com/documentation/fn_arctan.html) | :white_check_mark: | :white_check_mark:
| [COS](https://www.vensim.com/documentation/fn_cos.html) | :white_check_mark: | :white_check_mark:
| [DELAY1](https://www.vensim.com/documentation/fn_delay1.html) | :white_check_mark: | :white_check_mark:
| [DELAY1I](https://www.vensim.com/documentation/fn_delay1.html) | :white_check_mark: | :white_check_mark:
| [DELAY3](https://www.vensim.com/documentation/fn_delay3.html) | :white_check_mark: | :white_check_mark:
| [DELAY3I](https://www.vensim.com/documentation/fn_delay3.html) | :white_check_mark: | :white_check_mark:
| [DELAY FIXED](https://www.vensim.com/documentation/fn_delay_fixed.html) | :white_check_mark: | :x:
| [DEMAND AT PRICE](https://www.vensim.com/documentation/fn_demand_at_price.html) | :white_check_mark: | :x: | See [#840](https://github.com/climateinteractive/SDEverywhere/pull/840) for details.
| [DEPRECIATE STRAIGHTLINE](https://www.vensim.com/documentation/fn_depreciate_straightline.html) | :warning: | :x: | The `fisc` (fiscal period) argument is [not currently supported](https://github.com/climateinteractive/SDEverywhere/pull/264).
| [ELMCOUNT](https://www.vensim.com/documentation/fn_elmcount.html) | :white_check_mark: | :white_check_mark:
| [EXP](https://www.vensim.com/documentation/fn_exp.html) | :white_check_mark: | :white_check_mark:
| [FIND MARKET PRICE](https://www.vensim.com/documentation/fn_find_market_price.html) | :white_check_mark: | :x: | See [#840](https://github.com/climateinteractive/SDEverywhere/pull/840) for details.
| [GAME](https://www.vensim.com/documentation/fn_game.html) | :white_check_mark: | :white_check_mark: | Full support for the `GAME` function was added in August 2024.<br>See [#483](https://github.com/climateinteractive/SDEverywhere/issues/483) for more details.
| [GAMMA LN](https://www.vensim.com/documentation/fn_gamma_ln.html) | :white_check_mark: | :x:
| [GET DATA BETWEEN TIMES](https://www.vensim.com/documentation/fn_get_data_between_times.html) | :white_check_mark: | :white_check_mark:
| [GET DIRECT CONSTANTS](https://www.vensim.com/documentation/fn_get_direct_constants.html) | :white_check_mark: | :white_check_mark:
| [GET DIRECT DATA](https://www.vensim.com/documentation/fn_get_direct_data.html) | :white_check_mark: | :white_check_mark:
| [GET DIRECT LOOKUPS](https://www.vensim.com/documentation/fn_get_direct_lookups.html) | :white_check_mark: | :white_check_mark:
| [GET DIRECT SUBSCRIPT](https://www.vensim.com/documentation/fn_get_direct_subscript.html) | :warning: | :warning: | Currently only `csv` files are supported for this function (no `xlsx` support yet).
| [GET XLS CONSTANTS](https://www.vensim.com/documentation/fn_get_direct_constants.html) | :white_check_mark: | :white_check_mark: | This is treated as synonymous with `GET DIRECT CONSTANTS`; see [#402](https://github.com/climateinteractive/SDEverywhere/issues/402).
| [GET XLS DATA](https://www.vensim.com/documentation/fn_get_direct_data.html) | :white_check_mark: | :white_check_mark: | This is treated as synonymous with `GET DIRECT DATA`; see [#402](https://github.com/climateinteractive/SDEverywhere/issues/402).
| [GET XLS LOOKUPS](https://www.vensim.com/documentation/fn_get_direct_lookups.html) | :white_check_mark: | :white_check_mark: | This is treated as synonymous with `GET DIRECT LOOKUPS`; see [#402](https://github.com/climateinteractive/SDEverywhere/issues/402).
| [IF THEN ELSE](https://www.vensim.com/documentation/fn_if_then_else.html) | :white_check_mark: | :white_check_mark:
| [INITIAL](https://www.vensim.com/documentation/fn_initial.html) | :white_check_mark: | :white_check_mark:
| [INTEG](https://www.vensim.com/documentation/fn_integ.html) | :white_check_mark: | :white_check_mark:
| [INTEGER](https://www.vensim.com/documentation/fn_integer.html) | :white_check_mark: | :white_check_mark:
| [INVERT MATRIX](https://vensim.com/documentation/fn_invert_matrix.html) | :white_check_mark: | :white_check_mark:
| [LN](https://www.vensim.com/documentation/fn_ln.html) | :white_check_mark: | :white_check_mark:
| [LOOKUP BACKWARD](https://www.vensim.com/documentation/fn_lookup_backward.html) | :white_check_mark: | :white_check_mark:
| [LOOKUP FORWARD](https://www.vensim.com/documentation/fn_lookup_forward.html) | :white_check_mark: | :white_check_mark:
| [LOOKUP INVERT](https://www.vensim.com/documentation/fn_lookup_invert.html) | :white_check_mark: | :white_check_mark:
| [MAX](https://www.vensim.com/documentation/fn_max.html) | :white_check_mark: | :white_check_mark:
| [MIN](https://www.vensim.com/documentation/fn_min.html) | :white_check_mark: | :white_check_mark:
| [MODULO](https://www.vensim.com/documentation/fn_modulo.html) | :white_check_mark: | :white_check_mark:
| [NPV](https://www.vensim.com/documentation/fn_npv.html) | :white_check_mark: | :white_check_mark:
| [POWER](https://www.vensim.com/documentation/fn_power.html) | :white_check_mark: | :white_check_mark:
| [PULSE](https://www.vensim.com/documentation/fn_pulse.html) | :white_check_mark: | :white_check_mark:
| [PULSE TRAIN](https://www.vensim.com/documentation/fn_pulse_train.html) | :white_check_mark: | :white_check_mark:
| [QUANTUM](https://www.vensim.com/documentation/fn_quantum.html) | :white_check_mark: | :white_check_mark:
| [RAMP](https://www.vensim.com/documentation/fn_ramp.html) | :white_check_mark: | :white_check_mark:
| [SAMPLE IF TRUE](https://www.vensim.com/documentation/fn_sample_if_true.html) | :white_check_mark: | :white_check_mark:
| [SIN](https://www.vensim.com/documentation/fn_sin.html) | :white_check_mark: | :white_check_mark:
| [SMOOTH](https://www.vensim.com/documentation/fn_smooth.html) | :white_check_mark: | :white_check_mark:
| [SMOOTHI](https://www.vensim.com/documentation/fn_smooth.html) | :white_check_mark: | :white_check_mark:
| [SMOOTH3](https://www.vensim.com/documentation/fn_smooth3.html) | :white_check_mark: | :white_check_mark:
| [SMOOTH3I](https://www.vensim.com/documentation/fn_smooth3.html) | :white_check_mark: | :white_check_mark:
| [SQRT](https://www.vensim.com/documentation/fn_sqrt.html) | :white_check_mark: | :white_check_mark:
| [STEP](https://www.vensim.com/documentation/fn_step.html) | :white_check_mark: | :white_check_mark:
| [SUPPLY AT PRICE](https://www.vensim.com/documentation/fn_supply_at_price.html) | :white_check_mark: | :x: | See [#840](https://github.com/climateinteractive/SDEverywhere/pull/840) for details.
| [TAN](https://www.vensim.com/documentation/fn_tan.html) | :white_check_mark: | :white_check_mark:
| [TREND](https://www.vensim.com/documentation/fn_trend.html) | :white_check_mark: | :white_check_mark:
| [VECTOR ELM MAP](https://www.vensim.com/documentation/fn_vector_elm_map.html) | :white_check_mark: | :white_check_mark:
| [VECTOR SELECT](https://www.vensim.com/documentation/fn_vector_select.html) | :warning: | :warning: | Currently the only supported `numerical_action` values are 0 (sum) and 3 (max).
| [VECTOR SORT ORDER](https://www.vensim.com/documentation/fn_vector_sort_order.html) | :white_check_mark: | :white_check_mark:
| [VMAX](https://www.vensim.com/documentation/fn_vmax.html) | :white_check_mark: | :white_check_mark:
| [VMIN](https://www.vensim.com/documentation/fn_vmin.html) | :white_check_mark: | :white_check_mark:
| [WITH LOOKUP](https://www.vensim.com/documentation/fn_with_lookup.html) | :white_check_mark: | :white_check_mark:
| [XIDZ](https://www.vensim.com/documentation/fn_xidz.html) | :white_check_mark: | :white_check_mark:
| [ZIDZ](https://www.vensim.com/documentation/fn_zidz.html) | :white_check_mark: | :white_check_mark:
