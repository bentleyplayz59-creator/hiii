# Bentley Restaurant Photo Mode

<p align="center">
  <img src="https://img.shields.io/badge/BentleyPlayz-Creator-8B5CF6?style=for-the-badge" alt="BentleyPlayz Creator" />
  <img src="https://img.shields.io/badge/Stardew%20Valley-1.6-2EA44F?style=for-the-badge" alt="Stardew Valley 1.6" />
  <img src="https://img.shields.io/badge/SMAPI-4.x-2563EB?style=for-the-badge" alt="SMAPI 4.x" />
  <img src="https://img.shields.io/github/actions/workflow/status/bentleyplayz59-creator/hiii/main.yml?branch=main&style=for-the-badge&label=build" alt="Build status" />
</p>

<p align="center">
  <a href="https://nightly.link/bentleyplayz59-creator/hiii/workflows/main/main/BentleyRestaurantPhotoMode.zip"><img src="https://img.shields.io/badge/DOWNLOAD-Latest%20Build-16A34A?style=for-the-badge&logo=githubactions" alt="Download latest successful build artifact" /></a>
  <a href="https://github.com/bentleyplayz59-creator/hiii/releases"><img src="https://img.shields.io/badge/EXPERIMENTAL%20DOWNLOAD-GitHub%20Releases-7C3AED?style=for-the-badge&logo=github" alt="Experimental releases" /></a>
  &nbsp; <a href="https://discord.gg/g88sJZpdq9">Discord Support</a>
</p>

A separate, optional photography utility for **Bentley's Fast Food**. It temporarily stages selected vanilla villagers inside the restaurant for promotional screenshots.

**Experimental preview — in-game testing has not yet been confirmed.**

**Important:** The repository's original notes state that this mod has not yet been compiled or tested in-game by its author. The release is provided as an experimental preview, not a verified stable mod. It requires Bentley's Fast Food to be installed.

## Commands
- `bentley_photo_start` — temporarily stages the configured villagers and holds their positions for a screenshot.
- `bentley_photo_stop` — restores their remembered positions and removes the temporary overrides.

## Safety and cleanup
The mod is designed for temporary staging. It does not edit NPC schedules or save persistent NPC changes. The original project notes describe cleanup on command, at end of day, on save load, return to title, and mod unload.

## Requirements
- Stardew Valley 1.6+
- SMAPI 4.0.0+
- Bentley's Fast Food (optional dependency in the manifest)

## Install
1. Download the experimental ZIP from [GitHub Releases](https://github.com/bentleyplayz59-creator/hiii/releases).
2. Extract it so the `BentleyRestaurantPhotoMode/` folder is directly inside `Mods/`.
3. Launch through SMAPI with Bentley's Fast Food installed.

## Support
Join the [BentleyPlayz Discord Support Server](https://discord.gg/g88sJZpdq9). Include your game version, SMAPI version, and SMAPI log when reporting issues.
