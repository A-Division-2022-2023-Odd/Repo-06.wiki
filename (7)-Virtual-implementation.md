# 3-d Model
#  Circuit Diagram
![circuit diagram](https://user-images.githubusercontent.com/119307391/216312380-205fd5bf-022a-4e0f-b5b7-458599e983f6.png)

# Flowchart
![Screenshot (8)](https://user-images.githubusercontent.com/119307391/216312381-c268a925-057d-41c4-af93-627a10094467.png)

# Bills of Materials
|Sl no.|Name of the consumable|Specification|Description of the part|Quantity required|Fabrication|
|------|----------------------|-------------|------------
![Screenshot (8)](https://user-images.githubusercontent.com/119307391/216312023-a137ce7f-fec3-4c62-bad7-891eeb191092.png)
-----------|-----------------|-----------|
|1|DC motor|55g 39.5mm x 20.5mm x 40.7mm|Enables steering wheel rotation|1|-|
|2|Foam sheets|25cm x 20cm x 1.5cm|Base|9|-|
|3|Acrylic Sheets|25cm x 20cm x 1.5cm|Base|7|-|
|4|LED||Detection of locking mechanism|1||
|5|Jumper wires||Aluminium|16||
|6|Tower bolt|3 inches|Inhibits movement of steering wheel and thus locking it|1|| 
|7|Nuts and Bolts||To fix the position of base and steering wheel|17||
|8|Fingerprint Sensor||For locking mechanism|1||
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

T=1.655 kg/cm^3

We have to use 150 rpm , 12V centre shaft DC geared motor

## Adaptor sizing

|Component|Voltage|Current|
|---------|-------|-------|
|Arduino Mega|12V|100mA|
|DC motor 150 rpm|12V|350mA|

