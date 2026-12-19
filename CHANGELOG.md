# Changelog

## 1.6 — 19 December 2026

**The whole BBE 362 processor, rebuilt as one stage**

This is the full changelog for VOICE BOARD 1.6. It covers the whole
BBE 362 processor update in plain words: what the new stage does,
how the three bands are split and timed, how the high-band servo and
the fast S guard work, what PROCESS does, what the stage never does,
and how it sits in the board.

It also repeats the three factory presets, the rest of this build,
a short tour of the board and the checks that were made.

The sound and every control work with no internet. The board
never uploads your audio, presets or settings anywhere.

### At a glance — what is new in 1.6

1. **The whole BBE 362 processor, rebuilt as one stage**
2. **Three bands split at 183 Hz and 1.3 kHz, sum flat**
3. **Time alignment: LOW about 2.5 ms, MID about 0.5 ms, HIGH first**
4. **The high-band servo listens to 5–10 kHz and rides the top**
5. **The fast S guard catches a hard S front**
6. **PROCESS: servo and lift off at 0 %, full curve at 100 %**
7. **No compressor, limiter, de-esser or expander inside the BBE stage**
8. **Three factory presets: CLEAN LOUD POP HIT, Clean Loud Bass, ECHOLINK**
9. **HELP > WHAT CHANGED carries these full notes inside the exe**
10. **The version reads 1.6 in the top panel, title bar and docs**

The version is 1.6 in the title bar, the panel beside the wordmark,
the Help footer, the exe and the docs.

---

### Part 1 — the whole BBE 362 processor update

#### 1. Why a new BBE 362 stage

**The idea**

Dave's sound starts with the BBE 362 Sonic Maximizer. It is not a
bass and treble tone control. It is a timing and level processor.
A voice is a matter of time as well as tone. The deep part of the
voice is slow. The top of a consonant is fast. They leave the
microphone together and reach the ear apart, so the word smears.

The BBE 362 puts the time back where it belongs and then works on
the top band on its own. The whole voice is never squashed to do
it.

**Why one clean stage**

Before, several pieces of the old sound chain all tried to shape
the top end: a fixed bell, a boost shelf, a de-esser, an exciter
and a density stage. They overlapped. The result could sound loud
but crowded, and a hard S could still bite.

1.6 brings the whole BBE 362 update together as one standalone
processor in `Audio/Bbe362Processor.cs`. On the BBE 362 styles it is
the only BBE stage in the microphone path. Nothing else in the
chain adds a second aligner, a second shelf stack or a second
top-end stage.

**What the new stage is**

- one standalone module, used inside the voice chain;
- three bands split by Linkwitz-Riley 4th-order crossovers;
- fractional delays that align the three bands in time;
- a high-band servo driven by the 5–10 kHz part of the top band;
- a fast S guard for the leading edge of a hard S;
- a 50 Hz LO CONTOUR shelf, centered at 0 dB on this board;
- no output gain change inside the module.

**Good to know**

- The BBE sound is locked. No level, crossover, gain law or
  preset value was changed for the 1.6 version bump. 1.6 gives
  the whole BBE 362 update its name and its full release notes.
- The stage works at the sound format in use, mono or stereo, and
  keeps its state between audio buffers.
- The sound path uses no internet, AI or API. At start the board
  asks GitHub for the newest version number, quietly. It sends no
  audio, presets or settings and never installs anything.

#### 2. The three bands and the split

**The idea**

The ear hears the low body, the middle of the voice and the top
consonants as three parts of one sound. The BBE 362 splits them
apart, treats the top, then adds them back together.

**The three bands**

| Band | Range |
|---|---|
| LOW | 20 Hz to 183 Hz |
| MID | 183 Hz to 1.3 kHz |
| HIGH | 1.3 kHz to 20 kHz |

**The split**

Each split is a Linkwitz-Riley 4th-order filter, two Butterworth
second-order sections in series. That is 24 dB per octave.

- LOW is the low-pass side at 183 Hz.
- MID is high-passed at 183 Hz and low-passed at 1.3 kHz.
- HIGH is the high-pass side at 1.3 kHz.
- The filters are rebuilt for the sample rate Windows opens.

**Why the sum matters**

A three-band split is only clean if the three parts add back to
the original voice when nothing is changed. The crossover design
keeps the summed response flat to about ±0.2 dB from 20 Hz to
20 kHz.

**Good to know**

- The split is not a graphic EQ. It is the door into the timing
  and top-band stage.
- The MID band is also the reference the high-band servo compares
  against.
- Nothing is inverted in the mid band. The three bands add in
  phase.
- The high band is 1.3 kHz and up. The servo on it acts on that
  whole band, even though its detector listens only to part of it.

#### 3. Time alignment

**The idea**

A vowel and the consonant in front of it should arrive as one
event. The low body of the voice is slow. The top is fast. The
stage holds the slow bands back so all three line up.

**The target times**

| Band | Delay |
|---|---|
| LOW | held back about 2.5 ms |
| MID | held back about 0.5 ms |
| HIGH | no delay at all; it is the reference |

**How the delay is made**

A filter already adds a small delay of its own. The module first
measures the group delay of the crossover filters. A four-point
Lagrange fractional delay line then adds only the rest, so the
total delay of filter plus line lands on the target.

- LOW is measured at 20 Hz, where the 2.5 ms figure belongs.
- MID is measured at 1 kHz, where the 0.5 ms figure belongs.
- HIGH is the reference and stays first in time.

**Good to know**

- The delay line is fractional, not a whole number of samples.
  It lands on the target at 44.1 kHz, 48 kHz and the other
  formats Windows opens.
- The low and mid filters plus their delay lines are in series
  with the sum only; the top band is not delayed.
- Time alignment is the first job of the BBE stage. While
  ORIGINAL BBE SOUND is ticked it runs at every PROCESS setting,
  including 0 %.
- At PROCESS 0 % the split and the delay still run. Only the
  high-band servo correction and the gated lift are off, so the
  top band passes at unity and no boost is added.
- The whole BBE 362 stage leaves the path when ORIGINAL BBE SOUND
  is clear, or while F9 bypass is on.

**What it sounds like**

When the timing is right, the consonant and the vowel stop
running into each other. The ear hears that as clear, not as
louder. The stage adds no level of its own inside the module.

#### 4. The high-band servo

**The idea**

The top of the voice should be open when it is soft and controlled
when it is too strong. A fixed treble boost cannot do both. The
BBE 362 uses a servo on the high band: it watches the top against
the middle of the voice and moves the high-band gain up or down.

**The detector**

The main detector listens only to the 5–10 kHz part of the high
band. It is a band-pass filter centred near 7.07 kHz. That choice
matters. Presence around 2.5 kHz or 4 kHz does not flood the
detector and collapse the stage. Only the top octave that carries
the air and the S sound drives the servo.

The mid band is measured across its whole 183 Hz to 1.3 kHz span.
Both detectors use RMS envelopes with a 10 ms attack and a 100 ms
release, per channel.

**The gain law**

The servo compares the level of the 5–10 kHz detector with the
level of the mid band. The difference is the ratio, in dB.

| Ratio | Gain |
|---|---|
| at −16.5 dB | 0 dB, unity gain |
| below target | boost, +0.90 dB for each 1 dB below |
| boost cap | +8 dB at full travel |
| above target | cut, −0.50 dB for each 1 dB above |
| cut floor | −4 dB at full travel |

The boost cap is reached well before the detector runs out of
range. The cut floor stops the top band from being pulled down
forever. The whole correction is scaled by PROCESS. At 100 % the
full curve is in use. At 50 % half of the curve is in use.

**The pause rule**

When the mid band falls below −50 dBFS, the servo eases back to
0 dB regardless of the ratio. A pause therefore gets unity gain,
not a lift on hiss and room noise. This is important: the BBE
stage does not make a quiet room louder.

**The smoother**

The gain is smoothed with a 5 ms time constant before it is
applied. The gain acts on the whole high band, 1.3 kHz to 20 kHz.

**Good to know**

- The servo can add up to +8 dB and cut down to −4 dB at 100 %.
- The high band VCA is the only VCA in the BBE 362 module.
- The low band and the mid band are not compressed or levelled
  inside the module.
- The detector, the dB law and the time constants are digital
  tuning written for this board. They are not measured analog
  component values from a hardware unit.
- The idea comes from the public patent descriptions, mainly
  US 4,638,258 (high-band detector and VCA). The patents have
  expired. This board is written from the descriptions. It is not
  BBE code and not a copy of a BBE plug-in.

#### 5. The fast S guard

**The idea**

A hard S can start faster than a smooth RMS servo can catch. The
servo is tuned to ride the voice over tens of milliseconds. The
very front of an S can be through in a few milliseconds. So the
module has a second, much faster guard just for that front.

**What it does**

A separate detector watches the 4.5–9 kHz band. It has a fast
envelope: 0.5 ms attack and 2 ms release. It compares that fast
top-band level with a fast mid-band envelope.

When the 4.5–9 kHz band comes within 6 dB of the mid band, or
goes above it, the guard pulls the high band to its floor at
once. At 100 % PROCESS that floor is −4 dB.

The guard cut uses a 0.1 ms gain smoother instead of the normal
5 ms smoother. That short time is what catches the leading edge
of an S. The normal tuned gain law keeps its 5 ms smoother.

**Good to know**

- The guard works alongside the main servo. It does not replace
  it.
- It is scaled by PROCESS like the rest of the curve.
- It works only while the mid band is above the −50 dBFS silence
  line, so it does not chatter in a dead pause.
- The fast detector and guard are part of the digital tuning for
  this board. They are not a claim about an analog circuit value.
- The guard is why a hard S against a vowel is controlled even
  when the slower servo has not finished moving.

#### 6. PROCESS — one slider, three jobs

**The idea**

Page 1 has one slider for the BBE stage: PROCESS. It has three
jobs, and they are all tied to how far the slider is moved.

**What 0 % means**

At 0 % the high-band servo correction and the fast S guard are
off, and the gated drive and make-up are off. The high band
passes at unity gain, with no boost and no cut.

While ORIGINAL BBE SOUND is ticked the three-band split and the
time alignment still run at 0 %. The low and mid bands are still
held back so the top stays the time reference.

The PROCESS slider is greyed when ORIGINAL BBE SOUND is clear,
because the whole BBE 362 stage is out with that tick.

**What any setting above 0 % means**

The three bands stay split and time-aligned. There is a small
internal floor of 2 % on the aligner amount so the stage never
half-turns-off just above zero. The slider scales the high-band
servo curve from almost nothing up to the full curve, and scales
the gated lift in the same way.

**What 100 % means**

1. The high-band servo runs its full curve: up to +8 dB boost and
   down to −4 dB cut.
2. The fast S guard runs at full strength.
3. The gated lift runs at full strength. This is the hit and
   density part of PROCESS:
   - up to 5 dB of drive into a soft-knee limiter;
   - up to 4 dB of make-up while the voice is present;
   - together up to 9 dB of gain at 100 %, which is about
     7 dB more average level on speech in the lab notes.

   The lift opens on the voice and closes in a pause. It is
   envelope driven, with a 5 ms attack, a 120 ms release and a
   30 ms gain smoother. The gate opens from −45 dBFS to −25 dBFS
   and closes below that. In a pause the stage hands the dry
   voice back, so room noise and hiss are not lifted.
4. The stage's own limiter holds the peaks just under the board
   ceiling, then a final scale keeps the printed peak below the
   ceiling check. The rest of the board never sees a hotter
   signal.

**What the slider does not do**

- It does not add a fixed treble shelf.
- It does not add air or make an S sharper.
- It does not run a second BBE aligner. The 362 module in the
  Polish stage is the only one on the 362 styles.
- It does not change the factory preset values. Every factory
  preset sets PROCESS to 100 %.

**How to use it**

- A hot or rough sound: move PROCESS down a little. Less PROCESS
  is quieter and smoother.
- Too much thump: lower LOW or OUTPUT, not PROCESS alone.
- A hard S biting your ear: move PROCESS down first, then HIGH.
- To hear the change: use F4 for A/B. A is the preset as loaded,
  B is your change.
- To hear the raw microphone: press F9. The BBE stage, effects
  and the 5K LIMITER go out of the path, with the fader. The
  final 0.97 safety ceiling stays on the output. Press F9 again
  to come back.

**Good to know**

- PROCESS is saved in a preset you make.
- It is greyed while ORIGINAL BBE SOUND is clear.
- The hardware POLISH knob is not on page 1. The 362 stage runs
  at one fixed strength. AUX POLISH on page 7 is unchanged.

#### 7. The low band and LO contour

**The idea**

The BBE 362 hardware has a LO CONTOUR control: a low shelf at
50 Hz that can cut or lift the deep bottom. The board keeps the
module's contour stage, but sets it to the center, 0 dB.

**The 50 Hz contour**

In the module, LO CONTOUR is a low shelf at 50 Hz with a range of
−6 dB to +6 dB. At center it is 0 dB and costs nothing. On
VOICE BOARD 1.6 it stays at center. The LOW slider on page 1
remains the console shelf at 200 Hz.

**Why center**

- One low control is easier to use and easier to predict.
- The saved factory presets were voiced with the LOW slider and
  BODY, not with an extra hidden 50 Hz shelf.
- Keeping the contour at 0 dB stops two low shelves stacking and
  making pops thump.
- The module still contains the contour stage, so the processor
  is complete and ready if a future approved update asks for it.

**The low band in the split**

The low band is split off at 183 Hz, delayed about 2.5 ms and
summed back. There is no compressor, limiter or VCA on the low
band inside the BBE 362 stage. The LOW slider, BODY bell and
OUTPUT fader are where the low end is shaped and set.

#### 8. What the BBE stage never does

This list matters as much as what the stage does.

- **NO COMPRESSOR.** The BBE 362 module does not compress the
  voice. There is no threshold, ratio or make-up compressor
  inside it.
- **NO LIMITER.** There is no limiter inside the module. The
  stage's own peak control is in the PROCESS lift outside the
  module, and the board ceiling sits at the very end.
- **NO DE-ESSER.** There is no de-esser inside the module. The
  fast S guard is a high-band VCA cut inside the servo, not a
  separate de-esser plugged in after it.
- **NO EXPANDER OR GATE.** The noise gate buttons on page 1 are
  a separate stage. The BBE module has no expander and no gate.
  The −50 dBFS silence rule only eases the high-band VCA to
  unity in a pause.
- **NO COMPANDER.** There is no adaptive hiss filter tick box
  and no compander stage in this build. The old COMPANDER note
  was removed from the manual and quick help.
- **NO SECOND ALIGNER.** One BBE 362 module runs in the
  microphone chain on the 362 styles. The PROCESS stage does not
  run a second one.
- **NO TANH OR SOFT SATURATION.** The module does not use a tanh
  waveshaper or any saturation curve.
- **NO INVERTED MID.** The mid band is added in phase. It is not
  flipped.
- **NO OUTPUT LEVEL CHANGE.** Inside the module the output level
  is not raised or lowered. The high-band VCA moves the top band
  only. The gated lift and output faders live outside it.

#### 9. One voice, one BBE

**The idea**

A double BBE sounds messy: two splits, two sets of delays, two
servos. On the BBE 362 styles 1.6 runs one aligner only.

**How it works**

- The Polish stage owns the microphone's BBE 362 module.
- On a 362 style, the PROCESS stage skips its own aligner and
  adds only the gated drive, make-up and limiter.
- The BBE module is built into the voice chain after the tone
  controls and before BODY and the room.
- Media, caller and aux are not run through the microphone's
  BBE 362 module. Input 4 has its own AUX BBE stage on page 7.

**What happens in a bypass or stop**

- F9 BYPASS takes the BBE stage, the 5K LIMITER, effects and
  fader out of the path. You hear the raw microphone. The final
  0.97 safety ceiling stays on the output.
- START and STOP fade the BBE stage in and out cleanly. Its
  state is reset when the stage comes back, so an old tail from
  a previous run cannot leak in.
- The stage is skipped for the other processor styles; their
  legacy path is not changed by this update.

#### 10. The BBE tick, the rest of page 1 and the 5K limiter

**ORIGINAL BBE SOUND (page 1)**

Ticked: the one-page BBE board is in the path. This is the
product sound. VOICE COMPRESSOR, VOICE EQ, PRE-GAIN and POST-GAIN
are out of the path and locked.

Clear: the BBE 362 stage is out, those pages work and can be set,
and the audio is about 3 dB quieter. Turn OUTPUT up if you want
that level back.

**The 5K limiter (page 1)**

Ticked: an 8th-order Butterworth low-pass at 5 kHz sits at the
very end, after the output fader and ceiling. Its four second-
order sections give 48 dB per octave, so a 10 kHz tone is 48 dB
down. A final soft ceiling at 0.97 follows the filter, so filter
ringing can never push a peak over the top.

Clear: the filter is a straight wire. The full BBE top goes out.
ECHOLINK is the one factory preset with 5K LIMITER on.

**Noise gate (page 1)**

NORMAL, SHACK and MAX BLOWER change only how far the room floor
is pulled down between words: −42/18 dB, −36/22 dB, −30/30 dB.
They do not change the voice, the tone, the BBE or PROCESS.
NORMAL is the sound the board shipped with.

**The BBE style**

All three factory presets use the BBE362 style. On the BBE
styles the POLISH amount is fixed and the page 1 POLISH slider
is gone. AUX POLISH on page 7 is unchanged.

#### 11. The output ceiling and clipping

**The idea**

A chain cannot be clean if the last stage clips. There is a soft
ceiling at the very end of the board.

**What it does**

- The OUTPUT fader sets the master level. 100 % is full, 50 % is
  4 dB lower, 0 % is silence.
- The board ceiling holds peaks at 0.97. It runs after the fader.
- The 5K LIMITER runs after that ceiling. A second ceiling check
  runs after the 5K filter, so nothing leaves above 0.97 even on
  a hot input.
- Inside PROCESS, the gated lift has its own limiter and a 0.96
  scale so its output stays under the board's ceiling check and
  the block is not scaled back afterwards.
- A saved preset can carry its own small level trim. The three
  factory presets use +3 dB.

**Good to know**

- The top of the wave must be round, not flat. If the OUT meter
  stays at the top, turn OUTPUT down.
- 5K LIMITER changes the top end, not the level.
- F9 takes the BBE stage, the 5K filter, the effects and the
  fader out, because F9 means hear the raw microphone. The final
  0.97 soft ceiling stays on the output as a safety stop.

#### 12. Good to know — the whole BBE stage at a glance

A short table for anyone who wants the facts without the story:

| Item | Value |
|---|---|
| SPLIT | Linkwitz-Riley 4th order, 24 dB per octave |
| CROSSOVERS | 183 Hz and 1.3 kHz |
| BANDS | LOW 20–183 Hz, MID 183–1300 Hz, HIGH 1.3–20 kHz |
| SUM | flat about ±0.2 dB, 20 Hz to 20 kHz |
| DELAYS | LOW about 2.5 ms, MID about 0.5 ms, HIGH 0 ms |
| LOW CONTROL | 200 Hz console shelf on page 1 (LOW slider) |
| LO CONTOUR | 50 Hz shelf, ±6 dB in the module, 0 dB here |
| HIGH DETECTOR | 5–10 kHz band-pass, centred near 7.07 kHz |
| RMS ENVELOPES | 10 ms attack, 100 ms release |
| RATIO TARGET | −16.5 dB between 5–10 kHz and mid band |
| BOOST | +0.90 dB per dB below target, cap +8 dB |
| CUT | −0.50 dB per dB above target, floor −4 dB |
| SILENCE | mid band below −50 dBFS → unity gain |
| GAIN SMOOTHING | 5 ms |
| FAST S GUARD | 4.5–9 kHz detector, 0.5 ms attack, 2 ms release |
| S GUARD TRIP | fast top band within 6 dB of mid band or above |
| S GUARD CUT | to the floor (−4 dB at 100 %), 0.1 ms smoother |
| PROCESS | 0 % servo + lift off, bands aligned; 100 % full curve |
| PROCESS LIFT | gated drive up to 5 dB + make-up up to 4 dB |
| PROCESS GATE | opens −45 to −25 dBFS, closes in a pause |
| STAGE CEILING | limiter + 0.96 scale inside PROCESS |
| BOARD CEILING | 0.97, again after the 5K LIMITER |
| POLISH | fixed on the 362 styles; AUX POLISH unchanged |
| PAGES | ORIGINAL BBE SOUND locks pages 2 and 3 |

The fast S guard, the 5–10 kHz detector and the dB gain law are
digital tuning for this board. The timing and mid/high detector
idea follows the expired US patents 4,482,866 and 4,638,258.
This is not BBE code and not a copy of a BBE plug-in.

---

### Part 2 — three factory presets and the rest of this build

#### 13. Three factory presets

The factory preset list holds only these three ear-approved presets.
They are exact copies of the saved presets from the test folder.
Values are not rounded. No sound or BBE code was changed.

**CLEAN LOUD POP HIT**

- LOW 0, MID 12, HIGH 9, BODY 2.9767208694360447
- POLISH 100, PROCESS 100, OUTPUT 81, GAIN +3 dB
- REVERB 0, ECHO off, BBE on, 5K LIMITER off, style BBE362

**Clean Loud Bass**

- LOW 2.0494925924470144, MID 9.981623673539822
- HIGH 7.024012713393734, BODY 6
- POLISH 100, PROCESS 100, OUTPUT 81, GAIN +3 dB
- REVERB 0, ECHO off, BBE on, 5K LIMITER off, style BBE362

**ECHOLINK**

- LOW −2.046558261127922, MID 12, HIGH 3.989460808962671
- BODY 3.9975485979481173
- POLISH 100, PROCESS 100, OUTPUT 100, GAIN +3 dB
- REVERB 0, ECHO off, BBE on, 5K LIMITER on, style BBE362

**Each one turns BBE on**

Picking a factory preset ticks ORIGINAL BBE SOUND and sets the
style to BBE362. 5K LIMITER is on only on ECHOLINK.

**Your own presets**

Your own saved presets are kept. A factory preset has a fixed name.
A shared preset with the same name never replaces one.

**Opening the board**

The board opens with the preset you used last. If that saved session
was never edited, the board opens on the current factory values for
that preset, so an old saved copy cannot bring back a stale sound.
If you edited the session, your edited values come back as you left
them.

**One more check**

Move any slider, tick any box or press a GATE button and the
preset line reads VOICE PRESET - CHANGED *. UPDATE PRESET lights
red. HISTORY keeps the move. RESET and GATE count as changes.

#### 14. Also in this build

These parts of the board are carried in 1.6 and stay ready to use:

**HELP > SUPPORT**

The SUPPORT tab and the START error box share one fix table.
Windows error codes, no sound, other program cannot hear me,
hear myself twice, sound too hot or loud. Works with no internet.
The START error box gives the steps for the code.

**F8 start and stop**

F8 starts and stops the board in any program. No tone plays. The
label under START says PRESS F8 TO START / STOP. If another program
uses F8, the label says so.

**A/B compare — F4**

A is the preset as it was loaded. B is your change. F4 or the A/B
button switches between them. The footer says SHOWING A or
SHOWING B.

**Share presets**

EXPORT and INSTALL copy a sound to and from a `.vbpreset` file.
Small text, settings only, no internet. Same name: YES replaces a
user preset, NO adds (shared). A factory preset is never replaced.

**Analyze WAV file**

Pick a WAV and read the QUICK CHECK: clipping, pops, dropouts,
level, S sounds, pauses, tone and left/right. The file is only
read, never changed. COPY REPORT puts it on the clipboard.

**Memory and temp files**

Unused pages go back to Windows a few seconds after opening,
when minimised and when HELP closes. Temp files are cleared at
start and on close. The sound is not touched.

**Splash picture**

The opening splash shows the current picture, `Resources/1.png`.
The program icon and shortcuts are not changed.

**Hot-plug and two-channel mic**

A mic plugged in while running appears by itself. A mic pulled
out says MIC UNPLUGGED; the same mic back says MIC BACK. A mono
mic copied onto both channels, or a stereo mic, gets the voice
chain on both channels automatically.

**HELP > WHAT CHANGED**

This text rides inside the exe. No internet is needed. The HELP
window has QUICK HELP, WHAT CHANGED, SUPPORT, MANUAL and
PICTURES tabs, and a red BEFORE YOU START hook-up guide button.

---

### Part 3 — what the board does — a short tour

These parts are not new in 1.6. They are the board itself, in plain
words, for anyone new.

#### The voice chain

- **LOW / BODY / MID / HIGH:** the four voice tone bands. LOW is a
  200 Hz shelf, BODY a 1 kHz bell, MID a 2.5 kHz bell, HIGH an
  8 kHz shelf.
- **ORIGINAL BBE SOUND:** the new standalone BBE 362 stage. Split,
  time alignment, high-band servo and fast S guard, with PROCESS
  setting its strength and its gated lift.
- **PITCH:** a small shift up or down, 0 is normal.
- **ECHO and REVERB:** the room and repeat around the finished voice.
- **5K LIMITER:** an 8th-order low-pass at 5 kHz at the very end,
  with a final ceiling behind it.
- **NOISE GATE:** NORMAL, SHACK or MAX BLOWER.
- **VOICE COMPRESSOR and VOICE EQ:** five bands each, unlocked when
  ORIGINAL BBE SOUND is clear.

#### The rest of the board

- **MEDIA DUCK:** input 2, the duck and its level. The media plays
  straight when the duck is clear.
- **CALLER:** input 3, with the mute. The caller never hears himself.
- **AUX:** input 4, a second mic with its own tone, BBE, pitch,
  echo, reverb, EQ and compressor. Its POLISH is unchanged.
- **LIVE ROUTE:** headphones, a WAV file, or a virtual cable such as
  VB-CABLE. VB-CABLE installs from the board with one button.
- Scope, live meters, Record to WAV, presets, AUTO START and
  AUTO SAVE ON CLOSE.
- **UPDATE** asks GitHub for the newest version. It opens the download
  page only if you say Yes, and it never installs anything.
- No audio, preset or setting is uploaded by the board.

---

### What is not changed in 1.6

- The approved BBE 362 sound. No audio code, level, crossover,
  gain law or preset value changed for 1.6.
- All seven tabs, sliders, tick boxes, layout and labels.
- F8 start/stop, F9 bypass, F4 A/B and the bottom checkbox.
- Devices, routing, mix minus, caller and aux paths.
- Your own presets, saved settings and settings files.
- The noise gate, 5K LIMITER and echo/reverb behavior.
- No internet, no AI and no API in the sound path.
- No popup or nag for warnings.
- Nothing is uploaded to GitHub or anywhere else by this build.

---

### What was checked

- The portable and the release build have 0 errors and 0 warnings.
- The version is 1.6 in all 10 places: assembly and file version,
  window title bar, top panel beside the wordmark, trial title,
  Help footer, exe name, setup name, build script, docs.
- The built exe reads FileVersion 1.6.0.0 and its top panel shows
  the big gold 1.6 beside the wordmark.
- The running portable, tested in a fresh copy, shows only the
  three factory presets: CLEAN LOUD POP HIT, Clean Loud Bass and
  ECHOLINK.
- Each preset was picked and its values were read back: LOW, MID,
  HIGH, BODY, OUTPUT, PROCESS and REVERB match the list above, BBE
  is on, and 5K LIMITER is on only on ECHOLINK.
- HELP > WHAT CHANGED shows these 1.6 notes, and the Help footer
  reads VERSION 1.6.
- An old, unedited saved session opens on the current factory
  values. An edited session still comes back as left.
- The setup and the zip were built from the same tree in the same
  run: `VOICE_BOARD_Setup_1.6.exe` and `VOICE_BOARD_Setup_1.6.zip`.
- Not checked: listening by ear with a microphone and radio on
  the owner's PC; installing setup on a clean PC.

The version is 1.6 in the title bar, the panel, the Help footer,
the exe and the docs.

Thank you for using VOICE BOARD.

73, Dave W3VAD and John KC6MFX.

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
