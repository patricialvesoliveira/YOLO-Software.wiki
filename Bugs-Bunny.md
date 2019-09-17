This example is based on the [Bugs Bunny](https://pt.wikipedia.org/wiki/Bugs_Bunny) cartoon character. It uses the following profiles:

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[0.0,1.0,0.0\](green)     | Low | Ease in-out | 3.0      | 2    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[0.0,1.0,0.0\](green)     | Low | Ease in-out | 3.0       | 2    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[0.05,0.05,0.05\](grey)    | Low | Ease in-out | 1.0      | 1 (1 repetition per execution but performed as long as held)  | \-                   | \-         | \-        | \-      | \-   |
| Idle | \[0.05,0.05,0.05\](grey)  (finishing color: \[0.0,1.0,0.4\](orange) )   | High | Ease in-out | 2.0   | 4  | \-                   | \-         | \-        | \-      | \-   |

### SocialProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Attention Call | \[0.05,0.05,0.05\](grey)     | Low | Ease out | 4.0      | 1    | \-                   | \-         | \-        | \-      | \-   |
| Social 1   | \[0.05,0.05,0.05\](grey) | Low | Ease in-out    | 4.0       | 1 | Circle | 90      | Forward     | 3       | 1.5   |



### CreativityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Generic Creativity behavior for Rising Action | \[0.0,1.0,0.4\](orange)     | High | Instant | 2.0       | 2     | Curr. Rec. Shape (Mirror)   | 50         | Forward   | 2.0       | 2  |
| Generic Creativity behavior for Climax | \[0.0,1.0,0.4\](orange)    | High | Instant  | 2.0       | 2     | Any shape except Curr. Rec. Shape (Contrast)   | 80         | Forward   | 2.0       | 2  |
| Generic Creativity behavior for Falling Action | \[0.0,1.0,0.4\](orange)    | High | Instant | 2.0       | 2    | Curr. Rec. Shape (Mirror)   | 30         | Forward   | 2.0       | 2  |


### Implementation:

```python
import sys
sys.path.append('..')

from Core.Agent import *


controlColor = Color(rgb=(1.0,0.0,0.0))
agent = Agent("YOLO")
controlRef = agent.getControlRef()


helloBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseInOut(controlRef, Color(rgb=(0.0,1.0,0.0)), ColorBrightness.LOW, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseInOut(controlRef, Color(rgb=(0.0,1.0,0.0)), ColorBrightness.LOW, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(controlRef,[BlinkBehaviorEaseInOut(controlRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])

idleBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseInOut(controlRef,  Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 1, 2.0, Color(rgb=(1.0, 0.4, 0.0)))])

bugsBunnyGeneralProfile = GeneralProfile("BugsBunnyGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 1.0)


attentionCallBehavior = ComposedBehavior(controlRef, [BlinkBehaviorInstant(controlRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.HIGH, 4, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 1, 4.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorStraight(controlRef, 30, MovementDirection.FORWARD, 2, 1.5))
socialBehavior1 = ComposedBehavior(controlRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 1, 4.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorStraight(controlRef, 50, MovementDirection.FORWARD, 2, 1.5))
socialBehavior2 = ComposedBehavior(controlRef, behaviorList)


socialBehaviorList = []
socialBehaviorList.append(socialBehavior1)
socialBehaviorList.append(socialBehavior2)

bugsBunnySocialProfile = SocialProfile("BugsBunnySocial", attentionCallBehavior, 10.0, socialBehaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(controlRef, Color(rgb=(1.0,0.4,0.0)), ColorBrightness.HIGH, 2, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(controlRef, 50, MovementDirection.FORWARD, 2, 2.0))
risingCreativeBehavior = ComposedBehavior(controlRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(controlRef, Color(rgb=(1.0,0.4,0.0)), ColorBrightness.HIGH, 2, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorSpikes(controlRef, 80, MovementDirection.FORWARD, 3, 2.0))
climaxCreativeBehavior = ComposedBehavior(controlRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(controlRef, Color(rgb=(1.0,0.4,0.0)), ColorBrightness.HIGH, 2, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(controlRef, 30, MovementDirection.FORWARD, 2, 2.0))
fallingCreativeBehavior = ComposedBehavior(controlRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRisingDict ={e:risingCreativeBehavior for e in allShapes}
creativityClimaxDict ={e:climaxCreativeBehavior for e in allShapes}
creativityFallingDict ={e:fallingCreativeBehavior for e in allShapes}


bugsBunnyCreativityProfile = CreativityProfile("BugsBunnyCreative", 
	3.1, creativityRisingDict, StoryArcBehaviorType.MIRROR, 
	5.1, creativityClimaxDict, StoryArcBehaviorType.CONTRAST, 
	3.1, creativityFallingDict, StoryArcBehaviorType.MIRROR)


agent.interact(generalProfile = bugsBunnyGeneralProfile, socialProfile=bugsBunnySocialProfile, creativityProfile = bugsBunnyCreativityProfile)
```
