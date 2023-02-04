# Motor and Adaptor sizing
## **Motor sizing**

Volume of our model - 15.95 cm^3

mass=volume x density

m=15.95 x 0.048

> m=0.766 kg`

F=mg

F=0.766 x 9.8

F=7.5068 N

T=(F x r x 1.5)/9.8

Distance between wheel and gear is 5 cm

> T=3.445 kg/cm^3

___We have to use 60 RPM , 12V centre shaft DC geared motor___

___60 RPM 12V Low noise DC motor with metal gears - Grade A___

## Adaptor sizing

|Component|Voltage|Current|Current*Factor of Safety(1.2)|
|---------|-------|-------|------------------------|
|Arduino Mega|12V|100mA|120mA|
|DC motor 60 rpm|12V|900mA|1080mA|

For Arduino mega 12 Voltage and 100mA*factor of safety(1.2)=120mA is required

For 3 60 rpm DC motors 12 Voltage and 300mA*factor of safety(1.2)*quantity(3)=1080mA i.e. 1.08A is required

> 12V 1.5A Adaptor is required for our model