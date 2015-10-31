See [this page for list of issues and pull requests](https://github.com/dragonjet/KC3Kai/issues?q=milestone%3Av022).

## 22.2
*Oct 31 - 2100 JST* - This update will clear your settings. Please reconfigure.
* [**Support Equipment dragging**](https://github.com/KC3Kai/KC3Kai/issues/993)
  * F12-Panel: Fleet now updates when you use equipment dragging
* **Annoying Taiha Alert**
  * [Fixed build bug that causes alert error on WebStore builds only](https://github.com/KC3Kai/KC3Kai/issues/991)
  * [Does not trigger during PvP](https://github.com/KC3Kai/KC3Kai/issues/995)
* [**Ship and Enemy icons bundled into app**](https://github.com/KC3Kai/KC3Kai/issues/986)
  * No more problems with photobucket being blocked by ISP
  * Increase in app file size by 2~3mb
* [**Translations for New Quests**](https://github.com/KC3Kai/KC3Kai/issues/989)
  * There are still three untranslated quests on EN
* [**Fixed: Exit confirmation not working**](https://github.com/KC3Kai/KC3Kai/issues/985)

----

## 22.1
*Oct 30 - 2000 JST*

* [**Support Fleet Preset Feature**](https://github.com/KC3Kai/KC3Kai/issues/988)
  * F12-Panel: Fleet now updates when you select a preset
  * Strategy Room > Fleets > Presets

----

## 22.0
*Oct 30 - 1300 JST*

### Features and Enhancements
* [**Aircraft Proficiency Formula Applied**](https://github.com/KC3Kai/KC3Kai/commit/760611389a371e54b49b1bbdfb33fd558d2d1a79)
  * New Settings: Regular, With Veteran Bonus as Whole number, With Veteran bonus as bounds
  * [#968](https://github.com/KC3Kai/KC3Kai/pull/968) Fix calculation
* [**Docking page HP bars**](https://github.com/KC3Kai/KC3Kai/commit/6a3eb665a3cb2dd7b6c3622136dbf6625e5e7e7e)
  * Strategy Room > Ships > Docking
* [**Expedition History**](https://github.com/KC3Kai/KC3Kai/issues/103)
  * Strategy Room > Expeditions > History
* [**Rank Points Counter**](https://github.com/KC3Kai/KC3Kai/issues/122)
  * Strategy Room > Profile
  * F12-Panel: Clickable admiral rank to toggle points or rank name
* [**Real time morale indicator and alert**](https://github.com/KC3Kai/KC3Kai/issues/337)
  * F12-Panel: Fleet status morale time now counts down
  * Estimate only! Does not indicate real in-game morale recovery (+/- 3 mins)
  * [Forced Desktop notification](https://github.com/KC3Kai/KC3Kai/issues/958)
  * [Related enhancement](https://github.com/KC3Kai/KC3Kai/issues/472)
* [**Specialized Expedition Tab**](https://github.com/KC3Kai/KC3Kai/issues/685) 
  * F12-Panel: New tab: *Expedition*
  * Can select expedition number and it will check for requirements
  * Check the currently selected fleet (select using the numbers at the top)
  * See detailed features: [#932](https://github.com/KC3Kai/KC3Kai/issues/932) [#978](https://github.com/KC3Kai/KC3Kai/issues/978) 
* [**Ability to type on DMM Frames**](https://github.com/KC3Kai/KC3Kai/issues/942)
  * Press <kbd>F7</kbd>  to get 20 seconds of keyboard input time
  * There will be a time bar at the bottom of the game screen on input time
* [**Submit data to poi-statistics**](https://github.com/KC3Kai/KC3Kai/issues/952)
  * Enable on settings (*default disabled*)
  * Database: [db.kcwiki.moe](http://db.kcwiki.moe)
* [**Annoying Taiha Alert**](https://github.com/KC3Kai/KC3Kai/issues/954)
  * Enable on settings (*default disabled*)
  * Heartbeat sound effect
  * Blurred screen, blood splatter, and red inner glow for both screen and panel
  * May cause visual glitches for low-spec computers
* [**Equipment List: All**](https://github.com/KC3Kai/KC3Kai/pull/956)
  * Strategy Room > Equipment > Equipment List > All

### Bug Fixes
* [963](https://github.com/KC3Kai/KC3Kai/issues/963) Corrections on daily Akashi data
* [951](https://github.com/KC3Kai/KC3Kai/issues/951) Missing devmats on LSC history
* [966](https://github.com/KC3Kai/KC3Kai/issues/966) Supply bars over 100%

### Translations
[See translation commits](https://github.com/KC3Kai/kc3-translations/commits/master)
* New language: `nl` Dutch by [**@omekeki**](https://github.com/omekeki)
* `it` quests and terminologies update and new item by @RanFoxRun
* `tcn` quests and items update by @kololz
* `id` terminologies update and new item by @hufuhufu
* `th` terminologies update by @arialypse 
* `es` terminologies update by @ForteBX
* `scn` new item by @Javran
* `en` new item by @McDohl
* `en` "click on it" by @dragonjet
* `scn` updates by @Diablohu