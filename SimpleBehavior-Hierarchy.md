Two child classes [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior) were implemented so that behavior connected to either the [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator) or [MoveActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/MoveActuator) could be be executed (BlinkBehavior and MoveBehavior). Moreover, several children of each of those classes were built to reproduce specific behaviors. These classes have a similar signature to [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior), but integrate a small arity of specific attributes and produce a specific output. Below is included only their names, signature and description.

#BlinkBehavior

# Constructor and Attributes

### Constructor

```python 
BlinkBehavior(bodyRef,repetitions,duration,keepBehaviorSetting)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the agent.                                                        |
| body: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body)  | The Body of this agent instance.                                                    |
| mind: [Mind](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Mind) | The Mind of this agent instance.                                                    |
| defaultCreativityProfile: [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) | The default [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) to be considered when no other one is parameterized. |
| defaultGeneralProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | The default [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) to be considered when no other one is parameterized.  |
| defaultGeneralProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | The default [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) to be considered when no other one is parameterized.     |



# Methods

```python 
interact(generalProfile = None, personalityProfile = None, creativityProfile = None): void
```



BlinkBehavior sub-classes:
- BlinkBehaviorEaseIn: The robot's crown lights gradually turn on according to a sin function interpolation;
- BlinkBehaviorEaseOut: The robot's crown lights gradually turn off according to a sin function interpolation;
- BlinkBehaviorEaseInOut: The robot's crown lights gradually turn on and then off according to a sin function interpolation;
- BlinkBehaviorInstant: The robot's crown lights instantly turn on;
- BlinkBehaviorLinear: The robot's crown lights gradually turn on according to a linear interpolation.

MoveBehavior sub-classes:
- MoveBehaviorCurved: The robots' motors follow a wavelike path;
- MoveBehaviorStraight: The robots' motors move the robot in a straight line;
- MoveBehaviorLoops: The robots' motors follow a looped (curly) path;
- MoveBehaviorRect: The robots' motors move the robot in a ladder-type path;
- MoveBehaviorForwardAndBack: The robots' motors make the robot go in a straight line following two opposing directions alternately;
- MoveBehaviorSpikes: The robots' motors make the robot follow a spiked path.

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
