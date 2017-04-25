# Got white or black screen? DevTools doesn't link to game? Then fear not, you are not the first one and this guide was made for you!


## TL;DR
1. Update your Chrome browser and KC3 extension
2. Use ONLY **Play on DMM website** from now on
3. Check your ad-block extension. Check if Chrome is blocking js files i.e. your sources tab inside devtools will have yellow warning sign near it
4. Check `chrome://plugins` and(or) `chrome://flags` for things that might block Flash
5. If possible reinstall Chrome and KC3 Extension
6. Check if your chrome devtools aren't forcing [mobile mode](https://developers.google.com/web/tools/chrome-devtools/device-mode/)
7. Read all from bellow


### Little backstory
Since Chrome version 55 we got tons of opened issues [like this one](https://github.com/KC3Kai/KC3Kai/issues/1641). Problem was Chrome sided and was caused by Google (thanks Google). Guys from Google decided that it's [time to start killing Flash](https://blog.google/products/chrome/flash-and-chrome/). It's still a long road, but first strike was replace Flash with HTML5. That's why Play via DMM frame mode got broken. But fear not! Flash doesn't ends on chrome! There are browsers like chromium (yes, chromium is not a chrome) that can work with KC3 extension and still supports flash.

And another group of guys from Google wanna introduce us a new security feature called [OOPIFs](http://www.chromium.org/developers/design-documents/oop-iframes) which isolate cross-domain iframe into another Chrome process to prevent privacy data being stolen. That's why Play via API link mode is blocked by Chrome. Because this feature is strict to extensions and unstable, Google guys have tried to enable it secretly and test using a long time, until recently they finally decide to enable it for most of Chrome stable channel users. That's why API link mode still works sometimes or for someone. KC3 has not found any easy workaround for this yet, recommend try other mode instead, see [this thread](https://github.com/KC3Kai/KC3Kai/issues/1755). As there is no GUI to disable this feature yet, to make API link mode working again, follow official guide at [this page](https://groups.google.com/a/chromium.org/forum/#!topic/site-isolation-dev/UKSYoabCcOs).

## Important!
Can't post links that are starting from **chrome://** here, so if you see something **bold** starting from **chrome://** just copy paste it into your browser address bar.

## What should be my first step?
Please do check that you are using latest Chrome **chrome://help/** and [KC3 version](http://imgur.com/qjrPrOH.png). Chrome usually starts autoupdate process whenever you check for it's version. KC3 can be forced to autoupdate on this page **chrome://extensions/**


## I **can't** update browser. Is there a way to use old KC3 for me?
If you can't update browser by some reasons besides you don't know how to do it, there is still a chance for you. It's called developer mode. Download and extract packaged version from [this page](https://github.com/KC3Kai/KC3Kai/releases). Or more steps: First go to [this page](https://github.com/KC3Kai/KC3Kai). [Click on branch and then on tags] (http://imgur.com/5Dr4YMC.png). Now select previous version that was working for you and click green **Clone or download** on the right. Select download as zip in popup. Extract this zip to some folder (e.g. D:\KC3Kai). Go to this [page](https://github.com/KC3Kai/kc3-translations) and download zip from it too. Last one should be placed inside unzipped folder of first one (e.g D:\KC3Kai\src\data\lang).
Now go to your extensions **chrome://extensions/** page. Check **developers mode**. Click on load unpacked extension and select `src` folder from first zip (e.g. D:\KC3Kai\src).
You should see orange heart in the toolbar now. Extension from store has gold one.


## I am on the latest, still no game window or i see some katakana about *adobe flash player*.
Go to flags **chrome://flags** or settings **chrome://settings**. One of this two links should work. Look for sections with Flash (Ctrl+F should help). If option is saying **disable flash** or **replace flash with html5** set it to **disabled**. If it's saying **always run flash** then set it to **enabled**. The exact setting words may vary. It's also a chance that you don't have flash installed e.g. if you switch to other then chrome browser.

## I am on the latest, still no game window or i see some katakana about *PC*.
If it looks like so:
![image](http://i.imgur.com/i5wI8wG.png)
Then it means you have turned device mode on. You can turn it off with this [button](https://developers.google.com/web/tools/chrome-devtools/device-mode/imgs/device-mode-initial-view.png).

## Nope, still white screen or DevTools (KC3 panel) doesn't react.
Are you using **[Play on DMM site](http://imgur.com/qjrPrOH.png)** mode? If not you should use it. It already has all customization and should be more natural. Other modes was marked **(old)** for a reason and they **will** stop working because of Chrome updates at some point whether we want it or not. Read [backstory](#little-backstory).


## I am on **Play on DMM site** mode but panel doesn't work.
Just to be sure, consider checking if your ad-block extension is blocking anything. It's not like we want to show you ads but ad-block my disable some JS file that we need. We got [reports](https://github.com/KC3Kai/KC3Kai/issues/1819) about such behavior before. Even Chrome itself might block something. In this case you will see yellow warning sign near to Source tab inside devtools (in case of js files) or experience extension looking broken (in case of css). This reports shows that reinstall can help [1906](https://github.com/KC3Kai/KC3Kai/issues/1906) [1908](https://github.com/KC3Kai/KC3Kai/issues/1908). Also it's less likely but your malware protection might block some files too (check quarantine). If it does [let us know](https://github.com/KC3Kai/KC3Kai/issues/new) so we can update this page.

## I am on latest browser and extension versions. I am using **Play on DMM site** and it's not an ad-block issue.
I am sorry to say that i don't know what have caused troubles. Try run a game directly through [dmm](http://www.dmm.com/netgame/social/-/gadgets/=/app_id=854854/) without extensions. May be thing that prevents game from loading isn't related to KC3. After that please look if there is an already open issue with similar to yours description [here](https://github.com/KC3Kai/KC3Kai/issues) or in the latest [here](https://github.com/KC3Kai/KC3Kai/issues?q=is%3Aissue+is%3Aclosed). If it's not, open [new one](https://github.com/KC3Kai/KC3Kai/issues/new). Screenshots containing your [console and network](http://imgur.com/Qt0W6FY.png) tab inside DevTools might help us solve your issue faster, but if you see **API token** as part of any url on those, please don't forget to **blur it**. **Nobody besides you should know token**.