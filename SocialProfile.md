This structure allows the parameterization of the behaviors used by the robot when expressing a social profile.

# Constructor and Attributes

### Constructor

```python 
SocialProfile(name, attentionCallBehavior, attentionCallBehaviorDelayInSeconds, socialBehaviorList)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the profile. |
| attentionCallBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) used when the robot performs an attention call. |
| attentionCallBehaviorDelayInSeconds: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The time needed to activate an attention call. |
| socialBehaviorList: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)[] | An array with all the possible social behaviors which can be triggered in the course of an interaction. |


# Default SocialProfile

The current default SocialProfile corresponds to an empty behavior. Its `attentionCallBehaviorDelayInSeconds` is set to the value `30`.

# SocialProfile Presets

Three presets were developed for the SocialProfile classes: "HARMONIOUS", "EXUBERANT" and "ALOOF". Their `attentionCallBehaviorDelayInSeconds` is set to the value `30`.

The "HARMONIOUS" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Harmonious Idle           | \[1.0,0.55,0.0\] (yellow) | Medium     | Ease in-out | 2       | 1    | \-     | \-         | \-          | \-      | \-   |
| Harmonious Attention Call | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Circle | 40         | Forward     | 5       | 3    |
| Harmonious Social1   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Loops  | 50         | Forward     | 6       | 2    |
| Harmonious Social2   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Rect   | 50         | Forward     | 6       | 2    |
| Harmonious Social3   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | \-      | \-   | \-     | \-         | \-          | \-      | \-   |


The "EXUBERANT" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Exuberant Idle                | \[0.5,0.0,0.5\] (purple)  | High       | Ease in out | 2       | 1    | \-     | \-         | \-          | \-      | \-   |
| Exuberant Attention Call      | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 3       | 1    | Spikes | 90         | Alternating | 1.5     | 2    |
| Exuberant Social1        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 4.5     | 1    | Spikes | 90         | Forward     | 1.5     | 3    |
| Exuberant Social2        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 4.5     | 1    | Loops  | 80         | Forward     | 1.5     | 3    |
| Exuberant Social3        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 3       | 1    | \-     | \-         | \-          | \-      | \-   |


The "ALOOF" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Aloof Idle           | \[0.0,1.0,0.0\] (green)     | Low        | Ease in-out | 7       | 1    | \-                   | \-         | \-        | \-      | \-   |
| Aloof Attention Call | \-                          | \-         | \-          | \-      | \-   | \-                   | \-         | \-        | \-      | \-   |
| Aloof Social1   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 5       | 1    | Straight             | 20         | Forward   | 5       | 1    |
| Aloof Social2   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 5       | 1    | Straight             | 20         | Reverse   | 5       | 1    |
| Aloof Social3   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 8       | 1    | \-                   | \-         | \-        | \-      | \-   |





# Example

```python 
controlColor = Color(rgb=(0.2,0.0,0.0))
controlRef = agent.getControlRef()
    
behaviorList = []
behaviorList.append(BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(controlRef, behaviorList)
    
    
behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(controlRef, 90, MovementDirection.FORWARD, 3, 1.5))
socialBehavior1 = ComposedBehavior(controlRef, behaviorList)
    
    
socialBehaviorList = []
socialBehaviorList.append(socialBehavior1)
    
customSocialProfile = SocialProfile("CustomSocial", attentionCallBehavior, 30.0, socialBehaviorList)
```
