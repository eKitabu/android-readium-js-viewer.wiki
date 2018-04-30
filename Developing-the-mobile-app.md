We use Readium to transform the web app into a Chrome app, and then cca to convert the Chrome app to a Cordova mobile app for Android.

### To build the Chrome application, run:
`npm run chromeApp`

### To build a Cordova app from the Chrome app and run it to a connected Android device, run:
`cca run android --device`
<br/><br/>
**Important!** This creates a debug build that should not be distributed but only used during development. To create a release build, simply run `cca run android --device --release`.