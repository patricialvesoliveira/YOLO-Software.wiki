This class is responsible for initializing the robot, given the personality and creativity profiles. Instances of agent automatically generate a [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) instance which can be obtained using `getBodyRef`. Agent encapsulates all the functionalities of our robot and commands it to act through the method `interact`.

# Constructor and Attributes

### Constructor

```python 
Agent(name)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the agent.                                                        |
| body: [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body)  | The Body of this agent instance.                                                    |
| mind: [Mind](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Mind) | The Mind of this agent instance.                                                    |
| defaultCreativityProfile: [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) | The default [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) to be considered when no other one is parameterized. The value of this attribute in the current version of the software is also included in the page describing the [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile). |
| defaultGeneralProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | The default [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) to be considered when no other one is parameterized. The value of this attribute in the current version of the software is also included in the page describing the [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile). |
| defaultGeneralProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | The default [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) to be considered when no other one is parameterized. The value of this attribute in the current version of the software is also included in the page describing the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile).    |



# Methods

```python 
interact(generalProfile = None, personalityProfile = None, creativityProfile = None): void
```
### Description
This method triggers the beginning of a new interaction.

### Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| personalityProfile: [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) | Indicates the [PersonalityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/PersonalityProfile) the robot will use during an interaction.                                                       |
| personalityProfile: string   | Indicates a PersonalityProfile preset to be used by the robot during an interaction. The current valid presets include “PUNK”, ”AFFECTIVE”, ”ALOOF”.                                                    |
| generalProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | Indicates the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) the  robot will use during an interaction.                                                   |
| generalProfile: string | Indicates a [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) preset to be used by the robot during an interaction. The current valid presets include “PUNK”, ”AFFECTIVE”, ”ALOOF”. |
| creativityProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | Indicates the [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) the robot will use during an interaction.  |
| creativityProfile: string        | Indicates a [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) preset to be used by the robot during an interaction. The current valid presets include “PUNK”, ”AFFECTIVE”, ”ALOOF”.     |

# 

```python 
getBodyRef(): void
```
### Description
This method returns the [Body](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Body) instance associated to the agent. This instance is necessary when creating new [SimpleBehaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehaviors) and [ComposedBehaviors](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehaviors).

# 

# Example

```python
agent = Agent("YOLO")
body = agent.getBodyRef()   
(...)
    
#first interaction using custom behaviors
agent.interact(personalityProfile = customPersonalityProfile, generalProfile = customGeneralProfile, creativityProfile = customCreativityProfile)
    
#second interaction using a preset for the properties (discarding configurations of the other two)
agent.interact(personalityProfile = "PUNK")
```