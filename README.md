# Multiplayer Samples

This Repo contains samples that demonstrates how to enable Local Multiplayer in Mixed Reailty using Unity

If you are using [Meta XR Core SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169) v65+ and (Netcode for GameObjects or Photon Fusion 2) the majority of this code has been ported over to [Multiplayer Building Blocks](https://developer.oculus.com/documentation/unity/bb-multiplayer-blocks/) which provides a simpler version of this repo that demonstrates how to enable Mixed Reality Local Multiplayer

## Sample Description

The sample contains 3 different Unity Projects. Where each project contains one of the following Networking Layers

- Netcode for GameObjects
- Photon Fusion 1
- Photon Unity Networking 2

In each Unity Project, the Multiplayer Sample contains the following
- **Matchmaking** - Finding Players to play with
- **Player Connection**  - Players joining the same game to play in
- **Colocation** - Players can see the same object in the same position

## Repo Breakdown

[colocation-package](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/tree/main/colocation-package) - Contains network agnostic interfaces that can be used to implement colocation

[colocation-sample-fusion](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/tree/main/colocation-sample-fusion) - Contains a Local Multiplayer Sample using Photon Fusion 1 as the networking layer

 - [Getting Started](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/blob/main/colocation-sample-fusion/README.md)

[colocation-sample-ngo](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/tree/main/colocation-sample-ngo) - Contains a Local Multiplayer Sample using Netcode for GameObjcts as the networking layer

 - [Getting Started](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/blob/main/colocation-sample-ngo/README.md)
 - [Multiplayer Building Blocks Getting Started](https://developer.oculus.com/documentation/unity/bb-multiplayer-blocks/)

[colocation-sample-pun2](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/tree/main/colocation-sample-pun2) - Contains a Local Multiplayer Sample using Photon Unity Networking 2 as the networking layer

 - [Getting Started](https://github.com/oculus-samples/Unity-LocalMultiplayerMR/blob/main/colocation-sample-pun2/README.md)

## License

This codebase is available as both a sample and a template for mixed reality projects. The majority of the project is licensed under [MIT LICENSE](./LICENSE.txt), however files from [Text Mesh Pro](http://www.unity3d.com/legal/licenses/Unity_Companion_License), and Photon SDK[[1](./colocation-sample-fusion/Assets/ThirdParty/Photon/LICENSE.txt)] [[2](./colocation-sample-pun2/Assets/ThirdParty/Photon/LICENSE.txt)], are licensed under their respective licensing terms.

See the [CONTRIBUTING](./CONTRIBUTING.md) file for how to help out.

## Meta VR AI tooling

This repo provides Meta VR AI tooling through `AGENTS.md`, `.mcp.json`, `.cursor/rules/`, and client-specific instruction files. Use the `metavr` MCP server and Meta VR skill set; install the **Meta VR extension** for VS Code/Cursor separately.

Full toolchain (including Unity skills and per-client install instructions): <https://github.com/meta-quest/agentic-tools>

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The project MCP entries in `.mcp.json`, `.cursor/mcp.json` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files. An `opencode.jsonc` containing only `instructions` does not define an MCP server entry.

For a local native override, change only an existing `metavr` entry and preserve other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
