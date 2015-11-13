See [this page for list of issues and pull requests](https://github.com/dragonjet/KC3Kai/issues?q=milestone%3Av023).

## 23.2
* Fix [#1021](https://github.com/KC3Kai/KC3Kai/issues/1021) Master Data Comparator
* Fix [#1023](https://github.com/KC3Kai/KC3Kai/issues/1023) Padded Equipment ID for Library > Updates
* Fix [#1026](https://github.com/KC3Kai/KC3Kai/issues/1026) Ship Library preemptive counter to old data errors
* Fix [#1025](https://github.com/KC3Kai/KC3Kai/issues/1025) EN was not inherited if quests reloaded from live

----
## 23.1

### Features and Enhancements
* **Strategy Room: Library Modules**
  * Data Update Viewer
  * Ship Library
  * Equipment Library
* **[Data Collection](https://github.com/KC3Kai/KC3Kai/issues/1020)**
  * Submits data to [KC3改 Website](http://kc3.jetri.co/)
  * Data includes latest master file and untranslated quests
  * Configurable (default enabled)
* **[Facebook page on menu](https://github.com/KC3Kai/KC3Kai/issues/971 )**
  * https://www.facebook.com/kc3kai
* **[Quest Translations without WebStore release](https://github.com/KC3Kai/KC3Kai/issues/780)**
  * Checks for new quest translations on every startup of F12 panel
  * Configurable (default enabled)

### Bug Fixes
* [#1017](https://github.com/KC3Kai/KC3Kai/issues/1017) Negative quest reset timer
* [#1012 ](https://github.com/KC3Kai/KC3Kai/issues/1012) DMM buttons leaking thru in the iframe
* [#999](https://github.com/KC3Kai/KC3Kai/issues/999) corrections to akashi mod list
* [#998](https://github.com/KC3Kai/KC3Kai/issues/998) Taiha Alert triggers but no animation on-screen on API play
* [#995](https://github.com/KC3Kai/KC3Kai/issues/995) disable taiha alert for pvp battle


### Translations
[See translation commits](https://github.com/KC3Kai/kc3-translations/commits/master)
* [#1014](https://github.com/KC3Kai/KC3Kai/issues/1014) Quest translation correction
* [#1013](https://github.com/KC3Kai/KC3Kai/issues/1013) inherit english for untranslated terms
* [#1008](https://github.com/KC3Kai/KC3Kai/pull/1008) [#1006](https://github.com/KC3Kai/KC3Kai/pull/1006) More translatable terms
* [#989](https://github.com/KC3Kai/KC3Kai/issues/989) Oct 30 quests

----

### FAQ
#### Strategy Room: Ship Library
* **The CG viewer just says "Loading..." and Voice buttons don't work!**
  * Have you played the game since you updated to v23? If not, go play first and refresh the whole thing it if it has been open.
* **The CG viewer is looping all the images!**
  * I can't believe you're asking this... There are instructions on the Strategy Room itself, and it takes quite a significant amount of screen space for you to miss it.
* **When I visit the Adobe site, it prompts me to install a flash player but it is already installed!**
  * One or more extensions you have installed maybe is the cause of this. In one scenario [ScriptSafe](https://chrome.google.com/webstore/detail/scriptsafe/oiigbmnaadbkfbmpbfijlflahbdbdgdf?hl=en) can and will block sites from invoking certain calls to your flash player therefore as a result it knows your computer does not have flash installed (even though it is but is blocked by the site). You'll need to allow it for that to happen.
  * Another scenario is to think of this situation more differently. At times the Developer Console actually shows errors under Console tab which maybe is the cause for things to fail. Again in most cases it usually boils down to extensions.
* **The hourlies are in the wrong order**
  * We can see that. Kuma with it
* **I sometimes click hourlies and no sound (she actually has no hourlies)**
  * Yes, it is known that sometimes, hourly buttons show up even if the shipfu doesnt really have them. We are still finding whats the API flag for this. If anyone can help, [let us know](https://www.facebook.com/kc3kai)
* **Why do I need to do the flash security settings?**
  * You'll need to add KC3改 to the "trusted" locations that can load external files - so that we can show you the CG. If not, you probably have seen the looping disaster.
* **Where are the default equipment?**
  * It's not there, nothing to show you. [Just visit the wikia](http://kancolle.wikia.com)
* **Abyssals are not translated?**
  * You don't say!

#### Strategy Room: Equipment Library
* **Repair Team has two broken images**
  * You don't say!
* **Will you guys add list of ship types that can equip each item?**
  * Probably
* **Some rarity stars are wrong**
  * Nope, these are taken from game data, and we didn't specify each one so it can't possibly be wrong. Rarities must have changed between the time they made the icons and the present.