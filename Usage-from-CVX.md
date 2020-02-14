## <span id="dnn_ctr845_dnnTITLE_titleLabel" class="c_title_FireBrick">What is CVX?</span>

[CVX](http://www.cvxr.com/cvx/) (developed and maintained by [CVX
Research, Inc](http://www.cvxr.com/).) is a parser in MATLAB® for
disciplined convex programming. It allows you to express convex
optimization problems in an intuitive way. The description language is
very similar to what you would write in math, which makes it much easier
to quickly model problems than with the native ECOS interface. CVX will
parse the description for you, check convexity, and if you have
described a valid convex problem that CVX supports, it will transform
the problem data into the appropriate canonical format of the underlying
solver, and call it to numerically compute the solution to the problem.

DISCLAIMER: Not all of CVX's atoms are SOCP-representable. Some of the
atoms implemented in CVX require the use of SDP cones. Some atoms that
could be implemented with a second-order cone are instead implemented as
SDPs, but these are automatically converted to SOC cones. See [Issue
\#8](https://github.com/embotech/ecos/issues/8) for more information.


## Installing ECOS for use with CVX

Make sure you have a recent version of CVX installed in MATLAB®. Once
CVX is installed, add your ECOS directory to your MATLAB® install path
as described [here](http://176.10.116.53:8080/ECOS/Install) and then run

```
cvx_setup
```

This will automatically detect ECOS and add it to CVX's list of known
solvers.

## <span id="dnn_ctr824_dnnTITLE_titleLabel" class="c_title_FireBrick">Example - Random Instance</span>

Consider the following convex optimization model:


![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%5Ctext%7Bminimize%7D%20%26%20%7B%5C%7C%20Ax%20-%20b%5C%7C_%7B2%7D%7D%20%5C%5C%0A%5Ctext%7Bsubject%5C%20to%7D%20%26%20%7BCx%20%3D%20d%7D%20%5C%5C%0A%20%26%20%7B%5C%7C%20x%5C%7C_%7B%5Cinfty%7D%20%5Cleq%20e%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
\\text{minimize} & {\\| Ax - b\\|_{2}} \\\\
\\text{subject\\ to} & {Cx = d} \\\\
 & {\\| x\\|_{\\infty} \\leq e} \\\\
\\end{matrix}")  


The following code generates and solves a random instance of this model
using ECOS as a solver:

```
m = 20; n = 10; p = 4;  
  
A = randn(m,n); b = randn(m,1);  
C = randn(p,n); d = randn(p,1); e = rand;  
  
cvx_begin  
  
cvx_solver ecos % Set ECOS as the solver</span>  
variable x(n)
  
minimize( norm( A * x - b, 2 ) )  
subject to
    C * x == d  
    norm( x, Inf ) <= e  
cvx_end
```


<span style="text-align: right; font-size: 10px;">This example is
available from the [CVX Research Inc.](http://cvxr.com/cvx/)</span>


## <span id="dnn_ctr827_dnnTITLE_titleLabel" class="c_title_FireBrick">Example - Sparse Reconstruction</span>


Consider the following optimization problem

![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%5Ctext%7Bminimize%7D%20%26%20%7B%5C%7C%20x%5C%7C_%7B1%7D%7D%20%5C%5C%0A%5Ctext%7Bsubject%5C%20to%7D%20%26%20%7B%5C%7C%20Ax%20-%20y%5C%7C_%7B2%7D%20%5Cleq%20%5Cvarepsilon%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
\\text{minimize} & {\\| x\\|_{1}} \\\\
\\text{subject\\ to} & {\\| Ax - y\\|_{2} \\leq \\varepsilon} \\\\
\\end{matrix}")  

  

where ![](https://latex.codecogs.com/png.latex?y "y") is a measurement of the signal ![](https://latex.codecogs.com/png.latex?Ax "Ax").
Solving this optimization problem, the vector
![](https://latex.codecogs.com/png.latex?x "x") is reconstructed as a sparse vector, depending on the accuracy requirement 
![](https://latex.codecogs.com/png.latex?%5Cepsilon "\\epsilon"). 


```
m = 50; n = 1000;  
  
A = randn(m,n);  
y = randn(m,1);  
e = .001;  
  
cvx_begin  
  
cvx_solver ecos  % Set ECOS as the solver
variable x(n)
  
minimize( norm( x, 1 ) )  
subject to
  norm( A*x-y, 2 ) <= e  
  
cvx_end  
fprintf('x reconstructed with %4.2f%% non-zero entries.\n', nnz(abs(x)>=1e-8)/length(x)*100);
