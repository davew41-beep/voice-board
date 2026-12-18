# Changelog

## 1.5.7 — 18 December 2026

**New auto help: the board tells you what to do**

- If START fails, or a device change stops the board, a box opens with the
  Windows error code, plain words and the fix steps. The status line says
  `STOPPED` and why. The box has `COPY` and `SAVE NOTE`, and
  `OPEN MICROPHONE SETTINGS` for access denied. All fixes live in one text
  file inside the program. No internet is needed.
- `HELP > SUPPORT` has a `TYPE HERE` box. Type `888` and the list shows the
  `0x8889` fixes at once. Type the full code (`0x80070005`) and that fix
  shows. Type words like `echo`, `no sound` or `access denied` and it jumps
  to that fix. Press Ctrl+V with a screenshot and the board reads the error
  code in the picture and jumps to that fix. `CLEAR` shows all fixes again.
- The board knows if it runs on Windows 10 or Windows 11 and shows only that
  version's steps and settings paths.
- Plug or unplug a device while the board is running: the device lists follow
  the PC. A new mic appears by itself, with no popup and no auto-switch. Pull
  the mic out and the board keeps running, the meters fall to zero, and the
  status line names the mic. Plug the same mic back in and the board opens it
  by itself and says `MIC BACK`. `MONITOR` and `LIVE ROUTE` get their own
  messages. A refused device opens the fix box; if it is unplugged, the board
  goes back to the last mic that worked. If nothing can play, the board stops
  and says why, with the fix steps. Sleep and wake re-check the devices.
- `HELP` has `HOW TO HOOK IT UP (PDF)` and `SUPPORT`. The old
  `CHECK FOR UPDATES` item is gone; the `UPDATE` button does that job.
- The hook-up guide is a PDF inside the program and beside the manual.
- A two-channel microphone now gets the voice chain on both channels when
  both channels carry the same voice.
- No temp log files. Old temp files, old guide copies and old test folders
  are removed.
- `AUTO START`, the `UPDATE` button, the presets, BBE, POLISH and PROCESS are
  not changed. The loudness and every preset sound the same as in 1.5.6.

## 1.5.6 — 17 December 2026

**Merry Christmas and happy holidays**

- Thank you for using VOICE BOARD. This board is free. The work is not.
  Time and tokens and coffee are not free. If the board helps you on the
  air, a donation is much appreciated. The PLEASE DONATE box on the first
  screen shows where to send it.
- New holiday splash picture. The program icon and the shortcuts are
  unchanged.

**Audio**

- ECHOLINK keeps its +5.5 dB preset trim. Nothing was lowered.
- The output ceiling now runs again after the `5K LIMITER`, so the 5K filter
  can no longer push peaks over the top. 0 clips at 0 dBFS input. The BBE
  sound and the loudness stay the same. The other six factory presets are
  unchanged.
- Page-one BBE: low-band VCA from US patent 5,736,897, Fig. 5. 2:1, up to
  5 dB. The voice stays as loud as before.
- Page-one BBE: high-band S servo from US patent 4,638,258, Fig. 9.
  `PROCESS` is the lift into the servo. `POLISH` is gone from page 1.
- `PRE-GAIN` is 0 to +10 dB. New `POST-GAIN` on page 2, 0 to +10 dB, voice
  only. Both are locked while `ORIGINAL BBE SOUND` is ticked.
- `SMOOTH` preset added, the seventh factory preset.
- Simple steps for turning hot audio down, in README and the manual.

**All tabs**

- Every slider and tick box on all seven tabs marks the preset `CHANGED *`,
  lights `UPDATE PRESET` in red, and adds the move to `HISTORY`. `RESET`
  buttons and the `NOISE GATE` buttons count too.
- Every tick box has its own screen reader name.
- Auto save on close: every control is kept in `presets\last_state.json`
  beside the program and comes back on the next start.
- Opens with the last preset, `Route to VB-Cable` ticked, `AUTO START`
  button, and the four devices remembered.
- `HISTORY` and `RECALL` for the last 20 moves on any tab.

## 1.5.5 — 17 December 2026

**Auto save on close**

- Every control is saved when the board closes, and put back on the next
  start exactly as it was left. `UPDATE PRESET` and `CREATE NEW` still save
  a preset.
- It covers the `5K LIMITER` tick, every slider and tick on all seven pages,
  and the sound-file row: the `LIMIT` tick, the `LEVEL` slider and
  `INTO SEND`.
- The settings are kept in `presets\last_state.json`, in the program's own
  folder beside the saved presets. Nothing is kept in a temp folder. If the
  folder is read-only, the presets folder falls back to
  `%APPDATA%\VOICE BOARD\presets`.
- The preset name stays in the box. The line reads `CHANGED *` when the board
  differs from the saved preset.
- Closing the board no longer asks about saving changes. Picking another
  preset while the board has changes still asks first.
- The BBE 362 sound, the tone chain and the factory presets are not changed.

## 1.5.4 — 17 December 2026

**Opens ready to go**

- The board opens with the preset you used last. The name is kept in
  `%APPDATA%\VOICE BOARD\last_preset.txt`. If that preset is gone, it opens
  as before: the DJI preset for a DJI microphone, otherwise the first preset.
- `Route to VB-Cable` is ticked every time the board opens. You can still
  clear it during a session.

**Auto start**

- New button `AUTO START` next to `START`. Click it once: it turns gold and
  reads `AUTO START ON`, and the line under it says `RESTART PROGRAM TO TAKE
  EFFECT`.
- Next time the board opens it loads your last preset, your remembered
  devices and Route to VB-Cable, then starts by itself, the same as clicking
  `START`.
- `Record to WAV` does not start by itself, because it needs a file name.
- If the mic or the output is missing, no error box opens. The status line
  says so and the board waits for a click on `START`.
- The tick is kept in `%APPDATA%\DWTools\VoiceBoard\autostart.txt`.

## 1.5.3 — 15 December 2026

**BBE 362 and the letter S**

- The high band now follows the servo in US patent 4,638,258, Fig. 9. It
  compares the high band with the mid band and turns the high band down when an
  S is too strong for the voice. `PROCESS` is the lift into that servo: 0 % is
  no lift, 100 % is up to +12 dB. The old fixed BBE boosts are gone on the BBE
  362 styles. The rumble corner is the preset's `RUMBLE` value.
- The `POLISH` slider is removed from page 1. The BBE 362 stage runs at one
  fixed strength. `AUX POLISH` on page 7 is unchanged.

**Gains**

- `PRE-GAIN` is 0 to +10 dB on page 2, and its tick and slider are remembered
  on the next start.
- `POST-GAIN` is new on page 2: a lift after the five-band voice compressor,
  0 to +10 dB, voice only. Its tick and slider are remembered too.
- While `ORIGINAL BBE SOUND` is ticked on page 1, `PRE-GAIN` and `POST-GAIN`
  are greyed and out of the path, like `VOICE COMPRESSOR` and `VOICE EQ`.
  Untick the box to use pages 2 and 3.

**Presets**

- A saved preset keeps `POST-GAIN`.

## 1.5.2 — 14 December 2026

**New preset**

- `SMOOTH` is a new factory preset, the seventh. It is `CLEAN LOUD POP HIT` with
  HIGH +4, LOW 0, POLISH 50 % and RUMBLE 170. It keeps the S down and the low
  thump low. Measured on the owner's takes: 4.9 hiss bursts a minute against 23
  on `CLEAN LOUD POP HIT`, and 37 low bursts a minute against 62.

**Devices**

- The four device boxes are remembered. INPUT - MIC, MEDIA - INPUT 2, MONITOR
  and LIVE ROUTE come back as you left them, so the microphone is picked once.
- Fixed: at start-up the boxes were filled with the default microphone, and that
  default was written over the saved picks before they were read. The saved
  microphone was lost on every start.

## 1.5.1 — 12 December 2026

**Screen readers**

- Every control says its own name and value on all seven pages. The band knobs
  are named one by one, and the arrow keys, PAGE UP/DOWN, HOME and END move and
  speak each step.
- CTRL + 1 to CTRL + 7 jump to a page and put the keyboard inside it.

**Sound**

- Every factory preset loads with PROCESS at 100 %, so the BBE is in the path.
- PROCESS no longer adds air: its 5 kHz shelf stops at +1.5 dB.
- NOISE GATE buttons: NORMAL, SHACK, MAX BLOWER.

## 1.0 — 11 December 2026

First public release.

**Presets**

- A preset now saves every page: PRE-GAIN, MEDIA/DUCK, CALLER, AUX, and page one.
- The preset name no longer goes blank when you change a control.
- Click the preset that is already showing to load it again.
- Presets from the factory leave the other pages alone. Your own presets save
  all of them.

**Saving**

- The bottom row always shows `UPDATE PRESET` and `CREATE NEW`.
- The first change after you load a preset opens one box: save now, or keep
  tuning. `KEEP TUNING` puts an asterisk on the preset name and turns
  `UPDATE PRESET` red.
- It asks once per tuning session, not on every change.
- The first two boxes carry a tip about the two buttons.
- If you load another preset, or close the board, with changes not saved, it
  asks once: save, leave the changes, or stay.

**Sound**

- Three timed bands, 2.6 kHz presence lift, and the BBE-style low contour.
- De-esser, noise gate, and a duck control for media.
- Works with any Windows sound device, including USB cards and VB-CABLE.

**Windows**

- Windows 10 and 11 build, 64-bit.
- Windows 7 build, needs .NET Framework 4.8, the last one Microsoft shipped for
  Windows 7.
