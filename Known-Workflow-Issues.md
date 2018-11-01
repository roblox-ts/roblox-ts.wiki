This page lists known workflow issues with **roblox-ts**.

## Unrestricted File Access and Auto-Imports
Any file in your project has the ability to import any given module file. You can also auto-import files in VS Code by attempting to reference an exported member of a given module.

However, a `ModuleScript` inside of `game.ServerStorage` should not be accessible by a `LocalScript`.