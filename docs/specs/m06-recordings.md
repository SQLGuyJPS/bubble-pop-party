# Milestone 6: Record clips inside the game

Status: **agreed** (2026-11-14). The answers to the questions are in section 17; where a section depends on one, it
says "(Q n)". Step 2, the microphone test page, comes first; the Recordings screen waits for its results.

## Goal

1. A **Recordings** screen in the parent area: record, play, re-record and delete each spoken clip. The parent
   records **on the iPhone**, in the game added to the iPhone's home screen, where the microphone is better and the
   phone is at hand.
2. Recordings stay **on the device only** (IndexedDB), never in the repository, never public, never on the network.
3. **Moving and backup:** save every recording to one file through the share sheet, and load that file on any
   device. This is how recordings get **from the iPhone to the iPad**, where the child plays: AirDrop the file, then
   load it in the iPad's Recordings screen.
4. **One list of every spoken clip**, read by the game, the Recordings screen, `tools/update-audio.mjs` and the tests.
5. **Storage groundwork** (IndexedDB) that Milestones 7 to 13 add to.
6. Before any of the screen is built, a **throwaway microphone test page** proves recording works from the
   home-screen icon without spoiling the game's sound.

For the child nothing changes, apart from hearing a parent's voice in place of the computer voice.

**Two devices, one game.** The same game runs on both; nothing in it is iPhone-only or iPad-only. On the **iPhone**
the parent records and saves the file. On the **iPad** the parent loads the file and the child plays. Recording on the
iPad still works, but it isn't the usual way and the Done-when list doesn't rely on it. The iPhone was on iOS 27.2 at
the microphone test; the iPad is on iPadOS 18.

## 1. Out of scope

- New spoken lines or new game features. The spoken-lines sample (`tests/fixtures/spoken-sample.txt`) stays identical.
- Editing a recording (cutting by hand, effects). Only automatic trimming and levelling.
- Syncing between devices. Moving recordings is done by hand with the backup file.
- Changing how files in `audio/` work. They keep working exactly as today.
- Anything from Milestone 7 or later. Those milestones only add entries to the clip list and stores to the database.

## 2. What the parent sees

### 2a. Getting there (Q4)

Gear, then the 3-second hold, then the sum, then Settings, as today. At the bottom of Settings there is a new
**Recordings** section:

> **Recordings**: 5 of 17 recorded in your voice. **[Open recordings]**

**Open recordings** replaces the settings panel with the Recordings screen, inside the same overlay. The game stays
paused. **Back to settings** returns. **Done** on the settings screen closes everything, as today. No control on the
Recordings screen can be reached without passing the gate.

### 2b. The Recordings screen

```
 ‹ Back to settings                         Recordings
 ─────────────────────────────────────────────────────────
 5 of 17 recorded for the letters and numbers you play.    (Q6)
 23 recorded in all.  [Show every letter and number]
 Say the letter NAME ("bee"), not its sound ("buh").

 A ──────────────────────────────────────────────────────
  "Can you find the letter A?"       ● Your voice   [Play] [Re-record] [Delete]
  "Great! … A is for apple."         ○ Computer     [Record]
  "That's the letter A."             ◐ audio file   [Record]
 B ──────────────────────────────────────────────────────
  ...
 Whole game ─────────────────────────────────────────────
  "Hooray! You popped ten bubbles! Great job!"   ...
  "All done! Great playing. Bye bye!"            ...
 ─────────────────────────────────────────────────────────
 Backup
  [Save recordings to a file]   [Load recordings from a file]
  Kept safe from automatic clearing: Yes                    (section 6)
```

- One group per letter or number in the current settings, then "Whole game" (party, bye).
- Each row shows the words to say, where the game will get the clip from (your voice, a file in `audio/`, or the
  computer voice), and the buttons. **Record** shows when there's no in-app recording. **Play**, **Re-record** and
  **Delete** show when there is one.
- **Show every letter and number** lists all 36 items (110 clips). It isn't saved.
- **Play** on a row without an in-app recording plays what the game would use (audio file or computer voice), so the
  parent can compare before recording.

### 2c. Recording one clip

1. The parent taps **Record** (or **Re-record**). Anything playing stops first, so the game's voice is never recorded.
2. **Waiting for the microphone.** The iPhone asks for the microphone the first time Record is tapped after each
   opening of the app (section 10). While it asks, the panel says "Tap Allow to let the game use the microphone" and
   nothing is timed. If the parent says no, see section 9.
3. **Only once the microphone is recording** (the recorder has started), the recording panel shows: the words in
   large text, a red dot, a ring that fills over the length limit, and a big **Stop** button. The length limit is
   counted from that moment, not from the tap, so time spent on the permission question never shortens a take.
   Recording stops by itself at the limit (Q7).
4. The microphone is **fully released** (section 7).
5. The take is trimmed and levelled (section 7). If nothing was heard: "I didn't hear anything. Try again closer to
   the phone." Nothing is saved, and any earlier recording stays.
6. The take is saved and played back once (Q8). The row now shows "Your voice". There is no "Record next" button:
   the parent picks each row.

**Re-record** only replaces the old take once the new one is saved. If the new take fails for any reason, the old one
stays. **Delete** asks for confirmation on the row ("Delete your recording of 'Can you find the letter A?'"
**[Delete]** **[Keep]**), then removes it. The row falls back to the audio file or the computer voice.

### 2d. Only one spoken line at a time

- Play on any row stops whatever else is playing.
- Record stops all playback before the microphone opens. While recording, nothing plays.
- Leaving the screen, closing settings, or the app going to the background stops playback and cancels a take that
  is still recording.
- **Hear it** in Settings still always uses the computer voice (it's there to test the voice).

## 3. What the child hears

Which clip plays, for every clip:

1. **The in-app recording** on this device (recorded here or loaded from a file), if there is one that's usable (not damaged, decoded, words unchanged: Q14);
2. otherwise **the file in `audio/`** with that clip name, published with the game;
3. otherwise **the computer voice**.

- A deleted or damaged in-app recording falls back to 2, then 3.
- Recordings go through the same audio path as today's `audio/` files: decoded ahead of time, played through the
  game's Web Audio context and the volume setting, muted by the speaker button.
- **When they load** (changed after the playtest, see "Playtest fixes" below): at start-up the game reads the list
  of saved recordings (without the audio) and straight away decodes the clips the current settings can play, plus
  party and bye. Decoding doesn't need the first tap. **Play waits for them:** if Play is tapped before they're all
  decoded (or found unusable), the start screen shows **Loading…** and a bar that fills, and the game starts by
  itself when they're ready, or after 8 seconds at most (`LOAD_WAIT_MS`). Other clips are decoded when the settings
  change. If a clip is still needed before it has finished decoding (after a settings change, or after the 8
  seconds), that one play uses the next source in the list.
- **A breath before the prompt:** when a line has just finished by itself (a cheer, "That's the letter …", the party
  line), the prompt that follows waits `PROMPT_GAP_MS` (0.4 s) so the two don't run together. A prompt that follows
  nothing (the repeat button, the 8-second repeat) starts straight away.
- The trim and the volume change are applied once, when the clip is decoded. The decoded clip is stored ready to
  play, so playing it costs no more than today's `audio/` files.

## 4. Settings

**No new settings** (Q16). The Recordings screen doesn't save anything to `localStorage`. Recordings are data, not
settings, and they live in IndexedDB (section 6).

## 5. The clip list

New module `src/clips.ts`: no page or audio code, so the Node tools can load it too.

```ts
interface Clip {
  name: string;          // 'prompt:B', 'cheer:B', 'that:B', 'party', 'bye'
  file: string;          // the audio/ file name without extension: 'prompt-B', 'party'
  item?: Key;            // 'B' for item clips; missing for whole-game clips
  group: string;         // heading on the Recordings screen: 'B', 'Whole game'
  script: string;        // what a person says: 'Great! (short pause) B is for ball.'
  speech: string[];      // what the computer voice says, in pieces: ['Great!', 'bee is for ball.']
  when: string;          // 'She pops the right bubble'
}
export function allClips(): Clip[];                    // every clip, in screen order
export function clipsFor(settings: Settings): Clip[];  // the clips the current settings can play
export function clipByName(name: string): Clip | undefined;
export function clipByFile(file: string): Clip | undefined;
```

- `textFor()` and `speechPieces()` in `speech.ts` read `speech` from here. The printed spoken sample must not change.
- `tools/update-audio.mjs --script` prints `script` and `when` from here. `tools/recordings.mjs` (the `audio/`
  name rule) accepts a file only if `clipByFile()` knows its name. The tools load `src/clips.ts` with esbuild in
  memory (no build step needed).
- The `that` line for numbers is "That's the number 3." everywhere. The tool and AUDIO-GUIDE currently
  disagree on this.
- `voicetest` stays a special case in `speech.ts`. It isn't a clip and can't be recorded.
- Later milestones add entries here (counting, the name, picture prompts). They then appear on the Recordings screen,
  in the `--script` output and in the checks with no other change.

## 6. Storage

`src/store.ts`, the IndexedDB groundwork.

- Database `bubblePopParty`, version 1, one object store `clips` (key: the clip name). Later milestones add stores
  (for example `progress`) by raising the version. `store.ts` keeps a numbered list of upgrade steps, so an old
  database upgrades one step at a time.
- One record per clip:

  | Field | What it is |
  | --- | --- |
  | `clip` | The clip name, `'prompt:B'` |
  | `audio` | The **original** recording, an `ArrayBuffer`. An ArrayBuffer rather than a Blob: older Safari versions had bugs storing Blobs, and an ArrayBuffer is simpler for the fake storage in the tests |
  | `type` | The recorded format, for example `'audio/mp4'` |
  | `words` | The `script` text when it was recorded (Q14) |
  | `trimStart`, `trimEnd` | Seconds into the original where the speech starts and ends |
  | `gain` | The volume change, a number |
  | `recordedAt` | Date and time |
  | `processing` | Version of the trim/level rules (1), so better rules later can redo old takes from the original |

- **Every record is checked when it's read**, like settings: unknown clip name, missing or empty audio, a gain that
  isn't a number between 0.1 and 10, or trims outside the clip mean the record is ignored. The row on the
  Recordings screen then says "This recording is damaged. Re-record or delete it."
- **Blocked storage** (private mode, IndexedDB missing, open fails or never answers within 3 seconds): the game runs
  exactly as today, with `audio/` files and the computer voice. The Recordings screen says "This device isn't letting
  the game save recordings" and hides the Record buttons. Load from a file is also hidden; Play still works.
- **Asking to keep it:** after the first recording is saved, the game calls `navigator.storage.persist()`. The
  Recordings screen shows the answer from `navigator.storage.persisted()`: "Kept safe from automatic clearing: Yes",
  or "No: save a backup file now and then". Safari decides this itself, so the game can only ask.
- **Home-screen app vs Safari tab:** on iOS and iPadOS they have **separate storage**. Recordings made in the
  home-screen app aren't seen in a Safari tab, and the other way round. When the game isn't running from the
  home-screen icon, the Recordings screen says so: "You're in Safari. Recordings made here stay in Safari. To record for the
  home-screen game, open it from its icon."
- Recordings never touch the offline helper. `sw.js` only saves the files in the build's list when it installs, and
  never stores anything while the game runs.

## 7. Recording and processing

### Microphone (set by the test page results, section 10)

- Record: `navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: false, noiseSuppression: false,
  autoGainControl: false } })`, then a `MediaRecorder` on that stream. The format is **`audio/mp4`** (AAC,
  `mp4a.40.2`), saved with the extension **`.m4a`**. If `audio/mp4` isn't supported, the browser's own default is
  used and the file is named from its type.
- **Audio session (test C, the only way that kept the sound the same):** `navigator.audioSession.type` is set to
  `'play-and-record'` just before `getUserMedia`, and to `'playback'` in `releaseMic()`. It stays `'playback'` until
  the app is closed; on an iPhone this means the game's sounds also play with silent mode on, which is fine for the
  parent's recording session. Where `navigator.audioSession` is missing, recording still works without it.
  Without this step (tests A, B and D) the game's sounds came back **quieter** after a take.
- **`'playback'` from the start (playtest fix):** the game also sets `navigator.audioSession.type` to `'playback'`
  at page load and whenever a tap calls `ensureAudio()` (never while the microphone is open). Left at `'auto'`, the iPad treated the game's
  Web Audio as background sound, and the computer voice turned it down: a recording played straight after a
  computer-voice cheer was nearly inaudible. This also means the game's sounds play with silent mode on, on the
  iPhone too, from the start, and that opening the game pauses music playing from another app ("playback" doesn't
  mix with other apps' sound).
- The microphone stream is **not** connected to the game's audio context. **No level meter and no stopping on
  silence** (Q7): test D was quieter afterwards, and the meter was never tried together with the audio session.
  Recording stops with the Stop button or at 6 seconds, counted from when the recorder has started (after the
  microphone question is answered), not from the tap.
- **Letting go, always:** after every take, and on every early exit (Stop, the length limit, an error, the
  permission refused, leaving the screen, Done, the app going to the background, the gate's idle close),
  `recorder.stop()` if it's still running, `track.stop()` on every track, the stream and recorder are dropped,
  and the audio session is reset. One function, `releaseMic()`, does it, and every path calls it.

### Trimming silence (Q9)

The take is decoded with the game's audio context, then:

1. It's split into 20 ms windows and each window's loudness (RMS) is measured.
2. Background noise is the quietest 10% of windows. Speech is anything at least 10 dB above that, and above −50 dBFS.
3. Speech starts at the first run of **3 windows in a row** above the line, so the tap on the screen when Record is
   pressed (a short click) doesn't count. Speech ends at the last such run.
4. 0.08 s is kept before the speech and 0.15 s after, with 10 ms fades so there's no click.
5. No speech found: "I didn't hear anything", and nothing is saved.

### Evening out the volume (Q9)

- Every clip is set to the same speech loudness: the speech part's RMS is brought to **−18 dBFS**.
- The loudest peak is never allowed above −1 dBFS, so loud takes are turned down rather than distorted.
- The gain is capped at ×10 (+20 dB) so a very quiet take doesn't turn into hiss. A take that would need more gets
  "That was very quiet. Try again closer to the phone" (it's still saved, so the parent can choose).
- The original is kept unchanged. Only `trimStart`, `trimEnd` and `gain` are stored, and they're applied when the
  clip is decoded for play.
- The −18 target is a starting point. It is tuned by ear on the iPad (where the child hears it) against the pops and
  the computer voice before
  the milestone is done.

These are pure functions on sample arrays (`src/level.ts`), so the tests can feed them made-up signals.

## 8. The backup file (Q11, Q12)

**Save recordings to a file** makes one file and opens the device's share sheet (`navigator.share({ files })`). From
there the parent picks AirDrop (to the iPad), Save to Files, iCloud Drive or Mail. Where sharing a file isn't
supported, the file downloads instead.

**Format (recommended): a plain ZIP**, named `Bubble Pop recordings 2026-11-14.zip`:

```
recordings.json         what's inside (below)
prompt-B.m4a            the original recordings, named like files in audio/
cheer-B.m4a
...
README.txt              two sentences: what this file is, and that it loads in the game's Recordings screen
```

```json
{ "format": "bubble-pop-party-recordings", "version": 1, "saved": "2026-11-14T10:00:00Z",
  "clips": [ { "clip": "prompt:B", "file": "prompt-B.m4a", "type": "audio/mp4", "words": "Can you find the letter B?",
               "trimStart": 0.31, "trimEnd": 1.92, "gain": 2.4, "recordedAt": "…", "processing": 1 } ] }
```

- Entries are stored without compression (AAC doesn't compress), so writing it needs only a small ZIP writer
  (`src/bundle.ts`, about 150 lines, no library). Reading also accepts compressed entries (Safari's
  `DecompressionStream`), in case a computer re-zips the file.
- A parent can open the ZIP on a computer and get ordinary `.m4a` files named like `audio/` files. The closing
  record must give the right size and position of the list of files (the mic test page got this wrong at first).

**Load recordings from a file** opens the file picker. The game then:

1. Checks the file: it must have `recordings.json` with the right `format` and a `version` it knows, and be under
   50 MB, with each clip under 2 MB and at most 500 entries. Otherwise: "This isn't a Bubble Pop recordings file."
2. Checks each clip like a stored record (section 6). Unknown clip names, damaged entries and audio that won't decode
   are skipped and counted.
3. Shows a summary and asks (Q12): "This file has 32 recordings. 12 of them are already recorded on this device.
   **[Replace those 12]** **[Keep mine, add only the 20 new ones]** **[Cancel]**"
4. Saves them all in one storage transaction: either everything loads, or nothing changes.
5. Reports: "Loaded 32 recordings. 2 were skipped (damaged)."

## 9. Edge cases

| Situation | What happens |
| --- | --- |
| Parent refuses the microphone, or it was refused before | "The game needs the microphone to record. To allow it: Settings app, Apps, Safari, Microphone, then Allow." Nothing breaks. Record stays available, to try again. The mic is released |
| No microphone support (`getUserMedia` or `MediaRecorder` missing) | Record buttons hidden. "This browser can't record. You can still load a recordings file, or use the audio folder (AUDIO-GUIDE)." |
| iOS asks for the microphone every time the app is opened | **It does** (test page, iOS 27.2 on the iPhone: permission back to "prompt" after reopening). The README says so: "The first time you tap Record after opening the game, the iPhone asks to use the microphone. Tap Allow. This is normal." |
| Slow to answer the microphone question | Nothing is timed until recording starts (section 2c). If the question is still open after 60 seconds, the panel closes, the mic is released, and the old recording stays |
| Phone call, Siri or the app going to the background during a take | Take cancelled, mic released, old recording kept, "Recording stopped. Try again." |
| Storage full when saving (Q13) | Old take kept, nothing half-saved. "There's no room to save this recording. Save a backup file, then delete some recordings or free up space on this device." |
| Storage blocked or damaged | Section 6. The game itself always runs |
| A recording won't decode on this device (for example a file from another device) | Treated as damaged: falls back, and the row says so |
| The clip's words have changed since recording (Q14) | Not played. The row says "The words for this clip have changed. Please re-record." |
| Re-record fails partway | The old take stays |
| Tapping fast: Record twice, Play during Record, Delete during Play | Buttons are disabled while a take is recording or saving. Delete stops playback of that clip first |
| Leaving the Recordings screen open (Q5) | After 3 minutes with no taps, it closes to the game, as the gate does after 25 seconds. A take in progress is cancelled |
| Very long or very loud take | The length limit stops it. The peak cap turns loud takes down |
| Same clip in the backup file and on the device | Q12 |
| Opened in a Safari tab, not from the icon | Works, with the separate-storage note (section 6) |
| Old database version from a later milestone downgraded | Opening fails cleanly. Treated as blocked storage, game runs on defaults |

### Playtest fixes (2026-11-24)

| Found on the devices | Fix |
| --- | --- |
| Play tapped straight after opening: the first prompt was the computer voice (iPhone) or silent (iPad) | Recordings decode at start-up; Play waits for them with a "Loading…" bar (section 3) |
| A recorded cheer or "That's the letter …" ran straight into the prompt | `PROMPT_GAP_MS` pause before a prompt that follows another line (section 3) |
| Delete all, load the backup file, back to the game: no sound at all, not even the pops | iOS can leave the Web Audio context stuck after its file picker (or a call): "interrupted", or never waking. Opening the file picker marks it, and so does a tap that couldn't wake it within 0.8 s; the next tap closes it and makes a fresh one (decoded clips are kept). An "interrupted" context is replaced at the next tap |

## 10. Step 1: the microphone test page

A throwaway page, built and run **before** any of the Recordings screen.

**Which device:** steps 1 to 7 on the iPhone, where the parent records. Step 8 sends a recording from the iPhone and
plays it in Mic test on the iPad, with steps 1 and 7 also done there.

**Where:** `mictest/index.html` and `mictest/mictest.ts`, built into `dist/mictest/` like `perf/`. Published at
`https://sqlguyjps.github.io/bubble-pop-party/mictest/`. Not linked from the game, `noindex`, **not in the offline
file list**, and covered by the "no network calls" and "no leading `/`" checks. Getting it published needs Q1.

**From the home-screen icon:** the game's home-screen app has no address bar, so it can't open the test page. The test
page instead has its own "Add to Home Screen" setup (`apple-mobile-web-app-capable`, its own title "Mic test", and
the game's icon with an "M" so the two don't get mixed up). It runs in the same kind of home-screen app as the game.
A separate app can't be identical to the game's, so the Done-when list also tries recording in the real game.

**Steps on the page** (big buttons, one step at a time; answers are kept in the page's own `localStorage`, so closing
the app between steps loses nothing):

1. **Setup.** The page shows whether it's running from the home-screen icon, and the iPadOS/Safari version it can
   read. In home-screen mode the browser may not report it, so the page asks the parent to tap the version from
   Settings, General, About, from a short list (18.0 to 18.7, 26, Other).
2. **Before.** **Play test sounds**: the game's own pop and fanfare (Web Audio, same code), a short decoded audio clip
   through the same context, then a computer-voice line. The parent notes how loud they are.
3. **Record**, in three ways, each with the iPhone restarted-app clean (the page says "Close Mic test fully, swipe it
   away, and open it again" between them):
   - **A. Plain:** `getUserMedia({ audio: true })` and MediaRecorder.
   - **B. Voice processing off:** `echoCancellation`, `noiseSuppression` and `autoGainControl` all `false`.
   - **C. Audio session:** B, plus `navigator.audioSession.type = 'play-and-record'` while recording, then
     `'playback'` afterwards (skipped and noted if the iPhone doesn't have it).
   - **D. With a level meter:** B, plus the microphone connected to a separate audio context's analyser for a live
     meter (tells us whether a meter, and stopping on silence, are safe: Q7).
   Each one records about 4 seconds ("Say: Can you find the letter B?"), releases the mic, and plays the take back.
4. **After**, for each of A to D: **Play test sounds** again. The parent taps one answer for the game sounds and one
   for the computer voice: **Same as before**, **Quieter**, **From the earpiece (top)**, **No sound**.
5. **Prompt again?** "Close Mic test, open it again from the icon, and tap Record once." Answer: **It asked again** or
   **It didn't ask**.

**Measured by the page itself** (no tapping needed):

- Home-screen mode (`navigator.standalone` and `display-mode: standalone`); the full user-agent text.
- `MediaRecorder.isTypeSupported` for `audio/mp4`, `audio/mp4;codecs=mp4a.40.2`, `audio/aac`,
  `audio/webm;codecs=opus`, `audio/wav`; the `mimeType` actually used; the take's size in KB, length, and whether it
  decodes (sample rate, channels).
- The microphone track's settings (`getSettings()`: sample rate, channels, echo cancellation and so on).
- The game audio context's `sampleRate` and `state` before, during and after each take. A change from 48,000 to
  16,000 or 24,000 is the usual sign of the "call audio" switch.
- After release: how many microphone tracks are still `live` (must be 0), and whether the orange microphone dot at the top of the screen is gone
  (the parent answers Yes or No).
- `navigator.audioSession`: available or not, and its `type` before and after.
- Microphone permission state, if `navigator.permissions` reports it.
- **Extras (Q2):** an ArrayBuffer saved to IndexedDB and read back intact; `storage.persist()` and `persisted()`
  answers; `storage.estimate()`; `navigator.canShare({ files })` for a small `.zip`, with a **Share a test file**
  button and a **Load a test file** button (does the file the parent just saved come back?).

**Results** are shown on one screen in large text (at least 24 px, high contrast, fits one iPad screen in landscape,
no scrolling), with one line per finding and a green "OK" or orange "Check" against each. A screenshot or a photo of
the screen is enough. Example:

```
iPadOS 18.7 · home-screen app: yes · asked for mic again: no
Format: audio/mp4 (AAC) · 4.1 s · 34 KB · decodes: yes, 48000 Hz mono
A plain        sounds after: same / voice: same      rate 48000→48000   mic live after: 0   OK
B no-process   sounds after: same / voice: same      rate 48000→48000   mic live after: 0   OK
C audioSession sounds after: same / voice: same      play-and-record→playback          OK
D meter        sounds after: QUIETER / voice: same   rate 48000→24000                  Check
Storage: IndexedDB OK · persist: yes · share a .zip: yes · load back: yes
```

**What the results decide:** the recording format and file extension; which of A to D the game uses (the simplest one
that keeps "Same" for everything); whether the Recordings screen can have a level meter and stop on silence; whether
the README must warn about the mic prompt repeating. The answers are written into this spec (section 7) before the
screen is built.

### Results (2026-11-18, iPhone)

From the Results screen of Mic test on the **iPhone, iOS 27.2** (Safari 27.2), opened from its home-screen icon,
device and version confirmed against Settings:

| Finding | Result | Mark |
| --- | --- | --- |
| Format | `audio/mp4; codecs=mp4a.40.2`, 2.3 s, 58 KB, plays back. Can record: mp4, mp4 AAC, webm Opus | OK |
| A Plain | game sounds **quieter** after, voice same, mic dot gone, 48000 Hz throughout, echo cancelling on | Check |
| B Voice processing off | sounds **quieter**, voice same, dot gone, 48000 Hz | Check |
| C Audio session | sounds **same**, voice same, dot gone, 48000 Hz, session auto → play-and-record → playback | OK |
| D Level meter | sounds **quieter**, voice same, dot gone, 48000 Hz, meter heard | Check |
| Asks for the mic again after reopening | **Yes** (permission "prompt") | Check |
| Storage | IndexedDB ok, persist true, 41.2 GB free | OK |
| Share a .zip and load it back | yes, yes | OK |
| Send a recording (step 8) | yes | OK |
| Recording from the iPhone (2.6 s) played in Mic test on the iPhone | decodes, heard **too quiet** | Check |

The sample rate never changed, so the "quieter" effect doesn't show in the numbers; only the ear catches it, and
only the audio session step (C) avoided it. The computer voice was never affected.

**Decided from these results** (section 7): `audio/mp4` and `.m4a`; recording as test C; no level meter and no
stopping on silence; the README warns that the microphone prompt comes back each time the app is opened.

**Was open, now settled:**

- **Too quiet (measured, settled):** the take sent from the iPhone (`Mic test recording.zip`, 18 Nov 11:45, AAC,
  48000 Hz, **2 channels**, 2.7 s) was measured with the section 7 rules. Background noise −70 dBFS; speech found from
  0.42 to 1.96 s (the whole sentence, nothing cut off at the start); speech loudness **−34.8 dBFS**; loudest peak
  −21.1 dBFS. Reaching −18 dBFS needs **+16.8 dB (×6.9)**, inside the ×10 cap, and the peak then sits at −4.3 dBFS,
  under the −1 dBFS limit. Noise rises to about −53 dBFS, still quiet. So "too quiet" was the raw take, and
  levelling as planned fixes it, with about 3 dB to spare before the "very quiet" note. Takes are decoded and mixed
  to one channel before trimming and levelling.
- **The test page's .zip was slightly malformed:** its closing record gave the list of files as 12 bytes too long.
  The page's own reader didn't look at it, but standard zip tools call the file damaged. Fixed in the test page, with
  a check. The game's backup file (section 8) gets the same check.
- **Short takes (explained):** each take was meant to be 4 seconds but decoded to 2.3 and 2.6 seconds. The iPhone
  asks for the microphone each time the app opens fresh, and the test page's on-screen countdown started at the tap,
  while the parent was still answering that question. The recorder itself ran from when the microphone started, so
  the countdown reached 0 early and the parent tapped Stop then, cutting the take short. Nothing was lost by the
  iPhone. The game therefore counts the length limit only from when recording has
  started (section 2c), and the panel waits for the answer first.

### Results (2026-11-18, iPad)

From the Results screen of Mic test on the **iPad, iPadOS 18.7.9** (Safari 18.7.9, which describes itself as a Mac),
opened from its home-screen icon, device and version confirmed against Settings. Tests A to D and step 6 are for the
iPhone only and weren't run here.

| Finding | Result | Mark |
| --- | --- | --- |
| Can record | mp4, mp4 AAC, webm Opus | – |
| Storage | IndexedDB ok, persist true, 41.2 GB free | OK |
| Share a .zip and load it back | yes, yes | OK |
| The iPhone's recording (AAC, 2.7 s, sent by AirDrop) played in Mic test on the iPad | decodes, heard **clearly** | OK |

So the whole path works: an AAC recording from iOS 27.2 on the iPhone, moved in a .zip, decodes and plays on
iPadOS 18.7.9 through the game's sound code. It was heard clearly even before levelling (the iPad's speakers are
louder than the iPhone's); levelling still evens out all clips against each other and against the pops.

## 11. Layout

New modules (each under about 400 lines):

| Module | Holds |
| --- | --- |
| `src/clips.ts` | The clip list (section 5) |
| `src/store.ts` | IndexedDB: open, upgrade steps, read/check/write/delete clip records, persist |
| `src/mic.ts` | getUserMedia, MediaRecorder, the length limit, `releaseMic()` |
| `src/level.ts` | Trimming and levelling on sample arrays (pure) |
| `src/bundle.ts` | ZIP write and read, `recordings.json` check |
| `src/recscreen.ts` | The Recordings screen and recording panel (its styles in `src/recscreen.css`) |
| `src/backup.ts` | The screen's Backup section: save through the share sheet, load and ask (kept apart so `recscreen.ts` stays under 400 lines) |
| `tools/clips.mjs` | Loads `src/clips.ts` into Node for the tools and the checks |

Changed: `recordings.ts` (decides the source for each clip: in-app, then `audio/`, then voice), `sound.ts` (decoding
in-app clips with trim and gain), `speech.ts` (reads the clip list), `parent.ts` (the Recordings section and button),
`debug.ts` (new hooks), `index.html` (markup for the screen), `styles.css`, `tools/recordings.mjs`,
`tools/update-audio.mjs`, `tools/build.mjs` (the `mictest/` page). `precache.mjs` leaves out `mictest/` as it does
`perf/`.

## 12. New checks

Fakes added to `tests/harness.mjs`: an **in-memory IndexedDB** (with switches for missing, failing to open, never
answering, quota full, and damaged records), a **fake microphone** (`getUserMedia`, `MediaRecorder`, tracks that know
whether they're live, and a refusal switch), and a fake `decodeAudioData` that returns a chosen signal.

New areas `tests/recordings.mjs` (clip list, storage, playback order, levelling, microphone), `tests/recscreen.mjs` (the screen
and panel) and `tests/backup.mjs` (the backup file):

- **Clip list:** names are unique; every clip has `script`, `speech` and `when`; the `--script` output lists every
  clip for the chosen items; the build accepts an `audio/` file exactly when its name is in the list; the spoken
  sample is unchanged.
- **Playback order:** for every mix of in-app / `audio/` / none, the game picks the right source; a deleted, damaged,
  undecodable or changed-words (Q14) in-app clip falls back to `audio/`, then the voice.
- **Blocked storage:** with IndexedDB missing, failing, hanging or full, the game starts, plays a long simulated game
  with no errors, and the Recordings screen shows its message.
- **Damaged records** are ignored and reported on their row; a good record next to them still plays.
- **Length limit counted from the start of recording:** with the fake microphone answering the permission question
  late (several seconds after the tap), nothing is timed while it waits, and the take still runs the full limit.
  A question left open for 60 seconds closes the panel with the mic released.
- **Microphone always released:** after a finished take, Stop, the length limit, a refusal, an error, leaving the
  screen, Done, the app going to the background, and the idle close, there are 0 live tracks and no recording
  running. The audio session is back to how it was.
- **One line at a time:** nothing plays while recording; Play on one row stops another; Record stops playback; the
  game's `say()` never overlaps a preview.
- **Parent gate:** the Recordings screen and every Record, Delete and Load control exist only inside the settings
  overlay, and can't be opened unless the gate was passed.
- **Re-record and storage full:** a failed or full save leaves the old take in place.
- **Trimming and levelling:** made-up signals: silence, then a tone, then silence, is trimmed to within one window; a
  short click at the start is ignored; a quiet take is raised to the target; a loud take is turned down to the peak
  cap; a take of only noise is "didn't hear anything"; the gain never goes over the cap.
- **Backup:** save then load gives back identical records; the file's closing record matches its list of files, as
  other zip readers expect; a damaged ZIP, the wrong format, a too-new version, too
  big, unknown clip names and undecodable audio are handled as section 8 says; both merge choices; a failure halfway
  changes nothing.
- **Offline:** `mictest/` isn't in the offline list; the offline helper never stores anything while running, so in-app
  recordings can't end up in it.
- **No network:** the existing check also covers `mictest/`. Object URLs (`blob:`) for playback and download are
  allowed; nothing is sent anywhere.

Updated: `tests/screens.mjs` adds screenshots of the Recordings screen and the recording panel.

## 13. Docs

- **README:** a new "Recording in the game" section, with short numbered steps: add the game to the iPhone's home
  screen, open the gate, Settings, Open recordings, Record (and "the iPhone asks for the microphone each time you
  open the game: tap Allow"). Then moving them to the iPad (Save recordings to a file, AirDrop, Load recordings on the
  iPad), the backup steps (save to Files, load after reinstalling), the
  separate-storage note for Safari vs the icon, and what to do if the mic was refused. The parent-area section gains
  the Recordings line.
- **AUDIO-GUIDE:** start with "The easiest way: record in the game (README)". Keep the `audio/` folder steps for
  anyone who wants files published with the game, with the "files in `audio/` are public" warning kept. Fix the
  number wording ("That's the number 3."). Replace "wait for Milestone 6".
- **CLAUDE.md:** the layout list gains the new modules; "every new spoken line goes into the clip list" points to
  `src/clips.ts`.
- **ROADMAP:** mark Milestone 6 Done; move the answers to Q1 to Q17 into "Decisions made".
- No new spoken lines, so no new rows in AUDIO-GUIDE's clip table.

## 14. Order of work

Each step is its own commit, and all checks pass from step 3 on.

1. This spec, agreed.
2. **Microphone test page** (section 10), with this spec, in its own small pull request merged to `main` so it is
   published (Q1). You run it on the iPhone (steps 1 to 8) and the iPad (steps 1, 7 and 8) and send the results.
   The results go into sections 7 and 10. **The Recordings screen waits for this.** The rest of the milestone is one pull request afterwards.
3. Clip list: `src/clips.ts`; `speech.ts`, `recordings.mjs` and `update-audio.mjs` read it. Spoken sample identical.
4. Storage: `store.ts`, fake IndexedDB in the harness, blocked and damaged storage checks.
5. Playback order: in-app, then `audio/`, then voice, with stored clips put in by the tests.
6. Trimming and levelling (`level.ts`) with their checks.
7. Microphone (`mic.ts`) with the fake microphone and the release checks.
8. The Recordings screen and recording panel, inside the parent area, with their checks.
9. Backup and load (`bundle.ts`) with their checks.
10. Screenshots, docs.
11. Try it on the iPhone and the iPad (Done-when list). Tune the −18 dBFS target by ear. Delete the test page (Q3).

## 15. Done when

- [ ] `npm test` ends with `0 problems found`, on your computer and in GitHub Actions.
- [ ] The spoken-lines sample is unchanged (its words; the playtest fixes moved its timings: the pause before prompts).
- [ ] No file in `src/` is over about 400 lines.
- [x] The microphone test results are in this spec (iPhone and iPad: done), and the game uses what they showed.
- [x] On the iPhone, **from the home-screen icon**: record a few clips, including the first take after opening the
      app (the microphone question doesn't shorten it); the pops and the computer voice are **as loud as before and
      from the speakers**, also after several takes; the mic dot goes away after each take.
- [x] Save recordings to a file on the iPhone, AirDrop it to the iPad, load it in the game on the iPad (from its
      home-screen icon): the child hears the recordings in the game, at a comfortable loudness.
- [x] Recordings survive closing the app, restarting the device, and an update of the game, on both devices.
- [x] With Airplane Mode on: recording (iPhone), playing (iPad) and the game all work.
- [x] On the iPad, delete them all in the game, load the file again: they're back and play.
- [x] Clips at the same loudness as each other, and comfortable next to the pops (tuned by ear).
- [x] `git status` shows no recordings: nothing recorded on either device is in the repository.
- [ ] README, AUDIO-GUIDE, CLAUDE.md and ROADMAP are updated.

## 16. Risks

- **iOS "call audio" after using the microphone** (quieter, earpiece). This is the main risk, tested first. If no way
  of recording keeps the sound unchanged, we stop and decide together (for example: recording only in a Safari tab and
  moving clips with the backup file).
- **Safari can clear website storage.** Home-screen apps are treated better than Safari tabs, and `persist()` asks
  for more, but neither is a promise. The backup file is the safety net, and the screen says when storage isn't
  protected.
- **Memory:** decoded clips take about 0.4 MB each. With every letter and number chosen (110 clips) that is about
  40 MB. That's fine on the iPad's 3 GB, but it's why only the clips the current settings can play are decoded.
- **The test page is a separate home-screen app**, so it can differ slightly from the game's. The Done-when list
  re-checks the sound in the real game.

## 17. Decisions (answers to the questions)

Agreed 2026-11-14. All as recommended, except Q8.

| # | Question | Decision |
| --- | --- | --- |
| Q1 | Getting the test page onto the iPad | A small pull request now with only the test page and this spec, merged to `main`. The rest of the milestone is one pull request afterwards |
| Q2 | Extra checks on the test page | Yes: also IndexedDB, persist, share a file and load it back |
| Q3 | Keep or delete the test page | Delete it in the milestone's last step, once its results are in this spec |
| Q4 | Where the Recordings screen sits | A button at the bottom of Settings, same overlay, "Back to settings" |
| Q5 | Toddler safety | Delete asks for confirmation on the row. The Recordings screen closes to the game after 3 minutes with no taps. Settings unchanged |
| Q6 | What the count counts | The clips the current settings can play ("5 of 17"), plus "N recorded in all". Current items listed, with a button to show all 36 |
| Q7 | How recording stops | A Stop button and an automatic stop at 6 seconds. Stopping on silence and a level meter only if test D shows a meter is safe |
| Q8 | After a take | Save it and play it back once (a). **No "Record next" button** |
| Q9 | Trimming and levelling | Keep the original, store trim points and gain. Rules as in section 7, every clip at −18 dBFS speech loudness, tuned by ear |
| Q10 | Nothing heard / very quiet | Nothing heard: not saved. Very quiet: saved, with a note |
| Q11 | Backup file format | A plain ZIP with `recordings.json` and the originals named like `audio/` files. The README says copying them into `audio/` makes them public |
| Q12 | Loading over existing clips | Ask: Replace those / Keep mine, add only the new ones / Cancel. No "replace everything" |
| Q13 | Storage full | Keep the old take, save nothing, clear message. Show the space recordings use |
| Q14 | Words changed later | The old recording isn't played; the row asks for a re-record |
| Q15 | Delete all | Yes, at the bottom of the screen, with a confirmation that says to save a backup first |
| Q16 | New settings | None |
| Q17 | Recording from a Safari tab | Allowed, with the separate-storage note |
