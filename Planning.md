`Planning` coordinates the behaviors through the moments of the interaction.

# Constructor and Attributes

### Constructor

```python 
Planning(control, generalProfile, socialProfile, creativityProfile)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| control: [Control](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Control) | A reference to the agent’s Control instance. |
| generalProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | Indicates the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) the planning will consider during an interaction. |
| socialProfile: [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile) | Indicates the [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile) the planning will consider during an interaction. |
| creativityProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | Indicates the [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) the planning will consider during an interaction. |
| currBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The current behavior being performed by the robot. |
| startTime: Time | The time that the interaction began. |
| tLastTouchI: Time | The initial moment of the last touch (start of the touch). |
| tLastTouchF: Time | The final moment of the last touch (end of the touch). |
| tLastAttentionCall: Time | The time passed since the last attention call. |
| wasTouched: bool | Flag which represents if the robot was touched. |
| socialOrCreativeTriggered: bool | Flag which represents if the robot will perform a creative or social behavior (as opposed to a general one). |
| currStoryArcMoment: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations) | Represents the current story arc phase of the interaction. |
| currRecognizedShape: [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Enumerations) | Represents the current shape recognized by the Control (which uses [OpticalSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/OpticalSensor)). |
| isInteractionStarted: bool | Flag which reveals if the interaction start has been triggered. It does not differ from the actual interaction start. |
| isInteractionFinished: bool | Flag which reveals if an interaction finish has been triggered. |
| isPlanningFinished: bool | Flag which reveals if the current interaction has finished. |


# Methods

```python 
update(): void
```
### Description
This method updates the robot behavior schedule.

# 

```python 
predictShape(pointDataArray): ShapeType
```
### Description
A shape is returned based on the array of points given by the [OpticalSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/OpticalSensor) used in the [Control](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Control).

### Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| pointDataArray: Vector2D[] | The array of points recorded while the robot was moved. |

# 

```python 
resetCurrAndSetNewBehavior(newBehavior): void
```
### Description
Triggers the robot to immediately perform another behavior.

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| newBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The new behavior to be performed. |

# Example

```python 
control = Control()
generalProfile = (...)
personalityProfile = (...)
creativityProfile = (...)
planning = Planning(control, generalProfile, socialProfile, creativityProfile)
```