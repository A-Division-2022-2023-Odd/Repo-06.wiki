# ELECTRO MECHANICAL LOCK

## Need Statement
An electric automobile industry and furniture company are conducting a contest to get best looking mechanism for vehicles, doors, tables, drawers etc.

## Introduction
* Electromechanical locks has a wide range of usage where there are demands of fast locking and operation. Electromechanical locks can be used on both light and heavy interior doors, exterior doors and also on fire protective doors.
* These electronic door locks can be controlled by a variety of electrical impulse generating equipment. For example access control systems, keypad, card reader and timer. 
* The locks have sensors with the following monitoring outputs: position of bolt, handle down, request to exit, door status.
* The locks can always be opened mechanically through cylinder or thumbturn.

## Importance of Electromechanical locks
* Probably the first advantage of an electromechanical lock is the choice of electronic credentials. These include a keypad and codes, electronic cards including magstripe, proximity and smart cards, and biometrics including fingerprint, facial characteristics and retina scans.
* An advantage of electromechanical locks is employees, especially maintenance and security personnel, no longer have to carry rings of keys for access.
* Mechanical override is an important consideration. If the electronics stop functioning, a mechanical override can be a lifesaver. On the other hand, mechanical override is not monitored on some electromechanical locks, permitting someone to use a key in order to gain access at anytime without a record.
* Requiring more than one credential can provide a higher level of security.
* Some electromechanical locks keep a record of which users have gained access and which have been refused access.
* Add time and date to an electromechanical lock and you can limit access for one, many or all to specific dates and times. You can know when each unique user gains access (and if desired egress), at what day and time.
*  Some electromechanical locks provide dual purposes to control access and to be a time clock to know exactly when persons arrive. Some electromechanical locks and operating software enable companies to determine the time and attendance of personnel.
* Electromechanical locks can be master keyed (programmed) to operate all of the locks each user requires in order to do their jobs. If the locks are networked, the programming is at a central computer. If not networked, each lock must be programmed for each user.
* Electromechanical locks can provide remote access as well as one-time user codes for a single use by an authorized individual. A one-time user code is designed for single access and can be programmed to expire if the code has not been entered with a specified period of time.
* When it comes to car security, it’s important to add layers of security as opposed to just one type, like a [steering wheel] lock, for example. Don’t get us wrong, the steering wheel lock can aid in preventing your car from being stolen, but it’s not without its flaws. Ultimately, we wondered if steering wheel locks really serve their purpose.

## Disadvantages of an Electromechanical lock
* The disadvantage is that mechanical locks are usually easier to make repairs and less expensive to replace.
* Many electromechanical locks are designed for field troubleshooting, but are not designed for field repair. They may require replacement instead of repair.
* It requires low break-in force, and requires continuous power supply in order to maintain the locked state, higher power consumption and limited life of the back-up battery.

## Working and Components of an electromechanical lock
* These electronic door locks can be controlled by a variety of electrical impulse generating equipment. For example access control systems, keypad, card reader and timer. 
* The locks have sensors with the following monitoring outputs: position of bolt, handle down, request to exit, door status. 
* The locks can always be opened mechanically through cylinder or thumb turn.

1. Split Spindle
> Models with split spindle function have an electronically controlled outside handle while the lock always can be opened from the inside handle. This requires a split spindle handle. 
> The locks can always be opened mechanically by cylinder. 
> These electronic door locks are automatically deadlocked when the door is closed. 
> The split spindle function allows for a more convenient usage because the lack of need for a push button to exit.

![](https://www.safetron.com/images/sl5005.jpg)

2. Simple function
> On these models such as both inside and outside handles are electronically controlled. The locks can always be opened mechanically by cylinder or thumbturn. These electronic door locks are suitable when there’s a demand for extended door control as you can have access control on both entrance and exit.

![](https://www.kls-locks.com/img/cms/solenoid.png)           

3. Double action bolt
> Models with double action bolt such as are suitable for use where the door requires a push or pull operation. These electronic door locks can be used together with a automatic swing door operator. Safetron SL 530 is the only lock on the market with double action bolt which is approved for use in fire rated doors. They can also be operated together with emergency exit device Safetron 791 and 792.

![](https://commercial.schlage.com/content/dam/schlage-commercial/product-images/cylindrical-locks/SCH_ND10_RHO_626_1000x1000_EXT-ASM.png)

4. Biometric EM lock
> Fingerprint Reader, Built-in card reader
User verification with Fingerprint or card
Numeric Keys, Tamper Alarm
Reading Head to data Output. Few of Biometric EM locks other than fingerprint can also have an IRIS scanner, Face lock etc.

![](https://5.imimg.com/data5/UO/UC/MY-46674413/biometric-electronic-lock-for-wooden-door-500x500.jpg)

## Components to use in our project
1. Arduino mother board
1. MPU 6050
1. Wires and cables
1. Pneumatic actuator Servo Motor
1. Solenoid lock
1. Transistor


## Idea or Execution of the plan

Here are the link to the videos that we are going to be referring to while making the Electromechanical lock 
https://youtu.be/mzwovYcozvI
https://youtube.com/shorts/HOeZ9vCm4R8?feature=share
Steering Lock

![IMG_20221216_202339](https://user-images.githubusercontent.com/119519787/208235962-8db6977c-23a8-4633-a152-81c3cf4d000c.jpg)

## MPU6050 Gyro/Accelerometer Sensor
The sensor contains a MEMS accelerometer and a MEMS gyro in a single chip. It is very accurate, as it contains a 16-bits analog to digital conversion hardware for each channel. Therefor it captures the x, y, and z channel at the same time. The sensor uses the I2C-bus to interface with the Arduino.

The MPU6050 consist of 3-axis Accelerometer with Micro Electro Mechanical (MEMs) technology. It used to detect the angle of tilt or inclination along the X, Y, and Z axes as shown in the below figure.

![](https://how2electronics.com/wp-content/uploads/2018/06/3_Angle_of_Inclination-300x265.png)

## Cam and follower Mechanism: -

A cam is a rotating or sliding piece in a mechanical linkage that drives a mating component known as a follower. From a functional viewpoint, a cam-and-follower arrangement is very similar to the linkages. The cam accepts an input motion (rotary motion or linear motion) and imparts a resultant motion (linear motion or rotary motion) to a follower.

![](https://mechanicalengineering.blog/wp-content/uploads/2015/12/cam-nomeclature.png)

cam profile: Cam profile is outer surface of the disc cam.

Base circle: Base circle is the smallest circle, drawn tangential to the cam profile.

Trace point: Trace point is a point on the follower, trace point motion describes the movement of the follower.

Pitch curve: Pitch curve is the path generated by the trace point as the follower is rotated about a stationery cam.

Prime circle: Prime circle is the smallest circle that can be drawn so as to be tangential to the pitch curve, with its centre at the cam centre.

Pressure angle: The pressure angle is the angle between the direction of the follower movement and the normal to the pitch curve.

Pitch point: Pitch point corresponds to the point of maximum pressure angle.

Pitch circle: A circle drawn from the cam center and passes through the pitch point is called Pitch circle.

Stroke: The greatest distance or angle through which the follower moves or rotates

### Types of cam
Cams can be classified into the following three types based on their shapes. They are:

* Plate or disk cams: Plate or disk cams are the simplest and most common type of cam. A plate cam is illustrated in figure 3 (a). This type of cam is formed on a disk or plate. The radial distance from the center of the disk is varied throughout the circumference of the cam. Allowing a follower to ride on this outer edge gives the follower a radial motion.
* Cylindrical or drum cam: A cylindrical or drum cam is illustrated in figure 3 (b). This type of cam is formed on a cylinder. A groove is  cut into the cylinder, with a varying location along the axis of rotation. Attaching a follower that rides in the groove gives the follower motion along the axis of rotation.
* Linear cam: A linear cam is illustrated in figure 3 (c). This type of cam is formed on a translated block. A groove is cut into the block with a distance that varies from the plane of translation. Attaching a follower that rides in the groove gives the follower motion perpendicular to the plane of translation.
![](https://mechanicalengineering.blog/wp-content/uploads/2015/12/cam-types.png)
## Cam and follower Mechanism: -

A cam is a rotating or sliding piece in a mechanical linkage that drives a mating component known as a follower. From a functional viewpoint, a cam-and-follower arrangement is very similar to the linkages. The cam accepts an input motion (rotary motion or linear motion) and imparts a resultant motion (linear motion or rotary motion) to a follower.

![](https://mechanicalengineering.blog/wp-content/uploads/2015/12/cam-nomeclature.png)

cam profile: Cam profile is outer surface of the disc cam.

Base circle: Base circle is the smallest circle, drawn tangential to the cam profile.

Trace point: Trace point is a point on the follower, trace point motion describes the movement of the follower.

Pitch curve: Pitch curve is the path generated by the trace point as the follower is rotated about a stationery cam.

Prime circle: Prime circle is the smallest circle that can be drawn so as to be tangential to the pitch curve, with its centre at the cam centre.

Pressure angle: The pressure angle is the angle between the direction of the follower movement and the normal to the pitch curve.

Pitch point: Pitch point corresponds to the point of maximum pressure angle.

Pitch circle: A circle drawn from the cam center and passes through the pitch point is called Pitch circle.

Stroke: The greatest distance or angle through which the follower moves or rotates

### Types of cam
Cams can be classified into the following three types based on their shapes. They are:

* Plate or disk cams: Plate or disk cams are the simplest and most common type of cam. A plate cam is illustrated in figure 3 (a). This type of cam is formed on a disk or plate. The radial distance from the center of the disk is varied throughout the circumference of the cam. Allowing a follower to ride on this outer edge gives the follower a radial motion.
* Cylindrical or drum cam: A cylindrical or drum cam is illustrated in figure 3 (b). This type of cam is formed on a cylinder. A groove is  cut into the cylinder, with a varying location along the axis of rotation. Attaching a follower that rides in the groove gives the follower motion along the axis of rotation.
* Linear cam: A linear cam is illustrated in figure 3 (c). This type of cam is formed on a translated block. A groove is cut into the block with a distance that varies from the plane of translation. Attaching a follower that rides in the groove gives the follower motion perpendicular to the plane of translation.
![](https://mechanicalengineering.blog/wp-content/uploads/2015/12/cam-types.png)




# Links 
1. https://www.safetron.com/en/products/electromechanical-locks
1. https://www.locksmithledger.com/electronics-access-control/article/10252619/benefits-of-electromechanical-locks-for-controlling-access
1. https://www.assaabloy.com/tz/en/stories/news/electromechanical-&-electric-locks--know-your-options 

(1) When the ignition key is in the ACC or ON position When the ignition key is in the ACC or ON position, the lock stopper and lock bar are pushed to the right by the cam of the camshaft. The lock release lever therefore falls into the groove in the lock stopper, preventing the lock stopper and lock bar from moving to the left, and thus preventing the steering wheel from being locked while the vehicle is being driven.
(2) When the ignition key is turned from ON to ACC position When the ignition key is turned from ON to ACC position (shutting off the engine), the lock release lever strikes against the left edge of the groove in the lock stopper, preventing the lock stopper and lock bar from moving to the left (and thus preventing the steering wheel from being locked).

(3) When the ignition key is in the ACC position As long as the ignition key is not pushed in while the lock is in the ACC position, the push plate is pushed out by the cylinder rotor return spring. For the reason, the stopper plate protrudes out and strikes against the edge of the lock body, preventing the rotor and ignition key from being turned to the LOCK position.

(4) When the ignition key is turned from ACC to LOCK position When the key is pushed in while in the ACC position, the rotor and push plate are pushed in also. The upper part of the stopper plate therefore rides up the diagonal wall of the groove in the push plate, and the lower part of the push plate goes into the camshaft. The ignition key, push plate, and camshaft are therefore free to turn as on unit from the ACC position to the LOCK position. However, since the end of the lock release lever is still being hold down by the key, it prevents the lock stopper and lock bar from moving to the left.

(5) When the ignition key is removed When the key is pulled out from the rotor, the lock release lever disengages (moves up) from the lock stopper, and the lock bar goes into the steering main shaft groove, locking the steering main shaft.

Post navigation
A steering linkage is a combination of the rods and arms that transmit the movement of the steering gear to the left and right front wheels. The steering linkage must accurately transmit the movement of the steering wheel to the front wheels as they move up and down while the vehicle is running. There are various linkage arrangements and joint constructions designed to do this.
![image](https://user-images.githubusercontent.com/119512278/209097378-e0dbaeff-8e9d-4e18-b255-001737329639.png)
![image](https://user-images.githubusercontent.com/119512278/209097742-c71afc2d-a986-427d-b7ce-3472746d416c.png)


