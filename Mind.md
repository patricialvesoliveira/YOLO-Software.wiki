# Description

`Mind` coordinates the behaviors through the moments of the interaction.

# Constructor and Attributes

## Constructor

```python 
Mind(body, generalProfile, personalityProfile, creativityProfile)
```

## Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| body: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) | A reference to the agent’s Body instance. |
| generalProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | Indicates the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) the mind will consider during an interaction. |
| personalityProfile: [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) | Indicates the [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) the mind will consider during an interaction. |
| creativityProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | Indicates the [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) the mind will consider during an interaction. |
| currBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The current behavior being performed by the robot. |
| startTime: Time | The time that the interaction began. |
| tLastTouchI: Time | The initial moment of the last touch (start of the touch). |
| tLastTouchF: Time | The final moment of the last touch (end of the touch). |
| tLastAttentionCall: Time | The time passed since the last attention call. |
| wasTouched: bool | Flag which represents if the robot was touched. |
| personalityOrCreativeTriggered: bool | Flag which represents if the robot will perform a creative or personality behavior (as opposed to a general one). |
| currStoryArcMoment: [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) | Represents the current story arc phase of the interaction. |
| currRecognizedShape: [ShapeType](https://github.com/patricialvesoliveira/YOLO-Software/wiki/EnumerationsAndConstants) | Represents the current shape recognized by the Body (which uses [OpticalSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/OpticalSensor)). |
| isInteractionStarted: bool | Flag which reveals if the interaction start has been triggered. Does not differ from the actual interaction start. |
| isInteractionFinished: bool | Flag which reveals if an interaction finish has been triggered. |
| isMindFinished: bool | Flag which reveals if the current interaction has finished. |


# Methods

```python 
update(): void
```
## Description
This method updates the robot behavior schedule.

------------------------------------------------

```python 
predictShape(pointDataArray): ShapeType
```
## Description
A shape is returned based on the array of points given by the [OpticalSensor](https://github.com/patricialvesoliveira/YOLO-Software/wiki/OpticalSensor) used in the [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body).

## Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| pointDataArray: Vector2D[] | The array of points recorded while the robot was moved. |

------------------------------------------------

```python 
resetCurrAndSetNewBehavior(newBehavior): void
```
## Description
Triggers the robot to immediately perform another behavior.

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| newBehavior: [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior) | The new behavior to be performed. |

# Example

```python 
body = Body()
generalProfile = (...)
personalityProfile = (...)
creativityProfile = (...)
mind = Mind(body, generalProfile, personalityProfile, creativityProfile)
```