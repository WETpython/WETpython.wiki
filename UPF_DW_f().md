**Module:** `UniformPressurizedFlow` 

**Function:**

**`UPF_DW_f(q,f,d)`**

Definition of variables:
* `q`, flow - m3/s;
* `f`, Darcy friction factor;
* `d`, internal diameter - m.

**About:**

Calculate the friction loss in a pipe, with uniform flow and turbulent regime according to the Darcy Weysbach equation.

**Sample code**

    from UniformPressurizedFlow import*

    q=float(input("q (m3/s): "))
    f=float(input("f: "))
    d=float(input("d (m): "))

    fl = UPF_DW_f(q,f,d)

    print("f:",f,"m/m")

_Input data:_

    q (m3/s): 1.0
    f: 100.
    d (m): .75

_Results:_

    fl: 0.00864203591232 m/m