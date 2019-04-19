# Description

[Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) coordinates the actions related to the sensor and actuator classes ([TouchSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/TouchSensor) , [OpticalSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/OpticalSensor), [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator), [WheelActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/WheelActuator)).

# Constructor and Attributes

## Constructor

```python 
Body(name: string)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| touchSensor: [TouchSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/TouchSensor)| The body’s touch sensor controller. |                                            
| opticalSensor: [OpticalSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/OpticalSensor)| The body’s optical sensor controller. |                                                      
| LEDActuator: [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator) | The body’s LED actuator controller. |
| wheelActuator: [WheelActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/WheelActuator) | The body’s wheel actuator controller. |
| color: Color | The current color tone held by the robots’ LEDs. This attribute is related to the lower level class [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator). |
| colorBrightness: float | The current color intensity held by the robots’ LEDs. This attribute is related to the lower level class [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator). |


# Methods

```python 
update(): void
```
## Description
This method updates the robot’s sensors and actuators.

-----------------------------------------------------------------

```python 
setColor(newColor): void
```
## Description
Besides setting the color attribute of Body, this method applies a certain color tone to the robot’s LEDs (using [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator)).

## Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| newBrightness: Color | The new brightness to apply.|

-----------------------------------------------------------------

```python 
setWheelMovement(waypoint, speed): void
```
## Description
This method orders the wheelActuator to direct the robot to a certain point in space at a certain speed as defined in the [WheelActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/WheelActuator) class.

## Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| waypoint: Vector2D | The point for the [WheelActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/WheelActuator) to move the robot.|
| speed: float | The speed at which the [WheelActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/WheelActuator) moves the robot.|