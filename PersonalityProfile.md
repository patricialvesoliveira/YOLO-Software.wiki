This structure allows the parameterization of the behaviours used by the robot when expressing a personality.

# Constructor and Attributes

### Constructor

```python 
PersonalityProfile(name, minimumTouchTimeInSeconds, attentionCallBehavior, attentionCallBehaviorDelayInSeconds, personalityBehaviorList)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the profile. |
| minimumTouchTimeInSeconds: float | The time needed to activate a behavior while the robot is being held during an interaction. |
| attentionCallBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) used when the robot performs an attention call. |
| attentionCallBehaviorDelayInSeconds: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The time needed to activate an attention call. |
| personalityBehaviorList: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)[] | An array with all the possible personality behaviors which can be triggered in the course of an interaction. |


# Default PersonalityProfile

The current default personality profile corresponds to an empty behavior.

# PersonalityProfile Presets

Three presets were developed for the PersonaliyProfile classes: "AFFECTIVE", "PUNK" and "ALOOF".

The "AFFECTIVE" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Affective Idle           | \[1.0,0.55,0.0\] (yellow) | Medium     | Ease in-out | 2       | 1    | \-     | \-         | \-          | \-      | \-   |
| Affective Attention Call | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Circle | 40         | Forward     | 5       | 3    |
| Affective Personality1   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Loops  | 50         | Forward     | 6       | 2    |
| Affective Personality2   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Rect   | 50         | Forward     | 6       | 2    |
| Affective Personality3   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | \-      | \-   | \-     | \-         | \-          | \-      | \-   |


The "PUNK" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Punk Idle                | \[0.5,0.0,0.5\] (purple)  | High       | Ease in out | 2       | 1    | \-     | \-         | \-          | \-      | \-   |
| Punk Attention Call      | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 3       | 1    | Spikes | 90         | Alternating | 1.5     | 2    |
| Punk Personality1        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 4.5     | 1    | Spikes | 90         | Forward     | 1.5     | 3    |
| Punk Personality2        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 4.5     | 1    | Loops  | 80         | Forward     | 1.5     | 3    |
| Punk Personality3        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 3       | 1    | \-     | \-         | \-          | \-      | \-   |


The "ALOOF" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Aloof Idle           | \[0.0,1.0,0.0\] (green)     | Low        | Ease in-out | 7       | 1    | \-                   | \-         | \-        | \-      | \-   |
| Aloof Attention Call | \-                          | \-         | \-          | \-      | \-   | \-                   | \-         | \-        | \-      | \-   |
| Aloof Personality1   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 5       | 1    | Straight             | 20         | Forward   | 5       | 1    |
| Aloof Personality2   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 5       | 1    | Straight             | 20         | Reverse   | 5       | 1    |
| Aloof Personality3   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 8       | 1    | \-                   | \-         | \-        | \-      | \-   |





# Example

```python 
bodyColor = Color(rgb=(0.2,0.0,0.0))
bodyRef = agent.getBodyRef()
    
behaviorList = []
behaviorList.append(BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(bodyRef, behaviorList)
    
    
behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 90, MovementDirection.FORWARD, 3, 1.5))
personalityBehavior1 = ComposedBehavior(bodyRef, behaviorList)
    
    
personalityBehaviorList = []
personalityBehaviorList.append(personalityBehavior1)
    
customPersonalityProfile = PersonalityProfile("CustomPersonality", 1.0, attentionCallBehavior, 30.0, personalityBehaviorList)
```
