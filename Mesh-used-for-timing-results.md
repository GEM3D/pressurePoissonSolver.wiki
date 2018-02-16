## Mesh characteristics

* 7 grids at level 2
* 25 grids at level 3
* 33 grids at level 4
* 37 grids at level 5
* 28 grids at level 6

Check : 

```
>>> n = np.arange(2,7).astype('d')
>>> c = np.array([7,25,33,37,28])
>>> print("{:20.16f}".format(np.sum(c*4**(-x))))
  1.0000000000000000
```
Degrees of freedom on each mesh : 

* 




![4 level mesh](https://github.com/GEM3D/pressurePoissonSolver/blob/develop/domain_decomp/2D-petsc-example/mesh_4levels.png)