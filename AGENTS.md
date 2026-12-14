# VoiceKit - voice track creation

This file explains how to generate consistent character voice output, which has two parts to it:

1. Generating reference audio for a character.
2. Generating spoken tracks for a character using voice cloning of the character reference audio.

## Requirements

- An Apple Silicon Mac (MLX runs only on Apple Silicon).
- [uv](https://docs.astral.sh/uv/), with mlx-audio installed as a tool:
  `uv tool install mlx-audio` (or `uv tool upgrade mlx-audio` if it's already installed).
- **mlx-audio >= 0.6.10**. Older versions (e.g. 0.5.3) can run step 1 but fail step 2 with
  `ValueError: Model type fish_drama3 not supported for tts`, because the `fish_drama3` model
  architecture was only added in later releases.
- Memory and disk for the models, which download from Hugging Face on first use:

  | Model | Download | Peak memory while generating |
  | --- | --- | --- |
  | `Qwen3-TTS-12Hz-1.7B-VoiceDesign-bf16` (step 1) | ~4 GB | |
  | `fish-audio-drama-3-8bit` (step 2) | ~39 GB | ~46 GB |
  | `fish-audio-drama-3-4bit` (step 2, lower-memory option) | ~22 GB | ~28 GB |

  The 4-bit model is a drop-in replacement for machines without the memory for 8-bit. In a local
  comparison it matched the reference voice almost as closely, and differences were within normal
  take-to-take variation.

A Mac can easily have several mlx-audio installs (pip, conda, Homebrew Python, uv), and a bare
`mlx_audio.tts.generate` runs whichever comes first on `PATH`, which may be an old one. The
commands below go through `uvx --from 'mlx-audio>=0.6.10'` so they always pick a compatible
version (it reuses the installed uv tool when that one satisfies the version, so no extra download).

Run the commands from the repository root. Outputs go to `voice_refs/` and `generated_tracks/`,
which are git-ignored. Each run writes `audio_000.wav` and overwrites any existing file with that
name; add `--file_prefix <name>` (e.g. `--file_prefix newsreader`) to give outputs their own names.

## Generating reference audio for a character

```
uvx --from 'mlx-audio>=0.6.10' mlx_audio.tts.generate \
--model mlx-community/Qwen3-TTS-12Hz-1.7B-VoiceDesign-bf16 \
--text "You've called SKC Future Industries. Home of the synthetic pop duo \"Statues of Daedalus\" and other computational creations." \
--instruct "A warm, confident and highly educated Australian newsreader voice with an and professional but friendly tone and clear mid-range voice and steady pacing." \
--lang_code "English" \
--output_path "voice_refs"
```

## Generating spoken tracks using voice cloning

```
uvx --from 'mlx-audio>=0.6.10' mlx_audio.tts.generate \
--model mlx-community/fish-audio-drama-3-8bit \
--text 'Lets have a chat with the synthetic duo themselves. Meno and Pasi, everyone!' \
--ref_audio ./voice_refs/audio_000.wav \
--ref_text "You've called SKC Future Industries. Home of the synthetic pop duo \"Statues of Daedalus\" and other computational creations." \
--output_path "generated_tracks"
```

### Adding delivery cues for Fish Audio Drama 3

Follow Fish's own guidance: <https://fish.audio/drama-3/>. Drama 3 does not accept `--instruct`
or `--speed`; delivery is directed inline in `--text`, and cues are never spoken aloud. There are
two forms, and they can be mixed freely in one line:

- **`[bracketed]` directions and sounds**, placed exactly where they should happen. These can
  be natural-language directions covering emotion, intent, pacing or who is being addressed
  (e.g. `[warm and relaxed, like talking to an old friend]`, `[suddenly thrilled, voice jumping up]`,
  `[defensive, slightly uneasy tone]`) or sounds and beats (e.g. `[sigh]`, `[laugh]`, `[pause]`).
- **Paired tags** around specific words; they apply only to the words they wrap. Fish documents
  `<whisper>...</whisper>`, `<stress>...</stress>` and `<slow>...</slow>`. (Fish's editor also
  offers Emphasis, Soft, Faster and Forceful, but their tag names aren't documented.)

Example: a whispered sentence, then a natural-language direction for an excited reveal (in local
testing, 4 of 4 takes were complete, 3 fully whispered and 3 with a strong pitch jump):

```
uvx --from 'mlx-audio>=0.6.10' mlx_audio.tts.generate \
--model mlx-community/fish-audio-drama-3-8bit \
--text '<whisper>Lets have a chat with the synthetic duo themselves.</whisper> [suddenly thrilled, voice jumping up] Meno and Pasi, everyone!' \
--ref_audio ./voice_refs/audio_000.wav \
--ref_text "You've called SKC Future Industries. Home of the synthetic pop duo \"Statues of Daedalus\" and other computational creations." \
--output_path "generated_tracks"
```

What we measured locally with the newsreader reference voice (small samples, 2-10 takes per cue):

| Cue | Result |
| --- | --- |
| `[excited]`, `[suddenly thrilled, voice jumping up]` | Strong: pitch up 30-100%, louder |
| `[shouting]` (mid-line) | Louder and higher from the cue onward |
| `[sad]` | Quieter, lower and slower |
| `[laughs]` (mid-line) | Inserts a laugh at that point |
| `[pause]` | Works on its own: a 0.8-2 s gap (length varies). Lost when placed right before another bracket cue. Right before a `<whisper>` tag it made the model drop the rest of the line in 2 of 6 takes (one went silent for 16 s) |
| `[short pause]` | Little effect |
| `<slow>...</slow>` | Modestly slower (whole line ~12-18% longer) |
| `<whisper>...</whisper>` around the **first** sentence | A true whisper in most takes (7 of 9) |
| `<whisper>...</whisper>` around the **last** phrase of a line | Weaker: a true whisper in about 1 in 3 takes, otherwise just quieter |
| `<whisper>` around several sentences | Mostly fails (0 of 4): the whisper fades after about a sentence and drifts back to the reference voice. Wrap each sentence in its own tag instead (2 of 3) |
| `[whispers]`, `[whispering]`, `[leaning in, whispering conspiratorially]` | Unreliable: usually just quieter; once whispered a sentence then drifted back |

Tips:

- Keep whispers short, use the `<whisper>` tag, and prefer whispering at the start of a line; the
  voice tends to pull back toward how the reference clip sounds (here, a voiced newsreader).
- Give each bracket cue its own spot in the text; don't stack two bracket cues back to back, and
  don't put `[pause]` directly before a `<whisper>` tag.
- If a take ends early or trails into long silence, the model dropped part of the line: just
  regenerate it.
- Takes vary from run to run; generate a few and pick the best when a cue matters.

Other notes:

- `--ref_text` is required with `--ref_audio` and must be the exact transcript of the reference clip.
- Leave `--temperature`/`--top_p`/`--top_k` unset so the model's own sampling defaults are used.
