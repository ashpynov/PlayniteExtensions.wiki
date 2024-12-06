![DownloadCountTotal](https://img.shields.io/github/downloads/ashpynov/AutoFilterPresets/total?label=total%20downloads&style=plastic) ![DownloadCountLatest](https://img.shields.io/github/downloads/ashpynov/AutoFilterPresets/latest/total?style=plastic) ![LatestVersion](https://img.shields.io/github/v/tag/ashpynov/AutoFilterPresets?label=Latest%20version&style=plastic)

# About
Inspired by RetroBat Emulation station this plugin bring my Playnite a bit close to How it is looks and feel.

It Has 2 main Function:
* Implement automatic filter for fullscreen mode based on game sources and platforms.
* Manage theme images to show as filter images

## Full screen automatic filter presets
Main function:
* Extend native filter selector to make looped filter selection by gamepad shoulders button (this will be first motivation)
* Automatically create additional filters by Sources and Platforms. 
* > These filters will work only in Fullscreen mode
* > These filters will appear on Fullscreen preset picker control (Default Fullscreen theme - top row) at Select Fullscreen filter preset menu (by L3)
* > These filters will NOT appear in Desktop Mode and in Filters editor panel at Fullscreen mode.
* Reordering of presets
* > You may define custom order for Fullscreen filter presets (automatic and native)
* > You may define placement of another (new) presets groups position (like Sources filter in front of Platform), new items within these placeholders will be sorted Alphabetically
* Hiding of Automatic presets - to prevent some automatic filters creation - you may blacklist platform, source, or even filter preset 
* To manipulate ordering and hiding - Tree of filters is presented with drag and drop function to reorder or hide filter.
* Automatic created filter may add filter condition to sort auto filter items 'favorites first'

## Filter Images manipulation
Many Fullscreen themes may show images / platform logos in filter preset selector matching it by filters name.
This plugin give user friendly editor to manipulate with images. 
You may add/replace theme filter images by yours and export this preset to separate location for backup /restore on theme update.
