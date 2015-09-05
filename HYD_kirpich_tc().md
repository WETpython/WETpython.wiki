**Module:** `Hydrology` 

**Function:**

**`HYD_kirpich_tc(l,s)`**

Definition of variables:
* `l`, river lenght - km;
* `s`, river slope - %;

**About:**

It will calculate the time of concentration of a river.


**Sample code**

    from Hydrology import*

    l=float(input("L (km): "))
    s=float(input("s (%): "))
    tc = HYD_kirpich_tc(l,s)

    print("tc:",tc,"hours")

_Input data:_

    L (km): 100.
    s (%): .5

_Results:_

    tc: 17.6587986786 hours