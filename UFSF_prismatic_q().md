**Module:** `UniformFreeSurfaceFlow` 

**Function:**

**`UFSF_prismatic_q(y, n, s, b, ml, mr)`**

Definition of variables:
* `q`, flow - m3/s;
* `n`, Manning coefficient;
* `s`, slope, m/m;
* `b`, channel bottom, m/m;
* `ml`, slope of left embankment of the channel (1/ml);
* `mr`, Slop of the embankment of the channel (1/mr);

**About:**

It will solve the uniform flow.

Channel sections considerations:
* for a triangle section, `b = 0.0` 
* for a rectangular section, `ml = mr = 0.0`

**Sample code**

    from UniformFreeSurfaceFlow import*

    y=float(input("y (m): "))
    n=float(input("n: "))
    s=float(input("s (m/m): "))
    b=float(input("b (m): "))
    ml=float(input("ml (1/ml): "))
    mr=float(input("mr (1/mr): "))

    q = UFSF_prismatic_q(y, n, s, b, ml, mr)

    print("q:",q,"m3/s")

_Input data:_

    y (m): 0.7333
    n: 0.0133333
    s (m/m): 0.001
    b (m): 3.0
    ml (1/ml): 1.0
    mr (1/mr): 3.0
    q: 4.99313936627 m3/s

_Results:_

    q: 4.99313936627 m3/s