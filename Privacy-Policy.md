This page discusses the details and policies regarding the collection, storage, and use of the user's data, while the extension is enabled on their browser. These mechanics are meant to improve the services and features brought by the extension to the end user.

## Game Data Storage

### Game data stored in your browser
To enable the extension to display persistent data, and implement its core features like activity history in the Strategy Room, it needs to save the data into your browser in these forms:

* **Local Storage**: The extension caches your Kantai Collection data and KC3 extension data into the browser's Local Storage. The types of data saved in the Local Storage include your KC3 settings, temporary API link, and other data that's needed to be semi-persistent.

* **IndexedDB**: The extension saves your Kantai Collection data that are needed to be persistent, on an IndexedDB. Types of data stored here include ship list, battle history, build history, and other data that grow over time.

These can only be accessed by the KC3 extension, unless you use other extensions and modifications that may disrupt the inteded behavior of the browser. In code and its published form, the extension does not intend for these data to be accessed elsewhere.

Explicit attempts to bypass access to these information are outside the bounds of the extension developers and its team. These may include, but not limited to: explicitly running scripts that copy the contents of these storage mechanisms, done directly or indirectly by the user.

### Images downloaded to your local machine
The extension has certain features that lets you download images that have your in-game information embedded in them, usually, but not limited to, being able to replay them on an external site. These are only triggered manually by the user. By using those specific features, the user knowingly exports these data, and handling of the resulting files are the responsibility of the user.


## Game Data Collection
The KC3 extension has a feature that allows users to opt-in to submitting their in-game results to TsunDB, PoiDB, or OpenDB. The services keeps records to it can display collective analysis of the information sent in by all users. The users themselves benefit from these information.

The feature is by opt-in, which means users will have to take action, before the data can be transmitted to the external servers. The module needs to be enabled in a checkbox in the extension's Settings page.

The types of data that are submitted [can be seen here](https://github.com/KC3Kai/KC3Kai/wiki/Settings%3A-Database-Submissions).

The users will have to decide if they want to enable any of these data collection services. Two of the services are not handled by the KC3 team, and the users must make their own review if they can also be trusted and enabled.

Then if the user did not opt-in, they will be able to see the reports.


## Website Data
The extension injects scripts and cookies into select website and can be toggled in the Settings, which by default is enabled. The scripts main focus is to decorate the website's design, and can be customized by the user via the extension's Settings page.

The extension does not store or save any personal information from the target website. It only saves the bare minimum variables, if any, needed to be able to run Kantai Collection.
