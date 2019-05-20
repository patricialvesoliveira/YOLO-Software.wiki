We remember that in order to fully understand the examples, we recommend the user look through the extent of our API, namely our [Simple Behavior Hierarchy](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior-Hierarchy) and [Composed Behavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) modules.
This example is based on the [Ginie](https://pt.wikipedia.org/wiki/Genie_(Disney)) character. Its uses the following profiles:

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[0.0,0.4,1.0\](blue shade)  (finishing color: \[1.0,1.0,1.0\](white) )     | Low | Ease in | 5.0      | 1    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   |  \[0.0,0.4,1.0\](blue shade)     | Low | Ease out | 5.0       | 1    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  |  \[0.0,0.4,1.0\](blue shade)    | Low | Ease in-out | 1.0      | 3 (3 repetitions per execution but performed as long as held)  | \-                   | \-         | \-        | \-      | \-   |
| Idle 1 |  \[0.0,0.4,1.0\](blue shade)  (finishing color: \[1.0,1.0,1.0\](white) )   | High | Instant | 1.0   | 1 | \-                   | \-         | \-        | \-      | \-   |
| Idle 2 |  \[0.0,0.4,1.0\](blue shade)  | High | Ease out | 1.0   | 1  | \-                   | \-         | \-        | \-      | \-   |

### PersonalityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Attention Call | \[0.0,0.4,1.0\](blue shade)  (finishing color: \[0.0,0.0,1.0\](red) )      | High | Ease in-out  | 0.5      | 5    | \-                   | \-         | \-        | \-      | \-   |
| Personality 1   | - | - | -  | -   | - | Circle | 180      | Forward     | 3       | 5.0   |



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

bodyColor = Color(rgb=(0.0,0.4,1.0))
agent = Agent("Ginie")
bodyRef = agent.getBodyRef()

#behaviors
helloBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseIn(bodyRef, bodyColor, ColorBrightness.MEDIUM, 1, 5.0, Color(rgb=(1.0,1.0,1.0)))])
goodbyeBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.LOW, 1, 5.0, Color(rgb=(0.0,0.0,0.0)))])
puppeteerBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(1.0,1.0,1.0)))])

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 1.0, Color(rgb=(1.0,1.0,1.0))))
behaviorList.append(BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.LOW, 1, 1.0, Color(rgb=(0.0,0.0,0.0))))

idleBehavior = ComposedBehavior(bodyRef, behaviorList)

GinieGeneralProfile = GeneralProfile("GinieGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 1.0)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 5, 0.5, Color(rgb=(1.0,0.0,0.0))))
attentionCallBehavior = ComposedBehavior(bodyRef, behaviorList)

personalityBehavior1 = ComposedBehavior(bodyRef, [MoveBehaviorCircle(bodyRef, 180, MovementDirection.FORWARD, 5, 3.0)])

personalityBehaviorList = []
personalityBehaviorList.append(personalityBehavior1)

GiniePersonalityProfile = PersonalityProfile("GiniePersonality", attentionCallBehavior, 15.0, personalityBehaviorList)

behaviorList = []
behaviorList.append(MoveBehaviorCircle(bodyRef, 180, MovementDirection.FORWARD, 5, 3.0))
behaviorList.append(BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.LOW, 1, 5.0, Color(rgb=(0.0,0.0,0.0))))
mainCreativeBehavior = ComposedBehavior(bodyRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRABDict = {e:mainCreativeBehavior for e in allShapes}

GinieCreativityProfile = CreativityProfile("GinieCreative", 5.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 5.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 5.1, creativityRABDict, StoryArcBehaviorType.MIRROR)

agent.interact(personalityProfile = GiniePersonalityProfile, generalProfile=GinieGeneralProfile, creativityProfile = GinieCreativityProfile)
```
