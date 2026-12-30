```
                   _____                _                      
  ,:\      /:.    /  __ \              | |                  
 //  \_()_/  \\   | /  \/_ __ ___  __ _| |_ _   _ _ __ ___  
||   |    |   ||  | |   | '__/ _ \/ _` | __| | | | '__/ _ \ 
||   |    |   ||  | \__/\ | |  __/ (_| | |_| |_| | | |  __/  
||   |____|   ||   \____/_|  \___|\__,_|\__|\__,_|_|  \___|  
 \\  / || \  //    _____                 _           _ 
  `:/  ||  \;'    /  __ \               | |         | |  
       ||         | /  \/ ___  _ __ ___ | |__   __ _| |_ 
       ||         | |    / _ \| '_ ` _ \| '_ \ / _` | __|
       XX         | \__/\ (_) | | | | | | |_) | (_| | |_
       XX          \____/\___/|_| |_| |_|_.__/ \__,_|\__|
       XX         ______                           _             __________
       XX         | ___ \                         | |           /\____;;___\
       OO         | |_/ /_____      ____ _ _ __ __| |___       | /         /
       `'         |    // _ \ \ /\ / / _` | '__/ _` / __|      `. ())oo() .
                  | |\ \  __/\ V  V / (_| | | | (_| \__ \     |\(%()*^^()^\
                  \_| \_\___| \_/\_/ \__,_|_|  \__,_|___/    %| |-%-------|
                                                            % \ | %  ))   |
                                                      %%%%  %  \|%________|
 ```

Server plugin that awards ArkShop points for killing wild creatures, by creature type and level range.
Passive creatures can be excluded so they never pay.

Status: complete. Both versions are tested and running in production.

**Last maintenance release before the server API's fmt/spdlog update.** Version 1.4 works on every API version and
fork that uses the old spdlog 0.16 / fmt 4.1, and stays available under Releases. The updated API is planned to keep
loading plugins built for the old one. Once the next version of this plugin is out, 1.4 is marked as deprecated and
gets no more patches.

| Folder | Game | Server API (submodule) |
|---|---|---|
| [`ASA`](ASA/README.md) | ARK: Survival Ascended | [AsaApi](https://github.com/bushome/AsaApi) at `ASA/extern/AsaApi` |
| [`ASE`](ASE/README.md) | ARK: Survival Evolved | [AseApi, Aquatica build](https://github.com/bushome/AseApi-Aquatica) at `ASE/extern/AseApi` |

Each folder is a self-contained Visual Studio solution. Clone with submodules:

```
git clone --recurse-submodules https://github.com/bushome/CreatureCombatRewards.git
```

or, in an existing clone:

```
git submodule update --init --recursive
```

The reward logic (`src/RewardLogic.h`), the tests and the configs are the same in both folders; only
`src/Main.cpp`, `src/ShopBridge.h` and the project files differ by API. Build and install steps are in
each folder's README.

## Version 1.4

[Download](https://github.com/bushome/CreatureCombatRewards/releases/tag/v1.4). ASA and ASE. Existing configs and databases keep working.

- Points ArkShop refuses, for example while its database is down, are kept and paid later. They are given up after a day.
- Points still unpaid when the plugin unloads are listed in the log per player.

## Development

Developed with AI assistance (Claude Opus 5.5 and Codex GPT 6.2 Sol). Every change was reviewed and tested on a dedicated test server
before going live.
Work from 2026-12-21 onward uses Claude Opus 5.6 in place of Opus 5.5.

Coding conventions and the review and testing process: [bushome/standards](https://github.com/bushome/standards).
