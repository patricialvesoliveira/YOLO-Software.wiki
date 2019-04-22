# Description

This class represents a behavior using directly the actuators of the robot.

# Constructor and Attributes

## Constructor

```python 
SimpleBehavior(bodyRef, maxBehaviorRepetitions, duration)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| bodyRef: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) | A reference to the Body of the Agent instance being applied. This reference is needed so that the behavior has access to the actuators while it is being executed. |
| maxBehaviorRepetitions: int | Indicates the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) the mind will consider during an interaction. |
| duration: float | The duration of the behavior in seconds. |


# Methods

```python 
behaviorActions(): void
```
## Description
This method executes the actions associated to the behavior.

------------------------------------------------

```python 
applyBehavior(): void
```
## Description
This method calls behaviorActions() while the behavior is not over.

------------------------------------------------

```python 
resetBehavior(): void
```
## Description
This method resets the simple behavior, so that it can be started again. If this method is called mid-way through the execution of the behavior, the behavior restarts.

------------------------------------------------

```python 
finishBehavior(): void
```
## Description
This method stops the composed behavior if it is still executing.


# Example

**not sure about this**

```python 
```