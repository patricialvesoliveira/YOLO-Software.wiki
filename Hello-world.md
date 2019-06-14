This is a basic example to run YOLO software.

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,1.0,1.0\] (white)     | Low | EaseInOut | 2.0  | 2    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | - | - | - | -  | - | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | - | - | - | - | - | \-                   | \-         | \-        | \-      | \-   |
| Idle | - | - | - | - | - | \-                   | \-         | \-        | \-      | \-   |


### Implementation:
```python
import sys
sys.path.append('..')

from Core.Agent import *


agent = Agent("YOLO")
bodyRef = agent.getBodyRef()


helloBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(1.0, 1.0, 1.0)), ColorBrightness.LOW, 2, 2.0, Color(rgb=(0.0, 0.0, 1.0)))])
goodbyeBehavior = ComposedBehavior(bodyRef, [])
puppeteerBehavior = ComposedBehavior(bodyRef,[])
idleBehavior = ComposedBehavior(bodyRef, [])

helloWorldGeneralProfile = GeneralProfile("helloWorldGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 1.0)

agent.interact(generalProfile = helloWorldGeneralProfile)
```