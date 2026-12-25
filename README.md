# GW2 Addon Releases

The addon manager checks each addon's direct download URL by requesting the same URL with
`.md5` appended. To publish an update, replace the relevant DLL and its
32-character lowercase MD5 file together:

- `timers.dll` and `timers.dll.md5`
- `fight_analysis_danger.dll` and `fight_analysis_danger.dll.md5`
- `gw2_builds.dll` and `gw2_builds.dll.md5`
- `gw2_luker.dll` and `gw2_lurker.dll.md5`
- `dps_metric.dll` and `dps_metric.dll.md5`

They use  Direct update provider and point to their own
DLL. The MD5 sidecars are used by the addon manager to detect
a changed DLL. Do not publish source code or PDB files here.

Find latest dlls at [releases](https://github.com/cbart-cmd/gw2addonsreleases/releases).

MADE WITH AI (Astra, Deepseek, Sonet, Claude chat, Gemini chat).

## Timers 

Timers

## WvW Insights

Similar to Wvw Analysys, personalized for my needs.

## GW2 Builds and rotations

Shows WvW Builds and rotations. It does NOT press the skills for you.

## GW2 Lurker

Follow enemy guilds, so you know when they claim an objective.


## DPS metrics

An addon that is an alternative to ArcDPS. It can work in standalone mode (copy the DLL as d3d11.dll in the game folder), or as Nexus addon in the addons folder of the Game with the name dps_metric.dll (with or without ArcDPS). 
Some visual modes: normal, arcade, waifu, racing cars, video games.
Source code not released because, as ArcDPS, it reads memory and it could be easily modified to write in memory or give advantage to the player. 
If Arcdps is loaded, it disables itself in the memory reading because I've found issues as arcpds addon sometimes seems to place needles in the same memory places. I'm not an expert as this is mostly done with AI, and though I've tried to make them both read memory at same time I have not found another place for my reader.
Inspired by:
- https://github.com/gw2bgdm/gw2bgdm
- https://github.com/ibhagwan/gw2bgdm-osx
- https://www.deltaconnected.com/arcdps/x64/
- https://github.com/Krappa322/arcdps_healing_stats
- https://github.com/knoxfighter/GW2-ArcDPS-Boon-Table

Those guys are real monsters, the IA has done 95% of this addon, and those guys are just incredible programmers.

