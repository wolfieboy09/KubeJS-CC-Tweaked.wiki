- `method(name, methodFunction)`
- `mainThreadMethod(name, methodFunction)`

Both of these functions share the same parameters:<br>
`name: string`: the name of the method you want to declare on this peripheral<br>
`methodFunction: function(block, side, args, computer, context) {}`: the function code that will be executed when the peripheral method is called by a turtle/computer.<br>

`methodFunction` function parameter types:<br>
- `block: BlockContainerJS`: the peripheral block, see KubeJS [BlockContainerJS](https://github.com/KubeJS-Mods/KubeJS/blob/2001/common/src/main/java/dev/latvian/mods/kubejs/level/BlockContainerJS.java) code.<br>
- `side: Direction`: the side from which the peripheral is attached, see minecraftforge [Direction](https://nekoyue.github.io/ForgeJavaDocs-NG/javadoc/1.18.2/net/minecraft/core/Direction.html) java docs. In your JS code you can also use `Direction` global variable provided by KubeJS ([code](https://github.com/KubeJS-Mods/Rhino/blob/1.20/main/common/src/main/java/dev/latvian/mods/rhino/mod/wrapper/DirectionWrapper.java))<br>
- `args: array[]`: a javascript Array containing the arguments provided when calling the method<br>
- `computer: IComputerAccess`: the computer instance from which the method was called, you shouldn't need to use it, but it's there if you need it. See [IComputerAccess](https://github.com/cc-tweaked/CC-Tweaked/blob/mc-1.20.x/projects/core-api/src/main/java/dan200/computercraft/api/peripheral/IComputerAccess.java) java code.<br>
`context: ILuaContext`: lua context instance in case you need it at some point (you won't). See [ILuaContext](https://github.com/cc-tweaked/CC-Tweaked/blob/mc-1.20.x/projects/core-api/src/main/java/dan200/computercraft/api/lua/ILuaContext.java) java code.
<br><br>