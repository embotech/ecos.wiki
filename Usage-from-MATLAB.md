## <span id="dnn_ctr857_dnnTITLE_titleLabel" class="c_title_FireBrick">How to call ECOS from MATLAB</span>

To solve the convex second-order cone problem


![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%7B%5Ctext%7Bminimize%7D%5C%20%5C%20%7D%20%26%20%7Bc%5E%7BT%7Dx%7D%20%5C%5C%0A%7B%5Ctext%7Bsubject%5C%20to%7D%5C%20%5C%20%7D%20%26%20%7BAx%20%3D%20b%7D%20%5C%5C%0A%20%26%20%7BGx%20%5Cpreceq_%7BK%7Dh%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
{\\text{minimize}\\ \\ } & {c^{T}x} \\\\
{\\text{subject\\ to}\\ \\ } & {Ax = b} \\\\
 & {Gx \\preceq_{K}h} \\\\
\\end{matrix}")  

You can directly call ECOS from MATLAB® using its native interface:

\[x,y,info,s,z\] = ecos(c,G,h,dims,A,b,opts)  

It takes the problem data `c,G,h,A,b` and the necessary information on the dimension of the cones that is
given in the struct dims. Note that `A` and `G` have to be given in sparse format. The equality constraints
defined by A and b are optional and can be omitted. The dims structure has the following fields:

  - `dims.l` - scalar, dimension of positive orthant (LP-cone)
    ![](https://latex.codecogs.com/png.latex?R_%7B%2B%7D "R_{+}")</span></span>
  - `dims.q` - vector with dimensions of second order cones
    ![](https://latex.codecogs.com/png.latex?Q%5E%7Bn%7D%20%3D%20%5C%7B%28t%2Cx%29%20%5Cin%20R_%7B%2B%7D%20%5Ctimes%20R%5E%7Bn%20-%201%7D%5C%20%7C%5C%20t%20%5Cgeq%20%5C%7C%20x%5C%7C_%7B2%7D%5C%7D
    "Q^{n} = \\{(t,x) \\in R_{+} \\times R^{n - 1}\\ |\\ t \\geq \\| x\\|_{2}\\}")
  - `dims.e` - scalar, number of exponential cones
    ![](https://latex.codecogs.com/png.latex?K_%7Be%7D%20%3D%20closure%5C%7B%28x%2Cy%2Cz%29%20%5Cin%20R%5E%7B3%7D%5C%20%7C%5C%20exp%28x%2Fz%29%20%5Cleq%20y%2Fz%2Cz%20%3E%200%5C%7D
    "K_{e} = closure\\{(x,y,z) \\in R^{3}\\ |\\ exp(x/z) \\leq y/z,z \> 0\\}") 

The length of `dims.q` determines the number of second order cones. Use the empty matrix `[]` to 
indicate that a cone is not present, for example `dims.q = []` if there are no second-order cones in your
problem instance. Auxiliary settings can be passed to the solver by means of the struct opts, which is 
explained in detail here.

## <span id="dnn_ctr862_dnnTITLE_titleLabel" class="c_title_FireBrick">Return values</span>

After a solve, ECOS returns the following variables:

|  ID   | Description          |
| :---- | -------------------- |
| `x`   | Primal variables     |
| `y`   | Dual variables for equality constraints  |
| `s`   | Slack variables for inequality ![](https://latex.codecogs.com/png.latex?Gx%20%5Cpreceq_%7BK%7Dh%5CLeftrightarrow%20s%20%3D%20h%20-%20Gx "Gx \\preceq_{K}h\\Leftrightarrow s = h - Gx") |
| `z`   | Dual variables associated to ![](https://latex.codecogs.com/png.latex?s%20%5Cin%20K "s \\in K")  |
| `info`| Struct with detailed information on solve status   |


## <span id="dnn_ctr863_dnnTITLE_titleLabel" class="c_title_FireBrick">Information on Solve Status - the "info" Struct</span>

</div>

<div class="FireBrick01_c_menu">

</div>

<div class="FireBrick01_c_help">

</div>

<div class="clear_float">

</div>

</div>

<div class="c_content_style">

<div id="dnn_ctr863_ContentPane" class="FireBrick01_content">

<span id="MATLAB_API_SolveStatus" class="shifted_anchor"></span>

<div id="dnn_ctr863_ModuleContent" class="DNNModuleContent ModDNNHTMLC">

<div id="dnn_ctr863_HtmlModule_lblContent" class="Normal">

The struct info contains the following fields:

<div class="panel panel-default">

| Field      | Description                                                                         |
| ---------- | -------------------------------------------------------------------------------------- |
| exitflag   | Numerical value for status of the solve (details see below)                          |
| infostring | Information for humans on what the exitflag means                                    |
| pcost      | Primal objective value ![](https://latex.codecogs.com/png.latex?c%5E%7BT%7Dx "c^{T}x") |
| dcost      | Dual objective value ![](https://latex.codecogs.com/png.latex?-%20b%5E%7BT%7Dy%20-%20h%5E%7BT%7Dz "- b^{T}y - h^{T}z") |
| pres       | Normalized primal residual ![](https://latex.codecogs.com/png.latex?%5Ctext%7Bmax%7D%5Cleft%28%20%7B%5C%7C%20Ax%20-%20b%5C%7C_%7B2%7D%2F%5Ctext%7Bmax%7D%281%2C%5C%7C%20b%5C%7C_%7B2%7D%29%2C%5C%7C%20Gx%20%2B%20s%20-%20h%5C%7C_%7B2%7D%2F%5Ctext%7Bmax%7D%281%2C%5C%7C%20h%5C%7C_%7B2%7D%29%7D%20%5Cright%29 "\\text{max}\\left( {\\| Ax - b\\|_{2}/\\text{max}(1,\\| b\\|_{2}),\\| Gx + s - h\\|_{2}/\\text{max}(1,\\| h\\|_{2})} \\right)") |
| dres       | Normalized dual residual ![](https://latex.codecogs.com/png.latex?%5C%7C%20A%5E%7BT%7Dy%20%2B%20G%5E%7BT%7Dz%20%2B%20c%5C%7C_%7B2%7D%2F%5Ctext%7Bmax%7D%281%2C%5C%7C%20c%5C%7C_%7B2%7D%29 "\\| A^{T}y + G^{T}z + c\\|_{2}/\\text{max}(1,\\| c\\|_{2})")|
| pinfres    | Primal infeasibility measure ![](https://latex.codecogs.com/png.latex?%5C%7C%20A%5E%7BT%7Dy%20%2B%20G%5E%7BT%7Dz%5C%7C_%7B2%7D%2F%5Ctext%7Bmax%7D%281%2C%5C%7C%20c%5C%7C_%7B2%7D%29 "\\| A^{T}y + G^{T}z\\|_{2}/\\text{max}(1,\\| c\\|_{2})")|
| dinfres    | Dual infeasibility measure ![](https://latex.codecogs.com/png.latex?%5Ctext%7Bmax%7D%5Cleft%28%20%7B%5C%7C%20Ax%5C%7C_%7B2%7D%2F%5Ctext%7Bmax%7D%281%2C%5C%7C%20b%5C%7C_%7B2%7D%29%2C%5C%7C%20Gz%20%2B%20s%5C%7C_%7B2%7D%2F%5Ctext%7Bmax%7D%281%2C%5C%7C%20h%5C%7C_%7B2%7D%29%7D%20%5Cright%29 "\\text{max}\\left( {\\| Ax\\|_{2}/\\text{max}(1,\\| b\\|_{2}),\\| Gz + s\\|_{2}/\\text{max}(1,\\| h\\|_{2})} \\right)") |
| pinf       | Indicates primal infeasibility if ![](https://latex.codecogs.com/png.latex?h%5E%7BT%7Dz%20%2B%20b%5E%7BT%7Dy%20%3C%200 "h^{T}z + b^{T}y \< 0") |
| dinf       | Indicates dual infeasibility if ![](https://latex.codecogs.com/png.latex?c%5E%7BT%7Dx%20%3C%200 "c^{T}x \< 0") |
| gap        | Complementarity gap ![](https://latex.codecogs.com/png.latex?s%5E%7BT%7Dz "s^{T}z") |
| relgap     | Normalized complementarity gap ![](https://latex.codecogs.com/png.latex?s%5E%7BT%7Dz%2F%28%20-%20pcost%29 "s^{T}z/( - pcost)") |
| iter       | Number of iterations performed  |
| timing     | Struct with timing information  |

Note these values refer to the last iterate before ECOS exited because
of an exit criterion. See the exitcodes below for more details.

## <span id="dnn_ctr864_dnnTITLE_titleLabel" class="c_title_FireBrick">Example: L1 minimization (Linear Programming)</span>

In the following, we show how to solve a L1 minimization problem, which arises for example in sparse signal
reconstruction problems (compressed sensing):

![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%7B%5Ctext%7Bminimize%7D%5C%20%5C%20%7D%20%26%20%7B%5C%7C%20x%5C%7C_%7B1%7D%7D%20%5C%5C%0A%7B%5Ctext%7Bsubject%5C%20to%7D%5C%20%5C%20%7D%20%26%20%7BAx%20%3D%20b%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
{\\text{minimize}\\ \\ } & {\\| x\\|_{1}} \\\\
{\\text{subject\\ to}\\ \\ } & {Ax = b} \\\\
\\end{matrix}")  

where
![](https://latex.codecogs.com/png.latex?x%20%5Cin%20R%5E%7Bn%7D
"x \\in R^{n}"),
![](https://latex.codecogs.com/png.latex?A%20%5Cin%20R%5E%7Bmxn%7D
"A \\in R^{mxn}") with
![](https://latex.codecogs.com/png.latex?m%20%5Cll%20n
"m \\ll n"). We use the epigraph reformulation to express the L1-norm of
![](https://latex.codecogs.com/png.latex?x
"x"),

![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0Ax%20%26%20%7B%5Cleq%20u%7D%20%5C%5C%0A%7B-%20x%7D%20%26%20%7B%5Cleq%20u%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
x & {\\leq u} \\\\
{- x} & {\\leq u} \\\\
\\end{matrix}")  

where
![](https://latex.codecogs.com/png.latex?u%20%5Cin%20R_%7B%2B%7D%5E%7Bn%7D "u \\in R_{+}^{n}") and we minimize
![](https://latex.codecogs.com/png.latex?%5Csum%5Climits_%7Bi%20%3D%201%7D%5E%7Bn%7Du_%7Bi%7D
"\\sum\\limits_{i = 1}^{n}u_{i}"). Hence the optimization variables are stacked as follows:


```
z = [x; u]
```

With this reformulation, the sparse reconstruction problem can be written as the linear program (LP)


![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%7B%5Ctext%7Bminimize%7D%5C%20%5C%20%7D%20%26%20%7Bc%5E%7BT%7Dz%7D%20%5C%5C%0A%7B%5Ctext%7Bsubject%5C%20to%7D%5C%20%5C%20%7D%20%26%20%7B%5Coverset%7B%5Csim%7D%7BA%7Dz%20%3D%20b%7D%20%5C%5C%0A%20%26%20%7BGx%20%5Cleq%20h%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
{\\text{minimize}\\ \\ } & {c^{T}z} \\\\
{\\text{subject\\ to}\\ \\ } & {\\overset{\\sim}{A}z = b} \\\\
 & {Gx \\leq h} \\\\
\\end{matrix}")  

where the inequality is w.r.t. the positive orthant. The following MATLAB® code generates a random instance of
this problem, and calls ECOS to compute a solution:


```matlab
% set dimensions and sparsity of
A
n = 1000; m = 10; density = 0.01;  
  
% linear term
c = [zeros(n,1); ones(n,1)];  
  
% equality constraints
A = sprandn(m,n,density);  
Atilde = [A, zeros(m,n)];  
b = randn(m,1);  
  
% linear inequality constraints
I = speye(n);  
G = [  I -I;  
      -I -I];  
h = zeros(2*n,1);  
  
% cone dimensions (LP cone only)
dims.l = 2*n; dims.q = [];  
  
% call solver
z = ecos(c,G,h,dims,Atilde,b);  
x = z(1:n);  
nnzx = sum(abs(x) > 1e-8);  
  
% print sparsity info
fprintf('Optimal x has %d/%d (%4.2f%%) non-zero entries.\n', nnzx , n,  nnzx/n*100);  
```

## <span id="dnn_ctr859_dnnTITLE_titleLabel" class="c_title_FireBrick">Quadratic Programming with ECOS</span>

The MATLAB® package of ECOS comes with a quadratic programming interface that mimics the standard MATLAB® QP
solver interface by quadprog. It supports QPs of the form


![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%7B%5Ctext%7Bminimize%7D%5C%20%5C%20%7D%20%26%20%7B%5Cfrac%7B1%7D%7B2%7Dx%5E%7BT%7DHx%20%2B%20f%5E%7BT%7Dx%7D%20%5C%5C%0A%7B%5Ctext%7Bsubject%5C%20to%7D%5C%20%5C%20%7D%20%26%20%7BGx%20%5Cleq%20h%7D%20%5C%5C%0A%20%26%20%7BAx%20%3D%20b%7D%20%5C%5C%0A%20%26%20%7Blb%20%5Cleq%20x%20%5Cleq%20ub%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
{\\text{minimize}\\ \\ } & {\\frac{1}{2}x^{T}Hx + f^{T}x} \\\\
{\\text{subject\\ to}\\ \\ } & {Gx \\leq h} \\\\
 & {Ax = b} \\\\
 & {lb \\leq x \\leq ub} \\\\
\\end{matrix}")  

where we assume that ![](https://latex.codecogs.com/png.latex?H "H") is positive definite. This is the
standard formulation that also MATLAB®'s built-in solver quadprog uses. To deal with the quadratic objective,
we have to reformulate it into a second-order cone constraint to directly call ECOS. This conversion is done
within a MATLAB® interface called ecosqp. Hence you can simply use

```
[x,fval,exitflag,output,lambda,t] = ecosqp(H,f,G,h,A,b,lb,ub,opts)
```

to solve the quadratic program. See help ecosqp for more details. The last output argument indicates the
solution time required by the ECOS solver (without the conversion into an SOCP).
