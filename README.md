<h1 align="center">Steinberg Spectralayers - Spectral Audio Editing and Repair on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ff8c00?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Steinberg Spectralayers - spectral editing, audio repair, noise reduction, sound isolation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Steinberg Spectralayers on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://apirock951.github.io/steinberg-spectralayers/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Steinberg Spectralayers

Steinberg Spectralayers is spectral audio editing software from Steinberg Media Technologies. It displays audio as a frequency-over-time spectrogram, letting you select and edit individual sounds inside a mix with layer-based tools for repair, restoration, and sound design.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD multi-core, SSE4.2 | Quad-core or higher, recent generation |
| RAM | 8 GB | 16 GB or more for long files |
| GPU | OpenGL 2.1 capable | Dedicated GPU, OpenGL 3.3 or higher |
| Storage | 4 GB free for install | SSD with room for large WAV/FLAC projects |
| Project files | 44.1 kHz to 192 kHz WAV/AIFF/FLAC | Same, with scratch disk on a separate drive |

## Recipes

### Recipe 1: Remove a background hum from a vocal take

Strip steady low-frequency buzz without dulling the voice.

1. Open the file, then choose **Layer > Add Layer from File** so the original stays untouched.
2. With the **Rectangle Selection** tool, drag over the hum band in the spectrogram, usually 50 Hz or 60 Hz plus its first harmonics.
3. Press **Delete** and set the healing option in the dialog to interpolate from surrounding spectral content.
4. Audition, then commit with **Layer > Render**.

**Gotcha:** Over-wide selections cut the vocal fundamental, so zoom vertically and keep the band narrow.

### Recipe 2: Isolate a single instrument into its own layer

Split one instrument out of a full mix for remixing or sampling.

1. Select the whole file with **Ctrl+A**, then run **Edit > AI Stem Separation** and choose the instrument group.
2. Switch to the **Layers** panel and mute everything except the new stem layer.
3. Use the **Magic Wand** tool on leftover bleed and press **Delete**.
4. Export that layer alone via **File > Export > Export Layer**.

**Gotcha:** Separation quality drops fast on lossy MP3 sources, so work from the highest bitrate copy available.

### Recipe 3: Clean up a click or cough in a live recording

Repair a short transient that lands over the music.

1. Draw a tight selection around the event with the **Rectangle Selection** tool while zoomed to sample level.
2. Use **Edit > Heal** to replace the region with interpolated audio from both sides.
3. If residue remains, apply **Edit > Spectral Repair** and set the surrounding context size.
4. Crossfade the boundaries with the **Fade In** and **Fade Out** envelope handles.
​
**Gotcha:** Selections over about 100 ms rarely heal cleanly, so split longer noises into separate passes.

### Recipe 4: Reduce broadband hiss on a dialogue track

Lower constant noise floor while keeping consonants intact.

1. Select a noise-only region and run **Edit > Noise Reduction > Capture Noise Print**.
2. Select the full track and reopen **Noise Reduction** to apply the captured profile.
3. Dial the reduction amount back until speech stays natural, then preview the whole file.
4. Choose **Apply** and compare against the untouched layer using the **A/B** shortcut.
​
**Gotcha:** Aggressive settings cause metallic artifacts, so leave a few dB of noise rather than over-reducing.

### Recipe 5: Remove a spoken word from a sung vocal

Erase a stray spoken interjection that overlaps the melody.

1. Zoom into the spectrogram and select the speech with a **Lasso Selection** around its harmonics.
2. Press **Delete** with **Harmonic** healing enabled to rebuild the singer's sustained notes underneath.
3. If harmonics are missing, paint them back with the **Frequency Repair** brush.
4. Preview at the native sample rate and check for smeared consonants.

**Gotcha:** Speech and song harmonics overlap heavily, so verify at slow playback speed before rendering.

### Recipe 6: Export processed layers as separate stems

Deliver cleaned audio and repaired layers to a mix engineer.

1. In the **Layers** panel, name each layer clearly and check its solo state.
2. Open **File > Export > Export Layers** and pick WAV or FLAC.
3. Set bit depth, sample rate, and naming pattern per layer.
4. Confirm the target folder and start the batch render.

**Gotcha:** Muted layers are skipped by default, so unmute everything you intend to export first.

## FAQ

### Does Spectralayers edit audio destructively?

Edits are applied to layers inside the open project, so the source file changes only after you export or save over it.

### Can Spectralayers open a file from a video editor?

It works on WAV, AIFF, FLAC, and other audio files, so extract the audio from the video first and import that.

### What does the AI Stem Separation feature require?

It runs locally on your CPU and benefits from more RAM, and it works best on full-mix stereo sources with clear separation.

### Does Spectralayers integrate with a DAW?

Yes, it can host ARA2 in compatible DAWs on Windows, letting you edit spectrally from inside the host session.

## Notes

Steinberg, Spectralayers, and Cubase are trademarks of Steinberg Media Technologies GmbH. Windows is a trademark of Microsoft Corporation. All other product names belong to their respective owners. This page is informational and not affiliated with or endorsed by Steinberg.

<!-- m:650c8fb80f -->

