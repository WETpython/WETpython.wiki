### Module: UniformFreeSurfaceFlow

In this module it will be developed the uniform free surface flow.

### Functions

**`FSF_prismatic_y(q, n, s, b, ml, mr, maxerror, maxiter)`**

Definition of variables:
* `q`, flow - m3/s;
* `n`, Manning coefficient;
* `s`, slope, m/m;
* `ml`, slope of left embankment of the channel (1/ml);
* `mr`, Slop of the embankment of the channel (1/mr);
* `maxerror`, maximum "y" error between two iterations before stop, m;
* `maxiter`, maximum number of iterations.

It will solve the uniform flow height.

###Sample code

    from FreeSurfaceFlow import*

    y=float(input("y: "))
    n=float(input("n: "))
    s=float(input("s: "))
    b=float(input("b: "))
    ml=float(input("ml: "))
    mr=float(input("mr: "))
    maxerror=float(input("maxerror: "))
    maxiter=float(input("maxiter: "))
    (y,err,iter) = FSF_prismatic_y(q, n, s, b, ml, mr, maxerror, maxiter)

    print("y:",y,"err:",err,"iter:",iter)