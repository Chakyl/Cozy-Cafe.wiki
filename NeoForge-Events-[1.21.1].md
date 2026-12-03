Cozy Cafe has several events for mod and modpack devs to hook into for custom behavior.

- DishServedEvent
- DishCleanedEvent
- CafeClosedEvent
- CafeOpenedEvent

If you're a mod developer, you can use these events directly. If you're a modpack developer, [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) can access these events using `NativeEvents`.
## KubeJS
### DishServedEvent
Whenever a dish is served, the DishServedEvent emits a player, [CafeManagerBlockEntity](https://github.com/Chakyl/Cozy-Cafe/blob/1.21.1/src/main/java/io/github/chakyl/cozycafe/blockentities/CafeManagerBlockEntity.java), the served itemStack, and how much the player earned from the serve.
```js
// in kubejs/server_scriptes/scriptFile.js
const $DishServedEvent = Java.loadClass('io.github.chakyl.cozycafe.modevents.DishServedEvent')

NativeEvents.onEvent($DishServedEvent, (event) => {
    let player = event.player
    let cafeManagerBlockEntity = event.cafeManagerBlockEntity
    let dish = event.dish
    let moneyEarned = event.moneyEarned

    if (player) {
        player.tell(`Served dish: ${dish} at ${cafeManagerBlockEntity.getCafeName()} for ${moneyEarned}. Reputation: ${cafeManagerBlockEntity.getReputation()}`)
    }
})
```
### DishServedEvent
Whenever a dish is served, the DishCleanedEvent emits a player..
```js
// in kubejs/server_scriptes/scriptFile.js
const $DishCleanedEvent= Java.loadClass('io.github.chakyl.cozycafe.modevents.DishCleanedEvent')

NativeEvents.onEvent($DishCleanedEvent, (event) => {
    let player = event.player

    if (player) {
        player.tell(`You're really good at cleaning that dish...`)
    }
})
```
### CafeOpened/CafeClosedEvent
The open and closed events emit a player and [CafeManagerBlockEntity](https://github.com/Chakyl/Cozy-Cafe/blob/1.21.1/src/main/java/io/github/chakyl/cozycafe/blockentities/CafeManagerBlockEntity.java).
```js
// in kubejs/server_scriptes/scriptFile.js
const $CafeOpenedEvent = Java.loadClass('io.github.chakyl.cozycafe.modevents.CafeOpenedEvent')
const $CafeClosedEvent = Java.loadClass('io.github.chakyl.cozycafe.modevents.CafeClosedEvent')

NativeEvents.onEvent($CafeOpenedEvent, (event) => {
    let player = event.player
    let cafeManagerBlockEntity = event.cafeManagerBlockEntity

    if (player) {
        player.tell(`Opened Cafe: ${cafeManagerBlockEntity.getCafeName()}. Reputation: ${cafeManagerBlockEntity.getReputation()}`)
    }
})

NativeEvents.onEvent($CafeOpenedEvent, event => {
    let player = event.player
    let cafeManagerBlockEntity = event.cafeManagerBlockEntity

    if (player) {
        player.tell(`Closed Cafe: ${cafeManagerBlockEntity.getCafeName()}. Reputation: ${cafeManagerBlockEntity.getReputation()}`)
    }
})
``