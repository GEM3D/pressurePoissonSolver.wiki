The discussion focussed on results that were presented on the poster that was put together for Research Computing Days.   

We made several observations about about the runs that Brenton and Scott did :

* The Schur matrix method clearly out-performs the full matrix method for both the HYPRE and AMGX solvers.
* The actual time spent on the patch solves is negligible;  most of the solve time is spent in solving the Schur matrix system.  

* The number of iterations needed for the HYPRE solver remains essentially independent of processor count. 

* The Schur matrix method using NVidias AMGX solver shows the best over-all performance (10-30 time faster than the Schur/hypre approach).  However, there were several issues: 

    * The AMGX solver does not seem to scale very well (even all times were on the order of seconds)
    * We could not do the larger runs on the AMGX solver (not enough memory on the GPUs?)
    * The number of iterations needed to converge grows with processor count

The next step is to run on a larger adaptive mesh.  

Here is a plot and table of the timing results on a "div_3" mesh: 

![Results Table](https://github.com/GEM3D/pressurePoissonSolver/blob/develop/results/poster/results_table.png)

![Results plot](https://github.com/GEM3D/pressurePoissonSolver/blob/develop/results/poster/comparison.png)