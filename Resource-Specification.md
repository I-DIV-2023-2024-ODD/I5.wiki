# Actuator Selection

## calculation of torque
# Motor Selection
Mass of dc motor=2*(0.3) kg

Radius(r)=2.5 cm

Density of rubber=1.34 g/cm^3

Density of acrylic sheet= 1.15 g/cm^3

## Volume calculation
Volume of roller
V=π×r^2×h

=3.14×2.5×2.5×25

=490.6 cm^3

Volume of Blade
V=l×b×h =6×0.5×0.1 =0.3 cm^3

Volume of pulley
V=Πr^2+Πr^2 =3.14(3^2)+3.14(1.5^2) =35.32 cm^3
## Mass Calculation
Mass of pulley
Mass(m)=Density×Volume =0.92×35.32 =0.0324 kg

Mass of roller
Mass(m)=Density×Volume

   =2.7×490.6

   =1.32 kg
Mass of blade
m=Density×Volume =7.8×0.3 =0.00234 kg

Total Mass of DC carrying load
mass of roller + mass of pulley =1.323+0.0324 =1.355 kg

Force Calculation(DC)
F=µ×m =1.27(1.35)= 2*(1.71)N

Torque(DC)
T=Fr

=(3.42)(0.70)(1.5)

=3.60

Therefore motor selected to be is of 60 rpm.
## Adapter Selection
Power Calculation
## Power adaption selection 

|Component|Quantity|Current|Total Current|
|---------|--------|-------|-------------------|
|Arduino Mega 2560|1|400 mA|400 * 1.2 = 480 mA = 0.48 A|
|DC MOTOR|2|500 mA|500 mA * 2 *1.2=1.2 A|

Total current = 0.48 + 1.2 =1.68 A

Power = 12 * 1.68=20.16 W

## So the total power consumption is 20.16 W 
### one adaptor of 12 V,2 A will be required