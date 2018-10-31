This page serves as a list of _intentional_ changes in behavior from traditional TypeScript functionality.\
In general, these changes are made to remove bad behavior that TypeScript inherits from JavaScript.

***

### Conditional Truthiness of Empty Strings and 0
In general, conditionals in **roblox-ts** evaluate as you'd expect them to in Lua.

This means that `0`, `NaN`, and empty strings (`""`) are now truthy.

The only falsy values are `false` and `undefined`.

***

### Removed Features
Some features from traditional TypeScript have been removed intentionally or not yet supported.\
[You can find a list of them here.](https://github.com/roblox-ts/roblox-ts/wiki/Unsupported-Features)
