- `event.registerPeripheral(type, blockStateMatcher)`<br>
`type: string` The peripheral type name of your choice<br>
`blockStateMatcher: string | RegExp` A string or regular expression to match against one or multiple block ids (e.g.: `"minecraft:furnace"` or `/^modid:.*_pulverizer$/`).

- `event.registerComplexPeripheral(type, blockTester)`<br>
`type: string` The peripheral type name of your choice<br>
`blockTester: function(BlockContainerJS block) {}` A function that will test the block ([BlockContainerJS](https://github.com/KubeJS-Mods/KubeJS/blob/2001/common/src/main/java/dev/latvian/mods/kubejs/level/BlockContainerJS.java)) against one ore more conditions to write inside. The provided function must return `true` or `false` to be valid.

Both of those Event functions return a Peripheral (see next section below).