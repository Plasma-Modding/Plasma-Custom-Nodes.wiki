Using Custom Node Library:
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