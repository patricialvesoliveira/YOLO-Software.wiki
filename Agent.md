This class is responsible for initializing the robot, given the social and creativity profiles. Instances of agent automatically generate a [Control](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Control) instance which can be obtained using `getControlRef`. Agent encapsulates all the functionalities of our robot and commands it to act through the method `interact`.

# Constructor and Attributes

### Constructor

```python 
Agent(name)
```

### Attributes

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the agent.                                                        |
| control: [Control](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Control)  | The Control of this agent instance.                                                    |
| planning: [Planning](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Planning) | The Planning of this agent instance.                                                    |
| defaultCreativityProfile: [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile) | The default [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile) to be considered when no other one is parameterized. The value of this attribute in the current version of the software is also included in the page describing the [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile). |
| defaultGeneralProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | The default [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) to be considered when no other one is parameterized. The value of this attribute in the current version of the software is also included in the page describing the [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile). |
| defaultGeneralProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | The default [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) to be considered when no other one is parameterized. The value of this attribute in the current version of the software is also included in the page describing the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile).    |



# Methods

```python 
interact(generalProfile = None, socialProfile = None, creativityProfile = None): void
```
### Description
This method triggers the beginning of a new interaction.

### Parameters

|Name: expected type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| socialProfile: [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile) | Indicates the [SocialProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SocialProfile) the robot will use during an interaction.                                                       |
| socialProfile: string   | Indicates a SocialProfile preset to be used by the robot during an interaction. The current valid presets include “CHATTY”, ”ALOOF”, ”HARMONIOUS”.                                                    |
| generalProfile: [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) | Indicates the [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) the  robot will use during an interaction.                                                   |
| generalProfile: string | Indicates a [GeneralProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/GeneralProfile) preset to be used by the robot during an interaction. The current valid presets include “CHATTY”, ”ALOOF”, ”HARMONIOUS”. |
| creativityProfile: [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) | Indicates the [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) the robot will use during an interaction.  |
| creativityProfile: string        | Indicates a [CreativityProfile](https://github.com/patricialvesoliveira/YOLO-Software/wiki/CreativityProfile) preset to be used by the robot during an interaction. The current valid presets include “CHATTY”, ”ALOOF”, and ”HARMONIOUS”.     |

# 

```python 
getControlRef(): void
```
### Description
This method returns the [Control](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Control) instance associated to the agent. This instance is necessary when creating new [SimpleBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/SimpleBehavior) and [ComposedBehavior](https://github.com/patricialvesoliveira/YOLO-Software/wiki/ComposedBehavior).

# 

# Example

```python
agent = Agent("YOLO")
control = agent.getControlRef()   
(...)
    
#first interaction using custom behaviors
agent.interact(socialProfile = customSocialProfile, generalProfile = customGeneralProfile, creativityProfile = customCreativityProfile)
    
#second interaction using a preset for the properties (discarding configurations of the other two)
agent.interact(socialProfile = "CHATTY")
```