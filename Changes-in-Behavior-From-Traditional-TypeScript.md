This page serves as a list of _intentional_ changes in behavior from traditional TypeScript functionality.

***

### Conditional Truthiness of Empty Strings and 0
In general, conditionals in **roblox-ts** evaluate as you'd expect them to in Lua.

This means that 0 and empty strings (`""`) are now truthy.