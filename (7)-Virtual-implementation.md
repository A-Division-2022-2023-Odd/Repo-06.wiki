# 3-d Model
## Front View
![model front view](https://user-images.githubusercontent.com/119315594/216476849-6131c715-140a-499a-97ac-0cb4d1c2f755.png)
## Top View
![Screenshot_20230203_051855](https://user-images.githubusercontent.com/119315594/216476901-b8c74c4b-3a28-46c8-b023-8648679ac9b5.png)

#  Circuit Diagram
![circuit diagram](https://user-images.githubusercontent.com/119307391/216312380-205fd5bf-022a-4e0f-b5b7-458599e983f6.png)

# Flowchart
![Screenshot (8)](https://user-images.githubusercontent.com/119307391/216312381-c268a925-057d-41c4-af93-627a10094467.png)

# Bills of Materials
|Sl no.|Name of the consumable|Specification|Description of the part|Quantity required|Fabrication|
|------|----------------------|-------------|-----------------------|-----------------|-----------|
|1|DC motor|55g 39.5mm x 20.5mm x 40.7mm|Enables steering wheel rotation|3|-|
|2|Foam sheets|25cm x 20cm x 1.5cm|Base|14|-|
|3|Buzzer/Alarm||Detection of locking mechanism|1||
|4|Jumper wires||Aluminium|16||
|5|Tower bolt|3 inches|Inhibits movement of steering wheel and thus locking it|1|| 
|6|Nuts and Bolts||To fix the position of base and steering wheel|17||
|7|Fingerprint Sensor||For locking mechanism|1||
# Motor and Adaptor sizing
## Motor sizing

Volume of our model - 3095.77 cm^3

mass=volume x density

m=3095.77 x 0.048

m=0.14715 kg

F=mg

F=0.14715 x 9.8

F=1.442 N

T=(F x r x 1.5)/9.8

Distance between wheel and gear is 7.5 cm

T=3.555 kg/cm^3

We have to use 60 RPM , 12V centre shaft DC geared motor

60 RPM 12V Low noise DC motor with metal gears - Grade A

## Adaptor sizing

|Component|Voltage|Current|
|---------|-------|-------|
|Arduino Mega|12V|100mA|
|DC motor 60 rpm|12V|350mA|

