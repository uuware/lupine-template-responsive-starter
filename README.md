# lupine-template-responsive-starter

An app with tabs or a side menu for the web, iOS, Android, macOS and Windows: notes kept on the device, finance, tools, settings. Made with [Lupine.js](https://github.com/uuware/lupine.js) · [Live demo](https://uuware.github.io/lupine-template-responsive-starter/)

<!-- screenshots macos=3 windows=8 web=/ ios=3,14 android=8,11 -->
<table>
  <tr><th>macOS</th><th>Windows</th><th>Web</th></tr>
  <tr><td><a href="apps/lupine-template-responsive-starter/docs/macos-3-notes.png"><img src="apps/lupine-template-responsive-starter/docs/macos-3-notes.png" width="253" alt="macOS"></a></td><td><a href="apps/lupine-template-responsive-starter/docs/windows-8-finance.png"><img src="apps/lupine-template-responsive-starter/docs/windows-8-finance.png" width="253" alt="Windows"></a></td><td><a href="apps/lupine-template-responsive-starter/docs/web-1.png"><img src="apps/lupine-template-responsive-starter/docs/web-1.png" width="253" alt="Web"></a></td></tr>
</table>
<table>
  <tr><th colspan="2">iOS</th><th colspan="2">Android</th></tr>
  <tr><td><a href="apps/lupine-template-responsive-starter/docs/ios-3-notes.png"><img src="apps/lupine-template-responsive-starter/docs/ios-3-notes.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-responsive-starter/docs/ios-14-drawer.png"><img src="apps/lupine-template-responsive-starter/docs/ios-14-drawer.png" width="183" alt="iOS"></a></td><td><a href="apps/lupine-template-responsive-starter/docs/android-8-finance.png"><img src="apps/lupine-template-responsive-starter/docs/android-8-finance.png" width="183" alt="Android"></a></td><td><a href="apps/lupine-template-responsive-starter/docs/android-11-dark.png"><img src="apps/lupine-template-responsive-starter/docs/android-11-dark.png" width="183" alt="Android"></a></td></tr>
</table>
<!-- /screenshots -->

## A new project from it

```bash
npx create-lupine@latest my-app
# choose responsive-starter-tabs or responsive-starter-sidemenu
```

## Or this repository

```bash
npm install
cp .env-sample .env                                   # then fill in the keys (CRYPTO_KEY ...)
npm run dev                                           # the site, http://localhost:11080
npm run native -- macos   --app=lupine-template-responsive-starter --run
npm run native -- ios     --app=lupine-template-responsive-starter --run
npm run native -- android --app=lupine-template-responsive-starter --run
npm run native -- windows --app=lupine-template-responsive-starter --run
npm run native -- test macos --app=lupine-template-responsive-starter            # its tests
```

The app is in `apps/lupine-template-responsive-starter/app/src`; `DEFAULT_LAYOUT` in `app.tsx` chooses tabs or a side menu. The apps for phones and desktops need their tools (Xcode, Android Studio, Visual Studio): `npx lupine-native doctor` tells what is missing. See [Getting started](https://uuware.github.io/lupine.js/en/native/started).

## GitHub Pages

`npm run build`, then `npm run cp-docs` copies the page to `docs/`; in the settings of the repository, Pages from the `docs` folder of the branch. In a repository of another name, rename the folder `apps/lupine-template-responsive-starter/web/src/lupine-template-responsive-starter` and the paths in its `index.tsx`, `index.html`, `404.html` and in `lupine.json`.

---

Powered by [Lupine.js](https://github.com/uuware/lupine.js). If you find it helpful, a star on [GitHub](https://github.com/uuware/lupine.js) is always appreciated ⭐️
