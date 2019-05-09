This page contains some example use cases of our API. More specifically, we aimed to impersonate YOLO into three cartoon characters: **Barbie**,  **Mickey** and **Bugs Bunny**. The code for building each character is included below: 

### Barbie Character Example:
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

barbieGeneralProfile = GeneralProfile("BarbieGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 1.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(bodyRef, behaviorList)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 90, MovementDirection.FORWARD, 3, 1.5))
personalityBehavior1 = ComposedBehavior(bodyRef, behaviorList)

personalityBehaviorList = []
personalityBehaviorList.append(personalityBehavior1)

barbiePersonalityProfile = PersonalityProfile("BarbiePersonality", 1.0, attentionCallBehavior, 30.0, personalityBehaviorList)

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


### Mickey Character Example:

```python
import sys
sys.path.append('..')

from Core.Agent import *


bodyColor = Color(rgb=(1.0,0.0,0.0))
agent = Agent("YOLO")
bodyRef = agent.getBodyRef()


helloBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseIn(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(bodyRef,[BlinkBehaviorInstant(bodyRef, bodyColor, ColorBrightness.HIGH, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
idleBehavior = ComposedBehavior(bodyRef, behaviorList)

mickeyGeneralProfile = GeneralProfile("MickeyGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior)


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 3, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
attentionCallBehavior = ComposedBehavior(bodyRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 90, MovementDirection.FORWARD, 3, 1.5))
personalityBehavior1 = ComposedBehavior(bodyRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 4.5, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 90, MovementDirection.FORWARD, 3, 1.5))
personalityBehavior2 = ComposedBehavior(bodyRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, bodyColor, ColorBrightness.HIGH, 1, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
personalityBehavior3 = ComposedBehavior(bodyRef, behaviorList)

personalityBehaviorList = []
personalityBehaviorList.append(personalityBehavior1)
personalityBehaviorList.append(personalityBehavior2)
personalityBehaviorList.append(personalityBehavior3)

mickeyPersonalityProfile = PersonalityProfile("MickeyPersonality", 1.0, attentionCallBehavior, 30.0, personalityBehaviorList)

behaviorList = []
behaviorList.append(MoveBehaviorLoops(bodyRef, 30, MovementDirection.FORWARD, 2, 1.5))
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(1.0,0.0,0.0)), ColorBrightness.HIGH, 1, 3.0, Color(rgb=(0.0, 0.0, 0.0))))
mainCreativeBehavior = ComposedBehavior(bodyRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRABDict ={e:mainCreativeBehavior for e in allShapes}


mickeyCreativityProfile = CreativityProfile("MickeyCreative", 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR, 
	5.1, creativityRABDict, StoryArcBehaviorType.CONTRAST, 
	3.1, creativityRABDict, StoryArcBehaviorType.MIRROR)


agent.interact(personalityProfile = mickeyPersonalityProfile, generalProfile=mickeyGeneralProfile, creativityProfile = mickeyCreativityProfile)
```

### Bugs Bunny Character Example:

```python
import sys
sys.path.append('..')

from Core.Agent import *


bodyColor = Color(rgb=(1.0,0.0,0.0))
agent = Agent("YOLO")
bodyRef = agent.getBodyRef()


helloBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(0.0,1.0,0.0)), ColorBrightness.LOW, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0)))])
goodbyeBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(0.0,1.0,0.0)), ColorBrightness.LOW, 2, 3.0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(bodyRef,[BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 0, 1.0, Color(rgb=(0.0, 0.0, 0.0)))])

idleBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef,  Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 1, 2.0, Color(rgb=(1.0, 0.4, 0.0)))])

bugsBunnyGeneralProfile = GeneralProfile("BugsBunnyGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior)


attentionCallBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorInstant(bodyRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.HIGH, 4, 2.0, Color(rgb=(0.0, 0.0, 0.0)))])


behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 1, 4.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorStraight(bodyRef, 30, MovementDirection.FORWARD, 2, 1.5))
personalityBehavior1 = ComposedBehavior(bodyRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(0.05,0.05,0.05)), ColorBrightness.LOW, 1, 4.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorStraight(bodyRef, 50, MovementDirection.FORWARD, 2, 1.5))
personalityBehavior2 = ComposedBehavior(bodyRef, behaviorList)


personalityBehaviorList = []
personalityBehaviorList.append(personalityBehavior1)
personalityBehaviorList.append(personalityBehavior2)

bugsBunnyPersonalityProfile = PersonalityProfile("BugsBunnyPersonality", 1.0, attentionCallBehavior, 10.0, personalityBehaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(bodyRef, Color(rgb=(1.0,0.4,0.0)), ColorBrightness.HIGH, 2, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 50, MovementDirection.FORWARD, 2, 2.0))
risingCreativeBehavior = ComposedBehavior(bodyRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(bodyRef, Color(rgb=(1.0,0.4,0.0)), ColorBrightness.HIGH, 2, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorSpikes(bodyRef, 80, MovementDirection.FORWARD, 3, 2.0))
climaxCreativeBehavior = ComposedBehavior(bodyRef, behaviorList)

behaviorList = []
behaviorList.append(BlinkBehaviorInstant(bodyRef, Color(rgb=(1.0,0.4,0.0)), ColorBrightness.HIGH, 2, 2.0, Color(rgb=(0.0, 0.0, 0.0))))
behaviorList.append(MoveBehaviorCircle(bodyRef, 30, MovementDirection.FORWARD, 2, 2.0))
fallingCreativeBehavior = ComposedBehavior(bodyRef, behaviorList)

allShapes = list(map(int, ShapeType))
creativityRisingDict ={e:risingCreativeBehavior for e in allShapes}
creativityClimaxDict ={e:climaxCreativeBehavior for e in allShapes}
creativityFallingDict ={e:fallingCreativeBehavior for e in allShapes}


bugsBunnyCreativityProfile = CreativityProfile("BugsBunnyCreative", 
	3.1, creativityRisingDict, StoryArcBehaviorType.MIRROR, 
	5.1, creativityClimaxDict, StoryArcBehaviorType.CONTRAST, 
	3.1, creativityFallingDict, StoryArcBehaviorType.MIRROR)


agent.interact(generalProfile = bugsBunnyGeneralProfile, personalityProfile=bugsBunnyPersonalityProfile, creativityProfile = bugsBunnyCreativityProfile)
```
