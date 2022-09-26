# General Relativity
## Class: Metric
```python
general_relativity.Metric(matrix, t, x, y=None, z=None)
```

### parameter

`matrix : numpy array (n x n)`

array containing the elements of the covariant metric tensor

`t, x, y, z : sympy symbols`

spacetime coordinates

### self parameter
`self.dim`

dimension of spacetime

`self.matrix`

numpy-array containing elements of the metric tensor

`self.metric`

sympy-matrix of the metric tensor

`self.metrictensor`

metric tensor in sympy's tensor-like format

`self.g`

determinant of the metric tensor

`self.inv_metric`

inverse metric as sympy-matrix

`self.inv_metrictensor`

inverse metric in sympy's tensor-like format

`self.t`

time coordinate

`self.x`

first space coordinate

`self.y`

second space coordinate

`self.z`

third space coordinate

`self.coords`

list containing all not-none spacetime coordinates -> length of this list is `self.dim`

### methods
```python
self.diff_metric(i, j, k)
```
Calculates the derivative of the component [i, j] of the metric tensor with respect to the k-th spacetime coordinate

***parameter***

`i, j : int`

indices of the specified element of the metric

`k : int`

index of the spacetime coordinate to take the derivative

***return***

`deriv : sympy function`

derivative of the element

```python
self.christoffel_symbols(retC=True, simplify=True)
```
Calculates all Christoffel symbols of second kind

***parameter***
`retC : bool`

if True the list of Christoffel symbols will be returned

`simplify : bool`
if True the sympy.simplify method is used

***return***

`all_symbols : list`

if `retC=True` a list containing all Christoffel symbols will be returned such that `all_symbols[k][i, j]` equals Gamma^k_{ij}


***new self parameter***

`self.c0, self.c1, self.c2, self.c3 : sympy matrix`

Christoffel symbols Gamma^0_{ij}, Gamma^1_{ij}, Gamma^2_{ij} and Gamma^3_{ij} depending on `self.dim`

`self.cs : list`

list containing all Christoffel symbols

```python
self.ricci_tensor(retR=True, simplify=True)
```
Calculates the components of the Ricci tensor

***parameter***

`retR : bool`

if True the Ricci tensor will be returned

`simplify : bool`

if True the sympy.simplify method is used

***return***

`riccitensor : sympy matric`
if `retR=True` the Ricci tensor will be returned

***new self parameter***

`self.riccitensor`

Ricci tensor in sympy-matrix format

```python
self.ricci_scalar(retR=True, simplify=True)
```
Calculates the Ricci scalar

***parameter***

`retR : bool`
aaaaa
if True the Ricci scalar is returned

`simplify : bool`

if True the sympy.simplify method is used

***return***

`ricciscalar`

if `retR=True` the Ricci scalar is returned

***new self parameter***

`self.ricciscalar`

Ricci scalar

```python
self.covariant_partial(retC=True)
```
A general co-/contravariant partial has the form

partial = a*partial_0 + b*partial_1 + c*partial_2 + d*partial_3

E.g., trivially, partial_0=partial_0, meaning a=1 and b=c=d=0. This simplification is not true for a general partial derivative with contravariant index, partial^mu. Thats why the format of the partial is in this case maybe unnecessary difficult. The extra work will pay off in the next function.

***format***
```python
[partial] = [
		[1, 0, 0, 0],      <- mu=0
		[0, 1, 0, 0],      <- mu=1
		[0, 0, 1, 0],      <- mu=2
		[0, 0, 0, 1]       <- mu=3
]
		 ^  ^  ^  ^
                 |  |  |  |
	         a  b  c  d
```

***parameter***

`retC : bool`

if True the function will return the covariant partial

***return***

`covariantpartial : sympy matrix`

if `retC=true` the covariant partial is returned

***new self parameter***

`self.covariantpartial`

Covariant partial if `retC=True`

```python
self.contravariant_partial(retC=True)
```
Calculates partial^mu. The format is the same as in `self.covariant_partial`

***parameter***

`retC : bool`

if True the contravariant partial is returned

***return***

`contravariantpartial : sympy matrix`

Contravariant partial if `retC=True`

## Class: MinkowskiMetric
```python
general_relativity.MinkowskiMetric(Metric)
```
Initializes the 4-dim Minkowski metric with the sign convention (+,-,-,-).

## Class: SchwarzschildMetric
```python
general_relativity.SchwarzschildMetric(Metric)
```
Initializes the Schwarzschild metric:

ds^2 = (1-Rs/r) dt^2 - (1-Rs/r)^{-1} dr^2 - r^2 * (dtheta^2 + sin^2(theta) dphi^2)

## Class: FRWMetric
```python
general_relativity.FRWMetric(Metric)
```
Initializes the Friedmann-Robertson-Walker metric:

ds^2 = dt^2 - a^2(t) * [ dr^2/(1-kr^2) + r^2 dtheta^2 + r^2 sin^2(theta) dphi^2 ]

# Quantum Field Theory

## Class: Field
```python
quantum_field_theory.Field(field, x, y=None, z=None, t=None)
```
Initializes a general field attaching coordinates to a sympy variable

### parameter
`field : sympy function`

sympy function depending on spacetime coordinates

`x, y, z, t : sympy symbols`

spacetime coordinates

### self parameter
`self.field : sympy function`

sympy function depending on spacetime coordinates

`self.t, self.x, self.y, self.z : sympy symbols`

spacetime coordinates

`self.coords : list`

list of all not-none spacetime coordinates

`self.dim : int`

dimension of spacetime

## Class: RealScalarField4D
```python
quantum_field_theory.RealScalarField4D(Field, name, m=sy.symbols("m", real=True), metric=MinkowskiMetric())
```

### parameter

`name : string`

name of the field

`m : sympy symbol`

symbol for the mass term. Can also be set to zero.

`metric : spacetime metric from general_relativity.Metric()`

specified metric of spacetime

### self parameter

`self.m : sympy symbol`

mass

`self.fieldtype : string`

field type

`self.metric : Metric`

spacetime metric. default: MinkowskiMetric

`self.name : string`

name of the field

### methods

```python
self.gr_dalembert_operator(retG=True, simplify=True, latex=False)
```
Calculates the d'Alembert operator acting on the field, Nabla_mu*Nabla^mu*field, for a given metric.

***parameter***

`retG : bool`

if True the result is returned

`simplify : bool`

if True the sympy.simplify method is used

`latex : bool`

if True the result will be printed in latex format

***return***

if `retG=True` the d'alembert operator acting on the field is returned

***new self parameter***

`self.dalembert`

d'alembert

```python
self.klein_gordon(retK=True, simplify=True, latex=False)
```
Calculates the minimal coupled Klein-Gordon equation for a given metric. The result should be read as: 0 = console-print

***parameter***

`retK : bool`

if True the result is returned

`simplify : bool`

if True the sympy.simplify method is used

`latex : bool`

if True the result will be printed in latex format

***return***

if `retK=True` the d'alembert operator acting on the field is returned

***new self parameter***

`self.kleingordon`

Klein-Gordon equation