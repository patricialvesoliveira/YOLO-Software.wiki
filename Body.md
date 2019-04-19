# Description

Body coordinates the actions related to the sensor and actuator classes (TouchSensor, OpticalSensor, LEDActuator, WheelActuator).

# Constructor and Attributes

## Constructor

```python 
Body(name: string)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| touchSensor: TouchSensor                                | The body’s touch sensor controller.                                                       |
| opticalSensor: OpticalSensor                               | The body’s optical sensor controller.                                                       |
| LEDActuator: LEDActuator | The body’s LED actuator controller.
|
| wheelActuator: WheelActuator | The body’s wheel actuator controller.
|
| color: Color | The current color tone held by the robots’ LEDs. This attribute is related to the lower level class LEDActuator. 
|
| colorBrightness: float | The current color intensity held by the robots’ LEDs. This attribute is related to the lower level class LEDActuator.
|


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
Besides setting the color attribute of Body, this method applies a certain color tone to the robot’s LEDs (using LEDActuator).

## Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| newBrightness: Color | The new brightness to apply.|

-----------------------------------------------------------------

```python 
setWheelMovement(waypoint, speed): void
```
## Description
This method orders the wheelActuator to direct the robot to a certain point in space at a certain speed as defined in the WheelActuator class.

## Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| waypoint: Vector2D | The point for the wheelActuator to move the robot.|
| speed: float | The speed at which the wheelActuator moves the robot.|