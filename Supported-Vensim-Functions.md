The following table lists the Vensim functions that are currently supported by SDEverywhere.  This is a subset of the full [list of Vensim functions](https://www.vensim.com/documentation/22300.html) that can be found in the Vensim help documentation.

If you have a model that uses a function that is not currently supported, contributions are welcome!  Consult with the maintainers on the SDEverywhere [discussion board](https://github.com/climateinteractive/SDEverywhere/discussions) for assistance.

Refer to the [[Sample Models]] page for more details on sample models included in this repository that are used to validate SDEverywhere's handling of these functions.

| Function | Notes |
| -------- | ----- |
| [ABS](https://www.vensim.com/documentation/fn_abs.html)
| [ACTIVE INITIAL](https://www.vensim.com/documentation/fn_active_initial.html)
| [ALLOCATE AVAILABLE](https://www.vensim.com/documentation/fn_allocate_available.html)
| [ARCCOS](https://www.vensim.com/documentation/fn_arccos.html)
| [ARCSIN](https://www.vensim.com/documentation/fn_arcsin.html)
| [ARCTAN](https://www.vensim.com/documentation/fn_arctan.html)
| [COS](https://www.vensim.com/documentation/fn_cos.html)
| [DELAY1](https://www.vensim.com/documentation/fn_delay1.html)
| [DELAY1I](https://www.vensim.com/documentation/fn_delay1.html)
| [DELAY3](https://www.vensim.com/documentation/fn_delay3.html)
| [DELAY3I](https://www.vensim.com/documentation/fn_delay3.html)
| [DELAY FIXED](https://www.vensim.com/documentation/fn_delay_fixed.html)
| [DEPRECIATE STRAIGHTLINE](https://www.vensim.com/documentation/fn_depreciate_straightline.html) | The `fisc` (fiscal period) argument is [not currently supported](https://github.com/climateinteractive/SDEverywhere/pull/264).
| [ELMCOUNT](https://www.vensim.com/documentation/fn_elmcount.html)
| [EXP](https://www.vensim.com/documentation/fn_exp.html)
| [GAME](https://www.vensim.com/documentation/fn_game.html) | This is currently implemented as a no-op (it returns the input value).<br/>If you would like to help add support for a "game mode" in SDEverywhere, please get in touch.
| [GAMMA LN](https://www.vensim.com/documentation/fn_gamma_ln.html)
| [GET DATA BETWEEN TIMES](https://www.vensim.com/documentation/fn_get_data_between_times.html)
| [GET DIRECT CONSTANTS](https://www.vensim.com/documentation/fn_get_direct_constants.html) | Currently only `csv` files are supported for this function (no `xls[x]` support yet).
| [GET DIRECT DATA](https://www.vensim.com/documentation/fn_get_direct_data.html)
| [GET DIRECT LOOKUPS](https://www.vensim.com/documentation/fn_get_direct_lookups.html)
| [GET DIRECT SUBSCRIPT](https://www.vensim.com/documentation/fn_get_direct_subscript.html) | Currently only `csv` files are supported for this function (no `xls[x]` support yet).
| [IF THEN ELSE](https://www.vensim.com/documentation/fn_if_then_else.html)
| [INITIAL](https://www.vensim.com/documentation/fn_initial.html)
| [INTEG](https://www.vensim.com/documentation/fn_integ.html)
| [INTEGER](https://www.vensim.com/documentation/fn_integer.html)
| [LN](https://www.vensim.com/documentation/fn_ln.html)
| [LOOKUP BACKWARD](https://www.vensim.com/documentation/fn_lookup_backward.html)
| [LOOKUP FORWARD](https://www.vensim.com/documentation/fn_lookup_forward.html)
| [LOOKUP INVERT](https://www.vensim.com/documentation/fn_lookup_invert.html)
| [MAX](https://www.vensim.com/documentation/fn_max.html)
| [MIN](https://www.vensim.com/documentation/fn_min.html)
| [MODULO](https://www.vensim.com/documentation/fn_modulo.html)
| [NPV](https://www.vensim.com/documentation/fn_npv.html)
| [POWER](https://www.vensim.com/documentation/fn_power.html)
| [PULSE](https://www.vensim.com/documentation/fn_pulse.html)
| [PULSE TRAIN](https://www.vensim.com/documentation/fn_pulse_train.html)
| [QUANTUM](https://www.vensim.com/documentation/fn_quantum.html)
| [RAMP](https://www.vensim.com/documentation/fn_ramp.html)
| [SAMPLE IF TRUE](https://www.vensim.com/documentation/fn_sample_if_true.html)
| [SIN](https://www.vensim.com/documentation/fn_sin.html)
| [SMOOTH](https://www.vensim.com/documentation/fn_smooth.html)
| [SMOOTHI](https://www.vensim.com/documentation/fn_smooth.html)
| [SMOOTH3](https://www.vensim.com/documentation/fn_smooth3.html)
| [SMOOTH3I](https://www.vensim.com/documentation/fn_smooth3.html)
| [SQRT](https://www.vensim.com/documentation/fn_sqrt.html)
| [STEP](https://www.vensim.com/documentation/fn_step.html)
| [TAN](https://www.vensim.com/documentation/fn_tan.html)
| [TREND](https://www.vensim.com/documentation/fn_trend.html)
| [VECTOR ELM MAP](https://www.vensim.com/documentation/fn_vector_elm_map.html)
| [VECTOR SELECT](https://www.vensim.com/documentation/fn_vector_select.html) | Currently the only supported `numerical_action` values are 0 (sum) and 3 (max).
| [VECTOR SORT ORDER](https://www.vensim.com/documentation/fn_vector_sort_order.html)
| [VMAX](https://www.vensim.com/documentation/fn_vmax.html)
| [VMIN](https://www.vensim.com/documentation/fn_vmin.html)
| [WITH LOOKUP](https://www.vensim.com/documentation/fn_with_lookup.html)
| [XIDZ](https://www.vensim.com/documentation/fn_xidz.html)
| [ZIDZ](https://www.vensim.com/documentation/fn_zidz.html)
