* Change SL("some")+1 by SS("some")
* Rename old labels to ph_cycle_*, ph_start_*, ph_incr_*
* Replace PHALCON_INIT_VAR by PHALCON_INIT_VAR when the variable it's initialized for first time, only use PHALCON_INIT_VAR when the variable it's rewritten or it's inside a cycle
* Remove unnecessary PH_SEPARATE to increase performance
* Remove PHALCON_MM_GROW when no variable is allocate (also PHALCON_MM_RESTORE())
* Change Z_TYPE_P(x) == IS_BOOL && !Z_BVAL_P(x) by PHALCON_IS_FALSE(x)
* Change Z_TYPE_P(x) == IS_BOOL && Z_BVAL_P(x) by PHALCON_IS_TRUE(x)