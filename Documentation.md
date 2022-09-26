# General Relativity
## Class: Metric
```python
general_relativity.Metric(matrix, t, x, y=None, z=None)
```

**variables**

`matrix : numpy array (n x n)`

array containing the elements of the covariant metric tensor

`t, x, y, z : sympy symbols`

spacetime coordinates

***

**self variables**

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
