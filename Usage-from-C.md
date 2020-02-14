This page is structured as follows:

  - <span>[Using ECOS in C](#ECOS_C_API_Using_ECOS)</span>: Procedure on
    how to use ECOS in C.
  - <span>[ECOS Exitcodes](#ECOS_C_API_Exitcodes)</span>: A list of ECOS
    exitcodes.
  - <span>[Solving Mixed-Integer SOCPs](#ECOS_C_API_MISOCPs)</span>:
    Description on how one can solve mixed-integer second order cone
    programs using ECOS in C.

## <span id="dnn_ctr869_dnnTITLE_titleLabel" class="c_title_FireBrick">Using ECOS from C</span>

To solve the convex second-order cone problem

![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%7B%5Ctext%7Bminimize%7D%5C%20%5C%20%7D%20%26%20%7Bc%5E%7BT%7Dx%7D%20%5C%5C%0A%7B%5Ctext%7Bsubject%5C%20to%7D%5C%20%5C%20%7D%20%26%20%7BAx%20%3D%20b%7D%20%5C%5C%0A%20%26%20%7BGx%20%5Cpreceq_%7BK%7Dh%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
{\\text{minimize}\\ \\ } & {c^{T}x} \\\\
{\\text{subject\\ to}\\ \\ } & {Ax = b} \\\\
 & {Gx \\preceq_{K}h} \\\\
\\end{matrix}")  
  
ECOS essentially exports three main functions, cf. ecos.h. You need to
call these in the following sequence from your C code:

  - Setup: allocates memory for ECOS, computes the fill-in reducing
    ordering and provides other initialization necessary before solve
    can start.
  - Solve: the core interior-point solver. No memory manager (e.g.
    malloc) is required.
  - Cleanup: frees memory that has been allocated during Setup.

#### 1\. Setup

First, we need a struct that holds all data ECOS requires for solving
the problem:

```C

\#include \<ecos.h\>  
…  
pwork* mywork;

```

The following function can be used to initialize ECOS:

```C
pwork* ECOS_setup(idxint n, idxint m, idxint p, idxint l, idxint
ncones, idxint* q, idxint e,  
                  pfloat* Gpr, idxint* Gjc, idxint* Gir,  
                  pfloat* Apr, idxint* Ajc, idxint* Air,  
                  pfloat* c, pfloat* h, pfloat* b);

```

where you have to pass the following arguments:

| Argument      | Description                                 |
| ------------- | ------------------------------------------- |
| n             | Number of primal variables                  |
| m             | Number of constraints, i.e. dimension 1 of the matrix ![](https://latex.codecogs.com/png.latex?h%20 "h ")             |
| p             | Number of equality constraints, i.e. dimension 1 of matrix ![](https://latex.codecogs.com/png.latex?A "A") and length of vector ![](https://latex.codecogs.com/png.latex?b "b") |
| l             | Dimension of the positive orthant ![](https://latex.codecogs.com/png.latex?R_%7B%2B%7D%5E%7Bl%7D "R_{+}^{l}")   |
| ncones        | Number of second-order cones present in problem                                                                 |
| q             | Array of length ncones; q\[i\] defines the dimension of the cone i                                              |
| e             | Number of exponential cones present in problem                                                                  |
| Gpr, Gjc, Gir | Arrays for matrix ![G](https://latex.codecogs.com/png.latex?G "G") in column compressed storage (CCS)   |
| Apr, Ajc, Air | Arrays for matrix ![A](https://latex.codecogs.com/png.latex?A "A") in column compressed storage (CCS). Can be NULL if no equality constraints are present  |
| c             | Array of length n  |
| h             | Array of length m   |
| b             | Array of length p. Can be NULL if no equality constraints are present      |

**NOTE:** The problem data c, G, h, A, b may be modified by ECOS for
scaling purposes. Please ensure it resides in writeable memory.

#### 2\. Solve

After the initialization is done, you can call the solve function, which
contains the actual interior point method, by

```C
idxint ECOS\_solve(pwork\* w);
```

The return value is an integer, see below.

#### 3\. Cleanup

Call

```C
void ECOS\_cleanup(pwork\* w, idxint keepvars);
```

to free all allocated memory.

## <span id="dnn_ctr870_dnnTITLE_titleLabel" class="c_title_FireBrick">ECOS Exitcodes</span>

ECOS defines a number of exitcodes that indicate the quality of the
returned solution. In general, positive values indicate that the solver
has converged within the given tolerance. More specifically,

| Exitcode | Description                                                             | C Symbol                            |
| -------- | ----------------------------------------------------------------------- | ----------------------------------- |
| 0        | Optimal solution found                                                  | ECOS\_OPTIMAL                       |
| 1        | Certificate of primal infeasibility found                               | ECOS\_PINF                          |
| 2        | Certificate of dual infeasibility found                                 | ECOS\_DINF                          |
| 10       | Optimal solution found subject to reduced tolerances                    | ECOS\_OPTIMAL + ECOS\_INACC\_OFFSET |
| 11       | Certificate of primal infeasibility found subject to reduced tolerances | ECOS\_PINF + ECOS\_INACC\_OFFSET    |
| 12       | Certificate of dual infeasibility found subject to reduced tolerances   | ECOS\_DINF + ECOS\_INACC\_OFFSET    |
| \-1      | Maximum number of iterations reached                                    | ECOS\_MAXIT                         |
| \-2      | Numerical problems (unreliable search direction)                        | ECOS\_NUMERICS                      |
| \-3      | Numerical problems (slacks or multipliers outside cone)                 | ECOS\_OUTCONE                       |
| \-4      | Interrupted by signal or CTRL-C                                         | ECOS\_SIGINT                        |
| \-7      | Unknown problem in solver                                               | ECOS\_FATAL                         |

Negative numbers indicate that the problem could not be solved to the
required accuracy (the returned iterate might still be satisfactory -
please do check the duality gap etc.). It is in general good practice to
check the exitcode, in particular when solving optimization problems in
an unsupervised, automated fashion (in a batch job, for example).

## <span id="dnn_ctr871_dnnTITLE_titleLabel" class="c_title_FireBrick">Solving Mixed-Integer SOCPs</span>

In order to solve a mixed-integer convex second-order cone program of
the form

![](https://latex.codecogs.com/png.latex?%5Cbegin%7Bmatrix%7D%0A%7B%5Ctext%7Bminimize%7D%5C%20%5C%20%7D%20%26%20%7Bc%5E%7BT%7Dx%7D%20%5C%5C%0A%7B%5Ctext%7Bsubject%5C%20to%7D%5C%20%5C%20%7D%20%26%20%7BAx%20%3D%20b%7D%20%5C%5C%0A%20%26%20%7BGx%20%5Cpreceq_%7BK%7Dh%7D%20%5C%5C%0A%20%26%20%7B%5Ctext%7Bsome%7D%5C%20x_%7Bi%7D%20%5Cin%20%5C%7B%200%2C1%5C%7D%7D%20%5C%5C%0A%20%26%20%7B%5Ctext%7Bsome%7D%5C%20x_%7Bj%7D%20%5Cin%20%5Cmathbb%7BZ%7D%7D%20%5C%5C%0A%5Cend%7Bmatrix%7D
"\\begin{matrix}
{\\text{minimize}\\ \\ } & {c^{T}x} \\\\
{\\text{subject\\ to}\\ \\ } & {Ax = b} \\\\
 & {Gx \\preceq_{K}h} \\\\
 & {\\text{some}\\ x_{i} \\in \\{ 0,1\\}} \\\\
 & {\\text{some}\\ x_{j} \\in \\mathbb{Z}} \\\\
\\end{matrix}")  

using the branch-and-bound wrapper ECOS\_BB, you need to call similar 3
functions as for ECOS (Setup, Solve and Cleanup).

**NOTE:** The range of integers supported by ECOS\_BB is between and including -/+8388608.

#### 1\. Setup

Use the following function to initialize ECOS\_BB:

```C
ecos\_bb\_pwork\* ecos\_bb\_setup(idxint n, idxint m, idxint p,  
                             idxint l, idxint ncones, idxint\* q, idxint
e,  
                             pfloat\* Gpr, idxint\* Gjc, idxint\* Gir,  
                             pfloat\* Apr, idxint\* Ajc, idxint\* Air,  
                             pfloat\* c, pfloat\* h, pfloat\* b,  
                             idxint num\_bool\_vars, idxint\*
bool\_vars\_idx,  
                             idxint num\_int\_vars, idxint\*
int\_vars\_idx,  
                             settings\_bb\* stgs);
```

where you have to pass similar arguments as above, and the following
additional arrays:


| Argument        | Description                                                                                                                 |
| --------------- | --------------------------------------------------------------------------------------------------------------------------- |
| num\_bool\_vars | Number of boolean variables in the problem                                                                                  |
| bool\_vars\_idx | Array with indices of boolean variables (0-based indexing, must be strictly monotonically increasing)                       |
| num\_int\_vars  | Number of integer variables in the problem                                                                                  |
| int\_vars\_idx  | Array with indices of integer variables (0-based indexing, must be strictly monotonically increasing)                       |
| settings\_bb    | Struct carrying custom settings for the branch-and-bound module. This argument can be NULL if default settings are desired. |

The setup function returns a struct of type ecos\_bb\_pwork, which you
need to define first.

#### 2\. Solve

After the initialization is done, you can call the solve function, which
contains the branch and bound wrapper around the core ECOS solver, by

```C
idxint ecos\_bb\_solve(ecos\_bb\_pwork\* w);
```

The return value is an integer indicating the exit code, see the list
above.

#### 3\. Cleanup

Call

```C
void ecos\_bb\_cleanup(ecos\_bb\_pwork\* w);
```

to free all allocated memory.
