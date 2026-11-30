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

- **Edit questions:** see section 6.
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

## 6. Editing the questions (no coding needed)

Go to **Researcher settings › Questions › Edit questions**. You can:
- reword any question, section title or instructions, and the slider end labels;
- add new questions: **Slider 0–100**, **Checkbox grid** (rows × options, single or multiple choice), or **Open-ended** (type / dictate / voice);
- delete, reorder or move questions between sections, and add or remove sections;
- mark questions as required, and choose which section shows the body diagram.

Tap **Save** to start using the changes. Some things to know:
- **Changes apply only to new questionnaires.** A questionnaire that is already started or saved keeps the exact wording it was answered with.
- **Nothing collected is lost.** Exports include every question ever answered on that iPad. A deleted question still appears at the end of the spreadsheet, marked "(not in current version)" in the codebook. The `questionnaire_version` column shows which version each participant saw (0 = original), and `backup.json` has the full wording of every version.
- **Each question keeps its own spreadsheet column** (shown in the editor, e.g. `q3`). Fix typos freely, but for a question that asks something different, add a new question rather than rewording an old one, so the data stays comparable.
- **Edits are saved per device.** To use the same questions on every iPad, edit on one device, tap **Export questionnaire file**, and send the file to each iPad (AirDrop is easiest). Then on each iPad tap **Import questionnaire file…**, check the questions and tap **Save**. You can also edit on a computer by opening the site in a browser and exporting the file from there.
- **Reset to default questions** restores the built-in questionnaire (after you tap Save). Use this on any device that has its own older edits and should switch to the built-in questions.
- Q1 (Participant ID) and Q2 (Condition / Configuration) are set under **Conditions** and **Second selection**, not in the question editor.

## 7. Updating the app itself

When you receive a new version, upload the new files over the old ones on GitHub (**Add file › Upload files › Commit changes**). The iPads update the next time the app is opened with internet. Saved data and edited questions are kept.
