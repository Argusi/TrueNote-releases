<p align="center"><img src="docs/icon.png" width="96" alt=""></p>

# TrueNote

A tuner for guitar, bass, ukulele, banjo, mandolin, violin, viola and cello on Android, written in Kotlin with Jetpack Compose.

<p align="center">
  <img src="docs/screenshots/tuner-needle.png" width="230" alt="Needle view: A2 is 19 cents sharp, the needle amber on a dial coloured from red to blue">
  <img src="docs/screenshots/tuner-in-tune.png" width="230" alt="Needle view in tune: the needle and note glow blue, and the tuned E string is filled in">
  <img src="docs/screenshots/tuner-strobe.png" width="230" alt="Strobe view in tune: teal-to-violet rings stand still inside a lit bezel">
</p>

## Install

1. On the phone, open [Releases](https://github.com/Argusi/TrueNote-releases/releases/latest), download
   `TrueNote-x.y.z-android.apk` and open it. Android asks you to allow installing apps from your browser.
2. Open TrueNote and tap **Allow** for the microphone.

When a new version is out (TrueNote checks once a day when you open it), a banner on the tuner says so. Tap
**Update** and your browser downloads the new APK; open it to install it over the old one. Your settings and
tunings stay. **Later** hides the banner until the next time you open TrueNote, and **Settings → Updates** has
**Check for updates**. TrueNote uses the internet only for this check.
What's new in each version is in [CHANGELOG.md](CHANGELOG.md).

## Features

**Tuning**
- YIN pitch detection: finds low E by its fundamental, even when its harmonics are louder.
- Picks the string automatically, with "stickiness" so it doesn't flicker between two strings.
- Uses the phone's raw (unprocessed) microphone when it has one, so noise suppression doesn't distort the pitch.
- Reference pitch A4 430–450 Hz, and a sensitivity slider with a live input-level meter.

**Display**
- Needle from −50 to +50 cents; lights up in the theme colour and shows **IN TUNE** within ±3 cents.
- Strobe mode: a spinning disc like a hardware strobe tuner. It stands still when in tune and turns anticlockwise (flat) or
  clockwise (sharp). Each ring has twice the segments of the one inside it; far off, the fine rings blur, and they sharpen
  one by one as you get close.
- Pitch history: a graph of the last 6 seconds under the tuner, to see a note drift.
- Colour themes: Green, Teal, Blue, Slate, Purple, Rose, Orange, or your wallpaper's colours on Android 12+. The theme
  colour also means in tune.
- Two styles. **Colourful**: the dial fades from the far-off colour at its ends to the theme colour at the centre, and
  the needle takes the colour it points at; the strobe's rings each get their own shade of the theme colour; the note,
  dial and strobe glow when in tune; and tuned strings stay filled in. **Classic**: grey until you're in tune, then
  the needle and strobe light up. With a warm theme colour (Rose, Orange), Colourful shows close and far off in sky
  blue and violet instead of amber and red, so in tune always stands out.

**Instruments and tunings**
- Guitar: Standard, Drop D, Half-step down, DADGAD, Open G, Open D, Open E, Open C, Drop C, 7-string.
- Bass: Standard, Drop D, Half-step down, 5-string, 6-string.
- Ukulele: Standard, Low G, D tuning, Baritone.
- Banjo: Open G, Double C, Open D, Tenor. Also mandolin, violin, viola and cello.
- Custom tunings of up to 10 strings, for any instrument.
- Capo: moves every string's target up 1–9 frets.
- Chromatic mode for any note, with written notes for B♭, E♭ and F transposing instruments.

**Helpers**
- Reference tones: tap a string to hear its note, a plucked-string sound exact to the chosen A4.
- Auto-advance: a string held in tune for about a second gets a tick and a short buzz, and the next string gets a ring.
- Intonation check: compares a string's 12th fret with the open string and says which way to move the saddle.

## User guide

### Tune a string

1. Open TrueNote. The first time, tap **Allow** for the microphone.
2. Hold the phone 20–50 cm from the instrument (near the sound hole on an acoustic), away from other noise.
3. Pluck one string and let it ring. TrueNote finds the nearest string of the current tuning and shows its note,
   the frequency in Hz and how far off it is in cents (¢).
4. Follow the text under the needle: **Too low: tune up** or **Too high: tune down**. The text is amber when you're
   close and red when you're far off (sky blue and violet with the Rose and Orange themes in the Colourful style).
5. When the string is within ±3 cents, the note and needle light up in the theme colour and **IN TUNE** shows.
   In the Colourful style they also glow.

The row of circles at the bottom is the strings of the current tuning, lowest on the left. The string you're playing
is filled in. With auto-advance on, a tuned string gets a ✓ (and, in the Colourful style, stays filled in), the phone buzzes, the next string gets a ring, and
**Next:** under the row names it. Play the strings in any order you like; the ring is only a guide.

The line under the needle is the pitch history: flat means a steady note, a slope means it's drifting.

### Needle or strobe

Tap **Strobe** at the top to switch to the strobe disc, and **Needle** to switch back.

- The **needle** is quick to read and good for getting close.
- The **strobe** shows errors smaller than a cent. The disc turns anticlockwise when you're flat and clockwise when
  you're sharp, and turns faster the further off you are. Tune until it stands still.

### Hear a reference note

Tap a string's circle to hear its note. Tap it again (or another string) to stop. The microphone is ignored while
the tone plays, and the phone's volume keys set how loud it is. Use it to tune by ear, or to get a badly
detuned string into range.

### Settings

Tap **Settings** at the top right. Tap **‹ Back** or use the back gesture to return.

<p align="center">
  <img src="docs/screenshots/settings-1.png" width="230" alt="Settings: Display, Mode and Tuning sections">
  <img src="docs/screenshots/settings-3.png" width="230" alt="Settings: Reference pitch, Sensitivity, Colour with the Colourful and Classic styles, and Updates">
  <img src="docs/screenshots/custom-tuning.png" width="230" alt="New guitar tuning dialog with a name field and a row per string">
</p>

| Section | What it does |
|---|---|
| **Display** | Needle or Strobe. **Pitch history** and **Auto-advance** can each be turned off. |
| **Mode** | **Chromatic mode** shows the nearest note of any kind, with no string targets. Use it for instruments without a preset, or for checking single notes. With it on, **Transposing instrument** (Concert, B♭, E♭ or F) shows the written note instead of the sounding one. |
| **Tuning** | Pick the instrument with the buttons, then the tuning from the list. Each tuning shows its notes, low to high. |
| **Capo** | Slide to the fret your capo is on. Every string's target moves up by that many frets, and the top of the tuner shows **Capo n**. |
| **Intonation** | Opens the intonation check (see below). |
| **Reference pitch** | A4 from 430 to 450 Hz. Leave it at 440 Hz unless you're playing with a piano or band tuned elsewhere. **Reset to 440 Hz** puts it back. |
| **Sensitivity** | How quiet a sound TrueNote reacts to. See [If the tuner misbehaves](#if-the-tuner-misbehaves). |
| **Colour** | The app's colour, which is also the in-tune colour. **Wallpaper** follows your wallpaper on Android 12+. **Colourful** or **Classic** picks the style (see [Features](#features)). |
| **Updates** | Your version, **Check for updates**, and **Update to X** when a newer one is out. |

### Make a custom tuning

1. In **Settings → Tuning**, pick the instrument, then the tuning closest to the one you want.
2. Tap **+ New … tuning**. The dialog starts with the current tuning's strings.
3. Type a **Name**.
4. Use **−** and **+** on each string to change its note a semitone at a time.
   **Add string** and **Remove string** change how many strings it has (up to 10).
5. Tap **Save**. The tuning appears in the list with an **Edit** button, where you can change it or tap **Delete this tuning**.

### Check intonation

Intonation is whether the 12th fret plays exactly an octave above the open string. If it doesn't, chords high up
the neck sound out of tune even when the open strings are right.

<p align="center">
  <img src="docs/screenshots/intonation.png" width="300" alt="Intonation check result: A2 12th fret +10.2 cents, move the saddle back">
</p>

1. Tune the instrument first and take any capo off.
2. Open **Settings → Intonation → Check intonation**.
3. Tap the string to check.
4. Play it open and let it ring until the bar fills.
5. Fret the same string at the 12th fret, pressing lightly just behind the fret, and let it ring.
6. TrueNote shows how many cents sharp or flat the 12th fret is, and which way to move that string's saddle:
   - **Sharp**: move the saddle back, away from the neck.
   - **Flat**: move the saddle forward, towards the neck.

   Within a few cents is fine. Tap the string again to re-check after an adjustment, or pick another string.

### If the tuner misbehaves

- **The needle doesn't react to a quiet string, or jumps around in silence**: open **Settings → Sensitivity**.
  Pluck a string and watch the bar: it should pass the white line when you play and stay below it in silence.
  Raise the slider if it doesn't pass the line, lower it if silence does.
- **It shows the wrong string**: check the instrument and tuning in Settings, and the capo. For a string tuned far
  away from its target, use chromatic mode or a reference tone to get it close first.
- **Everything reads a few cents off**: check that the reference pitch is 440 Hz.

