**Module:** `UniformPressurizedFlow` 

**Function:**

**`UPF_CW_f(q,k,kvisc,d)`**

Definition of variables:
* `q`, flow - m3/s;
* `k`,  roughness coefficient - m;
* `kvisc`, kinematic viscosity of the fluid - m2/s;
* `d`, internal diameter - m.

**About:**

Calculate the friction loss in a pipe, with uniform flow according to the Colebrook-White equation.

**Sample code**

    from UniformPressurizedFlow import*

    q = float(input("q (m3/s): "))
    k = float(input("k (m): "))
    kvisc = float(input("kvisc (m2/s): "))
    d = float(input("d (m): "))

    f = UPF_CW_f(q,k,kvisc,d)

    print("f:",f,"m/m")

_Input data:_

    q (m3/s): 1.0
    k (m): 0.000003
    kvisc (m2/s): 0.001
    d (m): 0.75


_Results:_

    f: 0.0312184125157 m/m