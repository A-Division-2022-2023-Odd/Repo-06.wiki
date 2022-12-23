# Assign weights to the objectives
|Obejectives|Weights|
|-----------|-------|
|Safety|4|
|Ease of use|5|
|Portability|3|
|Looks/Aesthetic|2|
|Cost|1|

# Pugh chart for the 4 alternative designs shown in figures
|Design objectives|Weights|Concept 1|Concept 2|Concept 3|Concept 4|
|-----------------|-------|---------|---------|---------|---------|
|Safety|4|-|Datum|--|++|
|Easy to use|5|-|Datum|++|+|
|Durability|3|-|Datum|+|--|
|Looks/Aesthetic|2|+|Datum|+|+|
|Cost|1|+|Datum|+|--|
|Score(+) |   | 3 | 0 | 16 | 15   
|Score (-) |   | -12 | 0 | -8 | -8 |
|Total |   | -9 | 0 | 8 | 7|



Concept 1
![image](https://user-images.githubusercontent.com/119519787/209192266-1be8ea49-3e7d-47f1-b06a-39dedfaa3fa4.png)


Concept 2
![image](https://user-images.githubusercontent.com/119519787/209192368-ecfbd186-139b-4409-a0b1-bfac0fe4c1bf.png)


Concept 3
![image](https://user-images.githubusercontent.com/119519787/209192449-4cb3a51c-3da1-40fa-a102-d481b091bf6c.png)


Concept 4
![image](https://user-images.githubusercontent.com/119519787/209192518-70a32879-5cb5-4579-b7c7-16ad3185df5c.png)

# Justifications

|Design No. | Objective | Score Allocated | Justification for the Score|
|-----------|-----------|-----------------|----------------------------|
|1| Safety | - | Possibility of the third person figuring out the motion gesture is high|
| | Ease of Use | - | The IR sensor is not always accurate|
| | Durability | 0 | The sensor may easily be damaged due to external factors|
| | Looks/Aesthetics | + | Elegant|
| | Cost | + | The IR sensor is pretty cheap|
|2| Safety | Datum | MPU6050 is connected to a key which is pretty safe|
| |Ease of Use | Datum | The wheel unlocks/locks if it is rotated in a certain angle|
| |Durability | Datum | Since it's directly connected to steering wheel we consider this deign to be the most  durable|
| |Looks/Aesthetics | Datum | Elegant|
| |Cost | Datum | The MPU6050 board is affordable|
|3| Safety | -- | Pincodes can easily be hacked|
| |Ease of Use | ++ | It's pretty easy to use|
| |Durability | 0 | Passcode locks are pretty durable|
| |Looks/Aesthetics | + | Elegant|
| |Cost |+ | Cheap|
|4| Safety | ++ | Biometrics, hard to hack|
| |Ease of Use | + | Very easy to use|
| |Durability | 0 | The fingerprint sensor might wear off|
| |Looks/Aesthetics | + | Elegant|
| |Cost | -- | Fingerprint sensors are expensive| 

### Selected design - Design 2

# Product Architecture

## Functional Clustering

![flow chart](https://user-images.githubusercontent.com/119512278/209183119-20ea56a3-40ea-4e1a-a559-c56345e9a60a.jpg)

## Subsystem List

|Sl no.|Sub Systems|
|-------|-----------------|
|1|Steering Wheel Unit|
|2|Locking Unit|
|3|Indication|


## Interaction Details

|Steering wheel unit|Locking unit|Indication(Interference Unit)|
|--------------------------|----------------|--------------------------------------|
|Spatial|||
|Data|☒|☒|
|Material|||

|Locking unit| Steering wheel unit|Indication(Interference Unit)|
|----------------|---------------------------|--------------------------------------|
|Spatial|||
|Data|☒|☒|
|Material|||

|Indication(Interference Unit)| Steering wheel unit| Locking unit |
|---------------------------------------|--------------------------|------------------|
|Spatial|||
|Data|☒|☒|
|Material|||




