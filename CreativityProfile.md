# Description
This structure allows the parameterization of the behaviors used by the robot when expressing creativity. this profile takes in account the different moments of the story arc associated with one interaction as well as the different possible shapes that can be identified by the robot while being held.

# Constructor and Attributes

## Constructor

```python 
CreativityProfile(name, 
risingActionTimeInMinutes, risingActionBehaviorDict, risingActionBehaviorType, 
climaxTimeInMinutes, climaxBehaviorDict, climaxBehaviorType, 
fallingActionTimeInMinutes, fallingActionBehaviorDict, fallingActionBehaviorType)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the profile. |
| risingActionTimeInMinutes: float | The time span of the rising action phase. |
| risingActionBehaviorDict: Dictionary<[ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants), [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)> | A dictionary containing the mapping between the possible recognized shapes (represented by the enumeration ShapeType) and the [ComposedBehaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) triggered for each shape in the rising action story arc phase. |
| risingActionBehaviorType: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/StoryArc) | The type of behavior selection (represented by the enumeration [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/StoryArc)) to be expected in the rising action story arc phase. |
| climaxInMinutes: float | The time span of the climax story arc phase. |
| climaxBehaviorDict: Dictionary<[ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants), [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)> | A dictionary containing the mapping between the possible recognized shapes (represented by the enumeration [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants)) and the [ComposedBehaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) triggered for each shape in the climax story arc phase. |
| climaxBehaviorType: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/StoryArc) | The type of behavior selection (represented by the enumeration  [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/StoryArc)) to be expected in the climax story arc phase. |
| fallingActionTimeInMinutes: float | The time span of the falling action story arc phase. |
| fallingActionBehaviorDict: Dictionary<[ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants), [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)> | A dictionary containing the mapping between the possible recognized shapes (represented by the enumeration [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants)) and the [ComposedBehaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) triggered for each shape in the falling action story arc phase. |
| climaxBehaviorType: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/StoryArc)| The type of behavior selection (represented by the enumeration [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/StoryArc)) to be expected in the falling action story arc phase. |

## Example

```python 
creativitySlowBehaviorDict = {}
creativityFastBehaviorDict = {}

behaviorList = []
behaviorList.append(MoveBehaviorLoops(bodyRef, 95, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
curvedFastBehavior = ComposedBehavior(bodyRef, behaviorList)
creativityFastBehaviorDict[ShapeType.CURVED] = curvedFastBehavior
    
behaviorList = []
behaviorList.append(MoveBehaviorLoops(bodyRef, 30, MovementDirection.FORWARD, 2, 3.5))
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 2, 7.0, Color(rgb=(0.0, 0.0, 0.0))))
curvedSlowBehavior = ComposedBehavior(bodyRef, behaviorList)
creativitySlowBehaviorDict[ShapeType.CURVED] = curvedSlowBehavior
    
behaviorList = []
behaviorList.append(MoveBehaviorLoops(bodyRef, 95, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
loopsFastBehavior = ComposedBehavior(bodyRef, behaviorList)
creativityFastBehaviorDict[ShapeType.LOOPS] = loopsFastBehavior
    
behaviorList = []
behaviorList.append(MoveBehaviorLoops(bodyRef, 30, MovementDirection.FORWARD, 2, 3.5))
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 2, 7.0, Color(rgb=(0.0, 0.0, 0.0))))
loopsSlowBehavior = ComposedBehavior(bodyRef, behaviorList)
creativitySlowBehaviorDict[ShapeType.LOOPS] = loopsSlowBehavior
    
(...)
creativityProfile = CreativityProfile("Creative",
        3.1, creativitySlowBehaviorDict, StoryArcBehaviorType.CONTRAST,
        5.1, creativityFastBehaviorDict, StoryArcBehaviorType.CONTRAST,
        3.1, creativitySlowBehaviorDict, StoryArcBehaviorType.MIRROR)
```
