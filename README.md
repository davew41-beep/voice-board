<p align="center">
  <img src="images/logo.jpg" alt="VOICE BOARD" width="220">
</p>

<h1 align="center">VOICE BOARD</h1>

<p align="center">
  <b>A real-time voice processor for Windows, built like a broadcast rack.</b><br>
  Your microphone goes in. A shaped, present, radio-ready voice comes out.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free%20%C2%B7%20donationware-2ea44f" alt="Free and donationware">
  <img src="https://img.shields.io/badge/version-1.5.7-8a8f98" alt="Version 1.5.7">
</p>

---

## What it does

You speak. The board works on the voice while you speak, and sends it where you
want it: your headphones, a WAV file, or a virtual cable so Discord, OBS, Zoom or
a recorder sees a better microphone.

- **The BBE 362 sound, in software.** Three bands, put back together with their
  timing altered, the way the old hardware did it. The patents have run out.
- **4-band voice EQ** — LOW 200 Hz, BODY 1 kHz, MID 2.5 kHz, HIGH 8 kHz.
- **5-band compressor and limiter**, with a gate that sits before the compressor,
  where it can still tell a quiet syllable from room noise.
- **De-esser** on 6.5 kHz, so the S sounds stop cutting.
- **Media duck** — music or a game drops when you talk, and comes back after.
- **Caller page** — a phone patch on input 3, and the caller never hears himself.
- **Scope, live meter and record**, all on the same screen.
- **Presets** that save every page, with factory sounds to start from. The board
  opens with the preset you used last.
- **Auto start** — click `AUTO START` next to `START` once. Next time the board
  opens it loads your last preset, your devices and Route to VB-Cable, then
  starts by itself.
- **Auto save on close** — every control, every tick and the sound-file row
  (`LIMIT`, `LEVEL`, `INTO SEND`) is kept in `presets\last_state.json` beside
  the program and comes back on the next start.

Nothing is hidden behind an "enhance" button. Every stage is a named amount you
can see and set.

---

## What it looks like

<p align="center">
  <img src="images/board.png" alt="The board" width="100%">
</p>

The voice EQ, where most of the sound is made:

<p align="center">
  <img src="images/eq.png" alt="Voice EQ" width="100%">
</p>

The five-band compressor, on its own tab:

<p align="center">
  <img src="images/compressor.png" alt="Compressor" width="100%">
</p>

---

## Why it sounds different

BBE is a timing processor, not an equaliser. The voice is split into three bands
and put back together with the timing changed:

| band | range | timing |
|---|---|---|
| LOW | 30–200 Hz | delayed about **2.5 ms** |
| MID | 200–2500 Hz | delayed about **0.5 ms** |
| HIGH | 2500 Hz and up | **not delayed** — it is the reference |

So the body of the voice arrives a moment after the top. The leading edge of a
consonant stops smearing into the vowel, and the ear hears clarity, not more
treble. On top of that, articulation is lifted at **2.6 kHz**, the octave that
carries most of speech intelligibility.

The whole chain, the frequencies and the measurements are written down in the
Help window inside the program, so you can see what each control is doing.

---

## Presets

The board ships with factory presets. Change anything and the preset name gets an
asterisk, and `UPDATE PRESET` turns red.

- `UPDATE PRESET` saves over the preset you are using.
- `CREATE NEW` keeps the old preset and makes a second one.

The first two times you change something, a tip tells you what those two buttons
do. After that it stays quiet. Closing the board saves every control by itself;
it only asks before you load another preset with changes.

---

## Download

Go to [Releases](../../releases/latest) and take **`VOICE_BOARD_Setup_1.5.7.zip`**.

1. Unzip it.
2. Run the setup inside.
3. Start VOICE BOARD, pick your microphone, and press START.

**A note about the blue box.** Windows may say "Windows protected your PC",
because the setup is not signed with a paid certificate. Click **More info**, then
**Run anyway**. The certificate costs about 300 dollars a year, and this program
is free.

---

## What you need

- Windows 10 or 11, 64-bit.
- A microphone, USB or built in.
- Optional: **VB-CABLE** for Discord, OBS or Zoom. The setup can install it.
- Optional for radio work: a USB sound card and a phone patch cable.

---

## Updates

Click **HELP**, then **CHECK FOR UPDATES**. It opens this page in your browser.
The program never checks by itself, and never installs anything.

---

## Free, and donationware

The program is free. No trial, no key, no countdown. If it earns its place on
your desk, you can send a little.

Venmo: [@Davew41](https://account.venmo.com/u/Davew41)

---

## Support

[dwhitepix.com](https://dwhitepix.com) · help, questions, and the Windows build for
older machines.

---

<p align="center">
  <b>BUILT BY W3VAD &amp; KC6MFX</b><br>
  Dave White shapes the sound from years of CB and bench-tuning radios.
  John Bartal, broadcast engineer, wanted one small box in software instead of a
  rack of boards and a bag of cables.
</p>
