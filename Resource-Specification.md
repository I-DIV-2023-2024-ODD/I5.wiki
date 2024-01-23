# Actuator Selection

## calculation of torque
* Total mass of components used in machine(m)=2kg.
* The co-efficient friction between a acrylic sheet and paper(μ)=0.8.
* The radius(r)=c2m
***
  we know,
  Force(F)=μ x m

 F=0.8 X 2=1.6N/m

 Torque =force x radius

 T=1.6N/m x 2cm

 T=3.2kg/cm.
* By multiply the safety factor value =1.5;
total T=3.2X 1.5=4.8

## T=4.8kg/cm


+
motor used should be =60rpm

***

POWER ADAPTION CALCULATIONS
|COMPONENT|Quantity|current|total current|
|---------|--------|-------|-------------|
|arduion  |1       |400MA   |400MA x 1.2=0.4A|
|    DC Motor|   2   |1      |300MA   |300MA x 1x1.2=0.36|

        Total current=0.4+0.72
                     =1.12A

  Total current=1.12A

          power=VXI
               =12VX1.12A
               =13.44W
      
      WE use 12v,2A 2 adapters.

    POWER=13.44W
      