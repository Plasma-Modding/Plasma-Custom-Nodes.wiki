# `CreateCommandPort(AgentGestalt, string, string, int)`
#### Namespace: `PlasmaModding`
#### Class: `CustomNodeManager`
```csharp
public static AgentGestalt.Port CreateCommandPort(AgentGestalt gestalt, string name, string description, int operation);
```
## Parameters:
### Required Arguments:
- **`gestalt`**
<br>The gestalt for the custom node, can be created using [`PlasmaModding.CustomNodeManager.CreateGestalt`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/CreateGestalt-Method)
- **`name`**
<br>The display name for the port in-game
- **`description`**
<br>The description for the port in-game
- **`operation`**
<br>The id number that will be used in the `[SketchNodePortOperation(x)]` attribute in the custom node's Agent class to describe this node being activated
## Returns:
- New `AgentGestalt.Port` object for a port.
## Result:
- Adds the created port to the gestalt provided through the `gestalt` parameter
<br>

***
# `CreatePropertyPort(AgentGestalt, string, string, Behavior.Data.Types, bool, Behavior.Data?, string?)`
#### Namespace: `PlasmaModding`
#### Class: `CustomNodeManager`
```csharp
public static AgentGestalt.Port CreatePropertyPort(AgentGestalt gestalt, string name, string description, Behavior.Data.Types datatype = Behavior.Data.Types.None, bool configurable = true, Behavior.Data? defaultData = null, string? reference_name = null);
```
## Parameters:
### Required Arguments:
- **`gestalt`**
<br>The gestalt for the custom node, can be created using [`PlasmaModding.CustomNodeManager.CreateGestalt`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/CreateGestalt-Method)
- **`name`**
<br>The display name for the port in-game and the name it will be referenced by when calling [`PlasmaModding.CustomAgent.GetProperty`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Operations#getpropertystring) if `reference_name` is `null`
- **`description`**
<br>The description for the port in-game
### Named Arguments
- **`datatype`** - default: `Behavior.Data.Types.None`
<br>A value in the `Behavior.Data.Types` enum that describes the type of data that the port should accept
- **`configurable`** - default: `true`
<br>Whether or not the property should be manually editable
- **`defaultData`** - default: `null`
<br>`Behavior.Data` object matching the type specified by the parameter `datatype` describing what the default value of the property should be
- **`reference_name`** - default: `null`
<br>If this value is not `null`, this string will be used to reference the port when calling [`PlasmaModding.CustomAgent.GetProperty`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Operations#getpropertystring) instead of `name`, Must use if multiple property ports with the same name are present
## Returns:
- New `AgentGestalt.Port` object for a port.
## Result:
- Adds the created port to the gestalt provided through the `gestalt` parameter
<br>

***
# `CreateOutputPort(AgentGestalt, string, string, Behavior.Data.Types, bool, Behavior.Data?, string?)`
#### Namespace: `PlasmaModding`
#### Class: `CustomNodeManager`
```csharp
 public static AgentGestalt.Port CreateOutputPort(AgentGestalt gestalt, string name, string description, Behavior.Data.Types datatype = Behavior.Data.Types.None, bool configurable = true, Behavior.Data? defaultData = null, string? reference_name = null)
```
## Parameters:
### Required Arguments:
- **`gestalt`**
<br>The gestalt for the custom node, can be created using [`PlasmaModding.CustomNodeManager.CreateGestalt`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/CreateGestalt-Method)
- **`name`**
<br>The display name for the port in-game and the name it will be referenced by when calling [`PlasmaModding.CustomAgent.WriteOutput`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createoutputportagentgestalt-string-string-behaviordatatypes-bool-behaviordata-string) if `reference_name` is `null`
- **`description`**
<br>The description for the port in-game
### Named Arguments
- **`datatype`** - default: `Behavior.Data.Types.None`
<br>A value in the `Behavior.Data.Types` enum that describes the type of data that the port will output
- **`configurable`** - default: `true`
<br>Whether or not the property should be manually editable
- **`defaultData`** - default: `null`
<br>`Behavior.Data` object matching the type specified by the parameter `datatype` describing what the default value of the property should be
- **`reference_name`** - default: `null`
<br>If this value is not `null`, this string will be used to reference the port when calling [`PlasmaModding.CustomAgent.WriteOutput`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createoutputportagentgestalt-string-string-behaviordatatypes-bool-behaviordata-string) instead of `name`, Must use if multiple output ports with the same name are present
## Returns:
- New `AgentGestalt.Port` object for a port.
## Result:
- Adds the created port to the gestalt provided through the `gestalt` parameter