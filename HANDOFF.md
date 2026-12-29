# HANDOFF — WOTG Teleprompter

## Studio-quality audio + 1080p (added Nov 21, 2026)

**Problem:** recordings had thin, quiet, mono sound. The app asked the browser for a
plain mic (`audio: true`), which turns on "phone call" processing (echo cancel, noise
gate, auto volume) and records mono at a low bitrate. Video was capped at 720p.

**Now (matches the OBS setup):**
- Mic opened with echo cancel / noise suppression / auto gain **off**, 48 kHz, stereo.
- Sound goes through a small Web Audio chain: Mic Boost (default +6 dB) → compressor
  → stereo output (a mono mic is copied to both left and right).
- Audio recorded at 192 kbps (`REC_AUDIO_BPS`).
- Camera asks for 1920×1080 at 30 fps; video bitrate 8 Mbps (`REC_VIDEO_BPS`) ≈ 3.6 GB/hour.
- New Settings: **Microphone** (pick Yeti etc., saved as `tp_mic`) and **Mic Boost**
  (Off / +3 / +6 / +9 / +12 dB, saved as `tp_mic_boost`).
- Service worker cache bumped to `wotg-tp-v7` so phones pick up the update.
- **Save folder (computer only, Chrome/Edge):** Settings → "Save videos to" → 📁 pick a
  folder (Mike uses `/Volumes/Wotg Drive Mike/Raw Videos`, same as OBS). The folder is
  remembered (IndexedDB `tp-fs`); Chrome may ask "Allow" once per session when Record is
  pressed. If no folder/permission, it falls back to the normal download to Downloads.
  Only used when "Send to server" is off. Not shown on iPhone (Safari can't do this).
  Cache bumped to `wotg-tp-v8`.
- **OBS-style sound chain (v10):** Noise Removal (RNNoise, same engine as OBS) → Mic Boost
  → compressor → limiter at -1 dB → stereo. RNNoise files are vendored in `vendor/noise/`
  (from npm `@sapphi-red/web-noise-suppressor` 0.4.1, MIT). Settings → **Noise Removal**
  On/Off (`tp_noise`). If RNNoise fails to load, recording continues without it.
- **v11:** Mouse click / Magic Mouse tap on the text = play/pause (mouse only; phone keeps
  double-tap). First Record on a computer with no save folder opens the folder picker once.
  Best launched as a bare app window via `/Volumes/Wotg Drive Mike/obs/Open Teleprompter.command`
  (`Chrome --app=...`, no tabs/address bar). Toolbar ⛶ button (v12): in a tab it reopens
  the app in a small pop-up window (no tabs); in its own window it toggles full screen.
- **v13 Voice follow (🎤 button / V key):** browser speech recognition (Chrome/Safari, needs
  internet) listens while you read; the script is split into word spans (`renderScriptWords`),
  the last ~6 heard words are matched (typo-tolerant) against the next ~80 script words
  (`locateSpoken`), and the text glides so the current word sits on the blue line. Read words
  dim. Play/pause (Space, mouse tap, clicker) pauses listening. Language: Settings →
  "Voice follow language" Auto/Filipino/English (`tp_voice_lang`).
- **v21 Scripts on the Ryzen (Nov 21, 2026):** server.js got `GET/PUT/DELETE /scripts[/<id>]`
  storing JSON + a readable .txt in `/home/mike/repos/teleprompter-scripts` on the Ryzen
  (`SCRIPTS_DIR`), deletes go to `.trash/`. The app syncs both ways on start, when the 📁 list
  opens, on save and on delete (newest `updated` wins; offline changes queued in localStorage
  `tp_scripts_unsynced` / `tp_scripts_deleted`). Uses the same access code as cloud recording
  but does NOT enable cloud recording. The Mac launcher passes the code as `#token=` and opens
  Chrome "Profile 38" (michael.marga@gmail.com). Why: on Nov 21 the Mac drive filled up and
  Chrome reset the app's local storage, wiping the only copy of the script "grow" (restored
  from the Word file). Ryzen reachable from the Mac via `ssh -J bosgame mike@192.168.100.92`.
- **v20 (after a full Mac drive broke a 20-min recording on Nov 21):**
  - Video is written LIVE into the chosen folder (`createWritable` on the Raw Videos file, on
    the Wotg drive) while recording; IndexedDB pieces are only a backup; if both fail the
    piece is kept in memory (`recMem`) and included at Stop.
  - Pieces are deleted as soon as the file is confirmed in the folder (`clearPieces`);
    old saved backups cleared after 1 day; Settings → 🧹 Clear stored recording pieces.
  - Warns before recording if no folder and < 3 GB free.
  - Mouse wheel / Magic Mouse swipe and mouse drag always move the text (also in voice
    follow); voice follow re-syncs to the blue line after a manual move.
  - Rescue recipe if a recording is stuck in Chrome: copy
    `~/Library/Application Support/Google/Chrome/Profile 38/IndexedDB/https_goteleprompter.netlify.app_0.indexeddb.blob`,
    sort blob files by hex name, `cat` the ones from that recording (first starts with `ftyp`),
    then `ffmpeg -i raw.mp4 -c copy out.mp4`.
- **v19:** speed goes below 0.5 — steps of 0.1 under 1, down to 0.1 (very slow).
- **v18:** the − / + speed buttons also set voice follow's roll-up speed
  (glide factor `0.02 + speed*0.025`, max 0.5 per frame).
- **v17:** stricter voice matching — the last word heard must equal the script word it lands
  on (fixes jumping from "lindol" to the 2nd "sakuna"); skipped/misheard words cost points;
  search window 40 words; jumps > 6 words ahead need 3 matches.
- **v16:** voice follow order = read → gray → move up. Words gray only after heard; the text
  moves only when the last word of a line is heard (next line then glides onto the blue line).
  Big forward jumps (>12 words) need 3 matching words (scripts repeat phrases).
- **v14:** while voice follow is on, nothing else moves the text: auto-scroll can't start,
  mouse wheel / Magic Mouse swipes and touch drags are ignored; clicker up/down jumps a
  line and re-syncs voice follow to that spot (`voiceNudge`).
- **v13 Reading line at the top:** default Guide 15% / Top Margin 15% (v15, lowered a bit), one-time migration
  (`tp_guide_top` = '2'); `placeGuide()` keeps the blue line just below the toolbar (or at the very
  top when the toolbar is hidden with H).
- **Recording protection (v9):**
  - Pieces saved every 4 s to the device's storage are now kept as a backup for 2 days
    after the file is saved/downloaded (`savedAt` on the session), instead of deleted.
  - If the app/computer crashes mid-recording, reopening shows "recording was rescued —
    tap here to save it" (asks folder permission on that tap, then saves).
  - Camera or mic unplugged → recording stops cleanly and saves what was recorded.
  - Closing/reloading the app while recording shows a "Leave site?" warning.

## Live-save recordings to the server (added Nov 14, 2026)

**Problem:** the app kept the whole video in the iPhone's memory until Stop. A 1-hour
recording (several GB) would crash Safari and the video would be lost.

**Now:** every 4 seconds the recorder produces a small piece of video. Each piece is
1. saved to the phone's storage (IndexedDB, not memory), then
2. uploaded to the Ryzen box. Once the server confirms it, the phone copy is deleted.
3. On Stop, the server joins all pieces into one MP4.

If Wi-Fi drops, pieces wait on the phone and upload when the connection is back —
even if the app was closed and reopened. Tested with a simulated Wi-Fi drop mid-recording.

Other changes in the same update:
- Records MP4 first (plays on iPhone/Windows/editors); the old code named every file `.webm`.
- Bitrate fixed at ~5 Mbps → about 2.3 GB per hour of video.
- Screen is kept awake while recording (screen lock would stop the recording on iPhone).
- The app no longer auto-reloads for updates during a recording or upload.
- Service worker no longer touches requests to other sites (cache version bumped to v6).
- Timer shows hours (1:02:15).
- Settings → "☁️ Save Recordings to Server": on/off, server address, access code,
  Test connection, 🎬 My recordings.

## Server (Ryzen box, `aistaff`)

| What | Where |
|---|---|
| Code (copy kept here in `server/server.js`) | `/srv/apps/teleprompter-recorder/server.js` |
| Settings + access code | `/srv/apps/teleprompter-recorder/.env` (`TP_TOKEN`, `REC_DIR`, `PORT=9470`) |
| Videos | `/home/mike/teleprompter-recordings/` (unfinished pieces in `.incoming/`) |
| Service | `systemctl --user status teleprompter-recorder` |
| Tunnel | `systemctl --user status cloudflared-teleprompter-recorder` — config `~/.cloudflared/teleprompter-recorder.yml`, tunnel id `70b2eb69-3061-4705-9eba-aa01688d3f02` |
| Public address | https://teleprompter.marga.biz |
| Recordings page | `https://teleprompter.marga.biz/?token=<access code>` |

Endpoints: `PUT /chunk?id&seq`, `GET /status?id`, `POST /finish?id&total&ext&name`,
`GET /recordings`, `GET /recordings/<file>`, `GET /health`. All except `/health` need the
access code in header `X-TP-Token` (or `?token=`).

To update the server: copy `server/server.js` to the Ryzen path above, then
`systemctl --user restart teleprompter-recorder`.

## Known limits / to-do
- Videos are on the Ryzen's main (system) drive for now (681 GB free on Nov 14). Move
  `REC_DIR` to the Wotg Sept02 drive or the Synology once that's mounted.
- Not part of the Bosgame continuity mirror — if the Ryzen is down, recordings fall back
  to waiting on the phone until it's back.
- iPhone: the app must stay open on screen while recording (iOS stops the camera in the background).
- Stray DNS record `rec.aistaff.click.marga.biz` was created by mistake — delete it in Cloudflare.

## 2026-11-29 — Recordings out of sync after jumping ahead (fixed on the Mac)
- Cause: Chrome's MediaRecorder writes fragmented MP4 (moof chunks, no index). Timestamps are fine (checked), but players
  cannot seek into it accurately, so after skipping ahead sound and picture look out of sync.
- Fix: `/Volumes/Wotg Drive Mike/obs/fix_recordings.py`, run every 2 min by launchd (`~/Library/LaunchAgents/com.wotg.fix-recordings.plist`).
  Finished fragmented MP4s in Raw Videos (unchanged 3 min, not open) are remuxed with `ffmpeg -c copy -movflags +faststart`
  (no quality loss), checked, and the original kept in `Raw Videos/_originals/`. Log: `Raw Videos/_originals/fix_recordings.log`.

## 2026-11-29 — Phone as remote (read on iPhone, record on the Mac)
Mike reads the script on the iPhone; pressing ⏺ there makes the **Mac** record with the C922 webcam + Yeti mic and save to Raw Videos (the Mac's normal save folder).

How to use (Settings → 📡 Phone as Remote):
1. Mac (Chrome, the teleprompter window): tap **🖥️ Make this Mac the recorder**. This click turns on the camera and confirms the save folder + mic so later starts need no clicks.
2. iPhone: tap **📱 Control the Mac** (finds the Mac's room through the server using the access code). A link `#remote=<room>` also works.
3. ⏺ / ⏹ on the phone (or the Bluetooth clicker's record key) start/stop the Mac. The phone shows REC + the Mac's timer, and the Mac's messages (e.g. "💾 Saved to Raw Videos") pop up on the phone. Top-left badge shows the link state.
- The phone does NOT record itself while in remote mode. "✖ Turn off remote" goes back to normal.
- After the Mac page reloads, tap the Mac button again (browser needs a click for camera/folder). The phone reconnects by itself.

Server (`server/server.js` = `/srv/apps/teleprompter-recorder/server.js`): new relay, rooms kept in memory (closed after 12 h idle, gone if the service restarts):
- `POST /remote/open` (token) → `{room}`; `GET /remote/latest` (token) → newest room whose Mac polled in the last 60 s
- `POST /remote/<room>/send` `{from,type,data}`; `GET /remote/<room>/poll?since=n&for=mac|phone` (long-poll 25 s). Room id is a 28-char random secret, so these two need no token.
- Messages: phone→mac `start`, `stop`, `hello`, `ping`; mac→phone `status {rec,start,cam,now}` (every 15 s and on every change), `note {text,kind}` (copy of the Mac's status pill).
Client code: `PHONE AS REMOTE` section in index.html; `var remote` state at the top of the first script. Tested end-to-end in two headless Chrome windows (start, timer, stop, file saved). SW cache v22.

## 2026-12-06 — Camera choice (Sony ZV-E10 over USB)
Settings → **Camera** lists every camera the browser sees (e.g. "ZV-E10", "C922"). The choice is saved per browser (`tp_cam`) and used by `startCamera()`; if that camera is unplugged it falls back to the default. Picking a new camera while the camera is on switches right away. SW cache v23.

## 2026-12-06 — 6-digit pairing code (phone needs no access code)
When the Mac taps "🖥️ Make this Mac the recorder", the server returns a 6-digit code (shown big in Settings and in the top-left badge). On the phone, "📱 Control the Mac" first tries the access code (if saved); otherwise it asks for the 6-digit code. Server: `GET /remote/pair/<code>` → `{room}` (no token; 30 wrong tries per minute max; code lives as long as the room). SW cache v24.

## 2026-12-06 — Phone shows the Mac's script + voice follow on record
- When the phone pairs (and whenever the Mac opens/edits a script), the Mac sends the open script (`script {id,title,text,updated}`); the phone saves it in its own list and shows it. Server send limit raised to 2 MB for long scripts.
- Pressing ⏺ on the phone also turns on 🎤 Voice follow on the phone (its mic only listens for scrolling; the Mac's Yeti records). ⏹ turns voice follow off. SW cache v25.

## 2026-12-06 — Mirror modes + landscape
- 🪞 button now cycles: off → ↔ left-right → ↕ upside-down → ⤧ both (= turned 180°) → off. Also in Settings → "Mirror (teleprompter glass)". Saved as `tp_mirror_mode`.
- Upside-down flips `#stage` (new wrapper around the text + blue line). Voice follow reads positions through `vRect()`, which undoes the flip, so following works the same in every mode (tested: same line found in all 4 modes, portrait and landscape).
- `manifest.json` orientation `portrait-primary` → `any` so the installed app can turn sideways. SW cache v26.

## 2026-12-06 — Camera button on the phone remote
In phone-remote mode the 📷 button no longer asks for the phone camera (the Mac records); it shows a note instead. Outside remote mode, after "Don't Allow" the app shows a note (no pop-up alert) and asks "Ask again?" before requesting the camera again. SW cache v27.

## 2026-12-06 — 🎯 Framing check
When the camera is on, a 🎯 button appears next to 📷. It hides the script, shows the WHOLE camera picture (object-fit contain, the full recorded frame) at full brightness, with yellow center lines and faint rule-of-thirds lines placed exactly over the picture (`fitFrameGuide`). Tap 🎯 again to go back. SW cache v28.

## 2026-12-06 — Voice follow runs on the Mac and drives the phone
iPhone Safari's speech recognition does not support Filipino (fil-PH), so voice follow on the phone did nothing for Taglish scripts.
- Now in phone-remote mode the **Mac** listens (Chrome supports Filipino) and sends `pos {idx}` (word index, max ~6/s) to the phone; the phone calls `voiceMoveTo(idx)` so its text moves the same way.
- ⏺ from the phone: Mac starts recording AND voice follow; ⏹ stops both. The phone's 🎤 button sends `voice` → toggles voice follow on the Mac; the Mac's `status` now has `voice`, which lights the phone's 🎤.
- New message when a device can't listen in the script language (`language-not-supported`). SW cache v29.

## 2026-12-06 — Screen never sleeps + phone reconnects by itself
- Settings → "Keep screen on (no sleep)" (default ON, `tp_awake`). Uses Screen Wake Lock; if the phone refuses it (older iOS / in-app browsers) it plays a tiny invisible looping video (NoSleep trick). Taken again when the app comes back to the front and on any tap/key. `releaseWakeLock()` no longer lets the screen sleep after a recording while this is on.
- Bug fix: `remoteUI(); remoteResume();` had landed inside `testCloud()` instead of `init()`, so the phone did not reconnect to the Mac by itself after reopening. Moved into `init()`. SW cache v30.

## 2026-12-06 — Retakes + 🔖 bookmarks
- **Going back no longer breaks voice follow.** Any hand move (⏪/⏩, swipe, drag, wheel, ⏮, 🔖) re-aims voice follow at the word on the blue line (`manualMoved()`); on the phone remote it also sends `seek {idx}` so the Mac listens from there (Mac → `jumpToWord`).
- **Retake by voice:** `locateSpoken` now looks up to ~400 words back, but only jumps back when ~5 words in a row match (so common words don't pull it back by mistake).
- **🔖 Bookmark** (per script, `tp_bm_<scriptId>`): saved when you stop recording, pause/stop voice follow, close/reload the app, press ⏮, or go back more than a few words. Opening the script continues at the bookmark. 🔖 button (bottom bar) jumps back to it; if none yet, it sets one where you are.
- Phone remote: ▶/⏸ on the phone = Mac listening on/off. SW cache v31.

## 2026-12-06 — Swipe forward/back always wins
Problem: after swiping forward on the phone, the text got pulled back — the Mac's speech listener still held the words said before the move (and kept sending the old spot), and the glide animation fought the finger.
- Touch cancels any glide; phone ignores the Mac's `pos` for 1.5 s after any hand move (`lastManualAt`).
- After a hand move/seek, the listening device restarts speech recognition fresh (`voiceFreshStart()`: abort → auto-restart, results ignored for 0.5 s) so old words can't pull it back. SW cache v32.

## 2026-12-06 — Fix: text jumped ~4,000 words ahead mid-recording (phone remote)
Seen in "Trust God's Word" clip 4 (03:10): mid-sentence the text jumped from Point 1 to late Point 3; Mike read on, so the middle was never recorded. Cause: the Mac listened from its own (old/bookmarked) spot instead of where the phone was, and the phone followed the Mac's far jump.
- The PHONE is now the master of the position: it sends `seek` (word on its blue line) before ⏺ start, before turning the Mac's listening on, and after (re)connecting / receiving the script. The Mac no longer pushes its own spot after sending the script.
- The phone ignores any `pos` more than 150 words ahead or 450 words back of where it is (normal reading never does that) and re-sends its own spot to the Mac.
- After receiving a new script the phone resumes ITS bookmark for that script. Tested: Mac stale at word 1400, phone at 200 → both at 200 after pairing; a fake far jump to 1300 is ignored and the Mac is pulled back. SW cache v33.

## 2026-12-06 — Recording can no longer fail silently
Lesson from "Trust God's Word": Mike read Point 2 (02:24–03:10) but no file was ever written — the phone looked fine while the Mac was not recording.
- **Big REC banner** (top centre, `#recBanner`): phone remote shows "● REC on Mac 12:34 · 245 MB" from the Mac's status (now every 10 s, with `bytes` saved and `chunkAgo`); local mode shows its own time + MB.
- **Alarms** (red blinking banner + vibration + one alert per 15 s, `recAlarm()`): Mac did not confirm recording within 8 s of ⏺; no Mac status for 40 s while recording; Mac's saved size not growing for 2 statuses; local recording with no new video piece for 20 s; camera/mic track ended during recording; MediaRecorder error; local ⏺ with no camera.
- **Lost link blocks ⏺**: if the phone's room disappears it does NOT fall back to recording nothing — it shows "NOT connected to the Mac — NOT recording" and ⏺ opens Settings (state `tp_remote_lost`; cleared by reconnecting or "Turn off remote").
- **Server**: rooms saved to `rooms.json` (survive restarts; message numbers jump +100000 after a restart so no message is missed) and the Mac gets its SAME room + code back after a reload (`POST /remote/open {room}`, Mac keeps `tp_mac_room`). Every start/stop/status/note is logged to `remote-log.jsonl` next to server.js (for checking what happened).
- Tested headless: normal REC banner; stop after a server restart; Mac that can't start → alarm in 8 s; Mac reload keeps room+code; room gone → lost banner and ⏺ blocked. SW cache v34.

## v35 — Text stops when nothing is recording (Dec 13, 2026)
- **Guard:** if the text is moving (▶ scroll, voice follow, or the Mac's voice follow on the phone remote)
  and the recording is not running/saving for 4 s (9 s while recording is starting), the text is stopped,
  a red banner shows, the phone beeps 3× and a pop-up explains. Covers: never pressed ⏺, Mac didn't start,
  Mac stopped by itself, lost contact with the Mac (12 s), no video saved for 15 s (stuck).
- Every `recAlarm()` now also stops the text (`haltPrompter()`). On the phone remote it sends `halt` to the
  Mac (Mac turns voice follow off); older Mac pages get the old `voice` toggle as a fallback. While stopped
  for this reason the phone ignores the Mac's `pos` moves.
- Mac in recorder mode no longer shows pop-ups (they freeze the page); it sends `alarm` to the phone instead.
- Faster checks: phone pings every 4 s (Mac replies with status), Mac sends status every 5 s; "stuck" uses the
  Mac's `chunkAgo` (seconds since the last saved 4-s piece).
- Settings → "Stop the text if not recording" (on by default, `tp_rec_guard`; turn off only to rehearse).
- iPhone/iPad: reading line + first line of text sit 7% lower (`IOS_GUIDE_DROP`) so the top edge doesn't crop them.
- Cache `wotg-tp-v35`.

## v36 — Many bookmarks per script (Dec 13, 2026)
- 🔖 **press and hold** (550 ms) = save the word on the blue line as a bookmark (`tp_bms_<scriptId>`, up to 40;
  saving near an existing one replaces it). 🔖 **tap** = list (`#bmPanel`): "＋ Bookmark this spot", your
  bookmarks in script order (first words + % into the script, ✕ to delete), and "↩ Where you were" (the old
  automatic bookmark `tp_bm_<id>`, still saved on stop/pause/close/going back). Tap a row to jump; the spot you
  left becomes "Where you were". On the phone remote the jump is sent to the Mac (`seek`).
- Bookmarks are word positions: editing the text of a script shifts them.
- Cache `wotg-tp-v36`.

## v37 — Clean screen on iPhone (Dec 13, 2026)
- iPhone/iPad (`IS_IOS`): top toolbar AND bottom bar slide away 3 s after the last tap (`cleanArm`/`barsShow`);
  any tap brings them back. They stay while Settings, the script editor or the 🔖 list is open. 👁 hides them at once.
  Settings → "Hide buttons by themselves (iPhone)" (`tp_clean`, on by default). Why: in the glass rig (↕ flip) the
  bottom bar lands at the top of the reflection, right over the reading line.
- On iPhone the reading line no longer moves when the bars show/hide (bars float over the text).
- ⛶ on iPhone: explains Add to Home Screen (Chrome: Share at the top; Safari: Share at the bottom) — the Home Screen
  app opens with no browser bars. Note: the Home Screen app has its own storage (enter the access code + pair again).
- Status bar style `black` (page starts below the status bar in the Home Screen app). Cache `wotg-tp-v37`.
- Lesson: an apostrophe inside a single-quoted alert string broke the whole page — always run the syntax check
  (`node --check` on the extracted <script> blocks) AFTER the last edit.

## v38 — Small recording signs (Dec 13, 2026)
- While all is well: only a small blinking red dot (top-right, `#recIndicator`, timer text hidden) and a small
  "🖥️ Mac recording" tag next to it that blinks green (`.remote-pill.rec`). The big centered "● REC … MB" banner
  is gone in the OK state — `#recBanner` now shows ONLY for problems (red, blinking). Cache `wotg-tp-v38`.

## v39 — Sound delay for lip sync (Dec 13, 2026)
- The Sony ZV-E10 over USB delivers the picture later than the Yeti delivers the sound, so the voice comes before
  the lips. Settings → "Sound delay (lip sync)" (`tp_av_delay`, 0–600 ms, default Off) adds a Web Audio DelayNode
  after the limiter in `openRecordingAudio()`. Must be set on the computer that records (the Mac in phone-remote mode).
- To measure: record a clap in front of the camera, then compare the audio spike time with the frame where the hands
  meet (ffmpeg audio envelope vs frames). An existing file can be fixed with
  `ffmpeg -i in.mp4 -itsoffset 0.<ms> -i in.mp4 -map 0:v -map 1:a -c copy out.mp4`. Cache `wotg-tp-v39`.

## v40 — Clear record button + permanent pairing (Dec 13, 2026)
- ⏺ button is now drawn with CSS: white CIRCLE = not recording, white SQUARE (pulsing red) = recording, tap to stop
  (emoji ⏺/⏹ looked alike on iPhone). State = `.recording` class only; no textContent.
- Server (Ryzen `/srv/apps/teleprompter-recorder/server.js`, backup `server.js.bak-20261213`, user service
  `systemctl --user restart teleprompter-recorder`): pairing codes never expire; the Mac reopening its saved room
  keeps the SAME 6-digit code (Mike's: 342355); a Mac room is kept 90 days idle (other rooms 12 h).
- Mac: after a reload, recorder mode turns itself back on (`remoteStartMac(true)` from `remoteResume`) — same room,
  same code, camera/mic without a click. If Chrome no longer allows the Raw Videos folder, the first click anywhere
  on the Mac page asks for it (pick "Allow on every visit" so it never asks again).
- Phone: if the Mac's room is closed (404) the phone keeps the pairing and waits ("Waiting for the Mac…"), retrying
  every 5 s, instead of dropping the link and asking for the code. Cache `wotg-tp-v40`.

## v41 — False "stuck", phantom record, blank picture (Dec 13, 2026)
- **False "Mac recording is STUCK":** the `bytesSame` counter fired because the phone gets 3–5 status messages per
  4–6 s piece. Removed; "stuck" now = Mac's `chunkAgo` + age of the status > 15 s only (server log proved pieces kept coming).
- **Recording started without pressing ⏺ (phone sent `start` at 12:27:29 and 12:28:03):** on iPhone the hidden bars
  slide back on the first tap, so a double-tap on the text near the bottom hit ⏺. Now clicks on the toolbar/bottom bar
  within 700 ms of the bars reappearing are swallowed. Also: both sides ignore command messages (start/stop/voice/seek/
  halt/alarm) older than 10 s by server time, so nothing old is ever replayed after a reconnect.
- **Picture went blank at 1:52 in "2026-12-13 12-28 Who God is.mp4" (sound continued to 3:28):** macOS log shows Chrome's
  page stopped the ZV-E10 capture at 12:30:51 (AVCaptureSession stopRunning + new camera permission requests) — i.e.
  the page called stopCamera/startCamera mid-recording (📷 button, "C" key or camera menu). `startCamera` stops the old
  tracks, but MediaRecorder still uses them → video ends. Now stopCamera/toggleCamera/startCamera refuse while recording.
  "Make this Mac the recorder" while recording only reconnects (no camera/mic changes).
- **Frozen/missing picture alarm:** `picFrozen()` — last 2 saved pieces < 250 KB (normal ≈ 5–7 MB per piece) after
  15 s → alarm + text stops (Mac sends `alarm` to the phone).
- ZV-E10 over USB delivers 1280×720 MJPEG to Chrome (not 1080p). Cache `wotg-tp-v41`.

## v42 — Camera can't silently die before recording (Dec 13, 2026)
- "2026-12-13 12-41 Who God is.mp4" had NO video at all. macOS log: the ZV-E10 stream started 12:36:14 and Chrome
  stopped it at 12:41:02 — 33 s BEFORE record was pressed (12:41:35). `startCamera()` stopped the old tracks first and
  then asked again; the Sony is "opened for exclusive access" and needs a moment, so the new request failed, leaving
  `cameraStream` = a dead stream. `startRecording` only checked `cameraStream` existed → recorded sound only.
- Fixes: `cameraLive()` (a live video track); `startCamera` keeps an already-live same camera (no restart), otherwise
  stops → waits 400 ms → `camGet()` retries 5× (800 ms apart); busy ≠ denied (only NotAllowedError sets `cameraDenied`);
  warns (and tells the phone) when the chosen Sony isn't available and another camera is used; `startRecording` refuses
  without a live picture; camera watchdog every 4 s on the recording computer turns a dead camera back on while NOT
  recording. Chrome site permissions (Profile 38) are already permanent for camera, mic and the Raw Videos folder.
- Cache `wotg-tp-v42`.

## v43 — Lip sync measured: 100 ms (Dec 13, 2026)
- Clap test "2026-12-13 12-50 Who God is.mp4": clap sound at 17.13 s; hands meet between frames 17.19 and 17.23 s
  (~17.21 s) → the Sony ZV-E10 picture is ~80–100 ms behind the Yeti sound. `SONY_AV_DELAY = 100`.
- Sound delay setting now defaults to **Auto**: 100 ms when the recording camera's label matches /ZV-E10|Sony/, else 0.
  Choosing a value in Settings overrides it (`tp_av_delay`); "Auto" removes the override.
- To re-measure: clap once on camera; audio onset = sharpest high-frequency jump; hands-meet frame from a
  `select='between(t,A,B)'` + `drawtext=%{pts}` + `tile` contact sheet. Cache `wotg-tp-v43`.

## v44 — Lip sync is variable → Auto 60 ms (Dec 13, 2026)
- Second clap test "2026-12-13 12-54 Who God is.mp4" (recorded with NO delay): clap 9.42 s, hands meet 9.39–9.43 s →
  in sync. First test (12-50): sound 60–100 ms early. So the Sony's USB delay varies per session (0–100 ms).
- Viewers notice sound >~45 ms EARLY but not up to ~100+ ms LATE, so `SONY_AV_DELAY = 60` keeps both cases invisible.
  Re-test with a clap if a recording ever looks off. Cache `wotg-tp-v44`.

## v45 — Missing access code (Dec 27, 2026)
- Mike opened the app in a normal Chrome tab of a different Chrome profile (not the launcher's Profile 38 app window),
  which never got `tp_rec_token` → "Make this Mac the recorder" hit a dead-end alert. Now it asks for the code once
  (prompt) and saves it; the auto-resume stays silent. Best way to open on the Mac remains
  `/Volumes/Wotg Drive Mike/obs/Open Teleprompter.command` (Profile 38 + `#token=`). Cache `wotg-tp-v45`.
- Dec 27: Profile 38's local storage had lost `tp_rec_token`, `tp_remote` and `tp_mac_room` (cause unknown; drive not
  full). Reopened via the launcher command (Profile 38 + `#token=`) → v45. Server (`server.js.bak-20261227`): `/remote/open`
  with no room now reuses the most recent paired room (with a code), so a Mac that lost its saved room gets the SAME
  room + code (342355) back and the phone keeps working.

## v46 — Jump to Intro / Point 1 / 2 / 3 (Dec 27, 2026)
- 🔖 tap → "Go to": buttons **Intro, Point 1, Point 2, Point 3** (Mike asked for just these). `findSections()` runs in
  `renderScriptWords`: Intro = word 0; a point = a line starting "N. " / "N) " (first time each number appears), e.g.
  "3. LIVE OUT THE PURPOSE OF YOUR SALVATION". Word index counted with `normWord` exactly like `scriptWords`.
  Tested on "Understanding The Gift of Salvation": Point 3 lands on "3. LIVE OUT THE PURPOSE…".
- Voice follow guard: `locateSpoken` never searches before `max(voiceFloor, sectionStartOf(voiceIdx))` — it can't be
  pulled back into an earlier point by a repeated phrase. `voiceFloor` = spot you tapped (bmJump) or the phone's `seek`
  (Mac side); scrolling back by hand lowers it. Navigation itself is tap-only, no voice. Cache `wotg-tp-v46`.

## v47 — Bookmark on the Mac → phone jumps there (Dec 27, 2026)
- In recorder mode, bookmarking on the Mac (hold 🔖 / ＋ Bookmark this spot) or tapping Intro/Point/bookmark in the
  Mac's 🔖 list sends `goto {idx}` to the phone. The phone jumps there (explicit — unlike far `pos` updates, which it
  ignores), sets `voiceFloor`, saves it as a bookmark too, and shows "The Mac moved you to: …". `goto` older than 10 s is
  ignored like other commands. Tested with the real "Gift of Salvation" script: phone lands on the exact word.
  Cache `wotg-tp-v47`.

## v48 — Nothing saved on the Mac (Dec 29, 2026)
- While the live write to the chosen folder (Raw Videos on the Wotg drive) works, pieces are NO LONGER copied into
  IndexedDB on the Mac (Chrome profile on the internal drive). IndexedDB is now only an emergency copy if the drive write
  fails mid-recording (alarm: "Saving to the external drive FAILED…") or for cloud upload.
- On a computer, a recording that can't open the folder for live writing is refused (alarm "NOT RECORDING — cannot save to
  the external drive") instead of falling back to the Mac/Downloads. Cache `wotg-tp-v48`.

## v49 — Phone network blips ≠ "lost the Mac" (Dec 29, 2026)
- During a 20-min recording the phone got "Lost contact with the Mac" at 13:13:35 although the Mac kept saving pieces
  every ~5 s (server log) — the phone's own connection paused >12 s. The blocking alert() then froze the phone page
  (no pings/polls), making it worse. Now: stale 12–45 s = orange "Reconnecting to the Mac… (the Mac keeps recording on
  its own)", no text stop; alarm + text stop only after 45 s. No alert() pop-ups while recording (banner shows the full
  message instead, wraps). Cache `wotg-tp-v49`.
