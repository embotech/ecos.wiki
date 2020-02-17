## <span ed="dnn_ctr815_dnnTITLE_titleLabel" class="c_title_FireBrick">Installation</span>

Download Julia from [here](http://julialang.org/downloads/) and add the
binary to your PATH, for example type

```bash
export PATH="/Applications/Julia-0.3.2.app/Contents/Resources/julia/bin:$PATH"
```
or add this to your shell configuration to make it permanent.

You can install the Julia ECOS interface, ECOS.jl, through the Julia package manager. For Julia versions older
than 0.7, the command is

```
julia> Pkg.add("ECOS")
```
whereas for newer versions of Julia, enter the package manager by typing "]" in your Julia interpreter, 
then do 
```
pkg> add ECOS
```

ECOS.jl will automatically setup the ECOS solver itself:

- On Linux it will build from source.
- On OS X it will download a binary via
  [Homebrew.jl](https://github.com/JuliaLang/Homebrew.jl).
- On Windows it will download a binary.

## <span id="dnn_ctr833_dnnTITLE_titleLabel" class="c_title_FireBrick">Usage</span>

The ECOS interface is completely wrapped: the package exports the
functions `setup`, `solve`, and `cleanup`; it provides but does not export
`ECOS_ver`. Function arguments are extensively documented in the source,
and an example of usage can be found in `test/direct.jl`.

ECOS.jl also supports the [JuliaOpt](http://www.juliaopt.org/)
[MathProgBase](https://github.com/JuliaOpt/MathProgBase.jl) standard
solver interface. This interface can be used to solve linear programs
using `loadproblem\!` (see `test/mpb\_lin.jl`) and SOCPs through
`loadconicproblem\!`
([documentation](http://mathprogbasejl.readthedocs.org/en/latest/conic.html),
`MathProgBase.jl/test/conicinterface.jl`). Thanks to this support ECOS can
be used as a solver with both the
[JuMP](https://github.com/JuliaOpt/JuMP.jl) and (in the very near
future) [Convex.jl](https://github.com/cvxgrp/Convex.jl) modeling
languages. If you want to use JuMP type:

```
julia> Pkg.add("JuMP")
```
for Julia versions older than 0.7, and 
```
pkg> add JuMP
```
for newer versions of Julia.

## <span id="dnn_ctr834_dnnTITLE_titleLabel" class="c_title_FireBrick">Example - Knapsack Problem</span>

This example shows how we can model a simple [knapsack
problem](http://en.wikipedia.org/wiki/Knapsack_problem) with JuMP and use ECOS to solve it. To run the 
script shown below, type `include("NameOfTheScript.jl")`. Notice, to change directory use
`cd("Documents/...")`. More information can be found [here](http://julialang.org/).


```julia
using JuMP  
import ECOS  
items = [:Gold, :Silver, :Bronze]  
values = [:Gold => 5.0, :Silver => 3.0, :Bronze => 1.0]  
weight = [:Gold => 2.0, :Silver => 1.5, :Bronze => 0.3]  
  
m = Model(solver=ECOS.ECOSSolver())  
@defVar(m, 0 <= take[items] <= 1) # Define a variable for each
item  
@setObjective(m, Max, sum{ values[item] * take[item], item in
items})  
@addConstraint(m, sum{ weight[item] * take[item], item in items}
<= 3)  
solve(m)  
  
println(getValue(take))  
# take  
# [ Gold] = 0.9999999680446406  
# [Silver] = 0.46666670881026834  
# [Bronze] = 0.9999999633898735  
```
This example is
available from the [JuliaOpt
project](https://github.com/JuliaOpt/ECOS.jl)

ECOS.jl is licensed under the MIT License (see
[LICENSE.md](https://github.com/JuliaOpt/JuMP.jl/blob/master/LICENSE.md)),
but note that ECOS itself is GPL v3.
