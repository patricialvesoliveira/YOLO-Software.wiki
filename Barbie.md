This example is based on the [Barbie doll](https://pt.wikipedia.org/wiki/Barbie) character. It uses the following profiles:

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,0.4,0.6\] (pink)     | High | Ease in | 3.0  | 1    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[1.0,0.4,0.6\] (pink)     | High | Ease out | 3.0  | 1    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[1.0,0.4,0.6\] (pink)     | High | Instant | 1 (1 repetition per execution but performed as long as held) | 1  | \-                   | \-         | \-        | \-      | \-   |
| Idle | \[1.0,0.4,0.6\] (pink)     | High | Ease in-out | 2.0  | 1  | \-                   | \-         | \-        | \-      | \-   |

### SocialProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Attention Call | \[1.0,0.4,0.6\] (pink)     | High | Ease out | 3.0  | 1    | \-                   | \-         | \-        | \-      | \-   |
| Social 1   | \[1.0,0.4,0.6\] (pink) | High | Ease in-out    | 4.5  | 1    | Circle | 90      | Forward     | 3       | 1.5   |



### CreativityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Generic Creativity behavior | \[1.0,0.4,0.6\] (pink)     | High | Ease in | 3.0  | 1     | Curr. Rec. Shape (Mirror)   | 30         | Forward   | 2       | 3.5  |


### Implementation:
```python
import sys
sys.path.append('..')

from Core.Agent import *


controlColor = Color(rgb=(1.0,0.4,0.6))
agent = Agent("YOLO")
controlRef = agent.getControlRef()


helloBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseIn(controlRef, controlColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(controlRef,[BlinkBehaviorInstant(controlRef, controlColor, ColorBrightness.HIGH, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
idleBehavior = ComposedBehavior(controlRef, behaviorList)

barbieGeneralProfile = GeneralProfile("BarbieGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior,  1.0)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(controlRef, behaviorList)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(controlRef, 90, MovementDirection.FORWARD, 3, 1.5))
socialBehavior1 = ComposedBehavior(controlRef, behaviorList)

socialBehaviorList = []
socialBehaviorList.append(socialBehavior1)

barbieSocialProfile = SocialProfile("BarbieSocial", attentionCallBehavior, 30.0, socialBehaviorList)

behaviorList = []
behaviorList.append(MoveBehaviorLoops(controlRef, 30, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, Color(rgb=(1.0,0.3,1.0)), ColorBrightness.HIGH, 1, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
mainCreativeBehavior = ComposedBehavior(controlRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRABDict ={e:mainCreativeBehavior for e in allShapes}


barbieCreativityProfile = CreativityProfile("BarbieCreative", 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 
	5.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR)


agent.interact(socialProfile = barbieSocialProfile, generalProfile=barbieGeneralProfile, creativityProfile = barbieCreativityProfile)
```