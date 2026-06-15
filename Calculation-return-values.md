The following calculation keys can be defined when in an object's `calculate` return table:
- `eq_mult, Eqmult_mod`
  - Sets Mult to a value
- `eq_chips, Eqchips_mod`
  - Sets Chips to a value
- `xlog_mult`
  - Multiplies Mult by log(Mult), where the base is a specified value
- `xlog_chips`
  - Multiplies Chips by log(Chips), where the base is a specified value
- `plus_asc, plusasc_mod, asc, asc_mod`
  - Adds a value to the current Ascension Power
- `x_asc`
  - Multiplies a value to the current Ascension Power
- `exp_asc, exp_asc_mod`
  - Raises the current Ascension Power to the power of a value
- `hyper_asc, hyper_asc_mod, hyperasc, hyperasc_mod`
  - Raises the current Ascension Power to the hyperpower of a value, which is of the form `{arrows, value}`, where `arrows` and `value` are both numbers

*(All added by Entropy)*