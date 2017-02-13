# Got white\black screen? Devtools doesn't link to game? Then fear not, you are not the first one and this guide was made for you!


## TL;DR
1. Update your Chrome browser and KC3 extension
2. Use ONLY **Play on DMM website** from now on
3. Check your adblock extension
4. Check chrome://plugins and\or chrome://flags for things that might block Flash
5. Read all from bellow

### Little backstory
Since Chrome version 55 we got tonn of opened issues [like this one](https://github.com/KC3Kai/KC3Kai/issues/1641). Problem was Chrome sided and was caused by Google (thanks Google). Guys from Google decided that it's [time to start killing Flash](https://blog.google/products/chrome/flash-and-chrome/). It's still a long road, but first strike was disabling cross domain requests from flash. That's why play via api link mode got broken. But fear not! Flash doesn't ends on chrome! There are browsers like chromium (yes, chromium is not a chrome) that can work with KC3 extension and still supports flash.

## Important!
Can't post links that are starting from **chrome://** here, so if you see something **bold** starting from **chrome://** just copy paste it into your browser address bar.

## What should be my first step?
Please do check that you are using latest Chrome **chrome://help/** and [KC3 version](http://imgur.com/qjrPrOH.png). Chrome usually starts autoupdate process whenever you check for it's version. KC3 can be forced to autoupdate on this page **chrome://extensions/**


## I **can't** update browser. Is there a way to use old KC3 for me?
If you can't update browser by some reasons besides you don't know how to do it, there is still a chance for you. It's called developer mode. First go to [this page](https://github.com/KC3Kai/KC3Kai). [Click on branch and then on tags] (http://imgur.com/5Dr4YMC.png). Now select previous version that was working for you and click green **Clone or download** on the right. Select download as zip in popup. Extract this zip to some folder (e.g. D:\KC3Kai). Go to this [page](https://github.com/KC3Kai/kc3-translations) and download zip from it too. Last one should be placed inside unzipped folder of first one (e.g D:\KC3Kai\src\data\lang). Now go to your extensions **chrome://extensions/** page. Check **developers mode**. Click on load unpacked extension and select src folder from first zip (e.g. D:\KC3Kai\src).
You should see orange heart in the toolbar now. Extension from store has gold one.


## I am on the latest, still no game window or i see some katakana about adobe flash player.
Go to flags **chrome://flags** or settings **chrome://settings**. One of this two links should work. Look for sections with Flash (Ctrl+F should help). If option is saying **disable flash** or **replace flash with html5** set it to **disabled**. If it's saying **always run flash** then set it to **enabled**. The exact setting words may vary. It's also a chance that you don't have flash installed e.g. if you switch to other then chrome browser.


## Nope, still white screen or dev tools (KC3 panel) doesn't react.
Are you using **[Play on DMM site](http://imgur.com/qjrPrOH.png)** mode? If not you should use it. It already has all customization and should be more natural. Other modes was marked **(old)** for a reason and they **will** stop working because of Chrome updates at some point whether we want it or not. Read [backstory](#little-backstory).


## I am on **Play on DMM site** mode but panel doesn't work.
Just to be sure, consider checking if your adblock extension is blocking anything. It's not like we want to show you ads but adblock my disable some js file that we need. We got [reports](https://github.com/KC3Kai/KC3Kai/issues/1819) about such behaviour before. Also it's less likely but your malware protection might block some files too (check quarantine). If it does [let us know](https://github.com/KC3Kai/KC3Kai/issues/new) so we can update this page.


## I am on latest browser and extension versions. I am using **Play on DMM site** and it's not an adblock issue.
I am sorry to say that i don't know what have caused troubles. Please look if there is an already open issue with similar to yours description [here](https://github.com/KC3Kai/KC3Kai/issues) or in the latest [here](https://github.com/KC3Kai/KC3Kai/issues?q=is%3Aissue+is%3Aclosed). If it's not, open [new one](https://github.com/KC3Kai/KC3Kai/issues/new). Screenshots containing you [console and network](http://imgur.com/Qt0W6FY.png) tab inside devtools might help us solve your issue faster, but if you see **api token** as part of any url on those, please don't forget to **blur it**. **Nobody besides you should know token**.