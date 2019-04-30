Two child classes [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior) were implemented so that behavior connected to either the [LEDActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/LEDActuator) or [MoveActuator](https://github.com/patricialvesoliveira/YOLO-Software/wiki/MoveActuator) could be be executed (BlinkBehavior and MoveBehavior). Moreover, several children of each of those classes were built to reproduce specific behaviors. These classes have the same signature than [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior) and differ only on the output they produce. As such, below is included only their names and description.

BlinkBehavior sub-classes:
- BlinkBehaviorEaseIn: The robot's crown lights gradually turn on according to a sin function interpolation;
- BlinkBehaviorEaseOut: The robot's crown lights gradually turn off according to a sin function interpolation;
- BlinkBehaviorEaseInOut: The robot's crown lights gradually turn on and then off according to a sin function interpolation;
- BlinkBehaviorInstant: The robot's crown lights instantly turn on.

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
