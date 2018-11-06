This page serves as a list of _intentional_ changes in behavior from traditional TypeScript functionality.\
In general, these changes are made to remove bad behavior that TypeScript inherits from JavaScript.

***

### Conditional Truthiness of Empty Strings and 0
In general, conditionals in **roblox-ts** evaluate as you'd expect them to in Lua.

This means that `0`, `NaN`, and empty strings (`""`) are now truthy.

The only falsy values are `false` and `undefined`.

### Map and Set Values Are Not Ordered by Insertion
In TypeScript and JavaScript, `Map` and `Set` object values are kept in order by time of insertion when accessed. However, in roblox-ts, this is not the case for performance reasons, as [Maps are the only way we can represent all of the features of Lua tables](https://github.com/roblox-ts/roblox-ts/wiki/Known-Workflow-Issues#objects-may-only-have-string-keys).


***

### Removed Features
Some features from traditional TypeScript have been removed intentionally or not yet supported.\
[You can find a list of them here.](https://github.com/roblox-ts/roblox-ts/wiki/Known-Unsupported-Features)
