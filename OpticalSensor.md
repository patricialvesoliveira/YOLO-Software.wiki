# Description

This class allows the extraction of data from the optical sensor, positioned in the bottom of the robot. The optical sensor is recognized in the raspberry OS as a computer mouse. In order for shapes to be recognized this module uses a machine learning module. The location of the optical sensor is depicted by the figure below.

![OpticalSensor.png](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/OpticalSensor.png)

# Constructor and Attributes

## Constructor

```python 
OpticalSensor()
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| opticalSensor: Physical Optical Sensor | The connector for the mouse driver which monitors the robot optical sensor. |
| state: [OpticalState](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) | The current state of the sensor. Either [TouchState.NOT_RECEIVING](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) when the sensor is not being used or [TouchState.RECEIVING](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) otherwise. |
| opticalShape: [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) | The shape currently being recognized by the machine learning module. |
| newOpticalInfo | **TODO** |
| opticalSensorPosition | **TODO** |

# Methods

```python 
update(): void
```
## Description    
Updates the attribute `state` according to the information passed through the attribute `opticalSensor`.

------------------------------------------------

```python 
isOpticalSensorConnected(): bool
```
## Description
Checks if the OS recognizes the sensor.

------------------------------------------------

```python 
getCurrentRecognizedShape(): ShapeType
```
## Description
Getter for `opticalShape`.

# Example

```python 
shapeWasRecognized = (self.body.getOpticalSensor().getState() == OpticalState.FINISHED)
```