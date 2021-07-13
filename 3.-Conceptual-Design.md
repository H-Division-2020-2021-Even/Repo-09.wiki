## 2.1 Establishing Functions
`Table 1:List all the identified functions`
|Sl.No|Functions from User Perspective|Functions from Designer Perspective|
|-----|-------------------------------|-----------------------------------|        
|1|To Transfer the box one by one|Placing the box on racks|
|2|Machine should be User friendly|Adjusting time with User Perspective|
|3|Able to transfer heavy weight box|Maintaining Gap Between the box|
|4|Machine and User's Safety|Holding the box tightly|
|5||Buzzer After Completion|
|6||Warning of the Max Load|
|7||Alert Buzzer for gap of the boxes|
## 2.2 Function Tree
![2021-06-17 (3)](https://user-images.githubusercontent.com/83605785/122425710-4fcc1a00-cfad-11eb-9613-21f62da6415e.png)
## 2.3 Function Clustering
![2021-06-17 (4)](https://user-images.githubusercontent.com/83605785/122440528-44cbb680-cfba-11eb-843c-f3901aefce3f.png)
## 2.4 Sub Systems Identified
***
1. Box Handling Unit.
1. Box Operating Unit.
1. Interface Unit.
1. Casing.
# Subsytems Interaction
|Box Handling Unit|Handling with Box Operation Unit|Handling with Indication Unit|Handling with Casing Unit|
|-----------------|----------------------------|----------------------------|-------------------------|
|Material Interaction|Yes|No|Yes|
|Data Interaction|No|Yes|Yes|
|Spatial Interaction|Yes|No|Yes|

|Box Operating Unit|Operation with Box Handling Unit|Operation with Indication Unit|Operation with Casing Unit|
|------------------|----------------------------|------------------------------|--------------------------|
|Material Interaction|Yes|No|Yes|
|Data Interaction|No|No|Yes|
|Spatial Interaction|Yes|Yes|Yes|

|Indication Unit|Indication with Box Handling Unit|Indication with Box Operating Unit|Indication with Casing Unit|
|---------------|---------------------------------|----------------------------------|---------------------------|
|Material Interaction|No|No|Yes|
|Data Interaction|No|Yes|Yes|
|Spatial Interaction|Yes|No|Yes|
## 2.5 Morphological Chart
 |Serial No|Subfunction|Means 1|Means 2|Means 3|Means 4|
 |---------|-----------|-------|-------|-------|-------|
 |1|Sensing The Boxes|Infrared sensor![Infrared Sensor](https://user-images.githubusercontent.com/83605785/120936472-8ee4aa80-c725-11eb-9689-a961ecb37db7.jpg)|Proximity sensor![Proximity Sensor](https://user-images.githubusercontent.com/83605785/120936555-0b778900-c726-11eb-93bc-39cc5f2bc199.jpg)|Ultrasonic sensor![Ultasonic Sensor](https://user-images.githubusercontent.com/83605785/120936586-2d710b80-c726-11eb-8b8f-f60cb2756bdd.jpg)|Electric sensor![Electric Sensor](https://user-images.githubusercontent.com/83605785/120936670-a07a8200-c726-11eb-89ef-b8853aa49a09.jpg)|
 |2|Box movements|Chute conveyer![Chute Conveyer](https://user-images.githubusercontent.com/83605785/120936694-c2740480-c726-11eb-8766-4b00cbe1f409.png)|Conveyer belt![Conveyer Belt](https://user-images.githubusercontent.com/83605785/120936726-f8b18400-c726-11eb-8899-0a1e7c10f87d.png)|Roller conveyer![Roller Conveyer](https://user-images.githubusercontent.com/83605785/120936764-31515d80-c727-11eb-8298-dfd6a0101f17.gif)|Pneumatic conveyer|
 |3|Placing boxes|Slider![Slider](https://user-images.githubusercontent.com/83605785/122101833-6306aa80-ce32-11eb-9266-8b6127e67664.jpeg)|Robotic arm![Robotic Arm](https://user-images.githubusercontent.com/83605785/122102172-c7c20500-ce32-11eb-87c8-7e538a6e00cd.jpeg)|Vertical pipe||
 |4|Completion indicator|Buzzer![Buzzer](https://user-images.githubusercontent.com/83605785/120936820-8f7e4080-c727-11eb-8547-bf7411c5480f.jpg)|Speaker![Speaker](https://user-images.githubusercontent.com/83605785/122096812-95ada480-ce2c-11eb-9040-34e4e1f089cb.jpeg)|LED screen![LED Screen](https://user-images.githubusercontent.com/83605785/120936862-d3714580-c727-11eb-8c7c-81e54d79bd00.jpeg)|LED light![Small](https://user-images.githubusercontent.com/83605785/120936896-03b8e400-c728-11eb-9f73-ea245b1d6e55.png)|
 |5|On\Off|Switch![Switch](https://user-images.githubusercontent.com/83605785/122102443-0bb50a00-ce33-11eb-9bc0-8900774437ea.jpeg)|Timer switch![Timer Switch](https://user-images.githubusercontent.com/83605785/122103248-086e4e00-ce34-11eb-9d39-5ebd4978002e.jpeg)|Pedal Switch![Pedal Switch](https://user-images.githubusercontent.com/83605785/122103298-17550080-ce34-11eb-8234-2a8c03a90d4d.jpeg)|Key Switch![Key switch](https://user-images.githubusercontent.com/83605785/122103381-2e93ee00-ce34-11eb-9440-8c5460d7d686.jpeg)|
 |6|Speed control|DC Motor![Dc motor](https://user-images.githubusercontent.com/83605785/120936915-2d720b00-c728-11eb-919d-57825a76d7ac.jpg)|Stepper Motor![Stepper Motor](https://user-images.githubusercontent.com/83605785/122097249-19679100-ce2d-11eb-95bf-3256fe76981a.jpeg)|Servos Motor![Servos Motor](https://user-images.githubusercontent.com/83605785/122097731-a1e63180-ce2d-11eb-816a-76588d738a42.jpeg)|Induction Motor![Induction](https://user-images.githubusercontent.com/83605785/122097986-e70a6380-ce2d-11eb-9ebe-79d539051621.jpeg)|
 |7|Box Holder|Mechanical Arm|Vertical side support![Vertical Side Support](https://user-images.githubusercontent.com/83605785/122103501-5420f780-ce34-11eb-94be-d445d8e3e7c5.jpeg)|Gripper Belt![Gripper belt](https://user-images.githubusercontent.com/83605785/122103556-626f1380-ce34-11eb-8743-528ed0075c98.jpeg)|Robotic clamp![Robotic clamp](https://user-images.githubusercontent.com/83605785/122103621-73b82000-ce34-11eb-884c-d48b8360dc82.jpeg)|
 |8|Specific size of box|Magnetic Sorting|Optical Sorting|Sensor Sorting||

## _**2.6 Concept Generation.**_
***
## 2.6.1 Concept
![WhatsApp Image 2021-06-16 at 4 47 11 PM](https://user-images.githubusercontent.com/83605785/122406339-66b74000-cf9e-11eb-8a93-e10dac6e4577.jpeg)
## 2.6.2 Concept
![WhatsApp Image 2021-06-15 at 8 41 50 PM](https://user-images.githubusercontent.com/83605785/122101426-e8d62600-ce31-11eb-90eb-b09860d733a5.jpeg)
## 2.6.3 Concept 
![WhatsApp Image 2021-06-15 at 8 31 39 PM](https://user-images.githubusercontent.com/83605785/122087242-23d05d80-ce22-11eb-8013-b581575ef3e0.jpeg)
## 2.6.4 Concept
![Box Transfer Concept](https://user-images.githubusercontent.com/83605785/122231195-e4fcdf00-ced7-11eb-8b86-85de9a49f97e.jpeg)
