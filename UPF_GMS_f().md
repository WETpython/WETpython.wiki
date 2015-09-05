**Module:** `UniformPressurizedFlow` 

**Function:**

**`UPF_GMS_f(q,n,d)`**

Definition of variables:
* `q`, flow - m3/s;
* `n`, Manning friction factor;
* `d`, internal diameter - m.

**About:**

Calculate the friction loss in a pipe, with uniform flow and turbulent regime according to the Gauckler-Manning-Strickler equation.

**Sample code**

    from UniformPressurizedFlow import*

    q=float(input("q (m3/s): "))
    n=float(input("n: "))
    d=float(input("d (m): "))

    f = UPF_GMS_f(q,n,d)

    print("f:",f,"m/m")

_Input data:_

    q (m3/s): 1.0
    n: .01
    d (m): .75

_Results:_

    f: 0.00477426829456 m/m