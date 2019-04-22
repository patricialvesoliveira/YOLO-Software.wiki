# Description

This class allows the extraction of data from the touch sensor, positioned in the front of the robot (the golden tape depicted in the image below).

![TouchSensor.png](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/TouchSensor.png)

# Constructor and Attributes

## Constructor

```python 
TouchSensor()
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| sensorType: [SensorType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) | The type of the sensor. The value to be always set here is [SensorType.TOUCH](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants). |
| state: [TouchState](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) | The current state of the sensor. Either [TouchState.NOT_TOUCHING](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) when the sensor is not being touched or [TouchState.TOUCHING](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) otherwise. |


# Methods

```python 
update(): void
```
## Description
Updates the attribute state according to the information passed through the raspberry GPIO.

------------------------------------------------

```python 
getState(): TouchState
```
## Description
Getter for the state attribute.


# Example

```python 
isRobotBeingTouched = (self.body.getTouchSensor().getState() == TouchState.TOUCHING)
```