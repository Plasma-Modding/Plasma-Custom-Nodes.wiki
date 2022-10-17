# `CreateGestalt(Type, string, string?, AgentCategoryEnum)`
#### Namespace: `PlasmaModding`
#### Class: `CustomNodeManager`
```csharp
public static AgentGestalt CreateGestalt(Type agent, string displayName, string? description = null, AgentCategoryEnum category = AgentCategoryEnum.Misc);
```
## Parameters
### Required Arguments:
- **`agent`**
<br>The class of your Agent class, must inherit `Agent`, is advisable to inherit `PlasmaModding.CustomAgent`
- **`displayName`**
<br>The display name for the node in-game
### Named Arguments:
- **`description`** - default: `null`
<br>The description for the node in-game
- **`category`** - default: `AgentCategoryEnum.Misc`
<br>A value in the `AgentCategoryEnum` or a `AgentCategoryEnum` typed value returned from `PlasmaModding.CustomNodeManager.CustomCategory`
## Returns:
- New `AgentGestalt` object for a custom node with the settings specified