# Changelog

## 1.5.8 — 18 December 2026

**F8 start/stop, A/B compare, share presets, WAV analysis, WHAT CHANGED, less memory**

This is the full list of what is new in 1.5.8, the features carried from
1.5.7, and a plain tour of the board. No internet is needed.

### New in 1.5.8

#### 1. Start and stop with F8, in any program

Press **F8** to start the board. Press **F8** again to stop it. F8 works in
any program, also while OBS, your logging program or your browser is in
front. The gold label under START says `PRESS F8 TO START / STOP`. If another
program already uses F8, the label says so; START still works.

- No tone is played: the board makes no sound of its own on start or stop.
  A beep plays on the Windows default device and can leak into CABLE Input.
- Windows Narrator reads the new status line on START and STOP.
- F8 is fixed. There is no START KEY box and no key picker.
- F4 is only for A/B. It does not start or stop the board.

#### 2. A/B compare with F4

A is the preset as it was loaded. B is your change.

1. Pick a preset. That sound is A.
2. Change a slider or tick a box. That new sound is B.
3. Press **F4**, or click the `A/B (F4)` button at the bottom beside HISTORY.
   You hear A again. The footer says `SHOWING A`.
4. Press F4 again. You hear B, your change. The footer says `SHOWING B`.

- A change made on A stays on A. A change made on B stays on B.
- Picking another preset or saving starts again from A.
- Narrator reads `SHOWING A` and `SHOWING B`.
- Alt+F4 still closes the board. The board keeps running while you switch.

#### 3. Share presets — EXPORT and INSTALL

Two small buttons sit above the VOICE PRESET box.

- `EXPORT` saves the sound in the box to a small `.vbpreset` file. Send that
  file by email, chat or USB. The preset stays on your PC. If you changed the
  sound and did not save it, the board asks first.
- `INSTALL` picks a `.vbpreset` file from another person. The preset joins the
  VOICE PRESET list with a star, and the board picks it.
- Same name: the board asks. YES replaces a user preset. NO keeps both and
  adds `(shared)` to the new name. A factory preset is never replaced.
- The file is small text, settings only, no audio and no internet.
- Steps are in `HELP > QUICK HELP` and the USER MANUAL.

#### 4. HELP > WHAT CHANGED

The HELP window has five tabs: QUICK HELP, WHAT CHANGED, SUPPORT, MANUAL,
PICTURES. The new WHAT CHANGED tab shows the release notes of this build,
inside the exe, with no internet.

#### 5. Less memory

The board hands memory it no longer uses back to Windows: a few seconds after
it opens and is quiet, when you minimize it, and when the HELP window closes.
On the owner's PC the working set went from about 265 MB at idle to almost
nothing after the trim. The sound, the audio path and every setting are not
touched. Windows may load a page back from disk the first time you switch to
a hidden tab.

#### 6. Temp files cleared on close

The board clears its temp files at start and when it closes: the guide copy,
a SUPPORT screenshot copy, the old VB-CABLE driver unpack folder and old
unpack caches. It writes no log files in the temp folder. Your saved presets
are not touched.

#### 7. Bottom row space fix for the BBE note

The ORIGINAL BBE SOUND note is 2 lines now, so the bottom row fits the board
again. The BBE sound is not changed.

#### 8. Analyze WAV file — hear what your audio is doing

The new `ANALYZE WAV FILE` button sits right under `Record to WAV`. Click it,
pick a `.wav`, and the board reads the file and opens a report: plain words
on top, the small-print numbers under, and `COPY REPORT`. The picked WAV goes
into the SOUND FILE row, so `PLAY` plays it. The file is only read; it is
never changed.

The report starts with a **QUICK CHECK** in plain yes or no words:

- Clipping — `NONE - no clipping` or `FOUND - 12 frames at full scale`
- Pops / clicks — `NONE` or `FOUND - 3 spots, first at 0:12`
- Dropouts — `NONE - no dead-quiet gaps` or `FOUND`
- Level — `GOOD`, `HOT`, `QUIET` or `TOO HOT - clipping`
- S sounds — `OK`, `A LITTLE FORWARD` or `HARD - 8 dB over the voice`
- Pauses — `CLEAN`, `A BIT NOISY` or `NOISY - gaps only 9 dB below the voice`
- Tone — `BALANCED`, `TOO MUCH BASS`, `WEAK VOICE BAND` or `BRIGHT / THIN`
- Left / right — `EVEN`, `SLIGHTLY UNEVEN`, `ONE SIDE LOW` or `MONO`

Under the check, the advice in plain words: for example “The S sounds hit
8 dB hotter than your voice. Back POLISH down and check the DE-ESSER”, or
“The gaps between words are loud. That is room noise lifted by makeup.”

Then the small print: peak with time and channel, RMS, headroom, clip frames,
pop spots, noise floor, voice level, sibilance peak, energy in the lows
(under 250 Hz), the 1–3 kHz voice band and highs (over 4 kHz), left/right RMS
and DC, format, length and file size. No internet, no AI.

### Features carried from 1.5.7

- **New auto help.** If START fails or a device change stops the board, a box
  opens with the Windows error code, plain words and the fix steps. COPY and
  SAVE NOTE send the facts to Dave or John; OPEN MICROPHONE SETTINGS shows
  for access denied. The board shows only the steps for Windows 10 or
  Windows 11, whichever it runs on. All fixes live in one text file inside
  the program. The only silent stop is you pressing STOP.
- **HELP > SUPPORT.** A `TYPE HERE` box finds a fix fast: type `888` to see
  the 0x8889 fixes, a full code such as `0x80070005`, or words like `echo`,
  `no sound` or `access denied`. Press Ctrl+V with a screenshot and the board
  reads the code in the picture and jumps to that fix, with no internet.
  `CLEAR` shows all fixes again.
- **Plug or unplug a device while the board runs.** A new mic appears by
  itself with no popup. Pull the mic out and the board keeps running and
  names the mic. Plug it back and it opens by itself and says `MIC BACK`.
  MONITOR and LIVE ROUTE get their own messages. Sleep and wake re-check the
  devices.
- **The hook-up guide is a PDF inside the board.** HELP > HOW TO HOOK IT UP
  (PDF) opens it. It shows how to join the PC and the iBox to a CB or ham
  radio, with pictures of every socket and cable.
- **Two-channel microphones get the full voice chain.** When both channels
  carry the same voice, both run the voice chain. Music or a phone patch on
  channel 2 stays on the media path. STEREO MIC still forces stereo routing.

### What the board does — a short tour

- **The voice chain:** ORIGINAL BBE SOUND (the old BBE 362, in software),
  VOICE EQ (LOW 200 Hz, BODY 1 kHz, MID 2.5 kHz, HIGH 8 kHz),
  VOICE COMPRESSOR with a gate in front, LIMITER and 5K LIMITER, DE-ESSER on
  6.5 kHz, PRE-GAIN and POST-GAIN (0 to +10 dB each), POLISH and PROCESS.
- **Page 2:** MEDIA - INPUT 2 with MEDIA DUCK. Music or a game drops when you
  talk and comes back after. MIX keeps two mics on the media path.
- **Caller page:** a phone patch on input 3. The caller never hears himself.
- **LIVE ROUTE:** send the voice to headphones, a WAV file, or a virtual
  cable such as VB-CABLE, so Discord, OBS, Zoom or a recorder sees a better
  microphone. VB-CABLE installs from the board with one button.
- **Scope, live meter and record** are on the same screen.
- **Presets** save every page, with factory sounds to start from. The board
  opens with the preset you used last.
- **AUTO START:** click it once; next time the board loads your last preset,
  your devices and Route to VB-CABLE, and starts by itself.
- **Auto save on close:** every control, tick and the sound-file row is kept
  in `presets\last_state.json` beside the program.
- **No internet, no AI, no API** in the sound path. No popup or nag.

`AUTO START`, the `UPDATE` button, the presets, BBE and the sound are not
changed. The loudness and every preset sound the same as in 1.5.7.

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
