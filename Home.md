# Welcome to the phypy wiki!
Detailed information about phypy as well as a documentation can be found here.

## Features
Note that this is only a list of the available features and not a documentation. For examples, see below.
Note furthermore, that calculations can be done symbolically with the help of sympy.
### General Relativity
The chosen sign convention is (+---).
Given the covariant metric tensor the following objects can be calculated automatically.
- contravariant metric tensor
- determinant of the covariant metric tensor
- Christoffel symbols
- Ricci tensor
- Ricci scalar
- co- and contravariant partial derivative (partial_mu / partial^mu)

Predefined objects:
- Minkowski metric
- Schwarzschild metric
- Friedmann-Robertson-Walker metric
### Quantum Field Theory
If no metric is specified the Minkowski metric is assumed.
- Minimal coupled Klein-Gordon equation in the background of a given GR metric
- Wick contractions