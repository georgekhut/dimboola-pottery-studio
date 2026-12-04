# Moving the Workshop Manager to another computer

Use this if the MacBook Air is lost, broken or unavailable. The same steps are in the app (press **Help** in the data-file bar, or **Using a different computer?** when no file is connected).

Everything lives in Dropbox and online:
- **Data:** `dimboola-data.json` in Dropbox › Pottery Studio › Workshop Manager app
- **App:** https://georgekhut.github.io/dimboola-pottery-studio/ (GitHub Pages, repo `georgekhut/dimboola-pottery-studio`)
- **Cloud services:** Acuity, Zoho CRM and Flow, the website. None depend on the laptop.

## Needs
- Google Chrome or Microsoft Edge (Safari and Firefox cannot save to a data file).
- Dropbox login. Internet connection (the app's Excel library loads from a CDN).

## Steps
1. **Open the app** in Chrome at the GitHub Pages address above. Nothing to install.
2. **Get the data file.**
   - Best: install the Dropbox desktop app, sign in, wait until `dimboola-data.json` has a green tick.
   - No Dropbox app: sign in at dropbox.com, download the file. Changes will not sync back until the file is put back in the Dropbox folder.
3. **Connect it:** press **Open data file**, choose `dimboola-data.json`, allow editing when Chrome asks. The bar shows "dimboola-data.json · connected".
4. **Check:** open the **⑦ Calendar** tab, confirm the classes are there, search a known client.
5. **Printers:** install the Brother QL-820NWB driver and the A4/A3 printer. In Chrome's print dialog: Landscape for 100×62 labels, margins None, scale 100. Fonts are embedded in the app.

## If something looks wrong
- **Damaged or old file:** dropbox.com → the file → Version history → restore.
- **"conflicted copy" file appears:** Dropbox saw two versions at once. Open each, keep the one with the most recent classes, delete the other.
- **"NOT SAVED · changed outside this window":** use **Reload from file** unless this window has the newer work.

## Rules
- **One computer at a time.** Never have the data file open on two computers together; wait for Dropbox "Up to date" before switching.
- Press **Backup copy** monthly; keep the copy outside the main folder.
- The file holds client names, emails and phone numbers. On a borrowed computer, sign out of Dropbox and delete the downloaded file afterwards.

## Notes for maintenance
- The expected file name and location text is the `DF_HOME` constant at the top of the data-file code in `index.html`.
- The app remembers the last-used file per browser (IndexedDB) and offers **Reopen dimboola-data.json**; a new computer has no such memory, so step 3 is a one-time choice.
- Wrong-file guard: choosing a file not named `dimboola-data.json` asks for confirmation.
