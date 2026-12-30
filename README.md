# AFK Bot for Horizon

Leave a fake player at a farm while you play elsewhere in the same world.
The bot supports chunk simulation, natural mob spawning, despawn protection,
and nearby spawner activation through Horizon's official fake-player API.

## Install

1. In Horizon Launcher, select a Horizon instance based on
   `nightly-2026-12-30-66610a2` (Minecraft 26.4.1).
2. Open **Mods → Add from GitHub** and paste
   `https://github.com/issa12sharabash-rgb/afk-bot-horizon/releases/tag/v1.7.1`.
3. Review the source and approve the native mod. Choose **Build and play** in
   the launcher. The first build may download the SDK and build tools.

You can also download [afk_bot-1.7.1.hmod](https://github.com/issa12sharabash-rgb/afk-bot-horizon/releases/download/v1.7.1/afk_bot-1.7.1.hmod)
and put it in the instance's `horizon-native-mods` folder, then enable it and
build from the launcher.

## Compatibility

The `.hmod` contains Rust source. Horizon Launcher builds it for the current
computer. The pinned Horizon SDK ships native build targets for **Windows x64,
Linux x64, and macOS on Apple silicon and Intel**. Version 1.7.1 was built and
play-tested on **Apple M1**. The other targets have SDK support and have yet
to be play-tested for this mod. [Pinned Horizon SDK](https://github.com/horizon-rust/horizon/releases/tag/sdk-66610a21ef0f07dd79a9c333f58d96a10c3b4186)

Use the supported Horizon build above. Newer Horizon builds need their own
compatibility check. The world must be hosted by Horizon with this native mod
enabled. Joining an unmodified server from a modded client will not add the
`/bot` commands there.

## Use

- `/bot quickadd` places a bot where you are. Default key **J**.
- `/bot quickremove` removes the nearest eligible bot. Default key **K**.
- `/bot list` shows active bots and their locations. Default key **U**.
- `/bot spawn FarmBot` places a named bot at your current position. Append
  `x y z` to place it at specific coordinates.
- `/bot remove FarmBot` removes a named bot.

Shortcuts work only in a world hosted by your own game window. When joining another
host, use the chat commands manually if AFK Bot is installed and allowed there.

Place the bot at your farm's usual AFK spot and keep the world running. Vanilla
spawn rules and mob caps still apply. Keybinds are under **Options → Controls**
and mod settings are under **Options → Mods**.

## License and credits

The Horizon port is MIT licensed. It is based on [simpleAFKBot 1.3.0](https://modrinth.com/mod/simpleafkbot/version/2h92bE9z)
by 1078tin ([tyskb on GitHub](https://github.com/tyskb/simpleAFKBot)). The upstream JAR declares MIT in its metadata
and ships a CC0 license file, which is preserved here. The port uses the
[fake-player API added in Horizon PR #31550](https://github.com/horizon-rust/horizon/pull/31550).
