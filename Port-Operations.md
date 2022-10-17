# `GetProperty(string)`
#### Namespace: `PlasmaModding`
#### Class: `CustomAgent`
```csharp
protected AgentProperty GetProperty(string name);
```
## Parameters
### Required Arguments:
- **`name`**
<br>The name of the property port as set in the `name` or `reference_name` parameter of [`PlasmaModding.CustomNodeManager.CreatePropertyPort`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createpropertyportagentgestalt-string-string-behaviordatatypes-bool-behaviordata-string)
## Returns:
- The `AgentProperty` corresponding to the name `name`, call `AgentProperty.GetValue()` on this object to get the `Behavior.Data` data from it
<br>

***

# `WriteOutput(string, Behavior.Data)`
#### Namespace: `PlasmaModding`
#### Class: `CustomAgent`
```csharp
protected void WriteOutput(string name, Behavior.Data data);
```
## Parameters
### Required Arguments:
- **`name`**
<br>The name of the output port as set in the `name` or `reference_name` parameter of [`PlasmaModding.CustomNodeManager.CreateOutputPort`](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createoutputportagentgestalt-string-string-behaviordatatypes-bool-behaviordata-string)
- **`data`**
<br>The data that should be written to the output port
## Result:
- Writes `data` to the data of the Output Port with the name or reference name `name`