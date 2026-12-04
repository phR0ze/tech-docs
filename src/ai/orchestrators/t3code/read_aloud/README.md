# Read Aloud <img style="margin: 6px 13px 0px 0px" align="left" src="../../../../data/images/logo_36x36.png" />

Have a Jarvis-like voice read Claude's replies in [T3 Code](../README.md) out loud at a configurable
speed, using a Claude Code `Stop` hook and the local Kokoro text-to-speech model.

### Quick links
- [.. up dir](..)
- [Overview](#overview)
  - [What gets spoken](#what-gets-spoken)
  - [Limitations](#limitations)
- [Options](#options)
  - [Delivery](#delivery)
  - [Voices](#voices)
  - [Speed](#speed)
  - [Playback](#playback)
- [Install](#install)
  - [NixOS](#nixos)
  - [Other systems](#other-systems)
- [Usage](#usage)
  - [Commands](#commands)
  - [Test](#test)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)

## Overview
T3 Code `0.1.13` (December 2026) has [dictation](../README.md#voice-transcription) but can't read
replies aloud. T3 Code runs the Claude Code CLI with your user settings, so a Claude Code hook can do it:

1. Claude finishes its turn in a T3 Code thread, or any other interactive Claude Code session
2. Claude Code runs `jarvis hook` and passes it the reply as `last_assistant_message`
3. The hook exits silently if muted, or if the session is a scripted run (see
   [Limitations](#limitations))
4. Otherwise it converts the Markdown to plain sentences and hands them to a detached process
5. That process generates speech with Kokoro and streams it to PipeWire's `pw-cat` one sentence at a
   time

Speech starts roughly 1.2 seconds after the reply on a 6-core desktop CPU with no GPU: about 1 second
to load the model, which happens for every reply, then 150 ms for the first sentence. Text and audio
never leave the machine.

**References**
* [Jarvis source in nixos-config](https://github.com/phR0ze/nixos-config/tree/main/modules/apps/dev/claude/jarvis)
* [Claude Code hooks](https://code.claude.com/docs/en/hooks)
* [Kokoro voices](https://huggingface.co/hexgrad/Kokoro-82M/blob/main/VOICES.md)
* [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)

### What gets spoken
* Only the final message of each turn, not thinking, progress updates or tool output
* Code blocks, tables, images, HTML tags and emoji are dropped
* Links become their label, bare URLs become "link" and paths become their last component
* Replies from different threads queue and play one after another

### Limitations
* **Claude only** - other providers would need their own hook
* **Interactive sessions only** - T3 Code, `claude` in a terminal and IDE sessions are spoken,
  including threads started by other agents. Scripted runs are skipped by their
  `CLAUDE_CODE_ENTRYPOINT`: `claude -p` (`sdk-cli`), the Agent SDKs (`sdk-*`), `claude mcp serve` and
  GitHub Actions. A `claude -p` started from inside a T3 Code thread inherits `t3-code` and is spoken.
* **Host audio** - plays on the machine running the agent, not on a phone or remote client
* **No length limit** - long replies are read in full
* **No barge-in** - sending a new message doesn't stop the current speech, use `jarvis stop`
* **Wireless headsets clip the start** - see [Troubleshooting](#troubleshooting)

## Options

### Delivery
| Option | Starts automatically | Agents | Clients | Speed
|--------|----------------------|--------|---------|------
| `Stop` hook (this page) | Yes | Claude | Agent's host | `0.5`-`2.0` length scale
| T3 Code read aloud, [PR #35910](https://github.com/pingdotgg/t3code/pull/35910) | No, button per reply | All | Web, desktop, mobile | `0.75`, `1`, `1.25`, `1.5`

The PR was still open in December 2026. It supports system voices, hosted providers and local models
including the same Kokoro British voices, so the voice used here carries over if it ships.

### Voices
Compared on the same text. Harmonic-to-noise ratio (HNR) is a rough guide to how clean the speech
is; higher is cleaner, but pitch and breathiness also affect it so listen before choosing.

| Voice | Engine | HNR | Notes
|-------|--------|-----|------
| `bm_george` | Kokoro | 13.9 dB | British male, cleanest measured
| `bm_daniel` | Kokoro | 10.9 dB | British male, ***used here***
| `bm_fable` | Kokoro | 9.1 dB | British male
| `bm_lewis` | Kokoro | 7.1 dB | British male
| `northern_english_male` | Piper | 9.4 dB | British male
| `alan` | Piper | 8.7 dB | British male
| [Jarvis_Real](https://github.com/gstratto75/Jarvis_Real) | Piper | 8.9 dB | Imitates the actor, no license, some words are off
| [jgkawell/jarvis](https://huggingface.co/jgkawell/jarvis) high | Piper | 6.8 dB | Noisy
| [jgkawell/jarvis](https://huggingface.co/jgkawell/jarvis) medium | Piper | 6.3 dB | Noisy

* `DEFAULT_SID` in `jarvis.py` selects the voice: `24` is `bm_daniel`, `25` `bm_fable`, `26`
  `bm_george` and `27` `bm_lewis`
* The `jgkawell/jarvis` noise is in the model's speech itself. Lower noise settings, disabling
  normalization and denoising didn't fix it.
* `jgkawell/jarvis` is labelled MIT, but Piper's maintainer
  [declined to host it](https://huggingface.co/rhasspy/piper-voices/discussions/11) as the training
  audio may be copyrighted

**Licenses** - the sherpa-onnx Kokoro archive bundles three:

| Part | Used for | License
|------|----------|--------
| `model.onnx`, `voices.bin` | The model and its 54 voices, including `bm_daniel` | Apache 2.0
| `espeak-ng-data/` | Pronouncing words missing from the lexicon | GPL-3.0+ (eSpeak NG)
| `dict/` | Chinese word segmentation, unused for English | MIT (jieba)

All allow personal and commercial use. The GPL only adds obligations when redistributing the data,
which the setup below doesn't do: each machine downloads it from upstream.

**WARNING** Kokoro-FastAPI [reports](https://github.com/remsky/Kokoro-FastAPI) that the
`hexgrad/Kokoro-82M` Hugging Face account was taken over, so use checksum verified weights.

### Speed
Set the speed in Kokoro rather than stretching the audio afterwards. Stretching finished audio to
1.25× sounded lossy and noisy. Kokoro's ***length scale*** is inverse, lower is faster, and isn't
linear. Measured with `bm_daniel`:

| Length scale | Actual speed
|--------------|-------------
| `1.0`        | 1.00×
| `0.8`        | 1.17×
| `0.75`       | 1.31× (default)
| `0.7`        | 1.51×
| `0.65`       | 1.56×

### Playback
* **`pw-cat`, not `mpv`** - `mpv` appends about 100 ms of loud noise to the end of raw audio read
  from a pipe whenever it converts it (channels or sample rate), heard as static as each reply ends.
  Padding the stream with silence didn't stop it. PipeWire's own `pw-cat` plays the same stream
  cleanly.
* **Stereo, not mono** - Kokoro outputs mono, which PipeWire plays only on the center channel of a
  surround output, silent when the speakers are on the front jack. Jarvis duplicates it to stereo,
  which plays on the front left and right and is mixed back down on a mono headset.
* **Model loaded per reply** - a resident service holding the model would cut the start to about
  0.2 s but keep ~550 MB in memory. Rewriting in a compiled language would save only the ~80 ms of
  Python startup and imports, as the model load and synthesis are sherpa-onnx's C++ either way.

## Install

### NixOS
My [nixos-config](https://github.com/phR0ze/nixos-config/tree/main/modules/apps/dev/claude/jarvis)
packages all of it; enabling the Claude Code module's option is the whole install:
```nix
apps.dev.claude.jarvis.enable = true;
```
This builds the `jarvis` package and adds the `Stop` hook to `~/.claude/settings.json`:

| File | Purpose
|------|--------
| `jarvis.py` | The program
| `jarvis.nix` | Wraps it with a Python environment (`numpy`, `sherpa-onnx`) and `pw-cat`
| `kokoro.nix` | The Kokoro v1.0 archive from the sherpa-onnx releases, pinned by SHA-256

The build downloads the ~335 MB archive once. The model takes about 384 MB in the Nix store and the
Python environment roughly 700 MB more. Start a new thread afterwards so Claude Code reads the new
hook.

**Note** the hook doesn't use `"async": true`. Claude Code sends async hooks `SIGTERM` when it exits,
which cuts the speech off; `jarvis hook` detaches itself and returns in about 40 ms instead.

### Other systems
Linux with Nix and PipeWire:
1. Download the model and verify it before extracting
   ```bash
   mkdir -p ~/.local/share/jarvis-tts && cd ~/.local/share/jarvis-tts
   curl -fLO https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/kokoro-multi-lang-v1_0.tar.bz2
   echo "60703707bc05ccd48d60e1eb723f38b07d6e474795a0b6a588d7220400e0f7a4  kokoro-multi-lang-v1_0.tar.bz2" | sha256sum -c
   tar xjf kokoro-multi-lang-v1_0.tar.bz2 && mv kokoro-multi-lang-v1_0 model && rm kokoro-multi-lang-v1_0.tar.bz2
   ```
2. Build the Python environment; the output link keeps Nix from garbage collecting it
   ```bash
   nix build --impure -o ~/.local/share/jarvis-tts/python --expr \
     'with import (builtins.getFlake "nixpkgs") {}; python3.withPackages (p: [ p.sherpa-onnx p.numpy ])'
   ```
3. Save [jarvis.py](https://github.com/phR0ze/nixos-config/blob/main/modules/apps/dev/claude/jarvis/jarvis.py)
   as `~/.local/share/jarvis-tts/jarvis.py`
4. Save as `~/.local/bin/jarvis` and make it executable; `JARVIS_MODEL` points the program at the
   model instead of the Nix store path it's built with
   ```bash
   #!/usr/bin/env bash
   export JARVIS_MODEL="$HOME/.local/share/jarvis-tts/model"
   exec "$HOME/.local/share/jarvis-tts/python/bin/python3" -I "$HOME/.local/share/jarvis-tts/jarvis.py" "$@"
   ```
5. Merge into `~/.claude/settings.json`
   ```json
   {
     "hooks": {
       "Stop": [
         {
           "hooks": [
             { "type": "command", "command": "/home/<username>/.local/bin/jarvis hook", "timeout": 10 }
           ]
         }
       ]
     }
   }
   ```

## Usage

### Commands
Run from any terminal on the machine running the agent.

| Command              | Effect
|----------------------|-------------------------------------------------------
| `jarvis on`          | Unmute
| `jarvis off`         | Stop and mute until turned back on, across reboots
| `jarvis stop`        | Stop current and queued speech, later replies still play
| `jarvis speed`       | Show the length scale
| `jarvis speed 0.8`   | Set the length scale, applies to speech that hasn't started yet
| `jarvis say "Hello"` | Speak text directly
| `jarvis text < file` | Print what would be spoken for a Markdown file

Mute state and speed are stored in `~/.config/jarvis-tts`.

### Test
1. Check playback with `jarvis say "Good evening, sir"`
2. Start a new thread in T3 Code and send `Say hello in two sentences`

## Troubleshooting
* **`say` is silent** - playback problem; check the default output with `wpctl status`
* **`say` works but threads are silent** - run `jarvis on`, check the `Stop` hook and start a new
  thread; scripted sessions are skipped on purpose
* **Start of speech missing on a wireless headset** - DECT headsets such as the Plantronics Savi only
  bring the radio link up once audio starts, which takes a second or two, and drop what plays
  meanwhile. Long replies lose their first words; a phrase shorter than that, like a short `say`, can
  be lost entirely. Speakers and wired headsets are unaffected.
* **Render to a file** - test without speakers
  ```bash
  JARVIS_WAV=/tmp/out.wav jarvis say "Good evening, sir"
  ```

## Uninstall
* **NixOS** - remove `apps.dev.claude.jarvis.enable` and rebuild; the hook goes with it
* **Other systems** - remove the `Stop` hook from `~/.claude/settings.json` first, so Claude Code
  doesn't call a missing command, then the files
  ```bash
  rm -r ~/.local/bin/jarvis ~/.local/share/jarvis-tts
  ```

Either way `~/.config/jarvis-tts` holds only the mute state and speed: `rm -r ~/.config/jarvis-tts`.
