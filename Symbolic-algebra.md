Related to work on issue [#64](/eth-cscs/nestmc-proto/issues/64), how can we well represent symbolic descriptions of ODEs as described by NMODL `DERIVATIVE` or `KINETIC` blocks, or by our as yet hypothetical alternative mechanism description language?

Symbolic manipulation tasks:
* identification of a system of ODEs as being linear or diagonal;
* determination of null-space of linear ODE system (or more generally, null-space with respect to monomials in a polynomial ODE system; relevant to kinetic schemes);
* reduction of a consistent over-determined linear (or polynomial) ODE system, or at least perform symbolic substitution;
* polynomial expansion and simplification;
* constant folding.

We need to be able to translate our AST descriptions of an NMODL-specified state evolution into this symbolic representation, apply the above tests and manipulations, and then translate this into code for evaluation within the context of some choice of integrator.

## Third party packages

### GPL-licensed packages

These seem to constitute the majority: [GiNaC](www.ginac.de), [CoCoA](http://cocoa.dima.unige.it/), [Giac](http://www-fourier.ujf-grenoble.fr/~parisse/giac.html), [Maxima](http://maxima.sourceforge.net/), [SymbolicC++](http://issc.uj.ac.za/symbolic/symbolic.html). Due to licensing, we have to exclude them.

### LGPL-licensed packages

[YaCaS](http://www.yacas.org) is licensed under LGPL 2.1. From 1.6.0, Yacas builds a C++ library `libyacas.a` that provides the back end for its GUI and console drivers, but API documentation is scarce.

### BSD-licensed packages

* [Axiom](http://axiom-developer.org) has a modified BSD license (refer to the [`readme` on GitHub](https://github.com/daly/axiom)). It's very large, and has a long history. Embedding/linking would have to done via [Embedded Common Lisp (ECL)](https://common-lisp.net/project/ecl/), or via communication with an external process.
* [FriCAS](https://sourceforge.net/projects/fricas/) is an actively maintained fork of Axiom, and also appears to be under a [modified BSD license](https://sourceforge.net/p/fricas/code/HEAD/tree/releases/1.3.0/license/LICENSE.AXIOM). Same caveats apply.
* [Reduce](http://www.reduce-algebra.com/) also has a [modified BSD license](http://www.reduce-algebra.com/license.htm); it can run under Codemist Standard Lisp (included in the distribution) which apparently is suitable for linking with C.

### MIT-licensed packages

* [Symengine](https://github.com/symengine/symengine) (note the use a reference-counted pointer implementation from Trilinos which is under the BSD license). It is native C++, but API documentation is very scant. Fairly large distribution at circa 120k lines, 75k in library proper.

## Roll our own

This is definitely a possibility: our demands of a symbolic algebra system are fairly simple.


