We remember that in order to fully understand the examples, we recommend the user look through the extent of our API, namely our [Simple Behavior Hierarchy](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior-Hierarchy) and [Composed Behavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) modules.
This example is based on the [Barbie doll](https://pt.wikipedia.org/wiki/Barbie) characters. Its uses the following profiles:

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,0.4,0.6\] (pink)     | High | Ease in | 3.0  | 1    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[1.0,0.4,0.6\] (pink)     | High | Ease out | 3.0  | 1    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[1.0,0.4,0.6\] (pink)     | High | Instant | 1 (1 repetition1 per execution but performed as long as held) | 1  | \-                   | \-         | \-        | \-      | \-   |
| Idle | \[1.0,0.4,0.6\] (pink)     | High | Ease in-out | 2.0  | 1  | \-                   | \-         | \-        | \-      | \-   |

### PersonalityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Attention Call | \[1.0,0.4,0.6\] (pink)     | High | Ease out | 3.0  | 1    | \-                   | \-         | \-        | \-      | \-   |
| Personality 1   | \[1.0,0.4,0.6\] (pink) | High | Ease in-out    | 4.5  | 1    | Circle | 90      | Forward     | 3       | 1.5   |



### CreativityProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Generic Creativity behavior | \[1.0,0.4,0.6\] (pink)     | High | Ease in | 3.0  | 1     | Curr. Rec. Shape (Mirror)   | 30         | Forward   | 2       | 3.5  |


### Implementation:
```python
import sys
sys.path.append('..')

from Core.Agent import *


bodyColor = Color(rgb=(1.0,0.4,0.6))
agent = Agent("YOLO")
bodyRef = agent.getBodyRef()


helloBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseIn(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(bodyRef,[BlinkBehaviorInstant(bodyRef, bodyColor, ColorBrightness.HIGH, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
idleBehavior = ComposedBehavior(bodyRef, behaviorList)

barbieGeneralProfile = GeneralProfile("BarbieGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior,  1.0)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(bodyRef, behaviorList)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 90, MovementDirection.FORWARD, 3, 1.5))
personalityBehavior1 = ComposedBehavior(bodyRef, behaviorList)

personalityBehaviorList = []
personalityBehaviorList.append(personalityBehavior1)

barbiePersonalityProfile = PersonalityProfile("BarbiePersonality", attentionCallBehavior, 30.0, personalityBehaviorList)

behaviorList = []
behaviorList.append(MoveBehaviorLoops(bodyRef, 30, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(1.0,0.3,1.0)), ColorBrightness.HIGH, 1, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
mainCreativeBehavior = ComposedBehavior(bodyRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRABDict ={e:mainCreativeBehavior for e in allShapes}


barbieCreativityProfile = CreativityProfile("BarbieCreative", 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 
	5.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR)


agent.interact(personalityProfile = barbiePersonalityProfile, generalProfile=barbieGeneralProfile, creativityProfile = barbieCreativityProfile)
```