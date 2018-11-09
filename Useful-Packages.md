Here's a list of useful npm packages that are compatible with **roblox-ts**.

## [rbx-services](https://github.com/roblox-ts/rbx-services)
Exports most commonly used Roblox services. This makes them really easy to use.
```TS
import { Players } from "rbx-services";
Players.PlayerAdded.Connect(player => print("Player was added!", player.Name));
```

## [rbx-event](https://github.com/roblox-ts/rbx-event)
A type safe implementation of BindableEvents written in TypeScript

```TS
import { Event } from "rbx-event";
const e = new Event<[number, string]>();
e.connect((a, b) => print(a, b));
let n = 0;
while (true) {
    wait(1);
    e.fire(++n, "test");
}
```

## [rbx-inspect](https://github.com/osyrisrblx/rbx-inspect)
A copy of [kikito's inspect.lua library](https://github.com/kikito/inspect.lua) with type definitions.
```TS
import inspect = require("rbx-inspect");
print(inspect([1, 2, 3]));
```

## [rbx-datastore2](https://github.com/osyrisrblx/rbx-datastore2)
A copy of [Kampfkarren's DataStore2 library](https://devforum.roblox.com/t/how-to-use-datastore2-data-store-caching-and-data-loss-prevention/136317) with type definitions.
```TS
import { ReplicatedStorage, Players } from "rbx-services";
import DataStore2 = require("rbx-datastore2");

Players.PlayerAdded.Connect(player => {
    const coinsStore = DataStore2<number>("coins", player);

    const cointAmountRemote = ReplicatedStorage.CoinAmount as RemoteEvent;
    function callRemote(value: number) {
        cointAmountRemote.FireClient(player, value);
    }

    // Fire a remote event to the player telling them how many coins they have.
    // If this is their first time playing the game, they'll start out with 100.
    callRemote(coinsStore.Get(100));

    // Everytime the coin store updates, we'll send the RemoteEvent again.
    coinsStore.OnUpdate(callRemote);
});
```