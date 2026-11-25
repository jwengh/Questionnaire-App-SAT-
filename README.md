# SAT Trials Questionnaire: offline iPad/iPhone app

This is a web app that installs to the iPad Home Screen. Once installed it runs with no Wi-Fi or internet. All responses and voice recordings stay on the device until you export them.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (questionnaire, storage, recording, export) |
| `sw.js` | Offline cache, so the app opens with no connection |
| `manifest.webmanifest`, `*.png` | Home Screen name and icon |

## 1. Host it once (free, about 10 minutes)

The iPad has to load the app from a secure (https) web address once. After that it works fully offline. GitHub Pages is the easiest free option:

1. Create a free account at github.com and click **New repository**. Name it, e.g. `sat-survey`. It can be **Public** (it contains only the blank questionnaire, never any data).
2. Click **uploading an existing file** and drag in all the files from this folder. Then click **Commit changes**.
3. Go to **Settings › Pages**. Under *Branch*, choose `main` and `/ (root)`, then click **Save**.
4. After a minute your address appears, e.g. `https://yourname.github.io/sat-survey/`.

Any https host works (Netlify Drop, a university web server, etc.).

> Participant data is **never** sent to this website. The site only delivers the blank app.

## 2. Install on each iPad (while online)

1. Open the address in **Safari** (not Chrome).
2. Tap **Share** (the square with the arrow), then **Add to Home Screen**, then **Add**.
3. Open **SAT Survey** from the new Home Screen icon. Always use this icon, not the Safari tab. The icon and the Safari tab keep separate data.
4. Tap **Researcher settings & data** (PIN **1234**) and check that the **Device** section shows *Opened from Home Screen: Yes* and *Works offline: Yes*.
5. Tap **Test microphone** and allow microphone access.
6. Optional check: turn on Airplane Mode, close the app, and reopen it.

## 3. Running a session

1. The researcher taps **Start questionnaire**, enters the **Participant ID**, taps the **Condition** (CTS / DICE) and then the **Configuration** underneath it (55 degrees / 60 (CTS) / 60 (DICE sized) / 70).
2. The participant answers four sections:
   - **Sliders:** 0–100 scales. Each slider starts empty, and the participant taps or drags to answer. Participants never see the number; it is recorded behind the scenes. A "Clear answer" link resets it.
   - **Comfort grid (Q8):** checkboxes, so participants can select **all issues that apply** for each body area. Ticking "Comfortable, no issues" clears the other boxes in that row, and ticking any issue clears "Comfortable".
   - **Open-ended questions:** the participant can tap **Record voice answer**, type, or use the 🎤 key on the keyboard (iPad dictation, which works offline on recent iPads). Multiple recordings per question are allowed. Q17–20 are required: either text or a recording counts as an answer.
3. A **Review** page shows anything missed. Then the participant taps **Submit**, and a screen asks them to hand the iPad back. The researcher taps **Start next participant**.
4. **End questionnaire** (top right) stops early. Answers so far are saved and marked `ended_early`.
5. Every answer is saved the moment it's entered. If the app is closed mid-session, the home screen shows **Resume**.

## 4. Researcher settings (PIN-protected; default PIN `1234`, change it under Device)

- **View (per row):** opens one participant's full answers on the iPad: slider scores (0–100), comfort grid choices, typed answers, and playable voice recordings.
- **Conditions** and **Second selection (Configuration):** add, rename, reorder or remove the options at any time, and rename the "Configuration" heading. Data already collected keeps its original labels. Removing every Configuration option hides that selection.
- **Export all (ZIP with audio):** builds a ZIP on the iPad. Use **Share / Save to Files**, AirDrop or Mail. This works offline, except Mail.
- **Export CSV only:** exports just the spreadsheet.
- **Export (per row):** exports a single participant/condition.
- **Delete / Delete all data:** use only after exporting. A dot (•) marks questionnaires that haven't been exported yet.

### What's in the export ZIP

| File | Contents |
|---|---|
| `responses.csv` | One row per questionnaire. Includes participant ID, condition, configuration, status, start/end times, duration, every slider value (0–100, blank = not answered), comfort grid choices, typed text, and the names of the audio files for each question |
| `recordings.csv` | One row per voice recording (participant, condition, question, take, file, duration) |
| `recordings/` | Audio files (`.m4a`) named like `P012_DICE_60-DICE-sized_20261123-1405_Q18_take1.m4a` |
| `codebook.csv` | What every column means, including slider anchors |
| `backup.json` | Full raw backup of all answers |

## 5. Tips for field use

- **Export after every testing day.** iPadOS normally keeps Home Screen app data, but deleting the app icon or clearing Safari website data erases it.
- To keep the screen awake, go to Settings › Display & Brightness › Auto-Lock › **Never** during trials.
- To lock participants into the app, go to Settings › Accessibility › **Guided Access**, then triple-click the top button while in the app.
- iPadOS may ask for microphone permission again after the app has been fully closed. Have participants tap **Allow**.

## 6. Changing the app later

- **Question wording, adding or removing questions:** edit the `SURVEY` block near the top of the `<script>` in `index.html`. The default conditions, default PIN and whether the slider shows its number (`SHOW_SLIDER_VALUE`) are set just above it.
- After changing `index.html`, also change `CACHE_VERSION` in `sw.js` (e.g. `v1.2.1`), then upload both. Each iPad picks up the new version the next time the app is opened while online. Saved data is not affected.
