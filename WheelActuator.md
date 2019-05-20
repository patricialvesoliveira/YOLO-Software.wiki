This class allows the direct manipulation of the robot’s wheel motors. The considered movement space is an uniform grid (depicted by the figure below).

![WheelActuator.png](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/WheelActuator.png)

# Constructor and Attributes

### Constructor

```python 
WheelActuator()
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| A1,B1,C1,A2,B2,C2: ints | Internal wheel driver flags. |
| motor1,motor2,motor3: GPIO connector | Direct GPIO (programmable pins where the wheels are input) connectors. |

# Methods

```python 
resetPinInput(): void
```
### Description    
This method resets the attributes of WheelActuator to the original values.

# 

```python 
cleanupGPIOPins(): void
```
### Description
This method allows to safely delete the GPIO connections created when the actuator instance is built.

# 

```python 
moveTo(waypoint, speed): void
```
### Description
This method commands and coordinates the wheel motors so that the robot follows a specific direction. 

### Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| waypoint: Vector2(int,int) | Target movement coordenates. The coordinates correspond to those given in the figure above (or middle points interpolated between such coordinates). |
| speed: float | Motor speed in meters per second. |

# 

# Example

```python 
wheelActuator = WheelActuator()
wheelActuator.moveTo( [ 1.0, 1.0 ], 50 )
```