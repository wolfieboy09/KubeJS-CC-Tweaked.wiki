Welcome to the KubeJS + CC: Tweaked wiki! Here is where everything is

> [!TIP]
> `ComputerCraftEvents.peripheral(function (event) {})` has to be put inside a KubeJS startup script.
> Also, read [this](https://github.com/wolfieboy09/KubeJS-CC-Tweaked/wiki/Issues-and-Tips#reloading-a-script-after-making-changes) **super useful!!**


## PeripheralRegisterEvent functions

- `event.registerPeripheral(type, blockStateMatcher)`<br>
`type: string` The peripheral type name of your choice<br>
`blockStateMatcher: string | RegExp` A string or regular expression to match against one or multiple block ids (e.g.: `"minecraft:furnace"` or `/^modid:.*_pulverizer$/`).

- `event.registerComplexPeripheral(type, blockTester)`<br>
`type: string` The peripheral type name of your choice<br>
`blockTester: function(BlockContainerJS block) {}` A function that will test the block ([BlockContainerJS](https://github.com/KubeJS-Mods/KubeJS/blob/2001/common/src/main/java/dev/latvian/mods/kubejs/level/BlockContainerJS.java)) against one ore more conditions to write inside. The provided function must return `true` or `false` to be valid.

Both of those Event functions return a Peripheral (see next section below).

## Peripheral (PeripheralJS) functions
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