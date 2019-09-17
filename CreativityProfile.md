This structure allows the parameterization of the behaviors used by the robot when expressing creativity. This profile takes into account different moments of the story arc (rising action, climax, and falling action) associated with different creativity-stimulating techniques (divergent and convergent thinking techniques).

# Constructor and Attributes

### Constructor

```python 
CreativityProfile(name, 
risingActionTimeInMinutes, risingActionBehaviorDict, risingActionBehaviorType, 
climaxTimeInMinutes, climaxBehaviorDict, climaxBehaviorType, 
fallingActionTimeInMinutes, fallingActionBehaviorDict, fallingActionBehaviorType)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the profile. |
| risingActionTimeInMinutes: float | The time span of the rising action phase. |
| risingActionBehaviorDict: Dictionary<[ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations), [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)> | A dictionary containing the mapping between the possible recognized shapes (represented by the enumeration ShapeType) and the [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) triggered for each shape in the rising action story arc phase. |
| risingActionBehaviorType: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations) | The type of behavior selection (represented by the enumeration [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)) to be expected in the rising action story arc phase. |
| climaxInMinutes: float | The time span of the climax story arc phase. |
| climaxBehaviorDict: Dictionary<[ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations), [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)> | A dictionary containing the mapping between the possible recognized shapes (represented by the enumeration [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)) and the [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) triggered for each shape in the climax story arc phase. |
| climaxBehaviorType: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations) | The type of behavior selection (represented by the enumeration  [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)) to be expected in the climax story arc phase. |
| fallingActionTimeInMinutes: float | The time span of the falling action story arc phase. |
| fallingActionBehaviorDict: Dictionary<[ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations), [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)> | A dictionary containing the mapping between the possible recognized shapes (represented by the enumeration [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)) and the [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) triggered for each shape in the falling action story arc phase. |
| climaxBehaviorType: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)| The type of behavior selection (represented by the enumeration [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)) to be expected in the falling action story arc phase. |


# Default CreativityProfile


When no CreativityProfile is parameterized and passed to the agent, one is generated automatically.
The default profile does not include any behavior.


# CreativityProfile Presets

A concrete parameterization is used when one of the three presets are used: "HARMONIOUS", "CHATTY" and "ALOOF". It includes slow mirror and fast contrast behaviors for all shapes. Those behaviors are scheduled differently when the robot enters the different stages of the storytelling arc during an interaction (as represented in the enumeration [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations)). In the rising and falling action, it performs slow mirror movements and in the climax it resorts to fast contrast movements.

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Slow Mirror          | \-                          | \-         | \-          | \-      | \-   | Curr. Rec. Shape     | 30         | Forward   | 2       | 3.5  |
| Fast Contrast        | \-                          | \-         | \-          | \-      | \-   | Not Curr. Rec. Shape | 95         | Forward   | 2       | 1.5  |


# Example

```python 
creativitySlowBehaviorDict = {}
creativityFastBehaviorDict = {}

behaviorList = []
behaviorList.append(MoveBehaviorLoops(controlRef, 95, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
curvedFastBehavior = ComposedBehavior(controlRef, behaviorList)
creativityFastBehaviorDict[ShapeType.CURVED] = curvedFastBehavior
    
behaviorList = []
behaviorList.append(MoveBehaviorLoops(controlRef, 30, MovementDirection.FORWARD, 2, 3.5))
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 2, 7.0, Color(rgb=(0.0, 0.0, 0.0))))
curvedSlowBehavior = ComposedBehavior(controlRef, behaviorList)
creativitySlowBehaviorDict[ShapeType.CURVED] = curvedSlowBehavior
    
behaviorList = []
behaviorList.append(MoveBehaviorLoops(controlRef, 95, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
loopsFastBehavior = ComposedBehavior(controlRef, behaviorList)
creativityFastBehaviorDict[ShapeType.LOOPS] = loopsFastBehavior
    
behaviorList = []
behaviorList.append(MoveBehaviorLoops(controlRef, 30, MovementDirection.FORWARD, 2, 3.5))
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 2, 7.0, Color(rgb=(0.0, 0.0, 0.0))))
loopsSlowBehavior = ComposedBehavior(controlRef, behaviorList)
creativitySlowBehaviorDict[ShapeType.LOOPS] = loopsSlowBehavior
    
(...)
creativityProfile = CreativityProfile("Creative",
        3.1, creativitySlowBehaviorDict, StoryArcBehaviorType.CONTRAST,
        5.1, creativityFastBehaviorDict, StoryArcBehaviorType.CONTRAST,
        3.1, creativitySlowBehaviorDict, StoryArcBehaviorType.MIRROR)
```
