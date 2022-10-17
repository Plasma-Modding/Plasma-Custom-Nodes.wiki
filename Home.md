Using Custom Node Library:
# Create a custom node using this Library
*Note: This library requires that its methods are called before `[Assembly-CSharp.dll]Holder.Awake` so make sure the mod entry is happening at least prior to that*

1. Create a new class that inherits `CustomAgent`
2. Create a gestalt using `CustomNodeManager.CreateGestalt`
3. Add any ports to the gestalt using `CustomNodeManager.CreateCommandPort`, `CustomNodeManager.CreatePropertyPort` and `CustomNodeManager.CreateNode`
4. Create the node using `CustomNodeManager.CreateNode`

For extra information on each function and class, view the [Wiki](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki)

# Methods
#### - [Creating Gestalt For Node](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/CreateGestalt-Method) 
   - [Create Gestalt](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/CreateGestalt-Method#creategestalttype-string-string-agentcategoryenum): `PlasmaModding.CustomNodeManager.CreateGestalt(Type, string, string?, AgentCategoryEnum)`
#### - [Add Ports to Gestalt](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods)
   - [Create Command Port](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createcommandportagentgestalt-string-string-int): `CreateCommandPort(AgentGestalt, string, string, int)`
   - [Create Property Port](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createpropertyportagentgestalt-string-string-behaviordatatypes-bool-behaviordata-string): `CreatePropertyPort(AgentGestalt, string, string, Behavior.Data.Types, bool, Behavior.Data?, string?)`
   - [Create Output Port](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Port-Creation-Methods#createoutputportagentgestalt-string-string-behaviordatatypes-bool-behaviordata-string): `CreateOutputPort(AgentGestalt, string, string, Behavior.Data.Types, bool, Behavior.Data?, string?)`
#### - [Creating Node From Gestalt](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Create-Node-Method)
   - [Create Node](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Create-Node-Method#createnodeagentgestalt-string): `CreateNode(AgentGestalt, string)`
#### - [Getting/Creating Custom Categories](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Custom-Category-Method)
   - [Custom Category](https://github.com/Plasma-Modding/Plasma-Custom-Nodes/wiki/Custom-Category-Method#customcategorystring): `CustomCategory(string)`