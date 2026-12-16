# CRUSH//WAVE

Mini studio bit crusher. Single HTML file, no dependencies, runs client-side in the browser.

## What it does

Web Audio bit crusher with a parametric EQ, drive, tone, dry/wet, and output stage, followed by a soft-clip saturator. Signal chain:
## input → drive (soft saturation) → EQ → crusher (bit depth + sample rate reduction) → tone (low-pass) → dry/wet mix → output → saturator

- **Spectral Node**: drag a point on screen to set EQ frequency and gain at once, over a live spectrum. Q/width is a separate control.
- **Source**: drop an audio file (wav/mp3/m4a/ogg) anywhere on the page, or route live mic input. Waveform view, input meter and clip light.
- **Crusher**: continuous bit depth (1–16) and sample rate decimation. BYPASS for an instant A/B, RANDOMIZE for a new sound.
- **Capture**: records the fully processed output and exports a 16-bit stereo WAV.
- **Shortcuts**: SPACE play/pause, B bypass, R record, L loop, M mic, N randomise. Settings survive a reload.

Gain staging: a tanh curve normalised to full scale has a slope of `k/tanh(k)` at zero, so a "0 dB" setting would add about +7 dB. Both saturators scale their input by `tanh(k)/k`, so 0 dB is flat and only the peaks bend.

Runs on an AudioWorklet when available, with a ScriptProcessor fallback for older browsers. Parameter updates go through `postMessage` rather than AudioParam automation, since k-rate params don't behave consistently across engines.

## Usage

Open `crushwave.html` in a browser, or launch from here. Tap to power on (required for audio context autoplay rules).
Android APK is available under releases. 
