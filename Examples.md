# General Relativity
## Example 1: Christoffel symbols of the Schwarzschild metric
```python
metric = SchwarzschildMetric()
metric.christoffel_symbols(retC=False, simplify=True)
print(metric.c0)
```
By setting retC=False the function christoffel_symbols doent return the Christoffel symbols, but assign them to the class.
By simplify=True the sympy.simplify method will be used before assigning the Christoffel symbols to the class.
metric.c0 is the Christoffel symbol Gamma^0_{ij} in a matrix-format.
## Example 2: Define your own metric
```python
t, x, y, z = sy.symbols("t x y z", real=True)
matrix = np.array([
    [t, 0, 0, 0],
    [0, -x, 0, 0],
    [0, 0, -y, 0],
    [0, 0, 0, -z**2]
])
metric = Metric(matrix=matrix, t=t, x=x, y=y, z=z)
metric.ricci_scalar(retR=False, simplify=True)
print(metric.ricciscalar)
```
## Example 3: Ricci scalar of FRW metric
```python
metric = FRWMetric()
ricciscalar = metric.ricci_scalar(retR=True, simplify=True)
print(ricciscalar)
```
## Example 4: Contravariant partial
For a given metric one can determine the contravariant partial derivative. The FRWMetric is used as an example.
```python
metric = FRWMetric()
metric.contravariant_partial(retC=False)
print(metric.contravariantpartial)
```
The output looks like this:
```console
Matrix([[1, 0, 0, 0], [0, (k*r**2 - 1)/a(t)**2, 0, 0], [0, 0, -1/(r**2*a(t)**2), 0], [0, 0, 0, -1/(r**2*a(t)**2*sin(theta)**2)]])
```
Interpretation:

partial^0 = partial_t

partial^1 = (kr^2-1)/(a^2) partial_r

partial^2 = -1/(r^2a^2) partial_theta

partial^3 = -1/(r^2a^2sin^2(theta)) partial_phi

# Quantum Field Theory
## Example 1: Klein-Gordon equation in FRW metric
```python
name = "phi"
phi = RealScalarField4D(name=name, metric=FRWMetric())
kg = phi.klein_gordon(retK=True, simplify=True, latex=False)
print(kg)
```
## Example 2: Wick contractions
Find all Wick contractions of <0|T phi_1 phi_2 phi_3 phi_3|0>.
```python
names = ["phi_1", "phi_2", "phi_3", "phi_3"]
fields = [RealScalarField4D(name=name) for name in names]
WickContraction(fields=fields)
```
The output looks like this:
```console
<0|T[1, 2, 3, 3]|0> =

1 x [[1, 2], [3, 3]] +
2 x [[1, 3], [2, 3]]
```
This should be read as: <0|T phi_1 phi_2 phi_3 phi_3|0> = 1x<0|T phi_1 phi_2|0><0|T phi_3 phi_3|0> + 2x<0|T phi_1 phi_3>
<0|T phi_2 phi_3|0>.