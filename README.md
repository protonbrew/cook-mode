# Cook mode

**Version 1.2.1** (23/12/2026). The version also shows at the bottom of the Recipes screen and in Settings.

A step-by-step cooking app for my own recipes. It shows one step at a time in large text, highlights the ingredients each step uses, scales amounts, runs timers, and records how long each step takes.

**Privacy.** Only the app code lives on GitHub. Your recipes and cook records never go on GitHub. They stay on each device, and you keep copies in your own OneDrive folder. The app loads its fonts from Google Fonts. Nothing else leaves the device unless you export it.

---

## What's in this repository

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Lets the app work offline |
| `manifest.webmanifest` | The Home Screen name and icon |
| `icons/` | App icons |
| `README.md` | These instructions |

**Do not upload** any recipe files (`recipes-….json`) or cook logs (`cook-log-….json`) to this repository. GitHub Pages repositories are public.

---

## 1. Publish the app on GitHub Pages

1. On GitHub, create a new repository called `cook-mode`. Set it to **Public**, because free GitHub Pages needs a public repository.
2. Upload these files to the top level of the repository: `index.html`, `sw.js`, `manifest.webmanifest`, `README.md` and the `icons` folder (with all 5 files inside it). Commit to the `main` branch.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to `main`, and the folder to `/ (root)`. Click **Save**.
4. Wait 1 to 2 minutes. Your app address is `https://YOUR-USERNAME.github.io/cook-mode/`.
5. Open that address on your PC. You should see a page titled **Recipes** with an **Import recipes** button.

---

## 2. Set up your OneDrive folder

Create these folders in OneDrive:

```
OneDrive/
  Cook mode/
    recipes/      recipe files from the converter
    cook-logs/    cook records saved by the app
    backups/      optional full backups
```

Put `recipes-sample-2026-11-05.json` (from the `private` folder you were given) into `Cook mode/recipes/` so you can try the app straight away.

**iPad:** install the OneDrive app and sign in. Then open the **Files** app, tap **⋯** (or **Edit**) above the Locations list, and switch on **OneDrive**.

**Android:** install the OneDrive app and sign in.

---

## 3. Install on the iPad

1. Open your app address in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**. If you see **Open as Web App**, leave it on. Tap **Add**.
3. Close Safari and open **Cook mode** from the Home Screen icon.
4. **From now on, always open the app from the Home Screen icon.** The icon and a Safari tab keep separate data. Recipes you import in one won't appear in the other.
5. Tap **Import**, then **Choose File** or **Browse**. Go to **OneDrive → Cook mode → recipes** and pick your recipe file. You can select several files at once.
6. A summary appears showing what was added. Tap **Done**.

---

## 4. Install on Android

1. Open your app address in **Chrome** or **Brave**.
2. **Chrome:** tap **⋮ → Add to Home screen → Install**.
   **Brave:** tap **⋮ → Add to Home screen** (it may say **Install app**).
3. Open **Cook mode** from the home screen icon.
4. Tap **Import**. In the file picker, open the side menu (☰) and choose **OneDrive**, then **Cook mode → recipes**, and pick the file.

Each device keeps its own copy, so import your recipes on every device you cook on.

**Hiding the browser bars on the phone**
- **Best:** open the app from its home screen icon. It then has no address bar or bottom bar at all.
- **In a browser tab:** scroll the steps and the browser hides its bars, as on any long page. With **Full screen when cooking on a phone** switched on (Settings, on by default), tapping **Start cooking**, **Next** or the step area also switches to full screen. Swipe from the edge or use Back to leave full screen. Browsers only allow full screen after a tap, so it can't switch on by itself.

---

## 5. Cooking

On a recipe page, set the servings, then tap **Start cooking**. If the recipe needs something done ahead (such as defrosting), you'll get a reminder first. Recipes that suit prepping everything first start with a **Mise en place** checklist. You can switch this off on the recipe page.

| To do this | Do this |
|---|---|
| Next step | Tap the right side of the step area, swipe left, or tap **Next step** |
| Previous step | Tap the left side of the step area, swipe right, or tap **‹** |
| Jump to any step | Tap the step counter under the recipe title |
| Pause or resume the stopwatch | Tap the dark stopwatch button |
| Fix the stopwatch | **−1** or **+1** takes off or adds 1 minute on the step you're on |
| Start a recipe timer | Tap a green timer button, or the underlined time in the step text |
| Start your own timer | Tap **+ Timer** |
| See all ingredients (phone) | Tap the basket button |
| Pause, add a minute to or remove a timer (phone) | Tap the timer |
| Tick off ingredients before cooking | On the recipe page, switch on **Checkboxes** under the ingredient list |
| Change servings mid-cook | Use the **−** and **+** above the ingredient list |

**Ingredient checkboxes.** They're hidden until you switch on **Checkboxes** at the bottom of the ingredient list on a recipe page. Ticks are remembered on that device until you clear them. They aren't shared between devices and aren't part of the cook log, but **Export everything** includes them.

**Text size.** Choose from Extra small to Extra large in **Settings → Step text size**. Phones use a smaller size than the iPad at the same setting.

**Ingredient colours.** Yellow means the step on screen uses it. Grey means it's already been used.

**Stopwatch.** It starts when you start cooking. Time counts towards whichever step is on screen. If you go back to a step, its time continues from where it was. Countdown timers run separately and don't affect the stopwatch. So if you walk away while something bakes, pause the stopwatch, or fix it later with −1.

**Timers.** They keep running when you change steps. When one finishes, the app beeps and a red banner appears. Tap **Stop alarm**. Tap a timer's name to pause it, **+1** to add a minute, or **×** to remove it. Keep the app open on screen while timers run, because a locked or backgrounded device may not sound the alarm.

**Screen.** The screen stays on while you cook. This needs iPadOS 18.4 or later for Home Screen apps. On older versions, set **Settings → Display & Brightness → Auto-Lock** to **Never** while cooking.

**Finishing.** The last step is **Clean up and store**. Its time counts towards your time per serving. Tap **Finish cook** to see a summary. There you can:
- fix any step's time with −1 and +1;
- set how many servings you made;
- add a note;
- tap **Save cook**.

If the app is closed mid-cook, it reopens where you left off. If the stopwatch kept running while it was closed, you'll be offered **Remove it**.

---

## 6. Save your cook records to OneDrive

**Save cook** stores the record on the device only. To keep it safe, export it. A red number on **Save records** shows how many cooks haven't been exported yet.

**iPad**
1. Tap **Save records**.
2. In the share sheet, tap **Save to Files**.
3. Choose **OneDrive → Cook mode → cook-logs** and tap **Save**. If it asks to replace a file with the same name, **Replace** is fine.

**Android**
1. Tap **Save records**. The file `cook-log-YYYY-MM-DD.json` goes to your **Downloads** folder.
2. Open the OneDrive app, go to **Cook mode → cook-logs**, tap **+ → Upload**, and pick the file from Downloads.

**What a cook log file contains.** Every export holds your whole cooking history on that device, not just the latest cook. That means every cook of every recipe ever saved there, plus any records imported from other devices. So:
- you only ever need the newest file, and older ones are safe to delete;
- importing a cook log adds any cooks the device doesn't have yet and skips the ones it already has, so nothing is duplicated or overwritten;
- there is no way to export a single cook on its own.

---

## 7. Share records between the iPad and phone

On the other device, tap **Import** and pick the newest file in `cook-logs`. Records are merged and duplicates are skipped. If you cook on both devices, do this in both directions.

---

## 8. Add or update recipes

The `converter` folder holds the converter instructions (version 2.2):

| File | Use |
|---|---|
| `SKILL.md` | The Claude skill |
| `cook-mode-onenote-converter-instructions.md` | The full instructions, attached to the Gemini Gem as a file |
| `gemini-gem-instructions-box.txt` | The short text for the Gem's **Instructions** box |

**Set up once**
- **Gemini:** open your Gem. Paste the whole of `gemini-gem-instructions-box.txt` into the **Instructions** box. Under **Knowledge**, remove the old instructions file and attach `cook-mode-onenote-converter-instructions.md`. Save.
- **Claude:** save the updated skill when Claude offers it, or upload `SKILL.md` as a skill.

**File names.** The converter now names the file for you:
- one recipe: `recipe-prawn-farfalle.json`;
- two or three recipes: `recipe-prawn-far-gochuj-rice.json`;
- four or more: `recipe-multiple-YYYY-MM-DD.json`.

**Converting with Gemini**
1. Give the Gem a Word export (.docx) holding 1 or 2 recipes. Gemini is slow and unreliable with more. If you send more than 2, it converts the first 2, stops, and lists the ones it left out.
2. It replies with a line such as `File name: recipe-prawn-farfalle.json`, then one code block.
3. Quickest: copy the code block. In the app, open **Settings → Paste JSON**, paste, and tap **Import**.
4. To keep a copy for your other device, save it as a file on Windows:
   1. Open **Notepad**, paste, and choose **File → Save as**.
   2. Set **Save as type** to **All files** and **Encoding** to **UTF-8**.
   3. Type the file name Gemini suggested and save it to `OneDrive\Cook mode\recipes`.

**Converting with Claude**
1. Give Claude the Word export. It can handle more recipes at once and gives you a `.json` file to download.
2. Save the file to `OneDrive\Cook mode\recipes`.
3. In the app, tap **Import** and pick it. You can select several files at once.

**Re-converting a recipe you have cooked before:** give the converter the old JSON as well as the page. It then keeps the same step ids, so your step timing history still lines up.

**What happens on import**
- A recipe with the same id replaces the copy on the device.
- If the file is an older conversion than the one already on the device, the app keeps the newer copy and asks whether you want to replace it anyway.
- Any highlight problems are listed under **Check these**. The recipe still works. Details are in **Conversion notes** at the bottom of the recipe page.

---

## 9. Update the app

1. Upload the new files to GitHub (replace the old ones) and commit.
2. Check the version number matches in three places: `APP_VERSION` near the top of the script in `index.html`, `VERSION` in `sw.js`, and the top of this README. When you make your own edits, raise all three (for example 1.1.0 to 1.1.1). Changing `sw.js` clears the old offline copy.
3. The next time you open the app while online, it loads the new version. If you don't see the change, close the app fully and open it again.

---

## 10. Back up everything or move to a new device

Open **Settings → Export everything** and save the file into `OneDrive/Cook mode/backups`. On the new device, import that single file. It contains your recipes, all your cook records and your ingredient ticks.

---

## Troubleshooting

**My recipes are gone.** You probably opened the app in a browser tab instead of from the Home Screen icon, or the device cleared its storage. Import your recipe files and the newest cook log again from OneDrive.

**"This is not valid JSON."** The file probably has extra text in it. Use **Paste JSON** instead, which ignores text around the code block. Or open the file and check that it starts with `{` or `[`.

**An ingredient isn't highlighted in a step.** The converter's highlight phrase didn't exactly match the step text. See **Conversion notes** on the recipe page, then re-convert that recipe.

**No timer sound.** Turn the volume up and check that **Timer sound** is on in Settings. Keep the app open on screen.

**The screen turns off.** Check that **Keep screen on while cooking** is on in Settings. On iPadOS older than 18.4, set Auto-Lock to Never.

**The text looks plain.** The fonts download the first time you open the app while online. After that they work offline.

**Android won't download the record.** In Brave or Chrome, allow downloads for the site when asked.

---

## File formats (reference)

- **Recipes:** converter schema version 2 (skill v2.2). Accepted as a single recipe, an array of recipes, or `{ "recipes": [...] }`.
- **Cook log:** `{ "kind": "cook-log", "schema_version": 1, "cooks": [...] }`. Each cook has an `id`, `recipe_id`, start and finish times, `scale_factor`, `servings`, `active_seconds` (stopwatch total), `elapsed_seconds` (start to finish), `per_serving_min`, `notes`, and `steps` as `{ "step_id", "title", "seconds" }`. The app adds the step ids `mise` (mise en place) and `cleanup` (clean up and store).
- **Backup:** `{ "kind": "backup", "recipes": [...], "cooks": [...], "settings": {...}, "ingredient_checks": {...} }`.

---

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.2.1 | 23/12/2026 | Fixed step numbers on the recipe page: bullet points under a step were being counted as steps. Steps are now numbered straight through the recipe instead of restarting at 1 in each section. Saved timings are not affected. |
| 1.2.0 | 12/11/2026 | Optional ingredient checkboxes on the recipe page, remembered per device and included in Export everything. Tighter ingredient spacing on phones. Converter v2.2: descriptive file names, file name shown above the code block, and a 2-recipe limit for text replies. |
| 1.1.0 | 05/11/2026 | Phone layout: one-row lower bar with smaller buttons, compact top bar, smaller step text so an average step fits on one screen. Whole page scrolls on phones so the browser can hide its bars. Optional full screen on Android. Tap a timer on the phone for pause, +1 minute and remove. New Extra small and Small text sizes. Version number shown in the app. |
| 1.0.0 | 05/11/2026 | First release. |
