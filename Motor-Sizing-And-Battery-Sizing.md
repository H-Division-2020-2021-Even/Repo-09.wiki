Motor Sizing:-
The weight of the rotating disk is 

***
    m= Density * Volume

Volume = π(r^2)(d)
    Volume = (3.142)(5^2)(2.5)
    Volume = 196.25 cm^3.
Density of the Acrylic Sheet = 1.185 g/cm^3.
 
Mass = (1.185)(196.25)
     = 232.55g
Force = (Mass)(Acceleration due to gravity)
      = (9.8)(0.23255)
      = 2.27 N
Torque = (Force)(Radius)
       = (0.05)(2.27)
       = 0.1135 Nm
       = 1.157 Kg-cm
Total Torque = Torque * fos  
             = (1.157)(1.5)
             = 1.73 Kg-cm

"The Motor with rated upon rpm of 60 is required"

# Power Calculation
|Sl No.|Components|Capacity|Quantity|Total Capacity|
|------|----------|--------|--------|--------------|
|1|DC Geared Motor|12V,300mA|2|600mA|
|2|PIR Sensor|5V,10mA|2|20mA|
|3|Arduino|5V,100mA|1|100mA|
|4|LCD Display|5V,200mA|1|200mA|
|5|Buttons|5V,5mA|4|20mA|
|6|Buzzer|5V,50mA|1|50mA|
|7|LED Light|5V,20mA|3|60mA|

# Total Rating 
|Voltage Rating|Current Rating|Current Rating with FOS|
|--------------|--------------|-----------------------|
|5V|450 mA|540 mA|
|12V|600 mA|720 mA|

# Battery Requirements 
For 4 Hours of Backup
1)12V,720 mA - 2.8 Ah of Battery
2)5V,480 mA - 1.9 Ah of Battery

# Adapter Required
1) 12V,1A
2) 5V,0.5A

