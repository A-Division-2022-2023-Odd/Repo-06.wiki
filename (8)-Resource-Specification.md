# Motor and Adaptor sizing
## **Motor sizing**
### DC motor sizing calculation for wheel movement
Volume of our model - 15.95 cm^3

mass = volume x density

m = 15.95 x 0.048

> m = 0.766 kg`

F = mg

  = 0.766 x 9.8

  = 7.5068 N

T = (F x r x 1.5)/9.8

Here r is 5 cm

> T = 5.745 kg/cm^3

___We have to use two 30 RPM DC motors___

___30 RPM 12V Low noise DC motor with metal gears - Grade A___

### DC motor sizing calculation for gear

Mass of Rack and pinion - 0.207g

F = mg

  = 0.207 x 9.8

  = 2.0286 N 

T = (F x r x 1.5)/9.8

Distance between wheel and the gear is 2.5cm

T = (2.0286 x 2.5 x 1.5)/9.8

> T = 7.237 kg/cm^3`


___We have to use 10 RPM , 12V centre shaft DC geared motor___






## Adaptor sizing

|Component|Voltage|Current|Current*Factor of Safety(1.2)|
|---------|-------|-------|------------------------|
|Arduino Mega|12V|100mA|120mA|
|DC motor 60 rpm|12V|900mA|1080mA|

For Arduino mega 12 Voltage and 100mA*factor of safety(1.2)=120mA is required

For 3 60 rpm DC motors 12 Voltage and 300mA*factor of safety(1.2)*quantity(3)=1080mA i.e. 1.08A is required

> 12V 1.5A Adaptor is required for our model