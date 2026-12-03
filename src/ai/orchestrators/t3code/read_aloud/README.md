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
- [Install](#install)
  - [Voice model](#voice-model)
  - [Python environment](#python-environment)
  - [Program](#program)
  - [Launcher](#launcher)
  - [Claude Code hook](#claude-code-hook)
- [Usage](#usage)
  - [Commands](#commands)
  - [Test](#test)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)

## Overview
T3 Code `0.1.13` (December 2026) has [dictation](../README.md#voice-transcription) but can't read
replies aloud. T3 Code runs the Claude Code CLI with your user settings, so a Claude Code hook can do it:

1. Claude finishes its turn in a T3 Code thread
2. Claude Code runs `jarvis hook` and passes it the reply as `last_assistant_message`
3. The hook exits silently if muted, or if `CLAUDE_CODE_ENTRYPOINT` isn't `t3-code`
4. Otherwise it converts the Markdown to plain sentences and hands them to a detached process
5. That process generates speech with Kokoro and streams it to `mpv` one sentence at a time

Speech starts roughly 1-2 seconds after the reply on a 6-core desktop CPU with no GPU. Text and audio
never leave the machine.

**References**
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
* **All Claude threads** - applies to every project, including threads started by other agents
* **Host audio** - plays on the machine running the agent, not on a phone or remote client
* **No length limit** - long replies are read in full
* **No barge-in** - sending a new message doesn't stop the current speech, use `jarvis stop`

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

* The `jgkawell/jarvis` noise is in the model's speech itself. Lower noise settings, disabling
  normalization and denoising didn't fix it.
* `jgkawell/jarvis` is labelled MIT, but Piper's maintainer
  [declined to host it](https://huggingface.co/rhasspy/piper-voices/discussions/11) as the training
  audio may be copyrighted
* Kokoro's weights are Apache 2.0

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

## Install
Linux with Nix, PipeWire or PulseAudio, and `mpv`. Uses about 384 MB for the model plus roughly
700 MB in the Nix store.

### Voice model
1. Download and verify the model
   ```bash
   mkdir -p ~/.local/share/jarvis-tts && cd ~/.local/share/jarvis-tts
   curl -fLO https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/kokoro-multi-lang-v1_0.tar.bz2
   echo "60703707bc05ccd48d60e1eb723f38b07d6e474795a0b6a588d7220400e0f7a4  kokoro-multi-lang-v1_0.tar.bz2" | sha256sum -c
   ```
2. Extract it once the checksum reports `OK`
   ```bash
   tar xjf kokoro-multi-lang-v1_0.tar.bz2
   mv kokoro-multi-lang-v1_0 model
   rm kokoro-multi-lang-v1_0.tar.bz2
   ```

### Python environment
The output link also keeps Nix from garbage collecting it.
```bash
nix build --impure -o ~/.local/share/jarvis-tts/python --expr \
  'with import (builtins.getFlake "nixpkgs") {}; python3.withPackages (p: [ p.sherpa-onnx p.numpy ])'
```

### Program
Save as `~/.local/share/jarvis-tts/jarvis.py`. `DEFAULT_SID` selects the voice: `24` is `bm_daniel`,
`25` `bm_fable`, `26` `bm_george` and `27` `bm_lewis`.
```python
"""Speak T3 Code replies with a local Kokoro voice. See `jarvis help`."""
import fcntl, json, os, re, signal, subprocess, sys
from pathlib import Path

HOME = Path.home()
MODEL = Path(__file__).resolve().parent / "model"
CONF = Path(os.environ.get("XDG_CONFIG_HOME") or HOME / ".config") / "jarvis-tts"
RUN = Path(os.environ["XDG_RUNTIME_DIR"])
DEFAULT_SCALE = 0.75  # Kokoro length scale, lower is faster
DEFAULT_SID = 24      # bm_daniel
USAGE = """usage: jarvis <command>
  hook         read Claude Code Stop hook JSON on stdin and speak the reply
  say TEXT     speak text
  stop         stop everything being spoken or queued
  on | off     enable or disable speaking replies
  speed [N]    show or set the length scale, 0.5-2.0, lower is faster"""


def scale():
    try:
        value = float((CONF / "speed").read_text())
        return value if 0.5 <= value <= 2.0 else DEFAULT_SCALE
    except (OSError, ValueError):
        return DEFAULT_SCALE


def speakable(md):
    out, fence = [], None
    for line in md.splitlines():
        m = re.match(r"\s*(`{3,}|~{3,})", line)
        if m:
            mark = m.group(1)
            if fence is None:
                fence = mark
            elif mark[0] == fence[0] and len(mark) >= len(fence):
                fence = None
            continue
        if fence or re.match(r"\s*\|", line) or re.match(r"\s*([-*_]\s*){3,}$", line):
            continue
        out.append(line)
    text = "\n".join(out)
    text = re.sub(r"<!--.*?-->|</?[a-zA-Z][^>\n]*>", "", text, flags=re.S)
    text = re.sub(r"!\[[^\]]*\]\([^)]*\)", "", text)
    text = re.sub(r"\[([^\]]*)\]\([^)]*\)", r"\1", text)
    text = re.sub(r"https?://\S*[^\s.,;:!?)]", "link", text)
    # Say only the last part of a path
    text = re.sub(r"(?<![\w.])(?:~|\.{1,2})?/(?:[\w.@+-]+/)+([\w.@+-]*)", r"\1", text)
    lines = []
    for line in text.splitlines():
        line = re.sub(r"^\s*(?:>\s*)*(?:#+\s+|[-*+]\s+(?:\[[ xX]\]\s+)?|\d+[.)]\s+)?", "", line)
        line = re.sub(r"[*`]+|~~", "", line)
        line = re.sub(r"\s*(?:→|->|=>)\s*", " to ", line)
        line = re.sub(r"[\U0001F000-\U0001FAFF☀-➿️]", "", line).strip()
        if line:
            lines.append(line if line[-1] in ".!?:,;" else line + ".")
    return "\n".join(lines)


def speak(text):
    import numpy as np
    import sherpa_onnx as so

    lock = open(RUN / "jarvis-tts.lock", "w")
    pidfile = RUN / f"jarvis-tts.{os.getpid()}.pid"
    pidfile.touch()  # registered before waiting, so stop also clears the queue
    player = None

    def quit_now(*_):
        if player:
            player.kill()
        pidfile.unlink(missing_ok=True)
        os._exit(0)

    signal.signal(signal.SIGTERM, quit_now)
    try:
        fcntl.flock(lock, fcntl.LOCK_EX)  # one thread speaks at a time
        if os.environ.get("JARVIS_HOOK") and (CONF / "off").exists():
            return
        tts = so.OfflineTts(so.OfflineTtsConfig(
            model=so.OfflineTtsModelConfig(
                kokoro=so.OfflineTtsKokoroModelConfig(
                    model=str(MODEL / "model.onnx"), voices=str(MODEL / "voices.bin"),
                    tokens=str(MODEL / "tokens.txt"), data_dir=str(MODEL / "espeak-ng-data"),
                    lexicon=str(MODEL / "lexicon-gb-en.txt"), length_scale=scale()),
                num_threads=6),
            max_num_sentences=1))
        player = subprocess.Popen(
            ["mpv", "--no-config", "--no-video", "--really-quiet", "--no-terminal",
             *os.environ.get("JARVIS_MPV_ARGS", "").split(),
             "--demuxer=rawaudio", f"--demuxer-rawaudio-rate={tts.sample_rate}",
             "--demuxer-rawaudio-channels=1", "--demuxer-rawaudio-format=s16le", "-"],
            stdin=subprocess.PIPE)

        def chunk(samples, _progress):
            pcm = (np.clip(samples, -1, 1) * 32767).astype("<i2")
            try:
                player.stdin.write(pcm.tobytes())
                player.stdin.flush()
            except BrokenPipeError:
                return 0
            return 1

        tts.generate(text, sid=DEFAULT_SID, speed=1.0, callback=chunk)
        try:
            player.stdin.close()
        except BrokenPipeError:
            pass
        player.wait()
    finally:
        pidfile.unlink(missing_ok=True)


def stop():
    for pidfile in RUN.glob("jarvis-tts.*.pid"):
        pid = int(pidfile.name.split(".")[1])
        try:
            cmd = Path(f"/proc/{pid}/cmdline").read_bytes()
            if b"jarvis.py" in cmd:  # never signal a reused pid
                os.kill(pid, signal.SIGTERM)
                continue
        except (OSError, ProcessLookupError):
            pass
        pidfile.unlink(missing_ok=True)


def main(argv):
    cmd = argv[0] if argv else "help"
    if cmd == "hook":
        data = json.load(sys.stdin)
        if os.environ.get("CLAUDE_CODE_ENTRYPOINT") != "t3-code" or (CONF / "off").exists():
            return
        text = speakable(data.get("last_assistant_message") or "")
        if text:
            # Detach: Claude terminates hook processes when its session exits
            child = subprocess.Popen(
                [sys.executable, "-I", os.path.abspath(__file__), "speak-stdin"],
                stdin=subprocess.PIPE, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                start_new_session=True, env={**os.environ, "JARVIS_HOOK": "1"})
            child.stdin.write(text.encode())
            child.stdin.close()
    elif cmd == "speak-stdin":
        speak(sys.stdin.read())
    elif cmd == "say" and len(argv) > 1:
        speak(speakable(" ".join(argv[1:])))
    elif cmd == "stop":
        stop()
    elif cmd in ("on", "off"):
        CONF.mkdir(parents=True, exist_ok=True)
        if cmd == "off":
            (CONF / "off").touch()
            stop()
        else:
            (CONF / "off").unlink(missing_ok=True)
    elif cmd == "speed":
        if len(argv) > 1:
            value = float(argv[1])
            if not 0.5 <= value <= 2.0:
                sys.exit("speed must be between 0.5 and 2.0")
            CONF.mkdir(parents=True, exist_ok=True)
            (CONF / "speed").write_text(f"{value}\n")
        print(scale())
    elif cmd == "text":  # debugging: show what would be spoken
        print(speakable(sys.stdin.read()))
    else:
        print(USAGE)


main(sys.argv[1:])
```

### Launcher
Save as `~/.local/bin/jarvis` and make it executable with `chmod +x ~/.local/bin/jarvis`
```bash
#!/usr/bin/env bash
exec "$HOME/.local/share/jarvis-tts/python/bin/python3" -I "$HOME/.local/share/jarvis-tts/jarvis.py" "$@"
```

### Claude Code hook
Merge into `~/.claude/settings.json`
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

**Note** don't use `"async": true` in place of detaching. Claude Code sends async hooks `SIGTERM` when
it exits, which cuts the speech off. The program detaches itself and returns in about 40 ms instead.

## Usage

### Commands
Run from any terminal on the machine running the agent. Use the full path `~/.local/bin/jarvis` where
`~/.local/bin` isn't on your `PATH`, which can be the case in T3 Code's terminal panel.

| Command              | Effect
|----------------------|-------------------------------------------------------
| `jarvis on`          | Unmute
| `jarvis off`         | Stop and mute until turned back on
| `jarvis stop`        | Stop current and queued speech
| `jarvis speed`       | Show the length scale
| `jarvis speed 0.8`   | Set the length scale, applies to speech that hasn't started yet
| `jarvis say "Hello"` | Speak text directly
| `jarvis text < file` | Print what would be spoken for a Markdown file

Mute state and speed are stored in `~/.config/jarvis-tts`.

### Test
1. Check playback with `jarvis say "Good evening, sir"`
2. Start a new thread in T3 Code and send `Say hello in two sentences`

## Troubleshooting
* **`say` is silent** - playback problem; check the default audio output and that `mpv` is installed
* **`say` works but threads are silent** - run `jarvis on`, check the `Stop` hook and start a new thread
* **Render to a file** - use `mpv`'s PCM output to test without speakers
  ```bash
  JARVIS_MPV_ARGS="--ao=pcm --ao-pcm-file=/tmp/out.wav" jarvis say "Good evening, sir"
  ```

## Uninstall
1. Remove the `Stop` hook from `~/.claude/settings.json` first, so Claude Code doesn't call a missing
   command
2. Remove the files
   ```bash
   rm -r ~/.local/bin/jarvis ~/.local/share/jarvis-tts ~/.config/jarvis-tts
   ```
