# Motor Sizing:
Volume = lbh = 1000 cm^3.

Density of the Rubber Sheet = 1.522 g/cm^3.

Force = (Mass)(Acceleration due to gravity) 
      = (1.522)(9.81)
      = 14.9 N

Mass = Density of the Rubber sheet *volume 
     =(1.522)(1000) 
     = 1522 g 
     = 1.522 kg

Torque = (Force)(Radius) 
       = (0.5)(14.9) 
       = 7.46 kg-cm

Total Torque = Torque * fos
             = (7.46)(1.5) 
             = 11.2 Kg-cm

## Required DC motor is 60 rpm.

***



## Battery Sizing:
|SL NO|COMPONENTS|CAPACITY|QUANTITY|TOTAL CAPACITY|
|-----|----------|--------|--------|--------------|
|1|DC motor|12V,300mA|1|300mA|
|2|PIR sensor|5v,10mA|2|20mA|
|3|Arduino|5v,100mA|1|100mA|
|4|LED light|5v,20mA|2|40mA|
|5|ULTRASONIC SENSOR|5v,15mA|1|15mA|

Current Drawn =300+20+100+40+15+650 
              = 1125 mA

Factor of Safety (F.O.S) = 1.2

Current = 1125*1.2
        = 1350 mA

Number of hours of operation = 3

Required current = 1350 * 2
                 = 2700 mAh

Therefore, required current to run machine is 3 Ah.