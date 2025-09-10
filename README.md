## Steps to reproduce
Prerequisites
* Install the VSCode extension.
* Go to `frontend` and run `npm install`

There are two versions 

### `"biome.lsp.bin"` is present
1. In `.vscode/settings.json`, set:
```json
"biome.lsp.bin": "./frontend/node_modules/@biomejs/<your-distro>/biome"
```
In the video, it is configured as the `cli-linux-x64` binary. It may differ based on your operating system.

2. Restart Biome. This will output the following in Output:
```
2025-09-10 18:13:17.051 [info]  🔒 Started listening for lockfile changes.
2025-09-10 18:13:17.051 [info]  ⚙️ Started listening for extension settings changes.
2025-09-10 18:13:17.112 [info]  ✅ Biome is ready.
```
3. Go to `frontend/src/index.ts`.
    * Expected: `biome.json` configured unused variables to be an error. Show an error.
    * Actual: No error is present.

### `"biome.lsp.bin"` is removed
1. In `.vscode/settings.json`, remove `"biome.lsp.bin"`.
2. Restart Biome. This will output the following in Output:
```
2025-09-10 18:19:45.191 [info]  🔒 Started listening for lockfile changes.
2025-09-10 18:19:45.191 [info]  ⚙️ Started listening for extension settings changes.
2025-09-10 18:19:45.499 [error] Unable to find the Biome binary.
```
3. Go to `frontend/src/index.ts`
    * Expected: `biome.json` configured unused variables to be an error. Show an error.
    * Actual: No error is present.
