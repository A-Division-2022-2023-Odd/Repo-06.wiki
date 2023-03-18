# 6.1 3D MODELING

_**Front View**_

![model front view](https://user-images.githubusercontent.com/119315594/216476849-6131c715-140a-499a-97ac-0cb4d1c2f755.png)

_**Top View**_

![Screenshot_20230203_051855](https://user-images.githubusercontent.com/119315594/216476901-b8c74c4b-3a28-46c8-b023-8648679ac9b5.png)

# 6.2 CIRCUIT DIAGRAM 

## Handling Car Wheel Movement unit (Subsystem 1)

![Screenshot 2023-03-17 212425](https://user-images.githubusercontent.com/119315594/225955714-14e55aa6-d328-4fec-93fb-3e7e8e960db2.png)

## Locking unit (Subsystem 2)

![Screenshot 2023-03-17 211358](https://user-images.githubusercontent.com/119315594/225955946-9fb1376a-c6be-49fb-b501-e6edc6e815f3.png)

## Combined Subsystems

![Screenshot 2023-03-17 190543](https://user-images.githubusercontent.com/119315594/225920282-f67d6904-786c-4f57-b8c8-a759f8c28cdc.png)



# 6.3 FLOW CHART 

## **_Locking unit_**

![Screenshot 2023-03-17 214008](https://user-images.githubusercontent.com/119315594/225959684-e7215abe-a0fe-4869-8588-5aea0ca44e11.png)


## **_Handling Car Wheel unit_**

![image](https://user-images.githubusercontent.com/119315594/225959565-37dbf94c-9b99-4a70-82ad-331eab18fff6.png)

## **_All units combined_**


![Screenshot 2023-03-17 220705](https://user-images.githubusercontent.com/119315594/225965266-daad34f0-1535-4f63-832d-9aa4487d517c.png)



# 6.4 BILLS OF MATERIALS (BOM)

> Sprint 1 

|Sl no.|Name of the consumable|Specification|Description of the part|Quantity required|Fabrication|
|------|----------------------|-------------|-----------------------|:---------------:|:---------:|
|1|DC motor|10 RPM |Enables gear rotation rotation|3|-|
|2|Acrylic sheet|250mm x 150mm x 6mm|Chasis|1|Laser cutting|
|3|Jumper wires|-|Aluminium|8|-|
|4|Nuts and Bolts|M5 3mm|To fix the position of base, wheels and rack and pinion|10|-|
|5|Rack and Pinion|Rack - 140mm; Pinion - 20mm|Plastic|1|-|

> Sprint 2

|Sl no.|Name of the consumable|Specification|Description of the part|Quantity required|Fabrication|
|------|----------------------|-------------|-----------------------|:---------------:|:---------:|
|1|DC motor|Two 30 RPM |Enables wheel rotation rotation|3|-|
|2|Jumper wires||Aluminium|12|-|
|3|Bluetooth Module HC05|-|To control the movement of back wheels|1|-|

> Sprint 3 

|Sl no.|Name of the consumable|Specification|Description of the part|Quantity required|Fabrication|
|------|----------------------|-------------|-----------------------|:---------------:|:---------:|
|1|Fingerprint Sensor|-|For locking mechanism|1|-|
|2|Foam sheets|8 mm|Base|3|Sanding|



# 6.5 MECHANISMS AND RESOURCE SPECIFICATIONS

## _**Motor sizing**_

 **DC motor sizing calculation for wheel movement**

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

**DC motor sizing calculation for rack and pinion**

Mass of Rack and pinion - 0.207g

F = mg

  = 0.207 x 9.8

  = 2.0286 N 

T = (F x r x 1.5)/9.8

Distance between wheel and the gear is 2.5cm

T = (2.0286 x 2.5 x 1.5)/9.8

> T = 7.237 kg/cm^3`


___We have to use 10 RPM , 12V centre shaft DC geared motor___






## _**Adaptor sizing**_

|Component|Voltage|Current|Current*Factor of Safety(1.2)|
|---------|-------|-------|------------------------|
|Arduino Mega|12V|100mA|120mA|
|DC motor|12V|900mA|1080mA|

For Arduino mega 12 Voltage and 100mA*factor of safety(1.2)=120mA is required

For three DC motors 12 Voltage and 300mA*factor of safety(1.2)*quantity(3)=1080mA i.e. 1.08A is required

> 12V 1.5A Adaptor is required for our model

# 6.6 3D MODEL

**_PARTS .ipt FILES_**

[clamp.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003826/clamp.zip)

[gear.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003829/gear.zip)

[left rack and pinion assembly.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003830/left.rack.and.pinion.assembly.zip)

[left rack and pinion.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003832/left.rack.and.pinion.zip)

[rack 2.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003833/rack.2.zip)

[rack and pinion full assembly.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003834/rack.and.pinion.full.assembly.zip)

[wheel.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003835/wheel.zip)

[camp rod gear assembly.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003836/camp.rod.gear.assembly.zip)

[clamp to rod assembly.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003838/clamp.to.rod.assembly.zip)

[clamp to rod.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003839/clamp.to.rod.zip)

[clamp (2).zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003840/clamp.2.zip)

[base part.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003841/base.part.zip)

[base with rack and pinion.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003842/base.with.rack.and.pinion.zip)

**_FULL ASSEMBLY .iam FILE_**

[FULL ASSEMBLY.zip](https://github.com/A-Division-2022-2023-Odd/Repo-06/files/11003859/FULL.ASSEMBLY.zip)
