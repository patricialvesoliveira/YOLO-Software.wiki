This example is based on the [Mickey Mouse](https://pt.wikipedia.org/wiki/Mickey_Mouse) cartoon character. It uses the following profiles:

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,0.0,0.0\] (red)     | High | Ease in | 3.0       | 1    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[1.0,0.0,0.0\] (red)      | High | Ease out | 3.0       | 1     | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[1.0,0.0,0.0\] (red)      | High | Instant | 1 (1 repetition per execution but performed as long as held) | 1 | \-                   | \-         | \-        | \-      | \-   |
| Idle | \[1.0,0.0,0.0\] (red)      | High | Ease in-out | 2.0       | 1   | \-                   | \-         | \-        | \-      | \-   |

### SocialProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Attention Call | \[1.0,0.0,0.0\] (red) | High | Ease out | 3.0       | 3    | \-                   | \-         | \-        | \-      | \-   |
| Social 1   | \[1.0,0.0,0.0\] (red)  | High | Ease in-out    | 4.5  | 1  | Circle | 90      | Forward     | 3       | 1.5   |
| Social 2   | \[1.0,0.0,0.0\] (red)  | High | Ease in-out    | 4.5  | 1    | Circle | 90      | Forward     | 3       | 1.5   |
| Social 3   | \[1.0,0.0,0.0\] (red)  | High | Ease in-out    | 3.0       | 1    | - | - | - | - | - |


### CreativityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Creativity behavior for Rising Action | \[1.0,0.0,0.0\] (red)     | High | Ease in-out | 3.0       | 1     | Loops  | 30         | Forward   | 2       | 1.5  |


### Implementation:
```python
import sys
sys.path.append('..')

from Core.Agent import *


controlColor = Color(rgb=(1.0,0.0,0.0))
agent = Agent("YOLO")
controlRef = agent.getControlRef()


helloBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseIn(controlRef, controlColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(controlRef,[BlinkBehaviorInstant(controlRef, controlColor, ColorBrightness.HIGH, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
idleBehavior = ComposedBehavior(controlRef, behaviorList)

mickeyGeneralProfile = GeneralProfile("MickeyGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 1.0)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(controlRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(controlRef, 90, MovementDirection.FORWARD, 3, 1.5))
socialBehavior1 = ComposedBehavior(controlRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
socialBehavior2 = ComposedBehavior(controlRef, behaviorList)

socialBehaviorList = []
socialBehaviorList.append(socialBehavior1)
socialBehaviorList.append(socialBehavior2)

mickeySocialProfile = SocialProfile("MickeySocial", attentionCallBehavior, 30.0, socialBehaviorList)

behaviorList = []
behaviorList.append(MoveBehaviorLoops(controlRef, 30, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, Color(rgb=(1.0,0.0,0.0)), ColorBrightness.HIGH, 1, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
mainCreativeBehavior = ComposedBehavior(controlRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRABDict ={e:mainCreativeBehavior for e in allShapes}


mickeyCreativityProfile = CreativityProfile("MickeyCreative", 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 
	5.1, creativityRABDict, StoryArcBehaviorType.CONTRAST, 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR)


agent.interact(socialProfile = mickeySocialProfile, generalProfile=mickeyGeneralProfile, creativityProfile = mickeyCreativityProfile)
```