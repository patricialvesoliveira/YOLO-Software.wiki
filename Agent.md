# Agent

## Description

This class is responsible for initializing the robot, given the personality and creativity profiles. Instances of agent automatically generate a Body instance which can be obtained using `getBodyRef`. Agent encapsulates all the functionalities of our robot and commands it to act through the method interact.

## Attributes and Constructor

### Constructor

```python 
Agent(name)
```

### Attributes

|Name: Type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| name: string                                 | The name given to the agent.                                                        |
| body: Body                                   | The Body of this agent instance.                                                    |
| mind: Mind                                   | The Mind of this agent instance.                                                    |
| defaultCreativityProfile: PersonalityProfile | The default PersonalityProfile to be considered when no other one is parameterized. |
| defaultGeneralProfile: CreativityProfile     | The default CreativityProfile to be considered when no other one is parameterized.  |
| defaultGeneralProfile: GeneralProfile        | The default GeneralProfile to be considered when no other one is parameterized.     |



## Methods

```python 
interact(generalProfile = None, personalityProfile = None, creativityProfile = None): void
```
### Description
This method triggers the beginning of a new interaction.

### Parameters

|Name: Type| Description|
|----------------------------------------------|-------------------------------------------------------------------------------------|
| personalityProfile: PersonalityProfile    | Indicates the PersonalityProfile the robot will use during an interaction.                                                       |
| personalityProfile: string   | Indicates a PersonalityProfile preset to be used by the robot during an interaction. The current valid presets include “PUNK”, ”AFFECTIVE”, ”ALOOF”.                                                    |
| generalProfile: GeneralProfile  | Indicates the GeneralProfile the  robot will use during an interaction.                                                   |
| generalProfile: string | Indicates a GeneralProfile preset to be used by the robot during an interaction. The current valid presets include “PUNK”, ”AFFECTIVE”, ”ALOOF”. |
| creativityProfile: CreativityProfile     | Indicates the CreativityProfile the robot will use during an interaction.  |
| creativityProfile: string        | Indicates a CreativityProfile preset to be used by the robot during an interaction. The current valid presets include “PUNK”, ”AFFECTIVE”, ”ALOOF”.     |

```python 
getBodyRef(): void
```
### Description
This method returns the Body instance associated to the agent. This instance is necessary when creating new SimpleBehaviors and ComposedBehaviors.

## Example

```python
agent = Agent("YOLO")
body = agent.getBodyRef()   
(...)
    
#first interaction using custom behaviors
agent.interact(personalityProfile = customPersonalityProfile, generalProfile = customGeneralProfile, creativityProfile = customCreativityProfile)
    
#second interaction using a preset for the properties (discarding configurations of the other two)
agent.interact(personalityProfile = "PUNK")
```