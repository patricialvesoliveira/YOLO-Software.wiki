This is a basic example to run YOLO software.

### GeneralProfile:

| Behavior | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,1.0,1.0\] (white)     | Low | EaseInOut | 2.0  | 2    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[0.0,0.0,0.0\]     | High | Ease out | 0.0  | 0    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[0.0,0.0,0.\]     | High | Instant | 0 | 0  | \-                   | \-         | \-        | \-      | \-   |
| Idle | \[0.0,0.0,0.0\]     | High | Ease in-out | 0.0  | 0  | \-                   | \-         | \-        | \-      | \-   |


### Implementation:
```python
import sys
sys.path.append('..')

from Core.Agent import *


agent = Agent("YOLO")
bodyRef = agent.getBodyRef()


helloBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(1.0, 1.0, 1.0)), ColorBrightness.LOW, 2, 2.0, Color(rgb=(0.0, 0.0, 1.0)))])
goodbyeBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseOut(bodyRef, Color(rgb=(0.0, 0.0, 0.0)), ColorBrightness.HIGH, 0, 0, Color(rgb=(0.0, 0.0, 0.0)))])
puppeteerBehavior = ComposedBehavior(bodyRef,[BlinkBehaviorInstant(bodyRef, Color(rgb=(0.0, 0.0, 0.0)), ColorBrightness.HIGH, 0, 0, Color(rgb=(0.0, 0.0, 0.0)))])
idleBehavior = ComposedBehavior(bodyRef, [BlinkBehaviorEaseInOut(bodyRef, Color(rgb=(0.0, 0.0, 0.0)), ColorBrightness.HIGH, 0, 0, Color(rgb=(0.0, 0.0, 0.0)))])

helloWorldGeneralProfile = GeneralProfile("helloWorldGeneral", helloBehavior, goodbyeBehavior, puppeteerBehavior, idleBehavior, 1.0)

agent.interact(generalProfile = helloWorldGeneralProfile)
```