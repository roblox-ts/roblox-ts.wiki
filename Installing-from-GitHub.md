If you'd like to use the latest features of **roblox-ts** before they get published to npm or you'd like to set up **roblox-ts** for local development, this guide can help.

1. `cd` into a directory where you'd like to keep your copy of **roblox-ts**\
`cd /path/to/dir`

2. Clone the **roblox-ts** git repo\
`git clone https://github.com/roblox-ts/roblox-ts.git`

3. `cd` into the cloned repo\
`cd roblox-ts`

4. Install TypeScript\
`npm install -g typescript`\
(use `sudo` if needed)

5. Install project dependencies\
`npm install`

6. Compile
`tsc`

7. Link to npm
`npm link`\
(use `sudo` if needed)

8. You can now run `rbxtsc` anywhere!

9. In order to update to the latest version\
`git pull` and then `tsc`