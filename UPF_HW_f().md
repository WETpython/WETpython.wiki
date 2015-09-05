**Module:** `UniformPressurizedFlow` 

**Function:**

**`UPF_HW_f(q,c,d)`**

Definition of variables:
* `q`, flow - m3/s;
* `c`, friction factor;
* `d`, internal diameter - m.

**About:**

Calculate the friction loss in a pipe, with uniform flow and turbulent regime according to the Hazen Williams equation.


**Sample code**

    from UniformPressurizedFlow import*

    q=float(input("q (m3/s): "))
    c=float(input("c: "))
    d=float(input("d (m): "))

    f = UPF_HW_f(q,c,d)

    print("tc:",tc,"hours")

_Input data:_

    q (m3/s): 1.0
    c: 100.
    d (m): .75

_Results:_

    f: 0.00864203591232 m/m