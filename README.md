# VoiceKit

Consistent character voices, generated locally on an Apple Silicon Mac.

VoiceKit is a small, tested workflow for coding agents (Claude Code, Codex and others) and for
people. You describe a character's voice in plain English, then generate as many spoken lines in
that same voice as you need, with directions like whispers, excitement or pauses written into the
text.

Everything runs on your own machine with [mlx-audio](https://github.com/Blaizzy/mlx-audio). There
are no API keys or cloud services.

## How it works

1. **Design a voice.** [Qwen3-TTS VoiceDesign](https://huggingface.co/mlx-community/Qwen3-TTS-12Hz-1.7B-VoiceDesign-bf16)
   turns a description ("a warm, confident Australian newsreader…") into a short reference clip.
2. **Speak in that voice.** [Fish Audio Drama 3](https://fish.audio/drama-3/) clones the reference
   clip and speaks any new line in the same voice, following inline delivery cues:

   ```
   <whisper>Lets have a chat with the synthetic duo themselves.</whisper> [suddenly thrilled, voice jumping up] Meno and Pasi, everyone!
   ```

## Requirements

- An Apple Silicon Mac.
- [uv](https://docs.astral.sh/uv/), with mlx-audio 0.6.10 or later: `uv tool install mlx-audio`.
- Enough memory and disk for the models, which download on first use. The 8-bit Drama 3 model needs
  about 39 GB of disk and peaks at about 46 GB of memory. A 4-bit version needs about 22 GB of disk
  and 28 GB of memory, with very similar results.

## Usage

**With a coding agent:** open this folder in your agent and ask for what you want, e.g. *"make a
reference voice for a gruff old sea captain, then have him say these three lines"*. The agent
follows [AGENTS.md](AGENTS.md); Claude Code reads it through [CLAUDE.md](CLAUDE.md).

**By hand:** run the two commands in [AGENTS.md](AGENTS.md) from the repository root. Reference
clips go to `voice_refs/` and spoken lines to `generated_tracks/`.

## What's in AGENTS.md

- The exact commands for both steps, pinned to an mlx-audio version that supports Drama 3. Older
  installs, which are easy to have lying around on `PATH`, fail at the cloning step.
- How to direct delivery with Drama 3's `[bracketed]` directions and paired tags such as
  `<whisper>…</whisper>`, `<slow>…</slow>` and `<stress>…</stress>`.
- Measured results for each cue: which ones work, which don't (`[whispers]` doesn't actually
  whisper), and pitfalls to avoid (`[pause]` right before `<whisper>` can drop the rest of the line).

## Licences

The contents of this repository are released under the [MIT License](LICENSE). The repository holds
documentation only; the models are downloaded separately and keep their own licences, so check each model's page before using its output commercially. Fish Audio Drama 3 is
released under the
[Fish Audio Community License](https://github.com/fishaudio/fish-speech/blob/main/LICENSE).
