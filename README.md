# VocRB

Free AI text-to-speech and voice cloning, as a real desktop application (native Qt window, no browser), powered by [VoxCPM2](https://github.com/OpenBMB/VoxCPM). No account, no subscription, works offline after the first model download.

- **29 speech languages** including **Khmer**, **English** and **Chinese** (plus Japanese, Korean, Vietnamese, Lao, Burmese, Indonesian, Malay, Tagalog, Hindi, Arabic, Hebrew, Turkish, French, Spanish, German, Italian, Portuguese, Russian, Dutch, Polish, Swedish, Danish, Norwegian, Finnish, Greek and Swahili). Thai is intentionally not included. The language is detected from your text; the picker just loads a sample sentence.
- **14 interface languages**: English, Khmer, Chinese, Japanese, Korean, Vietnamese, Indonesian, Hindi, Arabic, French, Spanish, German, Russian, Portuguese (menu at the top right).
- **14 named voices** that **always sound the same**, each shown as name + female/male + tone: Mia, Grace, Zoe, Nora, Luna, Rose, Lily (female) and Alex, Leo, Marcus, Oliver, Walter, Ben, Pip (male), plus a Custom voice you describe yourself. *Preview voice* lets you hear one before using it.
- **Voice models** (Settings > AI engine): VoxCPM2 (30 languages, 5.0 GB), or [VoxPocket Khmer](https://huggingface.co/muyleanging/VoxPocket-TTS-Khmer) (Khmer and English, 3.5 GB) for computers with a small graphics card. Both are Apache-2.0. ★ marks the one that suits the computer; an interrupted download goes on where it stopped.
- **Voices settings** (Settings > Voices): choose the microphone or the computer's sound to record from; add, hear and delete voices.
- **Voice dashboard**: female and male voices in two columns, including 34 recorded voice profiles (`profiles` folder, part of the installer). ▶ plays a voice at once without generating, *Add voice* adds your own recording, and the bin removes a voice (your own is deleted, one that comes with VocRB can be brought back with ↺).
- **Style presets** for every voice and for cloned voices: Storytelling, Happy, Sad, Energetic, Calm, Serious, News anchor, Excited, Angry, Whisper, Dramatic, Friendly, Documentary, Advertisement, Kids' story, Motivational, Tutorial. The voice stays the same, only the delivery changes. (With a cloned voice, a chosen style is used instead of the transcript.)
- **Cozy look, light and dark**: a soft cream-and-sage design with tactile buttons that ease into their hover colour and pages that fade in. The **Light / Dark** button in the top bar switches the theme (it is remembered; the first time it follows your system). The window never gets smaller than its contents, so no button is cut off.
- **Subtitles (SRT)**: every speech result also gets a `.srt` file next to the WAV (same name), and **Save subtitles (.srt)** saves a copy anywhere. Subtitles follow the voice and are re-timed when you apply a different speed.
- **SRT to Speech** (own tab): drop a `.srt` subtitle file on the window (or press *Choose SRT file…*) and VocRB speaks it for you, so there is nothing to type. It reads the **timestamps** and works out the **number of speakers**, each speaker's **gender** (male/female), the **tone** of every line (happy, sad, angry, whisper, excited ...) and the **punctuation**. Speakers come from labels such as `John:`, `[Mary]`, `NARRATOR:`, `>>` turns and the `-` dialogue dash; gender from titles, words and common first names (also in Khmer, Chinese, Japanese and other languages); tone from stage directions like `(whispering)`, punctuation (`!!`, `...`, ALL CAPS) and emotion words. Descriptions such as `[music]` or `[door slams]` are not read aloud. An SRT file contains only text and times, so all of this is a best guess: you can change the number of speakers, each speaker's gender and voice: for every speaker choose **Preset voice** (any of the 14 voices) or **Cloned voice** (a saved recording, or *+ Add a recording...*), and double-click a line to change its speaker or tone, or edit its text. **Every line can have a voice of its own**: press the person icon on the line (select several lines first to change them together); the icon is green on such a line. *Keep the subtitle timing* starts every line at its time stamp and speeds a long line up a little (up to 1.6x) so it fits; switch it off to read the lines one after another. Every line is cleaned after it is made (and any generated speech is protected from runaway noise): if the model keeps making noise after the text has ended, the extra part is cut off (and the line is made again if needed), silence at the edges is trimmed, clicks are faded out and the volume is levelled. The result is one audio file plus a new `.srt` with the real timing.
- **Quick to open, quick to speak**: the window opens in about a second; PyTorch and the voice model load in the background (the GPU badge and the recommended *Quality steps* appear a few seconds later). The model is loaded straight from the downloaded copy (no internet check at every start) and without first filling it with random numbers, which halves the loading time. Each voice's reference clip is prepared once and reused for every sentence and subtitle line. On a graphics card with less than 10 GB, VocRB keeps the model inside the card's own memory (the text table moves to normal memory and the work cache is sized to what one text part needs), which on a 6 GB card makes speech about 6x faster with exactly the same result. The *Seed* now really makes results repeatable.
- **Khmer that sounds Khmer**: every named voice also has a short Khmer sample (made once from the voice itself, so it is the same voice; the installer creates them, `python prepare.py` does it again). Khmer text read in the natural delivery continues from that sample, so it gets Khmer rhythm and pronunciation instead of the English sample's. With a Style chosen, or with a cloned voice, nothing changes. Deleting a voice's `_km1.wav` file in the `voices` folder makes its Khmer sample again; `KHMER_NATIVE = False` in `core.py` switches this off.
- **Natural subtitle speech**: subtitle lines that continue each other (one sentence split over two lines) are spoken as one phrase, so they get a natural intonation instead of two separate half-sentences; the result still has one subtitle per line. Lines read one after another get human pauses: a short breath after a comma, a longer one after a sentence, a little more when another speaker answers.
- **Faster**: the model loads and warms up in the background when VocRB starts, and the default *Quality steps* adapts to your computer (full quality on a strong GPU, fewer steps on a small GPU or CPU, which is much faster). On a small graphics card VocRB also uses shorter text parts, takes short breathers between parts so the screen stays responsive, skips the memory-hungry GPU optimiser and gives the memory back after each result; a strong GPU keeps the full-speed path. A graphics-card out-of-memory error is retried automatically after freeing memory.
- **Voice Cloning** from a recording in almost any format: WAV, MP3, **M4A**, AAC, FLAC, OGG, WMA, MP4... (converted automatically; the first 30 seconds are used). Add a transcript for a closer match. Drag a file onto the window, or use *New voice* (a file), *Record* (the microphone) or *Sample voice* (a voice that is already in VocRB). **Cloned voices are saved** in the Voice Cloning tab: pick one from the list next time, or remove it with its ✕ button.
- **Speed** (0.5x to 2x) and **pitch** (-12 to +12 semitones). Change them after generating and press *Apply*; no need to regenerate.
- A red **Cancel** button appears while something is generating and stops it immediately.
- Waveform timeline with play / pause / stop / click-to-seek. Every result is saved as a WAV file in `Documents\VocRB`.

## Install

### Windows 10 / 11 (64-bit)

Double-click **`Install VocRB (Windows).bat`** and wait until it says *VocRB is installed*.

It installs **Python 3.10, 3.11 and 3.12** (only the ones missing; per-user, no administrator needed; the downloads are signature-checked), creates a private environment with Python 3.12, installs the voice engine and the window toolkit (with the NVIDIA GPU build of PyTorch if you have an NVIDIA card; the Microsoft Visual C++ runtime too if it is missing, which may show one permission prompt), **downloads the voice model and creates all 14 voices** (so everything works the first time you open VocRB), and adds a **VocRB** shortcut to your Desktop and Start menu. pip steps use a private cache and retry automatically (this avoids "Permission denied" errors on some PCs). If the model download is interrupted, run the installer again (or `python prepare.py`); it continues where it stopped. Afterwards start VocRB from the shortcut or `Start VocRB.bat`. If a PyTorch helper library is ever damaged (an error such as *module 'sympy' has no attribute 'core'*), VocRB repairs it by itself the first time you generate and carries on (this needs an internet connection and takes about a minute).

No internet during install? Put `python-3.10.11-amd64.exe`, `python-3.11.9-amd64.exe` and `python-3.12.10-amd64.exe` into `installer\python-installers\` first. (The packages themselves still need internet.)

### macOS / Linux

```bash
./install_mac_linux.sh      # installs Python 3.10/3.11/3.12 + VocRB, adds a launcher
./run.sh                    # start VocRB
```

macOS uses Homebrew if present, otherwise the official python.org installers. Debian/Ubuntu use apt (the *deadsnakes* repository is added on Ubuntu if needed, and fonts plus the Qt libraries are installed); Fedora/RHEL use dnf. On other Linux distributions install the Python versions with `pyenv` or `uv`, then run the script again.

### Requirements

- About 8 GB of free disk space, and internet while installing (the voice model downloads from Hugging Face). After that VocRB works offline.
- A **NVIDIA GPU with about 8 GB VRAM** is recommended (Apple Silicon also works). Without a GPU VocRB runs on the CPU, which works but is slow. The badge at the top right shows what is used.

## Using it

1. Choose the **speech language**, then type or paste your text.
2. Pick a **voice** on the left (press *Preview voice* to hear it first). Set speed and pitch on the right.
3. Optionally choose a **Style**. Press **Generate speech**. The result plays automatically; use *Save a copy*, *Save subtitles (.srt)* or *Open folder*.
4. **From subtitles**: open *SRT to Speech*, drop your `.srt` file, check each speaker's gender and voice (or give single lines a voice of their own with the person icon), and press *Generate from SRT*.
5. **Voice Cloning**: choose, record or drop in 5-30 seconds of clean speech from one person, tick the consent box, press *Clone voice & generate*.

### Why the named voices stay consistent

The model invents a slightly different voice each time it is only given a text description. So VocRB creates each named voice **once** (the first time you use or preview it, with a fixed seed), saves it as a short reference clip in your settings folder, and then uses that clip for everything that voice says, in every language. If you edit a voice's description it becomes a Custom voice; the same description always gives the same voice. The installer creates all of them up front (`python prepare.py` does it again if needed). To remake a voice, delete its file in the `voices` folder inside `%APPDATA%\VocRB` (Windows), `~/Library/Application Support/VocRB` (macOS) or `~/.config/VocRB` (Linux).

Other tips: keep the same **Seed** (Advanced) for repeatable results; long text is split into sentences automatically; extreme speed/pitch values can sound slightly processed.

## Use it from Claude (Windows)

Claude Code or the Claude desktop app, on the same computer, can ask VocRB for the voice of a video it is making.

The top line of **Settings > Claude** shows the state: off, not connected, connected (Claude is closed), active (Claude is open), or making a voice now.

1. Open **Settings > Claude** and press **Connect Claude Code** or **Connect the Claude desktop app**.
2. Close Claude and open it again.
3. Ask, for example: *"Make a 30-second video about saving money, with the Actress 1 voice from VocRB, in Khmer."*

Claude gets one WAV and one SRT file per scene, with the exact durations and line times. VocRB opens by itself when
it is closed, your own work goes first, and **Cancel** also stops Claude's jobs. It works only on this computer (a
private Windows pipe with a key, no network port). Claude can use the voices in your list, but can't add or delete any.
Untick the box in Settings to switch it off.

## Options

`python app.py --device cpu|cuda|mps`, `--no-preload` (don't load the model until needed), `--output FOLDER`. Use a VoxCPM2 model you already have with `VOCRB_MODEL=/path/to/VoxCPM2`. If something goes wrong at startup, details are written to `vocrb.log` in the settings folder.

On Linux, install a font for your scripts (the installer does it on Debian/Ubuntu) so Khmer, Arabic and other scripts display properly.

## Add another interface language

Copy `lang/en.json` to `lang/<code>.json`, translate the values (keep the `{n}`, `{i}`, `{path}`, `{name}` placeholders), and set `"_name"`. It appears in the language menu automatically; any missing text falls back to English.

## Tests (no GPU, model or window needed)

```bash
python test_engine.py
python test_core.py
python test_claude_link.py   # Windows
python test_settings.py
```

Speed tips: on a computer without a good GPU, lower *Quality steps* (Advanced) for faster results; long texts are generated in parts, and *Cancel* stops instantly.

## Responsible use

VoxCPM forbids using cloning for impersonation, fraud or disinformation. Only clone voices you have permission to use and label AI-generated audio. Code and model weights are Apache-2.0.
