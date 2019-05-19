Two child classes [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior) were implemented so that behavior connected to either the [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator) or [MoveActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/MoveActuator) could be be executed (**BlinkBehavior** and **MoveBehavior**). Moreover, several children of each of those classes were built to reproduce specific behaviors. These classes have a similar signature to [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior), but integrate a small arity of specific attributes and produce a specific output. Below is included only their names, signature and description.

# BlinkBehavior

### Constructor

```python 
BlinkBehavior(bodyRef, blinkColor, brightness, maxBehaviorRepetitions, duration, defaultColor)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| bodyRef: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) | A reference to the agent's [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) instance.                                                        |
| blinkColor: [Color](https://pypi.org/project/colour/) | The color of the behavior's blink procedure. |
| brightness: [ColorBrightness](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations) | The brightness of the behavior's blink procedure. |
| maxBehaviorRepetitions: int | The total number of times the behavior is executed. |
| duration: float | The duration of the behavior in seconds. |
| defaultColor: [Color](https://pypi.org/project/colour/) | The color considered when the blink animation ends. |



## Methods

```python 
behaviorActions(): void
```
### Description
This method executes the actions associated to the behavior.


```python 
finishBehavior(): void
```
### Description
This method stops the composed behavior if it is still executing.


```python 
checkForBehaviorEnd(): bool
```
### Description
This method checks if the behavior is over.


```python 
lerpColor(percentage: decimal, currentColor: [Color](https://pypi.org/project/colour/), newColor: [Color](https://pypi.org/project/colour/)): [Color](https://pypi.org/project/colour/)
```
### Description
This method applies a smooth transition between colors considering a certain ratio.

### Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| percentage: decimal | The ratio to consider. |
| currentColor: [Color](https://pypi.org/project/colour/) | The lerp's starting color. |
| newColor: [Color](https://pypi.org/project/colour/) | The lerp's ending color. |

## BlinkBehavior sub-classes:
- **BlinkBehaviorEaseIn**: The robot's crown lights gradually turn on according to a sin function interpolation;
- **BlinkBehaviorEaseOut**: The robot's crown lights gradually turn off according to a sin function interpolation;
- **BlinkBehaviorEaseInOut**: The robot's crown lights gradually turn on and then off according to a sin function interpolation;
- **BlinkBehaviorInstant**: The robot's crown lights instantly turn on;
- **BlinkBehaviorLinear**: The robot's crown lights gradually turn on according to a linear interpolation.


# MoveBehavior

### Constructor

```python 
MoveBehavior(bodyRef, movementSpeed, movementDirection, maxBehaviorRepetitions, duration)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| bodyRef: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) | A reference to the agent's [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) instance.                                                        |
| movementSpeed: decimal | The speed to which the robot moves. |
| movementDirection: [MovementDirection](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Behavior-Enumerations) | The brightness of the behavior's blink procedure. |
| maxBehaviorRepetitions: int | Indicates the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) the mind will consider during an interaction. |
| duration: float | The duration of the behavior in seconds. |
| defaultColor: [Color](https://pypi.org/project/colour/) | The color considered when the blink animation ends. |



## Methods

```python 
initBehavior(): void
```
### Description
This method initializes the actions associated to the behavior.


```python 
behaviorActions(): void
```
### Description
This method executes the actions associated to the behavior.


```python 
finishBehavior(): void
```
### Description
This method stops the composed behavior if it is still executing.



```python 
reversePath(path): Vector2[]
```
### Description
This method reverses a path so that the last waypoint becomes the first and so on.

### Parameters
|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| path: Vector2[] | The set of waypoints to reverse. |


```python 
followPath(pathLength, nextWaypoint): void
```
### Description
This method instructs the robot to follow a certain set of waypoints sequentially.


### Parameters
|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| pathLength: int | The number of waypoints in the path to follow. |



```python 
reachedNewWaypoint(pathLength): bool
```
### Description
This method checks if the robot has reached a certain spacial point.


### Parameters
|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| pathLength: int | The number of waypoints in the path being followed. |



```python 
checkForBehaviorEnd(): bool
```
### Description
This method checks if the behavior is over.


## MoveBehavior sub-classes:
- **MoveBehaviorCurved**: The robots' motors follow a wavelike path;
- **MoveBehaviorStraight**: The robots' motors move the robot in a straight line;
- **MoveBehaviorLoops**: The robots' motors follow a looped (curly) path;
- **MoveBehaviorRect**: The robots' motors move the robot in a ladder-type path;
- **MoveBehaviorForwardAndBack**: The robots' motors make the robot go in a straight line following two opposing directions alternately;
- **MoveBehaviorSpikes**: The robots' motors make the robot follow a spiked path.


# Example

```python
moveBehaviorExample = MoveBehaviorLoops(bodyRef, 95, MovementDirection.FORWARD, 2, 1.5)
blinkBehaviorExample = BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 2, 3.0, Color(rgb=(0.0, 0.0, 1.0)))
while true:
  moveBehaviorExample.applyBehavior()
  if moveBehaviorExample.isOver:
    blinkBehaviorExample.applyBehavior()
  if blinkBehaviorExample.isOver:
    break
moveBehaviorExample.finishBehavior()
blinkBehaviorExample.finishBehavior()
```
