### Ions:
  * Arbor recognizes `na`, `ca` and `k` ions by default. Any new ions used in NMODL need to be added explicitly into Arbor (can be done in the recipe). Simply specifying them in NMODL will not work.
  * Internal concentrations (`Xi`), external concentrations (`Xo`), reversal potentials (`eX`) and currents (`iX`) are not `PARAMETER`, `ASSIGNED` or `CONSTANT`, they don't need to be declared in NMODL at all. Each ion recognized by Arbor will have these parameters and will expose them to NMODL.
  * `READ` and `WRITE` permissions of `Xi`, `Xo`, `eX` and `iX` can be set in NMODL in the `NEURON` block. If a parameter is writable it is automatically readable and doesn't need to be specified as both.
  * If `Xi`, `Xo`, `eX`,`iX` are used in a `PROCEDURE` or `FUNCTION`, they need to be passed as arguments.
  * If `Xi` or `Xo` are _written_ in the NMODL mechanism they need to be declared as `STATE` variables and their initial values have to be set in the mechanism.

### Special variables:
  * Arbor exposes some parameters from the simulation to the NMODL mechanisms. These include `v`, `diam`, `celsius`, `time` in addition to the previously mentioned ion parameters.
  * Special variables should not be `ASSIGNED` or `CONSTANT`, they are `PARAMETER`.
  * `diam` and `celsius` can be set from the simulation side.
  * `v` is a reserved varible name and can be written in NMODL.
  * If Special variables are used in a `PROCEDURE` or `FUNCTION`, they need to be passed as arguments.
  * `dt` is not exposed to NMODL mechanisms.

### Unsupported features:
  * Unit conversion is not supported in Arbor (there is limited support for parsing units, which are just ignored).
  * Unit declaration is not supported (ex: `FARADAY = (faraday)  (10000 coulomb)`). They can be replaced by declaring them and setting their values in `CONSTANT`.
  * `FROM` - `TO` clamping of variables is not supported. The tokens are parsed and ignored. However, `CONSERVE` statements are supported.
  * `TABLE` is not supported, calculations are exact.
  * `derivimplicit` solving method is not supported, use `cnexp` instead.

### General comments:
  * `SOLVE` statements should be the first statement in the `BREAKPOINT` block.
  * The return variable of `FUCNTION`has to always be set. `If` without associated `else` can break that if users are not careful.