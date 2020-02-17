## <span id="dnn_ctr812_dnnTITLE_titleLabel" class="c_title_FireBrick">Using ECOS with YALMIP</span>

As of release R20130628, [YALMIP](http://users.isy.liu.se/johanl/yalmip/) supports ECOS as a solver - simply
use the command

```matlab
sdpsettings('solver', 'ecos');
```

to select ECOS as the solver for your problem.

## <span id="dnn_ctr823_dnnTITLE_titleLabel" class="c_title_FireBrick">Example</span>

```matlab
% Solve 1000 SOCPs  
x = sdpvar(3,1);  
Ufo = [norm(x) <= 2, norm(x+1) <= 2];  
plot(Ufo, x, 'y', 1000,
sdpsettings('solver', 'ecos'));  
```
