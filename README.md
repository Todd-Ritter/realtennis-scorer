# Real Tennis Scorer

A point-by-point charting app for real tennis, built for an iPad held sideways.

Matches are saved on the device that scores them. After each match, export a CSV and open it in Google Sheets. Use **Back up all** on the Matches screen now and then.

## Files
- `index.html`: the whole app. The option lists for serves, returns and ball 3 are near the top of the script, marked "OPTION LISTS".
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: let the app be added to the iPad home screen and work offline.

## Updating the app
Upload a new `index.html` to this repository, replacing the old one. GitHub Pages republishes it in a minute or two. Saved matches on the iPad are not affected.

If the iPad keeps showing the old version, close the app fully and open it again while online.
