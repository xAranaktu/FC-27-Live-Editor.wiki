# Compdata Limits

Live Editor provides a solution for editing compdata limits that are hardcoded in the game's executable.

# How to edit the limits

1. Download [LIVE_EDITOR_LIMITS.json](https://github.com/xAranaktu/FC-27-Live-Editor/blob/main/templates/LIVE_EDITOR_LIMITS.json) file

2. Edit the file as you need

3. In FIFA Editor Tool put it `dlc\dlc_FootballCompEng\dlc\FootballCompEng\data\compdata` legacy directory
or in Live Editor in `C:\FC 27 Live Editor\mods\legacy\dlc\dlc_FootballCompEng\dlc\FootballCompEng\data\compdata`
![](https://i.imgur.com/okXNfY1.png)

# Default Limits

Default Limits for FC 27 v1.0.0

[LIVE_EDITOR_LIMITS.json](https://github.com/xAranaktu/FC-27-Live-Editor/blob/main/templates/LIVE_EDITOR_LIMITS.json) already contains default limits


| Variable Name | Default Value | Source File |
| -----| ---- | ----------- |
| MAX_FCEDATA_ACTIVETEAMS | 64 | activeteams.txt |
| MAX_FCEDATA_ADVANCEMENT | 4500 | advancement.txt |
| MAX_FCEDATA_COMPAVGS | 115 | compids.txt |
| MAX_FCEDATA_COMPOBJECTS | 2500 | compobj.txt|
| MAX_FCEDATA_COMPTEAMS | 500 | initteams.txt |
| MAX_FCEDATA_FIXTURES | 6300 | ? |
| MAX_FCEDATA_SCHEDULING | 8500 | schedule.txt |
| MAX_FCEDATA_SCRIPTFUNCS | 1020 | tasks.txt |
| MAX_FCEDATA_SETTINGS | 5500 | settings.txt |
| MAX_FCEDATA_STAGEADVANCE | 115 | ?  |
| MAX_FCEDATA_STANDINGS | 6000 | standings.txt |
| MAX_FCEDATA_STATISTICS | 28000 | ? |
| MAX_FCEDATA_WEATHER | 420 | weather.txt |
| MAX_FCEDATA_OBJECTIVES | 670 | objectives.txt |
| MAX_FCEDATA_STADIUM | 100 | ? |
| MAX_FCEDATA_DEEPSIM | 50 | ? |

# FAQ

* **Do I always need Live Editor to make this work?**
  -  Yes. The entire logic is implemented in Live Editor. If you play without Live Editor, the game will use its original code.

* **How can I know the file is loaded properly?**
  - Load into career mode and check live editor log file. When LE will load the file you should see this entry

  ```
  10:09:12.824584	INFO	Load LIVE_EDITOR_LIMITS.json
  ```

* **How can I know the limit has changed?**
  - Load into career mode and check live editor log file. Example log entry
  ```
  10:09:33.600394	INFO	Set New Compdata Max Items for STANDINGS: 6000 -> 6500
  10:09:33.600799	INFO	Set New Compdata Max Items for OBJECTIVES: 670 -> 800
  ```

![](https://i.imgur.com/CgZPoa2.png)