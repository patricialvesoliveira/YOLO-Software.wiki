# Description

This class represents a behavior composed of several simple behaviors. When it is updated, started and stopped all the simple behaviors are updated, started and stopped accordingly. The behavior is over only when all simple behaviors are over.

# Constructor and Attributes

## Constructor

```python 
ComposedBehavior(bodyRef, behaviorList)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| bodyRef: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) | A reference to the [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) of the [Agent](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Agent) instance being applied. This reference is needed so that the behavior has access to the actuators while it is being executed. |
| behaviorList: [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior)[] | The list of [SimpleBehaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior) that constitute this [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior). |


# Methods

```python 
applyBehavior(): void
```
## Description
This method executes the composed behavior.

------------------------------------------------

```python 
resetBehavior(): void
```
## Description
This method resets the composed behavior, so that it can be started again. If this method is called mid-way through the execution of the behavior, the behavior restarts.


------------------------------------------------

```python 
finishBehavior(): void
```
## Description
This method stops the composed behavior if it is still executing.


# Example

```python 
composedBehavior = ComposedBehavior() #creates a behavior which does nothing
tInit = time.time()
while true:
  composedBehavior.applyBehavior()

  tSpan = (time.Time() - tInit) 
  if tSpan > 20:
    break
  elif tSpan > 10:
    composedBehavior.resetBehavior()
composedBehavior.finishBehavior()
```