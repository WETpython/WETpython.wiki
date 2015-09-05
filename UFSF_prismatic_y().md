**Module:** `UniformFreeSurfaceFlow` 

**Function:**

**`UFSF_prismatic_y(q, n, s, b, ml, mr, maxerror, maxiter)`**

Definition of variables:
* `q`, flow - m3/s;
* `n`, Manning coefficient;
* `s`, slope, m/m;
* `b`, channel bottom, m/m;
* `ml`, slope of left embankment of the channel (1/ml);
* `mr`, Slop of the embankment of the channel (1/mr);
* `maxerror`, maximum "y" error between two iterations before stop, m;
* `maxiter`, maximum number of iterations.

**About:**

It will solve the uniform flow height.

Channel sections considerations:
* for a triangle section, `b = 0.0` 
* for a rectangular section, `ml = mr = 0.0`

**Sample code**

    from UniformFreeSurfaceFlow  import*

    q=float(input("q (m3/s): "))
    n=float(input("n: "))
    s=float(input("s (m/m): "))
    b=float(input("b (m): "))
    ml=float(input("ml (1/ml): "))
    mr=float(input("mr (1/mr): "))
    maxerror=float(input("maxerror (m): "))
    maxiter=float(input("maxiter (#): "))
    
    (y,err,iter) = UFSF_prismatic_y(q, n, s, b, ml, mr, maxerror, maxiter)
    
    print("y:",y,"err:",err,"iter:",iter)

_Input data:_

    q (m3/s): 5.0
    n: 0.013333
    s (m/m): .001
    b (m): 3.0
    ml (1/ml): 1.0
    mr (1/mr): 3.0
    maxerror (m): .001
    maxiter (#): 100

_Results:_

    y: 0.733302807338 m  err: 0.000985810802693 m  #iter: 42