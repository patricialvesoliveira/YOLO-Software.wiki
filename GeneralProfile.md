This structure allows the parameterization of some broader behaviors of the robot, such as how the robot starts and ends an interaction, how it behaves while waiting for the user's input, and how it reacts when being held.

# Constructor and Attributes

### Constructor

```python 
GeneralProfile(name, helloBehavior, goodbyeBehavior, pupeteerBehavior, idleBehavior, minimumTouchTimeInSeconds)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the profile. |
| helloBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)| [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) executed when the current interaction starts. |
| goodbyeBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) executed when the current interaction ends. |
| pupeteerBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) executed while the robot is held. |
| idleBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) executed while the robot waits for events to be triggered. |
| minimumTouchTimeInSeconds: float | The time needed to activate a personality or creativity behavior (if any) while the robot is being held during an interaction. |


# Default GeneralProfile

When no general profile is parameterized and passed to the agent, one is generated automatically. 
This parameterization is also used when one of three presets are used: "AFFECTIVE", "PUNK" and "ALOOF". Its `minTouchTimeInSeconds` is set to the value `1.0` and it includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,1.0,1.0\] (white)     | Medium     | Ease in | 1       | 3    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[1.0,1.0,1.0\] (white)     | Medium     | Ease out | 1       | 3    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[1.0,1.0,1.0\] (white)     | Medium     | Instant | 1       | 1 (performed as long as held)   | \-                   | \-         | \-        | \-      | \-   |


# Example

```python 
controlColor = Color(rgb=(0.2,0.0,0.0))
controlRef = agent.getControlRef()
    
helloBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseIn(controlRef, controlColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(controlRef,[BlinkBehaviorInstant(controlRef, controlColor, ColorBrightness.HIGH, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])
    
behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
idleBehavior = ComposedBehavior(controlRef, behaviorList)
    
customGeneralProfile = GeneralProfile("CustomGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 3.0)
```
