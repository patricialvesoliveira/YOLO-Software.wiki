# Description

This class allows the direct manipulation of the robot’s crown lights (Depicted in the image below).

![LEDActuator.png](https://github.com/patricialvesoliveira/YOLO-Software/wiki/images/LEDActuator.png)

# Constructor and Attributes

## Constructor

```python 
LEDActuator()
```

# Methods

```python 
setColor(green, red, blue) : void
```
## Description    
This method commands the LEDs to display a certain color. The color pattern it uses is addictive GRB. GRB is used for code convenience (opposing to RGB) as the LED controller also uses this basic component ordering.

## Parameters
|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| green: float | The green component of the color. The expected value is in the range [0,1]. |
| red: float | The red component of the color. The expected value is in the range [0,1]. |
| blue: float | The blue component of the color. The expected value is in the range [0,1]. |
------------------------------------------------

## ```python 
setBrightness(brightness): void
```
## Description
This method commands the LEDs to display the last set color with a certain intensity. 

## Parameters
|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| brightness: float | The color brightness. The expected value is in the range [0,1]. |

------------------------------------------------

# Example

**TODO**