# `CreateNode(AgentGestalt, string)`
#### Namespace: `PlasmaModding`
#### Class: `CustomNodeManager`
```csharp
public static void CreateNode(AgentGestalt gestalt, string unique_node_name);
```
## Parameters
### Required Arguments:
- **`gestalt`**
<br>An instance of the `AgentGestalt` class. Generate using [`PlasmaModding.CustomNodeManager.CreateGestalt`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/CreateGestalt-Method#creategestalttype-string-string-agentcategoryenum)
- **`unique_node_name`**
<br>**This string must be absolutely unique!** This will never be displayed in-game, it is used when saving progress. The string is hashed to create the id for this node so it must not overlap with any other nodes including nodes in other mods.
## Result:
- Adds the node described by the gestalt to the game
