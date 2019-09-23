This example is based on the [Genie](https://pt.wikipedia.org/wiki/Genie_(Disney)) cartoon character. It uses the following profiles:

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[0.0,0.4,1.0\](blue shade)  (finishing color: \[1.0,1.0,1.0\](white) )     | Low | Ease in | 5.0      | 1    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   |  \[0.0,0.4,1.0\](blue shade)     | Low | Ease out | 5.0       | 1    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  |  \[0.0,0.4,1.0\](blue shade)    | Low | Ease in-out | 1.0      | 3 (3 repetitions per execution but performed as long as held)  | \-                   | \-         | \-        | \-      | \-   |
| Idle 1 |  \[0.0,0.4,1.0\](blue shade)  (finishing color: \[1.0,1.0,1.0\](white) )   | High | Instant | 1.0   | 1 | \-                   | \-         | \-        | \-      | \-   |
| Idle 2 |  \[0.0,0.4,1.0\](blue shade)  | High | Ease out | 1.0   | 1  | \-                   | \-         | \-        | \-      | \-   |

### SocialProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Attention Call | \[0.0,0.4,1.0\](blue shade)  (finishing color: \[0.0,0.0,1.0\](red) )      | High | Ease in-out  | 0.5      | 5    | \-                   | \-         | \-        | \-      | \-   |
| Social 1   | - | - | -  | -   | - | Circle | 180      | Forward     | 3       | 5.0   |



### CreativityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Generic Creativity behavior for Rising Action | \[0.0,0.4,1.0\](blue shade)   | Low | Ease out | 3.0       | 5     | Curr. Rec. Shape (Mirror)   | 180         | Forward   | 5.0       | 1  |
| Generic Creativity behavior for Climax | \[0.0,0.4,1.0\](blue shade)     | Low | Ease out  | 3.0       | 5     | Curr. Rec. Shape (Mirror)   | 180         | Forward   | 5.0       | 1  |
| Generic Creativity behavior for Falling Action | \[0.0,0.4,1.0\](blue shade)     | Low | Ease out | 3.0       | 5     | Curr. Rec. Shape (Mirror)   | 180         | Forward   | 5.0       | 1  |


### Implementation:

```python
import sys
sys.path.append('..')

from Core.Agent import *

controlColor = Color(rgb=(0.0,0.4,1.0))
agent = Agent("Genie")
controlRef = agent.getControlRef()

#behaviors
helloBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseIn(controlRef, controlColor, ColorBrightness.MEDIUM, 1, 5.0, Color(rgb=(1.0,1.0,1.0)))])
goodbyeBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.LOW, 1, 5.0, Color(rgb=(0.0,0.0,0.0)))])
puppeteerBehavior = ComposedBehavior(controlRef, [BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(1.0,1.0,1.0)))])

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(controlRef, controlColor, ColorBrightness.HIGH, 1, 1.0, Color(rgb=(1.0,1.0,1.0))))
behaviorList.append(BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.LOW, 1, 1.0, Color(rgb=(0.0,0.0,0.0))))

idleBehavior = ComposedBehavior(controlRef, behaviorList)

GenieGeneralProfile = GeneralProfile("GenieGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 1.0)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(controlRef, controlColor, ColorBrightness.HIGH, 5, 0.5, Color(rgb=(1.0,0.0,0.0))))
attentionCallBehavior = ComposedBehavior(controlRef, behaviorList)

socialBehavior1 = ComposedBehavior(controlRef, [MoveBehaviorCircle(controlRef, 180, MovementDirection.FORWARD, 5, 3.0)])

socialBehaviorList = []
socialBehaviorList.append(socialBehavior1)

GenieSocialProfile = SocialProfile("GenieSocial", attentionCallBehavior, 15.0, socialBehaviorList)

behaviorList = []
behaviorList.append(MoveBehaviorCircle(controlRef, 180, MovementDirection.FORWARD, 5, 3.0))
behaviorList.append(BlinkBehaviorEaseOut(controlRef, controlColor, ColorBrightness.LOW, 1, 5.0, Color(rgb=(0.0,0.0,0.0))))
mainCreativeBehavior = ComposedBehavior(controlRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRABDict = {e:mainCreativeBehavior for e in allShapes}

GenieCreativityProfile = CreativityProfile("GenieCreative", 5.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 5.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 5.1, creativityRABDict, StoryArcBehaviorType.MIRROR)

agent.interact(socialProfile = GenieSocialProfile, generalProfile=GenieGeneralProfile, creativityProfile = GenieCreativityProfile)
```
