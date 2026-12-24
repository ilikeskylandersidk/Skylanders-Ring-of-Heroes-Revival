# Skylanders: Ring of Heroes Revival

**This project was made by Claude AI and play tested by me.**

A fan project to make the mobile game *Skylanders: Ring of Heroes* playable again on Android 11, now that its official servers are gone.

The game needs a server even to get past the title screen. This project replaces that server with a small one running on a home PC, so the game can start, log in and save again.

## Current state

**Early work in progress.** Tested on one phone (Pixel 4a 5G, Android 11, rooted) with game version 2.0.12.

| Part | State |
| --- | --- |
| Title screen and login | Working |
| Opening movie and story intro | Working |
| Naming your Portal Master | Working |
| Town, with starters Spyro, Stealth Elf and Eruptor | Working |
| Cali's guided tutorial | Starts in town, not yet played to the end |
| Story battles and rewards | Not tested yet |
| Summoning, duels, guilds, events, shop | Not working or not tested |

## Does it work on BlueStacks?

**No.** The game's built-in anti-cheat blocks the changes this project needs there. Use a real ARM Android phone instead. Other emulators have not been tested.

## How it works

1. The phone is connected to a PC by USB.
2. The game's server addresses are pointed at the PC instead of the internet.
3. A Python server on the PC answers the game's requests and saves your progress.

See the [setup guide](SETUP.md) for how to use your own copy of the game.

## What is not here

This repository does **not** contain the game, its APK or OBB, artwork, music, data tables or any other original files, and it does not link to them. Please don't ask for them or post them in issues.

The server code is not published yet.

## Disclaimer

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Activision or Com2uS. Skylanders and all related names and characters belong to their respective owners.
