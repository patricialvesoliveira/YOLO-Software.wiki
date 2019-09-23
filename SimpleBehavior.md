This class represents a behavior using directly the actuators of the robot.

# Constructor and Attributes

### Constructor

```python 
SimpleBehavior(controlRef, maxBehaviorRepetitions, duration)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| controlRef: [Control](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Control) | A reference to the Control of the Agent instance being applied. This reference is needed so that the behavior has access to the actuators while it is being executed. |
| maxBehaviorRepetitions: int |  The total number of times the behavior is executed. |
| duration: float | The duration of the behavior in seconds. |


# Methods

```python 
behaviorActions(): void
```
### Description
This method executes the actions associated to the behavior.

# 

```python 
applyBehavior(): void
```
### Description
This method calls behaviorActions() while the behavior is not over.

# 

```python 
resetBehavior(): void
```
### Description
This method resets the simple behavior, so that it can be started again. If this method is called mid-way through the execution of the behavior, the behavior restarts.

# 

```python 
finishBehavior(): void
```
### Description
This method stops the composed behavior if it is still executing.