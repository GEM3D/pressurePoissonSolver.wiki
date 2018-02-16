## Mesh characteristics

The mesh used for timing results has the following number of levels, grids and so on.

* Level 2 : 7 grids
* Level 3 : 25 grids
* Level 4 : 33 grids
* Level 5 : 37 grids
* Level 6 : 28 grids
* **Total** number of grids : 130

Check to see that total area adds to 1 :

```
>>> l = np.array([2,3,4,5,6],dtype='d')
>>> n = np.array([7,25,33,37,28])
>>> print("{:20.16f}".format(np.sum(n*4**(-l))))
  1.0000000000000000

```
For timing results, these grids have been subdivided 2 ("Div 2" mesh), 3 ("Div 3 mesh") or 4 ("Div 4" mesh) times.  
The corresponding size of each mesh is 

* Div 2 mesh : 128 x 128
* Div 3 mesh : 256 x 256
* Div 4 mesh : 512 x 512

The resulting degrees of freedom are then given by 

* DOF on the Div 2 mesh : approx. 2.1 million (2129920 = 130*128^2)
* DOF on the Div 3 mesh : approx. 8.5 million (8519680 = 130*256^2)
* DOF on the Div 4 mesh : approx. 34.1 million  (34078720 = 130*512^2)

Check DOF calculations : 
```
>>> print("{:d}".format(128**2*np.sum(n)))
2129920
>>> print("{:d}".format(256**2*np.sum(n)))
8519680
>>> print("{:d}".format(512**2*np.sum(n)))
34078720
```



![4 level mesh](https://github.com/GEM3D/pressurePoissonSolver/blob/develop/domain_decomp/2D-petsc-example/mesh_4levels.png)