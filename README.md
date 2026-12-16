# MatchZy — a modified version of 0.9.2 adapted to work with the PopLight website.

A customized fork of [MatchZy](https://github.com/shobhit-pathak/MatchZy) for **Counter-Strike 2**, developed for use with the **Poplight** project.

> This is an unofficial fork, not an official MatchZy release. The Poplight web application is a separate project and is not included in this repository. (Private for now!)

<p align="center">
  <img src="documentation/poplight.jpg" width="600">
</p>

## About Poplight

Poplight is a private CS2 match platform inspired by PopFlash. It combines a web-based lobby, match configuration, and a dedicated CS2 server to make organizing competitive matches with friends easier.

## Changes & Improvements

- **Ready / Unready ClanTag**
- **Demo record fix**
- **Slovak translation**
- **HUD messages** — adjusted in-game HUD messages.
- **Round backup cleanup** — removes old, unnecessary round backup files.
- **Poplight integration** — plugin-side adjustments for the Poplight platform.
- **Granade rethrow fix**
- **Add warmup welcome message** - can by modified in the config.cfg
- **Other minor fixes and improvements**

## Version 0.2.9
- Fixed potential demo recording issues when playing consecutive matches on the same map.
- Fixed incorrect team scores and sides during halftime.
- Fixed missing player statistics when disconnecting before the end of a round, including PopLight web statistics.
- Fixed incorrect team assignment when reconnecting during warmup.
- Fixed incorrect LIVE status briefly appearing after a match ends.
- Preserved spaces in team names in chat messages and server hostname.
- Restored the original server hostname after match completion or reset.

## Download & Installation

Download the latest compiled build from [Releases](../../releases). Follow the original MatchZy installation requirements and instructions, then replace the relevant plugin files with this build.

## Credits

This project is based on the original [MatchZy](https://github.com/shobhit-pathak/MatchZy). Credit for the original plugin goes to its authors and contributors.

This fork is an independent customization and is not an official MatchZy release.
