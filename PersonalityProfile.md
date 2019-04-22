# Description

This structure allows the parameterization of the behaviours used by the robot when expressing a personality.

# Constructor and Attributes

## Constructor

```python 
PersonalityProfile(name, minimumTouchTimeInSeconds, attentionCallBehavior, attentionCallBehaviorDelayInSeconds, personalityBehaviorList)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the profile. |
| minimumTouchTimeInSeconds: float | The time needed to activate a behavior while the robot is being held during an interaction. |
| attentionCallBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) used when the robot performs an attention call. |
| attentionCallBehaviorDelayInSeconds: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The time needed to activate an attention call. |
| personalityBehaviorList: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior)[] | An array with all the possible personality behaviors which can be triggered in the course of an interaction. |

## Example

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
