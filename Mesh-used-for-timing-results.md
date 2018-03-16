
***
## Mesh characteristics

The mesh used for timing results is a quadtree partition of the unit square, with the number of quadrants at each level given as follows: 

* Level 2 : 7 quadrants
* Level 3 : 25 quadrants
* Level 4 : 33 quadrants
* Level 5 : 37 quadrants
* Level 6 : 28 quadrants
* **Total** number of quadrants : 130

**Check** The total area should sum to 1.

```
>>> l = np.array([2,3,4,5,6],dtype='d')
>>> n = np.array([7,25,33,37,28])
>>> print("{:20.16f}".format(np.sum(n*4**(-l))))
  1.0000000000000000

```

For timing results, three meshes have been created from the partitioned square.  To generate the mesh, we put a uniform Cartesian grid in each quadrant.  To generate meshes used for weak scaling studies, we increase the number of grids in each quadrant while keeping the same basic 130 quadrants.  The level 0 grid is the coarse 130-mesh with 32x32 grids in each quadrant.  A level 1 grid has a 2x2 array of 32x32 grids, a level three mesh has a 4x4 array of 32x32 grids in each coarse quadrant, and so on.   

The following three meshes (labeled "Div 2", "Div 3" and "Div 4" meshes) 
have quadrants with grids given by the following sizes :

* Div 2 mesh : 4x4 array of 32x32 grids in each quadrant  (2080 total quadrants)
* Div 3 mesh : 8x8 array of 32x32  grids in each quadrant (8320 total quadrants)
* Div 4 mesh : 16x16 array of 32x32 grids in each quadrant (33280 total quadrants)

The resulting degrees of freedom for each mesh are give by : 

* DOF on the Div 2 mesh : approx. 2.1 million (16.5 MB) (2129920 = 130*128^2)
* DOF on the Div 3 mesh : approx. 8.5 million (65 MB) (8519680 = 130*256^2)
* DOF on the Div 4 mesh : approx. 34.1 million  (260 MB) (34078720 = 130*512^2)

Check DOF calculations : 
```
>>> 128**2*np.sum(n)
2129920
>>> 256**2*np.sum(n)
8519680
>>> 512**2*np.sum(n)
34078720
```



![4 level mesh](https://github.com/GEM3D/pressurePoissonSolver/blob/develop/domain_decomp/2D-petsc-example/mesh_4levels.png)