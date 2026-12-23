# Aaj Kya Pakay

A daily "what should I cook today?" app for Pakistani home cooks. No login, and it installs on your phone like an app.

Open the app and a covered silver platter slides in. Lift the lid and a dish suggestion appears.

## Features

- **A random suggestion each time.** Picked from 80 Pakistani dishes. Choose one or several for today; they stay listed at the top while you keep getting suggestions. Dishes you cooked in the last 7 days are skipped.
- **Categories** such as Chicken, Beef, Mutton, Fish, Egg, Daal, Vegetables, Rice, BBQ, Breakfast and Sides narrow the pick. Turn on "Only" to hide dishes with another main ingredient, such as chicken without rice.
- **Your own dishes.** Add, edit, delete and tag them.
- **Private.** Everything is stored on your device. There is no account and no server.
- **Backup.** Export your dishes to a file, or copy them as text, and import them on another phone. The app reminds you to back up only when you have changed your list.
- **Installable and offline.** Add it to your home screen and it opens like an app, even without internet. Your dishes are kept on the device, and the app asks the browser not to clear them.
- **No build step and no dependencies.** Plain HTML, CSS and JavaScript.

## Install on your phone

Open the app's web address on your phone.

- **Android (Chrome):** open Settings in the app and tap **Install app**, or use the browser menu and choose *Install app*.
- **iPhone (Safari):** tap the Share button, then **Add to Home Screen**.

## Run it yourself

The app is static, so any static host works. It uses only relative paths, so it also works from a repo subfolder, as on GitHub Pages. Service workers need `https` or `localhost`, so serve it (for example `python3 -m http.server`) rather than opening the file directly.

## Files

- `index.html`: the whole app
- `manifest.webmanifest`, `icons/`: install details and icons
- `sw.js`: offline support. Change the `V` version name in it when you want phones to drop their old cached copy.
- `pakistani-dishes.json`: the starter list

## Starter list

To use `pakistani-dishes.json` on a device, open Settings, then Backup, then Import, and choose **Replace my list**.

The same list is built into `index.html`, so a first-time visitor gets it automatically.

## Licence

MIT. See [LICENSE](LICENSE).
